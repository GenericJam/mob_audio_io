# mob_audio_io: Agent Instructions

You're in **mob_audio_io**, a Mob capability plugin: low-latency audio
streams (output, input, duplex; AAudio on Android, RemoteIO /
VoiceProcessingIO + `AVAudioSession` on iOS), device lists and file decoding,
with a C ABI (`priv/include/mob_audio_io.h`) that an app's own static NIF
uses to render and capture audio. Linear: MOB-531. `docs/VERIFICATION.md`
has what was measured on phones (and the spike that preceded the plugin).

Also read `~/code/mob/AGENTS.md`, `~/code/mob/MOB_PLUGINS.md` (manifest
schema) and `~/code/mob/guides/upstream_first.md` (the checklist this plugin
follows).

> Keep this file current: API shape, gotchas, host requirements.

## Anatomy

* `priv/include/mob_audio_io.h`: the C ABI (`mai_register`, `mai_post`,
  `mai_now_ns`, `mai_processor`, `mai_time`). Thread rules are in its header
  comment. ABI 1 is frozen with 0.1.0: bump `MAI_ABI_VERSION` on any
  incompatible change.
* `priv/native/common/mai_core.c`: registry, stream table, `mai__process`
  (capture then render, stream clock, input meter, counters), the
  presentation-time anchor (seqlock) and timing math, the `mai_post` SPSC
  ring, and the streaming decode's state machine (`mai__dec_*`: slots and
  ids, mono fold, chunking, `max_ms`, the ack window, cancel, the sink or
  processor the chunks go to). No erl_nif, no platform API:
  `test/c/mai_core_test.c` runs it on the host.
* `priv/native/common/mai_nif.c`: the NIF functions, owner monitors, the
  event thread (reopen with backoff, xrun tuning, the anchor poll, posts,
  messages; parked on a condvar while no stream is open), a thread per
  file decode (`decode_main`: `be_decode`, then the end; the sink sends the
  owner its messages), and the `be_*` backend interface the platform files
  implement.
* `priv/native/android/mob_audio_io_nif.c`: AAudio (dlopen), JNI (devices,
  RECORD_AUDIO), AMediaCodec decoding (dlopen).
* `priv/native/ios/mob_audio_io_nif.m`: the `AVAudioSession` policy across
  streams, permissions, notifications; it includes the plain-C Apple parts
  (audio unit callbacks, ExtAudioFile decoding) that the macOS CI job also
  runs against real CoreAudio.
* Both platform files `#include "../common/mai_nif.c"`, so the ABI's symbols
  are the same code on both; `scripts/check_abi_symbols.sh` checks it in CI.
* `src/mob_audio_io_nif.erl`: the NIF's Erlang module.
* `lib/mob_audio_io.ex` (API, option validation, the moduledoc is the
  spec; `decode/2` collects a `decode_stream/3`), `native.ex`, `fake.ex` +
  `fake/wav.ex` + `fake/decoder.ex` (a process per Fake decode),
  `backend.ex` (behaviour), `log.ex` (logs native events with the
  `[mob_audio_io]` prefix), `self_test.ex`.
* `example/`: a `mob.new` app (`com.genericjam.audioiospike`) whose
  `c_src/spike_dsp.c` (+ `verify_dsp.c`) registers a click, Magpie's
  sampler core, `"tone_loop"` and `"loop_latency"`. `AudioIoSpike.Probe` is
  the verification, over RPC.

## Testing

`mix test` (Fake backend, option validation, WAV decoding and the Fake's
streaming decode, self-test classification, and the C core's host test when
`cc` exists). CI also runs the C core under ASan+UBSan and TSan, compiles
the Android NIF with the NDK and the iOS NIF with Xcode's clang
(`-Werror`), checks the ABI symbols, runs the Apple C parts against
CoreAudio on macOS (streaming 5-minute WAV/M4A/MP3 files: memory, cancel),
and loads the real NIF into a host BEAM (`test/c/mai_nif_host.c`, the
ExtAudioFile decode and no streams) for `test/host_nif_smoke.exs`. On this
Mac run `test/c/mai_apple_test.c` with `MAI_APPLE_TEST_NO_HARDWARE=1`: its
hardware part opens the default output (silent, but it is the speaker).

