# clipforge-ffmpeg

LGPL FFmpeg binaries for the ClipForge video editor, built in the open by GitHub Actions
from the archived [ffmpeg-kit](https://github.com/arthenica/ffmpeg-kit) v6.0 build scripts.

- **Android:** `ffmpeg-kit-android-clipforge.aar` (arm64-v8a, x86_64; API 24+; MediaCodec)
- **iOS:** `ffmpeg-kit-ios-clipforge.zip`: xcframeworks (arm64 device, arm64/x86_64 simulator; iOS 12.1+; VideoToolbox)
- **Included:** FFmpeg 6.0, FreeType (text), FriBidi. **No GPL code.**

## Build

- **Test build:** Actions → *build* → *Run workflow*. The files appear as run artifacts.
- **Release:** push a tag such as `v6.0-cf1`. The workflow publishes a GitHub Release with
  the two files, `SHA256SUMS`, and a build-provenance attestation.

## Use in ClipForge

Download the release files into `clipforge/vendor/ffmpeg/`, check them against `SHA256SUMS`, then
set (in `eas.json` → `build.<profile>.env`):

```
FFMPEG_IOS_URL=./vendor/ffmpeg/ffmpeg-kit-ios-clipforge.zip
FFMPEG_ANDROID_URL=./vendor/ffmpeg/ffmpeg-kit-android-clipforge.aar
FFMPEG_VARIANT=full
```

See [NOTICE.md](NOTICE.md) for sources and licences. Licence: LGPL-3.0 (see [LICENSE](LICENSE)).
