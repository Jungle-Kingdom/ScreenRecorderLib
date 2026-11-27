# Rift Kingdom patches to ScreenRecorderLib

This repository is Rift Kingdom's fork of [sskodje/ScreenRecorderLib](https://github.com/sskodje/ScreenRecorderLib).
Rift Recorder's helper uses it. The upstream MIT licence (`LICENSE`) and its copyright notice
are kept unchanged. Every change the fork makes on top of upstream is listed here.

- **Base:** upstream tag `v6.6.0` (commit `39ad1e2`). The fork does not follow `master`, which is
  v7 and changes the audio API.
- **Branch:** `rk/backpressure` holds the patches.
- **Tags:** `v6.6.0-rk.N`, where `v6.6.0` is the upstream base and `N` counts this fork's releases
  on that base (`v6.6.0-rk.1`, `v6.6.0-rk.2`, ...). On a new upstream base the counter starts again
  at 1 (for example `v6.7.0-rk.1`). Pushing a `v*` tag runs `.github/workflows/release.yml`, which
  publishes `ScreenRecorderLib.x64.zip`, `.x86.zip` and `.ARM64.zip` as release assets.

## Patch 1: drop video frames while the encoder is briefly full

**Why.** With AMD's AMF hardware H.264 encoder, `IMFSinkWriter::WriteSample` sometimes returns
`MF_E_SAMPLEALLOCATOR_EMPTY` (`0xC00D4A3E`) when the encoder's sample pool is momentarily
exhausted, for example while another app is using the same encoder. Upstream treats
any failed video write as fatal, so a fraction of a second of encoder pressure ends the whole
recording. The fork drops the video frame instead and keeps recording, and only gives up if the
encoder stays full for a long time.

**What changes** (`ScreenRecorderLibNative/OutputManager.cpp`, `OutputManager::RenderFrame`, video
branch):

- When the video write returns `MF_E_SAMPLEALLOCATOR_EMPTY`, the frame is dropped: the drop
  counter goes up, the video time (`StartPos`) of the first drop in the current streak is kept,
  the frame's audio is written exactly as on a successful write (including the silence padding
  and its bookkeeping), and `RenderFrame` returns `S_OK`.
- A successful video write ends the streak.
- If a streak spans more than 3000 ms of video time (the current dropped frame's `StartPos`
  minus the first dropped frame's `StartPos` of the streak), `RenderFrame` returns the original
  `HRESULT` with upstream's log text, so the recording fails exactly as upstream would.
- Every other failing `HRESULT` behaves exactly as upstream. Audio write failures, slideshow and
  screenshot modes are unchanged.
- A `LOG_WARN` line is written on the first drop of a streak and on every 60th drop of the
  recording.

**Managed API.** `ScreenRecorderLib.Recorder.DroppedFrameCount` (read-only `Int64`): video frames
dropped in the current or last recording, 0 at the start of a recording, safe to read from any
thread. It is plumbed through `RecordingManager::GetDroppedFrameCount()`, which mirrors the
`OutputManager` counter after every rendered frame.

**Fault injection.** For tests, set the environment variable
`RR_SRL_INJECT_ALLOCATOR_EMPTY="<startMs>:<count>"` in the recording process. It is read once
when each recording starts. Once the video time reaches `startMs`, the next `count` video writes
return `MF_E_SAMPLEALLOCATOR_EMPTY` without touching the sink writer, and then take the same drop
path as a real one (counted, part of a streak, audio still written). Unset, or malformed (not two
non-negative decimal integers separated by a colon), means no injection; a malformed value logs a
warning. Example: `RR_SRL_INJECT_ALLOCATOR_EMPTY=5000:30` drops 30 video frames starting 5 s in.

## Workflow change

`.github/workflows/release.yml`: the `release` job has `permissions: contents: write`, because
the fork's default workflow token is read-only and the release action has to create the release.
No build setting changes: the DLL is built with the same toolset, configuration and runtime
linkage as upstream.

## Rebasing onto a new upstream tag

1. Fetch upstream tags: `git remote add upstream https://github.com/sskodje/ScreenRecorderLib.git`
   (once), then `git fetch upstream --tags`.
2. Create a branch from the new tag, for example `git switch -c rk/backpressure-v6.7.0 v6.7.0`.
3. Cherry-pick the fork's commits from `rk/backpressure` (the commits after `v6.6.0`), resolving
   conflicts in `OutputManager.cpp` `RenderFrame` by re-applying the behaviour above to the new
   code.
4. Push the branch and wait for the `MSBuild` workflow to go green for x64 and x86.
5. Run Rift Recorder's injection tests against the new build, then tag `v6.7.0-rk.1` and push the
   tag to publish the release.
