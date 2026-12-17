# iOS frameworks

Three bundles belong here and **none of them are in git**. `python3 run_ios.py` downloads
`runtime.zip` + `bridge.zip`. It slices the bridge to ios-arm64 `.framework` copies. The engine stays `facerecognitionsdk.xcframework`.

| Bundle | What it is | Source |
| ------ | ---------- | ------ |
| `FaceLivenessBridge.framework` | The Objective-C face of the native liveness screens | `bridge.zip` on the [FaceLivenessDetection-iOS release](https://github.com/Faceplugin-ltd/FaceLivenessDetection-iOS/releases/latest) |
| `FaceLivenessKit.framework` | The engine lifecycle the bridge calls | the same `bridge.zip` |
| `facerecognitionsdk.xcframework` | The engine | `runtime.zip` on the [FaceRecognition-LivenessDetection-iOS release](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-iOS/releases/tag/latest) |

`fp_releases.py` re-slices the bridge xcframeworks to the device `.framework` copies the binding project references. The engine is linked as the xcframework.

A usable bridge must contain a real Mach-O (`FaceLivenessBridge.framework/FaceLivenessBridge`).
An Info.plist-only stub (from a failed `xcodebuild -create-xcframework` without
`-allow-internal-distribution`) causes MT158 at link time — delete `Frameworks/` and re-fetch
after a good `bridge.zip` is published.

## Why a bridge at all

The liveness screens in
[FaceLivenessDetection-iOS](https://github.com/Faceplugin-ltd/FaceLivenessDetection-iOS) are
Swift, and .NET for iOS can only bind Objective-C. That repository therefore publishes
**FaceLivenessBridge**, a framework target whose only job is to put an `@objc` face on the same
screens — it compiles the very same source files the app does, so the two cannot drift.

<details>
<summary>Rebuilding the bridge yourself instead</summary>

Requires macOS with Xcode:

```bash
cd FaceLivenessDetection-iOS
./scripts/build_bridge.sh
cp -R build/xcframeworks/FaceLivenessBridge.xcframework \
      build/xcframeworks/FaceLivenessKit.xcframework \
      <this repo>/src/FaceLiveness.Net.Maui/Platforms/iOS/Frameworks/
# then re-run python3 run_ios.py so fp_releases.py slices the device .framework copies
```
</details>

**Device only** (`ios-arm64`). The engine ships no simulator slice, which is the same reason the
app only runs on a physical phone.

`src/FaceLivenessBridge.Binding/` binds the bridge; the app's build fails with a named list if any
of the three is missing, so a missing runtime is reported before the compiler runs.
