## 2023-04-17
\[[docs](https://docs.rs/thindx-xaudio2/0.0.0-2023-04-17/),
~~milestone~~,
[diff](https://github.com/MaulingMonkey/thindx-xaudio2/compare/2022-11-19...2023-04-17)\]
`thindx-xaudio2` only: Re-export <code>[xaudio2](https://docs.rs/thindx-xaudio2/0.0.0-2023-04-17/thindx_xaudio2/xaudio2_9/xaudio2/)::[HResult{,Error}](https://docs.rs/thindx-xaudio2/0.0.0-2023-04-17/thindx_xaudio2/xaudio2_9/xaudio2/#reexports)</code>

## 2022-11-19
\[[docs](https://docs.rs/thindx-xaudio2/0.0.0-2022-11-19/),
[milestone](https://github.com/MaulingMonkey/thindx-xaudio2/milestone/3?closed=1),
[diff](https://github.com/MaulingMonkey/thindx-xaudio2/compare/2022-10-10...2022-11-19)\]

Internal changes:
* Avoid `eprint!` when catching panics, as it can panic, which is theoretically UB in the xaudio2 threads.
* Internal simplifications

## 2022-10-10
\[[docs](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-10/),
[milestone](https://github.com/MaulingMonkey/thindx-xaudio2/milestone/2?closed=1),
[diff](https://github.com/MaulingMonkey/thindx-xaudio2/compare/2022-10-07...2022-10-10)\]
API cleanup

API changes:
* Marked [`xaudio2::create`](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-10/thindx_xaudio2/xaudio2_9/xaudio2/fn.create.html#safety) `unsafe`, allowed `None` for `processor`.
* Removed [`IXAudio2SourceVoiceTyped`](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-07/thindx_xaudio2/xaudio2_9/struct.IXAudio2SourceVoiceTyped.html) in favor of new [`xaudio2::SourceVoiceDynamic`](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-10/thindx_xaudio2/xaudio2_9/xaudio2/struct.SourceVoiceDynamic.html)
* Introduced [`thindx_xaudio2::disable_catch_unwind`](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-10/thindx_xaudio2/fn.disable_catch_unwind.html)

Internal changes:
* Fixed another spatial provenance issue: [4d767b3](https://github.com/MaulingMonkey/thindx-xaudio2/commit/4d767b35bf1446d4f003850563187dcfb707cf5f)
* Diagnosed lingering instability as an actual hardware issue with executing AVX instructions on my system: [#20](https://github.com/MaulingMonkey/thindx-xaudio2/issues/20)

Other:
* Introduced [`examples/play-wav.rs`](https://github.com/MaulingMonkey/thindx-xaudio2/blob/2022-10-10/crates/thindx-xaudio2/examples/play-wav.rs)

## 2022-10-07
\[[docs](https://docs.rs/thindx-xaudio2/0.0.0-2022-10-07/),
[milestone](https://github.com/MaulingMonkey/thindx-xaudio2/milestone/1?closed=1),
[diff](https://github.com/MaulingMonkey/thindx-xaudio2/compare/930004080ae03f17efb731c981dae9965f6c0720...2022-10-07)\]
Initial release
