# ClipForge FFmpeg build: notices

These binaries are built unmodified by the GitHub Actions workflow in this repository
(`.github/workflows/build.yml`), from the following sources:

| Component | Version | Source | Licence |
| --- | --- | --- | --- |
| ffmpeg-kit | v6.0 | https://github.com/arthenica/ffmpeg-kit (tag `v6.0`) | LGPL-3.0 |
| FFmpeg | n6.0 | https://github.com/arthenica/FFmpeg (tag `n6.0`, fetched by ffmpeg-kit) | LGPL-3.0-or-later (built with `--enable-version3`) |
| FreeType | 2.13.0 | https://github.com/arthenica/freetype2 (tag `VER-2-13-0`) | FreeType License (FTL) |
| FriBidi | 1.0.13 | https://github.com/arthenica/fribidi (tag `v1.0.13`) | LGPL-2.1-or-later |

No GPL components are enabled (no `--enable-gpl`, no x264/x265). Video is encoded with
the platform hardware encoders (Android MediaCodec, Apple VideoToolbox).

Portions of this software are copyright © The FreeType Project (www.freetype.org). All rights reserved.

The exact source for every binary is the commit of this repository that produced it,
plus the upstream tags above. Each release lists SHA-256 checksums and carries a GitHub
build-provenance attestation, which you can check with:

```
gh attestation verify <file> --repo leelamadhuri007/clipforge-ffmpeg
```
