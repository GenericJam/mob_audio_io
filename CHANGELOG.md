# Changelog

## [Unreleased]

- Android 8-11: `present_ns` (output and input) is a frame-linear estimate:
  the callbacks' raw times (wake time plus the buffer) fitted to a line that
  a slow correction (1 s time constant) keeps on the device's clock, so
  consecutive blocks are `frames / rate` apart instead of following the
  callback's wake-up jitter (up to a burst). A single late wake is ignored;
  two raw times in a row over 20 ms off (a stall, an underrun's lost time)
  start a new line. The duplex input, which has no timestamps on any API
  level, uses the same estimate on its own position. (MOB-549)
- Android: a stream's AAudio streams are stopped, and AAudio has reported
  them stopped, before they close and the duplex ring is freed: a late
  callback could otherwise run after `STOPPED` into freed memory. (MOB-547)
- iOS: after a media-services reset the session's category, mode, rate, IO
  buffer and preferred input are set again when the streams reopen
  (before, a reopened input or `:voice` stream could run without
  PlayAndRecord or VoiceChat). (MOB-547)
- iOS: the preferred input follows the open input streams: when one that
  asked for a device closes, the newest remaining stream's device (or the
  system's choice) is preferred within 100 ms. (MOB-547)

## 0.1.0

- C ABI `priv/include/mob_audio_io.h` (ABI 1): `mai_register`,
  `mai_unregister`, `mai_post`, `mai_abi_version`, `mai_now_ns`;
  `mai_processor` (render, capture, `stream_event(ctx, stream, event,
  time)`) and `mai_time` (stream frame, host ns, presentation ns, rate,
  channels). iOS times are on mach_absolute_time's clock (the clock of
  `AudioTimeStamp.mHostTime` and mob_midi), Android's on CLOCK_MONOTONIC.
- Presentation time per block: iOS from `mHostTime` plus the session's
  latency; Android 12+ from AAudio timestamps (polled off the audio thread),
  Android 8-11 estimated from the buffer, never calling
  `AAudioStream_getTimestamp`, which aborts there.
- `MobAudioIo.open/3` takes `:module` (the app's NIF module, loaded first),
  `:channels`, `:input_channels`, `:preset`, `:device`, `:input_device`; a
  failed open returns the platform's detail (`{:error, {:unavailable,
  detail}}`).
- `status/0`: `cb_frames` (the last callback's), `cb_frames_min/max`,
  `input_latency_ms`, `present`, `input_underflows`, `in_peak_db`,
  `in_rms_db`.
- Posts still queued at close reach the owner before `:stopped`, or are
  counted in `:stopped`'s `posts_dropped` when the owner has exited.
- The event thread sleeps while no stream is open; failed reopens back off
  from 0.5 s to 8 s.
- iOS: an interruption that began while the app was suspended, or whose end
  never came, is recovered when the app returns to the foreground.
- `MobAudioIo.devices/1`.
- `MobAudioIo.decode_stream/3`: a file decoded on a thread of its own and
  handed out in chunks as it decodes, to the owner (`{:mob_audio_io,
  :decoded, id, binary}`, at most `window:` chunks unacknowledged:
  `decode_ack/2`) or to a registered processor's `capture` on the decode's
  thread (`processor:`), with `:decode_started` and one end
  (`:decode_done`, `:decode_cancelled`, `:decode_error`); `mono:`,
  `chunk_frames:`, `max_ms:` (`:too_long`, at once from the file's stated
  length). `decode_cancel/1` stops it within one codec buffer and releases
  the codec; the owner's exit cancels it. `decode/2` collects one; the Fake
  runs both on WAV. CI decodes 5-minute WAV, M4A and MP3 files in chunks on
  macOS (memory bounded, cancel mid-file), through the real NIF too.
- `MobAudioIo.SelfTest` checks output and, when the microphone is
  permitted, input.
* Android: AAudio input with presets (default, generic, performance,
  unprocessed, voice) and device selection, duplex (input read as 16-bit in
  the output callback through a ring), `RECORD_AUDIO` check, `devices/1`
  through `AudioManager`, file decoding through `AMediaCodec`.
* iOS: RemoteIO input (VoiceProcessingIO for `:voice`), duplex in one unit,
  the session configured from all open streams, preferred input by port UID,
  microphone permission check, `devices/1`, file decoding through ExtAudioFile.
* A stream lost within 1 s of each start backs off (0.5 s to 8 s) instead
  of reopening at once; an explicit Android device that disappears falls
  back to the system's route on reopen.
* Manifest: `RECORD_AUDIO` and `NSMicrophoneUsageDescription`.
* CI: the C core under ASan+UBSan and TSan; the Apple C parts against real
  CoreAudio on macOS.
