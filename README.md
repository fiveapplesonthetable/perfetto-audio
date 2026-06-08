# perfetto-audio (design)

Audio for Perfetto, the same way `android.display.video` did video: a data
source that records what the device played during a trace, and a UI plugin that
shows it on the timeline as a waveform you can scrub and play back. This repo is
the design for that single CL — what to add and how it fits together.

## The idea

Video frames work because SurfaceFlinger already composites the final screen;
the data source taps that, encodes it, and writes each frame onto the trace
clock. Audio has the same shape: **AudioFlinger** already mixes every app's
output into one stream. Tap that mix, encode it, and write each chunk onto the
timeline. Then any event in the trace lines up with what you could hear at that
instant.

```
AudioFlinger output mix ──tap──> MediaCodec (AAC/Opus) ──> TracePacket.audio_frame
                                                            (on the boot-time clock)
        │
        ▼
trace_processor: __intrinsic_audio_frames (+ encoded blob)
        │
        ▼
UI plugin: waveform track + WebCodecs AudioDecoder -> WebAudio playback
```

## Where it runs

In **audioserver**, inside AudioFlinger, as a Perfetto data source — the audio
counterpart to running the video data source next to SurfaceFlinger. AudioFlinger
is where all tracks are mixed, so its output thread already has the final PCM;
the data source adds an output tap that copies the mixed buffer to an encoder.
It only runs while the mix is active, so a silent device costs nothing (the audio
analogue of video's "emit on change").

## How a chunk is produced

1. When a trace enables the `android.audio` data source, AudioFlinger attaches a
   tap to the output mix thread.
2. The mixed PCM is fed to a `MediaCodec` audio encoder (AAC-LC by default; Opus
   optional — both decode in the browser via WebCodecs).
3. The encoder output is drained on a worker thread. The first output is the
   codec config (AudioSpecificConfig / Opus header) written once; after that, one
   `TracePacket.audio_frame` per encoded frame (~20 ms), stamped with
   `BUILTIN_CLOCK_BOOTTIME` and carrying the codec `pts_us`.
4. Each frame also carries a cheap `peak`/`rms` amplitude (computed from the PCM
   before encoding) so the UI can draw the waveform without decoding anything.

This matches the video pipeline: tap the already-mixed output, hardware/soft
encode in place, drain on a worker, one packet per unit on the trace clock.

## Wire format

`AudioFrame` is a new `TracePacket` field (see `audio_frame.proto`). A config
packet carries codec, sample rate, channels, stream name, and `codec_config`; the
rest carry `au_data`, `pts_us`, and the amplitude hints. `AudioFrameError`
reports encoder/tap failures, the same pattern as video.

## trace_processor

Parse the packets into `__intrinsic_audio_frames` (`id, ts, stream_id, codec,
pts_us, is_config, sample_rate, channels, peak, rms`), with the encoded bytes in
a blob fetched by `__intrinsic_audio_frame_au_data(id)`. The `peak`/`rms` columns
are enough to render the track; the blob is only read for playback.

## UI

A `dev.perfetto.Audio` plugin adds one track per stream:

- **Waveform** drawn from the `peak`/`rms` columns (no decode needed) — the audio
  analogue of the video track's frame slices.
- **Playback / scrub**: on selection, decode the frames in range with a WebCodecs
  `AudioDecoder` and schedule them on a WebAudio `AudioContext`, with the timeline
  cursor driving playback position — the analogue of the video preview's
  decode-from-keyframe + `requestAnimationFrame` paint loop.
- Hover shows the local level.

WebCodecs `AudioDecoder` (codec `mp4a.40.2` for AAC-LC or `opus`) plus the codec
config from the config packet is all the browser needs; no container.

## What's different from video

- Audio is continuous, not event-driven, so frames are emitted at the encoder's
  steady cadence while sound is playing (gated off during silence).
- The track is a waveform, not thumbnails. Storing `peak`/`rms` per frame lets
  the UI draw it cheaply and only decode for playback.
- Playback is WebAudio scheduling rather than canvas painting.

## Overhead

Audio is tiny next to video — a few tens of kbit/s encoded — and the encode is a
light MediaCodec path. The output tap is a buffer copy on the mix thread. A
per-stream byte cap (like the video size cap) bounds worst case.

## Scope of the CL

One CL, four parts, mirroring the video change:
1. `audio_frame.proto` + the `TracePacket` field.
2. The AudioFlinger data source (tap + encoder + emit) in audioserver.
3. The trace_processor importer and `__intrinsic_audio_frames` table.
4. The `dev.perfetto.Audio` UI plugin (waveform track + WebAudio playback).

## Open questions

- Output mix only, or also capture input (mic) and per-app streams as separate
  `stream_id`s? Privacy review needed for mic/secure audio.
- AAC-LC (universal encoder) vs Opus (smaller, better) as the default.
- Whether the waveform envelope is good enough from `peak`/`rms`, or trace_processor
  should also expose a downsampled PCM summary for zoomed-in views.
- Secure/DRM audio: exclude from the tap, the way secure layers are excluded from
  the video mirror.