On a device: `cd example`, zig **0.17.0** first on `PATH`
(`~/.local/share/mise/installs/zig/0.17.0/bin`), lease the device
(`agent-lease`), `mix mob.deploy --native --android --device <serial>` (or
`--ios --device <udid>`), then:

* Android / simulator: `mix mob.connect --no-iex`, then
  `mix run --no-start scripts/rpc.exs <node> 'AudioIoSpike.Probe.run_all()' 600000`.
* iPhone: the Mac can't reach the phone's Wi-Fi-named node (EHOSTUNREACH,
  macOS local-network privacy). Launch it named for 127.0.0.1 and go
  through usbmuxd: `xcrun devicectl device process launch --device <udid>
  --terminate-existing --environment-variables '{"MOB_NODE_HOST":"127.0.0.1"}'
  com.genericjam.audioiospike`, then
  `mix run --no-start scripts/rpc.exs --iphone <udid> '<elixir>' <timeout>`
  (it runs `iproxy` to the phone's port 9101).

## Releases

Bumping `version` in `mix.exs` on `main` publishes to Hex through
`.github/workflows/release.yml` (added with the 0.1.0 bump; it needs the
`HEX_API_KEY` and `MOB_PLUGIN_SIGN_KEY` repo secrets). Bump only when the
latest `tests` run on `main` is green; say so with `@all` on Muster `#mob`
first; then watch the `release` and `tests` runs and confirm with
`mix hex.info mob_audio_io`.

## Gotchas

* The example uses the plugin as a path dependency (`{:mob_audio_io, path:
  ".."}`); mob_dev names a path plugin by its directory, so the checkout
  must be called `mob_audio_io` (worktrees: `<dir>/mob_audio_io`). App C
  includes the header by a relative path (MOB-541):
  `../../priv/include/mob_audio_io.h` here,
  `../deps/mob_audio_io/priv/include/mob_audio_io.h` with the Hex package.
* `render`/`capture` must not lock, allocate, log or call `enif_*`.
  `mai_post` is single-producer: call it only from the stream's callbacks.
* `stream_event(STARTED)` runs before the first callback on a normal
  thread: that's where a processor learns the rate (Magpie's `SP_CMD_RATE`).
* Processors exist once the app's NIF module is loaded: pass `module:` to
  `open/3`.
* Never call `AAudioStream_getTimestamp` below API 31: it aborts the process
  on Android 11's legacy path. The core's anchor poll guards it.
* iOS times are on mach_absolute_time's clock (`CLOCK_UPTIME_RAW`), the
  clock of `AudioTimeStamp.mHostTime` and mob_midi, not Darwin's
  `CLOCK_MONOTONIC`.
* MOB_RELEASE doesn't reach plugin code (MOB-510): there is no test-only
  native code here; `reset_stats/1` and the built-in processors are safe to
  ship.
* A decode's messages to its owner go out under `g_dec_lock` (that is what
  makes "nothing after `decode_cancel/1` but `:decode_cancelled`" hold);
  `decode_ack/2` and `decode_cancel/1` take it on a normal scheduler, so
  keep the work under it to a send. A processor's `capture` runs outside
  it, on the decode's thread.

## Observing a running app (Insider)

When a problem shows up only while the plugin runs inside an app (a reply that never arrives, a crash in a callback, a process that stalls or a mailbox that grows), observe the host app's dev node with [Insider](https://hexdocs.pm/insider) instead of guessing from the code:

1. Install the CLI once: `mix escript.install hex insider_lab`, and put Mix's escripts directory on `PATH`.
2. In the host app (e.g. `~/code/mob_plugin_demo`), deploy a dev build with `mix mob.deploy`. Its `config/config.exs` needs `if config_env() == :dev, do: config(:insider, :environment, :development)`: Insider only observes development nodes, and Mix doesn't run on a device. On Android, run `mix mob.connect --no-iex` first.
3. In the host app, `mix mob.insider` (mob_dev 0.7.37 or later) prints the node, the cookie file and the commands. The loop: `capabilities --load`, `start --component logger`, `mark`, exercise the plugin on the device, `digest --since-mark --human`, `stop`.

iOS simulators and Android devices only: a physical iPhone's node isn't on this Mac's loopback, and `insider-lab` refuses it. Release builds (`mix mob.release`) are refused too. Full walkthrough: [Observing a running app with Insider](https://hexdocs.pm/mob/agentic_coding.html#observing-a-running-app-with-insider).
