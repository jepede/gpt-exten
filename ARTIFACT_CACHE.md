# Artifact Cache

GitHub Actions 可复用 Artifact 索引。下载资源前优先按 `Name + Version + Platform + Architecture` 查询；是否仍可用以 GitHub 实际返回的 `expires_at` 为准。

## Index
| AOSP Clang 14.0.7 Linux ARM64 | 14.0.7 / AOSP r450784e / build 8508608 | Linux / glibc | AArch64 native | `44999143557` | SPLIT × 2 (103,131,080 B) | `2027-02-20T07:38:21Z` |
| AOSP Clang 17.0.2 Linux ARM64 | 17.0.2 / AOSP r487747c / build 10087095 | Linux / glibc | AArch64 native | `44999143557` | SPLIT × 2 (110,287,280 B) | `2027-02-20T07:38:21Z` |
| AOSP Clang 18.0.0 Linux ARM64 | 18.0.0 / AOSP r510928 / build 11368308 | Linux / glibc | AArch64 native | `44999143557` | SPLIT × 2 (112,869,784 B) | `2027-02-20T07:38:21Z` |
| AOSP Clang 19.0.1 Linux ARM64 | 19.0.1 / AOSP r536225 / build 12833971 | Linux / glibc | AArch64 native | `44999143557` | SPLIT × 2 (123,311,708 B) | `2027-02-20T07:38:21Z` |
| AOSP Clang 22.0.1 Linux ARM64 | 22.0.1 / AOSP r584948c / build 15323222 | Linux / glibc | AArch64 native | `44999143557` | SPLIT × 2 (134,384,844 B) | `2027-02-20T07:38:21Z` |
| AOSP Clang 12.0.5 Linux ARM64 | 12.0.5 / AOSP r416183b / 7284624 | Linux / glibc | AArch64 native host | `44970015495` | SPLIT × 1 (92,199,348 B) | `2027-02-20T01:08:19Z` |
| Godot 4.7.2 Editor | 4.7.2-stable | Linux | x86_64 | `44689846405` | SINGLE | `2027-02-18T06:43:45Z` |
| IL2CPP managed Linux tools | Il2CppDumper 6.7.46 + ILSpy 11.2.0.10050 + .NET 10.0.15 + Keystone 0.9.2 | Linux | x86_64 / AArch64 (Keystone x86_64) | `43712010762` | SINGLE | `2027-02-13T12:04:50Z` |
| Il2CppDumper source | v6.7.46 | Any | Any | `38414524682` | SINGLE | `2027-01-11T14:34:29Z` |
| ARM64 RE offline analysis wheels | unicorn 2.1.4 + capstone 5.0.6 + pyelftools 0.32 | Linux / Python 3.13 | x86_64 host / AArch64 target | `41417939591` | SINGLE | `2027-01-31T09:06:13Z` |
| Honor of Kings IL2CPP coordinate native kit | 12.1.1.1 | Android | arm64-v8a | `40311637215` | SINGLE × 4 | `2027-01-24T10:59:21Z` |
| OSS NDK r28c pinned source snapshot | cJSON 1.7.19 + zlib 1.3.1 + xxHash 0.8.3 | GitHub source / Any | Portable C source | `40162823267` | SINGLE | `2027-01-23T04:41:50Z` |
| OSS Android ARM64 NDK r28c cJSON+zlib+xxHash | cJSON 1.7.19 + zlib 1.3.1 + xxHash 0.8.3 | Android API35 / Linux | arm64-v8a target, x86_64 host | `40162461240` | SINGLE | `2027-01-23T04:35:49Z` |
| Android NDK minimal Clang/LLD | r28c-minimal-v1 | Linux | x86_64 host + AArch64 target | 39121838147 | SPLIT × 2 (95 MB) | 2027-01-16T11:05:31Z |
| Mozilla NSS TLS Root Store | release-b9bd270cfa3e-20261005 | Any | Any | `37253767754` | SINGLE | `2027-01-03T02:02:10Z` |

| Name | Version | Platform | Architecture | Run ID | Storage | Expires At |
|---|---|---|---|---:|---|---|
| radare2 and native r2ghidra | 6.2.2 | Linux / glibc | AArch64 host | `43712258073` | SINGLE | `2027-02-13T12:07:42Z` |
| Native Python RE wheels | Capstone 5.0.6 + Unicorn 2.1.4 + Keystone 0.9.2 | Linux / CPython | AArch64 host and target | `43712201463` | SINGLE | `2027-02-13T12:07:03Z` |
| Cpp2IL CLI and Stripped CodeReg Support | 2022.1.0-pre-release.21 | Linux / glibc | x86_64, aarch64 | `43711759007` | SINGLE | `2027-02-13T12:01:48Z` |
| Android 36 ARM64 graphics/framework sysroot | android36-r02-graphics-20261017 | Android API36 | AArch64 | 39007458676 | SINGLE | 2027-01-15T05:45:59Z |
| Android 36 ARM64 i18n ICU APEX | android36-r02-i18n-20261017 | Android API36 APEX | AArch64 | 39007941479 | SINGLE | 2027-01-15T05:54:10Z |
| QEMU TCG Plugins: execlog/hotblocks/vmptrace | v10.0.13-plugin-api4-20261017 | Ubuntu 24.04 / Linux (QEMU Debian 13) | x86_64 host, AArch64 guest | `39003891690` | SINGLE | `2027-01-15T04:47:37Z` |
| Android Emulator (Ranchu/GLES) | 37.2.12.0 | Linux | x86_64 | `39122587987` | SPLIT × 4 | 2027-01-16T11:16:44Z |
| Android Platform-Tools ADB cached subset | 37.0.1 | Linux | x86_64 | `39123346053` | SINGLE | 2027-01-16T11:28:02Z |
| AOSP API36 full ARM64 SDK image (~95 MB partitions) | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `39119724365` | SPLIT × 9 | 2027-01-16T10:33:28Z |
| AOSP API36 full ARM64 SDK image | 36_r02-full-v1 | Android 16 / API36 | AArch64 | `39003325276` | SPLIT × 3 | `2027-01-15T04:38:31Z` |
| AOSP API35 full ARM64 SDK image | 35_r02-full-v1 | Android 15 / API35 | AArch64 | `39002974865` | SPLIT × 2 | `2027-01-15T04:32:52Z` |
| QEMU AArch64 User Static | 1:10.0.13+ds-0+deb13u1 | Debian 13 / Linux | x86_64 host + AArch64 guest | `39001231108` | SINGLE | `2027-01-15T04:05:09Z` |
| PRoot runtime bundle | 5.1.0-1.3 | Debian 12 / Linux | x86_64 | `38999498688` | SINGLE | `2027-01-15T03:37:28Z` |
| ARM64 NDK C debugging validation | r28c-run38642113778 | Ubuntu 24.04 Linux / Android Bionic API 36 | x86_64 host + AArch64 guest | `38642113778` | SINGLE | `2027-01-12T21:40:57Z` |
| Delta Force CN Android APK | 1.201.37117.67 | Android | arm64-v8a | `38596903200` | SPLIT × 4 | `2027-01-12T16:18:07Z` |
| PUBG CTF GL APK | 4.6.0-v1.0.1 | Android | arm64-v8a | `38431125316` | SINGLE | `2027-01-11T16:30:53Z` |
| Google Android Key Attestation trust reference | 2026-10-13 | Any | Any | `38354591700` | SINGLE | `2027-01-11T06:03:07Z` |
| UPX KeyGuard Android ARM64 QEMU E2E build | v1.1-testonly-20261013 | Android/Bionic API28+ | arm64-v8a | `38335627167` | SINGLE | `2027-01-11T02:10:30Z` |
| UPX KeyGuard Android ARM64 | 5.2.1-keyguard-arm64-demo-20261013 | Android / Bionic API 28+ | arm64-v8a | `38334950099` | SINGLE | `2027-01-11T02:01:54Z` |
| UPX KeyGuard ARM64 Linux | v5.2.1-keyguard-v1-20261013 | Linux | AArch64 | `38333914943` | SINGLE | `2027-01-11T01:48:51Z` |
| UPX KeyGuard | v5.2.1-keyguard-v1-20261013 | Linux | x86_64 | `38333114942` | SINGLE | `2027-01-11T01:38:45Z` |
| TinyHTTPS OpenSSL + curl reference sources | OpenSSL 4.0.3 + curl 8.22.0 | Any | Any | `37458536791` | SINGLE | `2027-01-04T11:45:33Z` |
| PUBG MOBILE Global Base APK | 4.6.0 (21525) | Android | arm64-v8a | `37217716536` | SINGLE | `2027-01-02T16:41:47Z` |
| radare2 | 6.2.2 | Linux / Debian | x86_64 | `36873712969` | SINGLE | `2026-12-30T14:06:12Z` |
| r2ghidra | 6.2.2 | Debian / Linux | x86_64 | `38850726295` | SINGLE | `2027-01-14T04:27:37Z` |
| TrustAttestor UI Gradle dependency cache | agp8.7.2-kotlin2.0.21-ui-releasecomplete-v3 | Linux | x86_64 | `34698530131` | SINGLE | `2026-12-11T14:10:58Z` |
| Android SDK Build-Tools | 34.0.0 | Linux | x86_64 | `34698130020` | SINGLE | `2026-12-11T14:02:53Z` |
| TrustAttestor UI Gradle dependency cache | agp8.7.2-kotlin2.0.21-ui-kotlincompile-v2 | Linux | x86_64 | `34698303924` | SINGLE | `2026-12-11T14:06:23Z` |
| Android SDK compile bundle | api35-bt35.0.0-clt12.0-pt37.0.1-v1 | Linux | x86_64 | `34697680626` | SINGLE | `2026-12-11T13:53:27Z` |
| Temurin JDK | 17.0.20.1+1 | Linux | x86_64 | `34697680626` | SINGLE | `2026-12-11T13:53:27Z` |
| Gradle | 8.10.2 | Linux | x86_64 | `34697680626` | SINGLE | `2026-12-11T13:53:27Z` |
| TrustAttestor UI Gradle dependency cache | agp8.7.2-kotlin2.0.21-ui-deps-v1 | Linux | x86_64 | `34697680626` | SINGLE | `2026-12-11T13:53:27Z` |
| Android NDK | r28c | Linux | x86_64 | `39019800471` | SPLIT × 5 | `2027-01-15T09:05:25Z` |
| USDA FoodData Central Foundation Foods CSV | 2026-04-30 | Any | Any | `31695314247` | SINGLE | `2026-11-11T11:23:52Z` |
| USDA FoodData Central SR Legacy CSV | 2018-04 | Any | Any | `31695560856` | SINGLE | `2026-11-11T11:27:10Z` |
| CulinaryDB CSV bundle | 2018-03-15 | Any | Any | `31723890750` | SINGLE | `2026-11-11T17:04:36Z` |
| cquant Binance Spot 15m Klines | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `32575307131` | SINGLE | `2026-11-20T13:16:44Z` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `32617341667` | SINGLE | `2026-11-21T04:13:42Z` |
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `32618059050` | SINGLE | `2026-11-21T04:30:49Z` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `32641331696` | SINGLE | `2026-11-21T13:06:16Z` |
| TShield 6.2 Live W response | 6.2-live-w-bridge-run11-v1 | Any | Any | `32483541702` | SINGLE | `2026-11-19T12:47:00Z` |
| QEMU user-static | 1:7.2+dfsg-7+deb12u18+b3 | Debian 12 / Linux | x86_64 | `32748029497` | SINGLE | `2026-11-22T15:57:40Z` |
| Debian 12 elfutils runtime | 0.188-2.1 | Debian 12 / Linux | x86_64 | `33241532212` | SINGLE | `2026-11-27T07:44:22Z` |
| Debian 13 binutils host repair | 2.44-3 | Debian 13 / Linux | x86_64 | `36876468018` | SINGLE | `2026-12-30T14:27:26Z` |
| nlohmann/json single header | 3.12.0 | Any | Any | `32814216489` | SINGLE | `2026-11-23T05:47:17Z` |

| libUE4 GL | 4.5-v1.0.1 | Android | AArch64 | `33073762454` | SINGLE | `2026-11-25T12:50:04Z` |
| libUE4 GL | 4.6-v1.0.1 | Android | AArch64 | `37218608943` | SINGLE | `2027-01-02T16:56:20Z` |
| VaultPony VeraCrypt-compatible CLI | 0.1.0+fb4c460 | Android (API 24+) | AArch64 | `33089426736` | SINGLE | `2026-11-25T15:43:58Z` |
| Wine portable | 11.16 | Linux | x86_64 | `34743014984` | SINGLE | `2026-12-12T06:32:52Z` |
| 逃跑吧！少年 4399 channel APK | 8.41.0 | Android | Multi-ABI APK | `36716019163` | SPLIT × 5 | `2026-12-29T12:38:04Z` |
| ARM64 system lab | debian13-v1-qemu10.0.13-linux6.12.111 | Linux / Debian 13 | x86_64 host + AArch64 guest | `36566866696` | SINGLE | `2026-12-28T12:15:02Z` |

## TShield 6.2 Live W response

- Workflow: `.github/workflows/tshield-fetch-6-2.yml` (temporary PR #1 only; do not merge)
- Workflow Name: `TShield 6.2 Live W Bridge`
- Run ID: `32483541702`
- Run Number: `11`
- Run Conclusion: `success`
- Source: exact raw HTTP response captured by the temporary TShield 6.2 bridge workflow
- Repository Visibility: `Public`
- Requested Retention: `90 days`
- Storage Mode: `SINGLE`
- Artifact Name: `tshield-live-w-response`
- Artifact ID: `9446959149`
- File: `response.raw`
- Artifact Archive Size: `757` bytes
- Artifact Archive SHA256 / Digest: `6e3d247db11f6a0169d7577cc2643d2d5809804cde84869d3b9430b9acc06a93`
- Original Size: `810` bytes
- Original SHA256: `0b90973c5938d418345f1d0845ee2480b037fecc38950c38b94b21e8d9f62152`
- Part Count: `1`
- Created At: `2026-08-21T12:47:08Z`
- Expires At: `2026-11-19T12:47:00Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| TShield 6.2 Live W response | 6.2-live-w-bridge-run11-v1 | Any | Any | `response.raw` | `0b90973c5938d418345f1d0845ee2480b037fecc38950c38b94b21e8d9f62152` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9446959149` | `tshield-live-w-response` | `810` | `0b90973c5938d418345f1d0845ee2480b037fecc38950c38b94b21e8d9f62152` | `757` | `sha256:6e3d247db11f6a0169d7577cc2643d2d5809804cde84869d3b9430b9acc06a93` | `2026-08-21T12:47:08Z` | `2026-11-19T12:47:00Z` |

### Restore

下载 Artifact `9446959149`，校验 Artifact ZIP SHA256 `6e3d247d...`；解压得到 `response.raw`，再校验其 SHA256 `0b90973c...`。该 Artifact 来自临时 PR #1；缓存复用不依赖合并该 PR。

## Android NDK r28c — preferred five-part cache

- Workflow: `.github/workflows/repack-ndk-r28c-five-parts.yml`
- Workflow Run ID: `39019800471`
- Run URL: https://github.com/jepede/gpt-exten/actions/runs/39019800471
- Run Conclusion: `success` (all 5 data artifacts and manifest uploaded successfully)
- Source: existing verified three-part cache, Run `38921184228` (no re-download from Google)
- Source Artifact IDs: `12053444812`, `12054800876`, `12055205324`
- Storage Mode: `SPLIT`
- Original File: `android-ndk-r28c-linux.zip`
- Original Size: `722261334` bytes
- Original SHA256: `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`
- Original SHA1: `a7b54a5de87fecd125a17d54f73c446199e72a64`
- Part Count: `5`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (GitHub actual expiration)
- Created At: `2026-10-17T09:05:40Z` to `2026-10-17T09:05:46Z`
- Expires At: `2027-01-15T09:05:25Z` (all five data artifacts and manifest)
- Integrity: each old part SHA256 verified, whole file SHA1/SHA256 and size verified, all five new parts reconstructed on Actions and matching whole-file SHA256, individual part SHA256 logged.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android NDK | r28c | Linux | x86_64 | `android-ndk-r28c-linux.zip` | `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw File | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---|---:|---|---:|---|---|---|
| 1/5 | `12096092994` | `ndk-r28c-five-part-00` | `ndk-r28c.part.00` | `144452267` | `5171e5cc785cc062e090c3edecf594ce355fa83143c6fb2e62aafdba9c70a621` | `144452413` | `sha256:a0e4865e6e3c8bf0f6f3b2e3f5f2a67122ce04c43849a0ae64b8a5fcd8638594` | `2026-10-17T09:05:40Z` | `2027-01-15T09:05:25Z` |
| 2/5 | `12096038185` | `ndk-r28c-five-part-01` | `ndk-r28c.part.01` | `144452267` | `56983eda293816841e9c87bb90adc2a41e80f216fdb0fce3a927083c677fded7` | `144452413` | `sha256:2a6ddad52bbf7bb907df85af39de6e036b73997ac2ccb7c2320ebb4d63fda381` | `2026-10-17T09:05:41Z` | `2027-01-15T09:05:25Z` |
| 3/5 | `12095993665` | `ndk-r28c-five-part-02` | `ndk-r28c.part.02` | `144452267` | `342c5394c75929a11ce8538997ae16a8a1213728440efcded5560c07c794faf5` | `144452413` | `sha256:3bdcf73aa23f420146f729d3ded007fff81bcb1b1235662ea4ba60d6c2fe7082` | `2026-10-17T09:05:43Z` | `2027-01-15T09:05:25Z` |
| 4/5 | `12095869374` | `ndk-r28c-five-part-03` | `ndk-r28c.part.03` | `144452267` | `fe4905960f15b33defa09a871d5f44c18076b02f5334d6bdf6eef94ae6da7394` | `144452413` | `sha256:61a3f4a5ab88d76bb738399d096162efe348a9e83317b91f0270fd4396fe9e6e` | `2026-10-17T09:05:44Z` | `2027-01-15T09:05:25Z` |
| 5/5 | `12096053090` | `ndk-r28c-five-part-04` | `ndk-r28c.part.04` | `144452266` | `f853ef4464dab98c084336ea80b8da9986770803e2718a01f4f0fea66e70d1d1` | `144452412` | `sha256:547ecef346b37c2c1ec204f7b841e0aa3aea4319561209261c5f8869ee4c76be` | `2026-10-17T09:05:46Z` | `2027-01-15T09:05:25Z` |

- Manifest Artifact ID: `12096182768`; Name: `ndk-r28c-five-part-manifest`; File: `five-part-manifest.txt`; Artifact ZIP Size: `580` bytes; Artifact Digest: `sha256:9ca5faf7d127833a5cfd9e078b7db80f77eff5514e635d695888926e57acd6e3`; Created At: `2026-10-17T09:05:46Z`; Expires At: `2027-01-15T09:05:25Z`.

### Restore

First verify all five artifacts exist and are unexpired via GitHub API. Download each with GitHub connector `download_workflow_artifact` using the corresponding `Artifact ID`. Every individual artifact archive is below 512MB. Verify each downloaded outer artifact ZIP against `Artifact Digest`, extract the single raw file `ndk-r28c.part.00` through `ndk-r28c.part.04`, verify each raw part against `Raw SHA256`, then concatenate in numeric order. Verify reconstructed file size `722261334` and SHA256 `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f` before extracting NDK. Prefer this five-part cache over the older three-part backup below; no new upstream Google download is needed.

## Android NDK r28c (older three-part fallback)

- Workflow: `.github/workflows/download-ndk-r28c.yml`
- Run ID: `38921184228`
- Run Number: `8`
- Run Conclusion: `success`
- Run URL: https://github.com/jepede/gpt-exten/actions/runs/38921184228
- Source: `https://dl.google.com/android/repository/android-ndk-r28c-linux.zip` (re-downloaded 2026-10-16)
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual GitHub `expires_at` is authoritative)
- Storage Mode: `SPLIT`
- Original File: `android-ndk-r28c-linux.zip`
- Original Size: `722261334` bytes
- Original SHA-1: `a7b54a5de87fecd125a17d54f73c446199e72a64` (verified by the workflow)
- Original SHA256: `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f` (verified by the workflow)
- Part Count: `3`
- Created At: `2026-10-16T15:06:28Z` to `2026-10-16T15:06:36Z`
- Expires At: `2027-01-14T15:06:12Z` (all three artifacts, verified by GitHub API)
- Previous artifact IDs deleted and verified absent before refresh: `12053422732`, `12053417838`
- Split verification: exactly three equally sized raw chunks; concatenated SHA256 matched the original in Actions.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android NDK | r28c | Linux | x86_64 | `android-ndk-r28c-linux.zip` | `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/3 | `12053444812` | `ndk-r28c-part-00` | `240753778` | `e487b472b81d478714bb9550575e75ddf13d7159fa6dd960e98e7ce9e0c0340d` | `240753924` | `sha256:006a5c80f627bb631d5ea71b6ffb36c4afb528b5c6bb34bd682e7846a0fffae7` | `2026-10-16T15:06:28Z` | `2027-01-14T15:06:12Z` |
| 2/3 | `12054800876` | `ndk-r28c-part-01` | `240753778` | `02cc5d048dc3560f705c614e1782a7f1664f286f7091da8c5e419f7cf419223c` | `240753924` | `sha256:e2325d8e5b8e04424e66adc28ce0806fa6585f5cac1e09cb1ab4e291e94f9474` | `2026-10-16T15:06:32Z` | `2027-01-14T15:06:12Z` |
| 3/3 | `12055205324` | `ndk-r28c-part-02` | `240753778` | `09aab1b4fba172ff21ee44a6ec5b6c7740ae5b52b060c4ca24f7188ce72d90c6` | `240753924` | `sha256:5b07da1d08399f30a9c1e0a511cbca150fa8ee5e7b7d8e8ecf0e3e98cdddd99c` | `2026-10-16T15:06:36Z` | `2027-01-14T15:06:12Z` |

### Restore

Use GitHub connector `download_workflow_artifact` for each Artifact ID (`12053444812`, `12054800876`, `12055205324`) from `jepede/gpt-exten`. Every individual artifact is less than the 512MB download limit. Verify each downloaded outer artifact ZIP SHA256 against its `Artifact Digest` in this index; extract respectively `ndk-r28c.part.00`, `ndk-r28c.part.01`, and `ndk-r28c.part.02`. Verify each raw part's `Raw SHA256` and concatenate in numerical order into `android-ndk-r28c-linux.zip`. Verify the reconstructed file size is `722261334` bytes and SHA256 is `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`. The CI workflow has already verified that concatenating the three parts reproduces this checksum.

## USDA FoodData Central Foundation Foods CSV 2026-04-30

- Workflow: `.github/workflows/fetch-fdc-foundation-2026-04.yml`
- Run ID: `31695314247`
- Source: `https://fdc.nal.usda.gov/fdc-datasets/FoodData_Central_foundation_food_csv_2026-04-30.zip`
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (GitHub public-repository cap)
- Storage Mode: `SINGLE`
- Artifact Name: `fdc-foundation-foods-2026-04-csv`
- Artifact ID: `9179050974`
- File: `FoodData_Central_foundation_food_csv_2026-04-30.zip`
- Artifact Archive Size: `3825971` bytes
- Artifact Archive SHA256: `e8b10363483702a565a896acda1ad521becf7be476313a6c4aafaf7affed9cb3`
- Original File: `FoodData_Central_foundation_food_csv_2026-04-30.zip`
- Original Size: `3825517` bytes
- Original SHA256: `d6d4f41dcd19a46abcdd67775379cb6f0292ff08daa7e0680fdd0982830bf57b`
- Part Count: `1`
- Created At: `2026-08-13T11:23:58Z`
- Expires At: `2026-11-11T11:23:52Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| USDA FoodData Central Foundation Foods CSV | 2026-04-30 | Any | Any | `FoodData_Central_foundation_food_csv_2026-04-30.zip` | `d6d4f41dcd19a46abcdd67775379cb6f0292ff08daa7e0680fdd0982830bf57b` |

### Artifact

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9179050974` | `fdc-foundation-foods-2026-04-csv` | `3825517` | `d6d4f41dcd19a46abcdd67775379cb6f0292ff08daa7e0680fdd0982830bf57b` | `3825971` | `sha256:e8b10363483702a565a896acda1ad521becf7be476313a6c4aafaf7affed9cb3` | `2026-08-13T11:23:58Z` | `2026-11-11T11:23:52Z` |

### Restore

下载 Artifact `9179050974`，解压得到原始 USDA ZIP 与 `SHA256SUMS.txt`，校验原始文件 SHA256 后再解压 Foundation Foods CSV 数据集。

## USDA FoodData Central SR Legacy CSV 2018-04

- Workflow: `.github/workflows/fetch-fdc-sr-legacy-2018-04.yml`
- Run ID: `31695560856`
- Source: `https://fdc.nal.usda.gov/fdc-datasets/FoodData_Central_sr_legacy_food_csv_2018-04.zip`
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (GitHub public-repository cap)
- Storage Mode: `SINGLE`
- Artifact Name: `fdc-sr-legacy-2018-04-csv`
- Artifact ID: `9179147903`
- File: `FoodData_Central_sr_legacy_food_csv_2018-04.zip`
- Artifact Archive Size: `6075034` bytes
- Artifact Archive SHA256: `10588dc4e136782a6575356fd9a08327d8bbfa686836aea831a137a7704c6419`
- Original File: `FoodData_Central_sr_legacy_food_csv_2018-04.zip`
- Original Size: `6074592` bytes
- Original SHA256: `b80817294b8850530aaedf2e515c02593b1824f763a0ff356e5c2081643e6fd0`
- Part Count: `1`
- Created At: `2026-08-13T11:27:15Z`
- Expires At: `2026-11-11T11:27:10Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| USDA FoodData Central SR Legacy CSV | 2018-04 | Any | Any | `FoodData_Central_sr_legacy_food_csv_2018-04.zip` | `b80817294b8850530aaedf2e515c02593b1824f763a0ff356e5c2081643e6fd0` |

### Artifact

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9179147903` | `fdc-sr-legacy-2018-04-csv` | `6074592` | `b80817294b8850530aaedf2e515c02593b1824f763a0ff356e5c2081643e6fd0` | `6075034` | `sha256:10588dc4e136782a6575356fd9a08327d8bbfa686836aea831a137a7704c6419` | `2026-08-13T11:27:15Z` | `2026-11-11T11:27:10Z` |

### Restore

下载 Artifact `9179147903`，解压得到原始 USDA ZIP 与 `SHA256SUMS.txt`，校验原始文件 SHA256 后再解压 SR Legacy CSV 数据集。

## CulinaryDB CSV bundle 2018-03-15

- Workflow: `.github/workflows/fetch-culinarydb.yml`
- Run ID: `31723890750`
- Source: `https://cosylab.iiitd.edu.in/culinarydb/static/data/CulinaryDB.zip`
- Repository Visibility: `Public`
- Dataset License: `CC BY-NC-SA 3.0` (non-commercial/share-alike; keep derived evidence optional)
- Requested Retention: `400 days`
- Effective Retention: `90 days` (GitHub public-repository cap)
- Storage Mode: `SINGLE`
- Artifact Name: `culinarydb-2017-csv`
- Artifact ID: `9190437874`
- File: `CulinaryDB.zip`
- Artifact Archive Size: `5310899` bytes
- Artifact Digest: `sha256:c0bf58f37048f26f9cedea382f54164e111f808715ae329fcacf611bdaa732ba`
- Original File: `CulinaryDB.zip`
- Original Size: `5310046` bytes
- Original SHA256: `ca8bd2e94e31990f7c5c0989ee9409a7959b05bc3daf9acabba93f2f8ef52b4e`
- Part Count: `1`
- Created At: `2026-08-13T17:04:53Z`
- Expires At: `2026-11-11T17:04:36Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| CulinaryDB CSV bundle | 2018-03-15 | Any | Any | `CulinaryDB.zip` | `ca8bd2e94e31990f7c5c0989ee9409a7959b05bc3daf9acabba93f2f8ef52b4e` |

### Artifact

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9190437874` | `culinarydb-2017-csv` | `5310046` | `ca8bd2e94e31990f7c5c0989ee9409a7959b05bc3daf9acabba93f2f8ef52b4e` | `5310899` | `sha256:c0bf58f37048f26f9cedea382f54164e111f808715ae329fcacf611bdaa732ba` | `2026-08-13T17:04:53Z` | `2026-11-11T17:04:36Z` |

### Restore

下载 Artifact `9190437874`，解压得到原始 `CulinaryDB.zip`、`SHA256SUMS.txt` 与 `CONTENTS.txt`；校验原始 ZIP SHA256 后再解压 CSV。由于数据许可为 CC BY-NC-SA 3.0，项目中的 CulinaryDB 派生先验应保持可选并明确标注非商业许可边界。

## cquant Binance Spot 15m Klines 2025-01-01 to 2026-08-21

- Workflow: `.github/workflows/fetch-cquant-binance-spot-15m-20250101-20260821.yml`
- Run ID: `32575307131`
- Source: `https://data.binance.vision/data/spot/{monthly,daily}/klines/...`
- Repository Visibility: `Public`
- Dataset: Binance Public Data, Spot USDT pairs, 15m Klines
- Symbols: `BTCUSDT ETHUSDT BNBUSDT SOLUSDT XRPUSDT DOGEUSDT ADAUSDT LINKUSDT SUIUSDT AVAXUSDT`
- Range: `2025-01-01T00:00:00Z` through `2026-08-21T23:45:00Z`
- Requested Retention: `400 days`
- Effective Retention: actual GitHub expiry below
- Storage Mode: `SINGLE`
- Artifact Name: `cquant-binance-spot-15m-20250101-20260821`
- Artifact ID: `9476457085`
- Artifact ZIP Size: `27277451` bytes
- Artifact ZIP SHA256 / Digest: `06c0d11a87c9c85119d473d80643f7f23d7c2f95c09387470bf9f8e8e368cda0`
- Original File: `cquant-binance-spot-15m-20250101-20260821.tar.gz`
- Original Size: `27195970` bytes
- Original SHA256: `a433ff6bebc4b715d3a1c53fa36cf11442bf3eae779a3d46eb42a792e7d14923`
- Part Count: `1`
- Created At: `2026-08-22T13:23:00Z`
- Expires At: `2026-11-20T13:16:44Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cquant Binance Spot 15m ADAUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/ADAUSDT.csv` | `4056e6ab1f34261498b0584ad286ed37643ce758fed1ec89ca207612a14ef396` |
| cquant Binance Spot 15m AVAXUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/AVAXUSDT.csv` | `89f6b7a5e9081c78e8426ea8553aac90a7e68d02bd3e0bb6e27398497670bdc5` |
| cquant Binance Spot 15m BNBUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/BNBUSDT.csv` | `14f7dea250de074fd94d3b50c0fc21a3f91408c57707edeb6f0a624c52a5ad43` |
| cquant Binance Spot 15m BTCUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/BTCUSDT.csv` | `c9d9133452e87d2a02ed7fd05f8665387029db34832f9afa53d108d026dca550` |
| cquant Binance Spot 15m DOGEUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/DOGEUSDT.csv` | `92e8638b6fe338389a1deb043a646667b5c9b537995d2ffa5dfbeff831a3b344` |
| cquant Binance Spot 15m ETHUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/ETHUSDT.csv` | `1bb434dfdda8a6463354de64b153dcd87479466cafc2d012837a2144e658cf8f` |
| cquant Binance Spot 15m LINKUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/LINKUSDT.csv` | `a9da7c76da811d733bc382db25907beb926a499ec1b79d0c574e432315ea1afb` |
| cquant Binance Spot 15m SOLUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/SOLUSDT.csv` | `0380d49c61cc1578a46d9024a43ef0b910b15ae06b94bf0fd1a6e3a0f4684692` |
| cquant Binance Spot 15m SUIUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/SUIUSDT.csv` | `f99e6f6f37f9191b0459c610b58175b58acd013dd02ba9e443712dfd97a901dc` |
| cquant Binance Spot 15m XRPUSDT | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `raw/XRPUSDT.csv` | `744b9e8c7ac785aab69e6fa7e2536c454adc5446f60ed1e8064db3d65bfde0ba` |
| cquant Binance Spot 15m source manifest | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `SOURCE_MANIFEST.tsv` | `a83d32d77a39c3a57ff0c545a0d22133bac5c995d5c45438769c48bdcd9e0f7d` |
| cquant Binance Spot 15m metadata | 2025-01-01_2026-08-21-15m-v1 | Any | Any | `DATASET_METADATA.json` | `a417ba1d53e49eb024b7b878aa89498183cda6f738a2cc0f57b2dc5583a5991d` |

### Artifact

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9476457085` | `cquant-binance-spot-15m-20250101-20260821` | `27195970` | `a433ff6bebc4b715d3a1c53fa36cf11442bf3eae779a3d46eb42a792e7d14923` | `27277451` | `sha256:06c0d11a87c9c85119d473d80643f7f23d7c2f95c09387470bf9f8e8e368cda0` | `2026-08-22T13:23:00Z` | `2026-11-20T13:16:44Z` |

### Restore

下载 Artifact `9476457085`，校验 Artifact ZIP SHA256 `06c0d11a...`；解压后校验 `cquant-binance-spot-15m-20250101-20260821.tar.gz` SHA256 `a433ff6b...`，再解压数据集并执行 `sha256sum -c DATASET_MANIFEST.sha256`。10 个 CSV 均应为 57,408 根 15m Kline，且本版本连续性检查为 0 gap。

## cquant Binance USD-M Derivatives 2025-01-01 to 2026-08-21

- Workflow: `.github/workflows/fetch-cquant-binance-um-derivatives-20250101-20260821.yml`
- Run ID: `32617341667`
- Source: `https://data.binance.vision/data/futures/um/...`
- Dataset: Binance Public Data, USD-M perpetual 15m Klines + daily metrics + monthly funding rate
- Symbols: `BTCUSDT ETHUSDT BNBUSDT SOLUSDT XRPUSDT`
- Range: `2025-01-01` through `2026-08-21` (funding monthly through latest archived month)
- Requested Retention: `400 days`
- Storage Mode: `SINGLE`
- Artifact Name: `cquant-binance-um-derivatives-20250101-20260821`
- Artifact ID: `9487402324`
- Artifact Size: `46865584` bytes
- Artifact Digest: `sha256:68711a092b32066e445f45fa4cd3913a3bebacc28de7cadbaebf81e83622adc0`
- Original File: `cquant-binance-um-derivatives-20250101-20260821.tar.gz`
- Original Size: `46192615` bytes
- Original SHA256: `91773a0f5804bb511d348b3ebf8323a3d8e7c27fcd3e979ed4456c8080adb87a`
- Part Count: `1`
- Created At: `2026-08-23T04:19:17Z`
- Expires At: `2026-11-21T04:13:42Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/klines/BNBUSDT.csv` | `5f39c0617ecc4f8a4d90b231c67b4d931a7da4c3148c4fc821a3550da63a53c5` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/klines/BTCUSDT.csv` | `65a35cf24e1cc9d51c0cf069b7c4a1e5d5f916942b7ac0ad916cf98adde52f7c` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/klines/ETHUSDT.csv` | `9ce0a2a00d0d5030b4f58567990f06a6f481975259da5ebd47946641b4110699` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/klines/SOLUSDT.csv` | `f4b8e9bbf697efd1a3b3b9fc1ced81d4c63b0e8462618171ba23115eee901514` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/klines/XRPUSDT.csv` | `b8a5fd04a028a095b3dc855bd891db65823390cf1255c52fa30ad7e22d831faf` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/metrics/BNBUSDT.csv` | `3fd6902028f7baae49724ec872d6939aca76ac9797dbdc98edd2c7e1baf7f03c` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/metrics/BTCUSDT.csv` | `4cb4312b7ed53b371cee5f9e9211b72ce582345f21c9e50f9b09362c7f57fb9c` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/metrics/ETHUSDT.csv` | `656f423fe5939c7301fefcc034c2cd9aa974fd3255da9531e1d8796e42ebd619` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/metrics/SOLUSDT.csv` | `d8974f4dc5f678371e1b97227b9ead7c017ba0ad051bb1c95103fbe91dd86199` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/metrics/XRPUSDT.csv` | `a14d6cc7be4be66bc9fea21c79f6b85576496feee974d6ec147b2f1e8afbd093` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/funding/BNBUSDT.csv` | `de94959771503bc884dd5705dd7443273659877847308f836027dfed5435777a` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/funding/BTCUSDT.csv` | `7cb5d75e6bb5bf5d17287d18e6c11c1666fe5574b8e82fddad6c49b235084d63` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/funding/ETHUSDT.csv` | `d19765bc1123ba2af065e4c02825ea31ca1f3ea7d7839f569d2f4404c8472f30` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/funding/SOLUSDT.csv` | `75334aad4b3eec1e01286770e3fd29012197438553911fd49ee64c33bff25d45` |
| cquant Binance USD-M Derivatives | 2025-01-01_2026-08-21-15m-um-derivatives-v1 | Any | Any | `raw/funding/XRPUSDT.csv` | `b8b39bd52911e7becdc3312fb7b8a7488bf8ba4182e33bb97f7b540ddc54c8fe` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9487402324` | `cquant-binance-um-derivatives-20250101-20260821` | `46192615` | `91773a0f5804bb511d348b3ebf8323a3d8e7c27fcd3e979ed4456c8080adb87a` | `46865584` | `sha256:68711a092b32066e445f45fa4cd3913a3bebacc28de7cadbaebf81e83622adc0` | `2026-08-23T04:19:17Z` | `2026-11-21T04:13:42Z` |

### Restore

Download the single Artifact, verify the inner tar.gz SHA256, extract it, then run `sha256sum -c DATASET_MANIFEST.sha256`.

## cquant Binance Spot 15m Golden Holdout 2025-01-01 to 2026-08-21

- Workflow: `.github/workflows/fetch-cquant-binance-spot-15m-golden-holdout-20250101-20260821.yml`
- Run ID: `32618059050`
- Source: `https://data.binance.vision/data/spot/{monthly,daily}/klines/...`
- Symbols: `AAVEUSDT ATOMUSDT ETCUSDT FILUSDT UNIUSDT`
- Role: pristine symbol holdout for the frozen Regime Rotation v1 protocol
- Storage Mode: `SINGLE`
- Artifact Name: `cquant-binance-spot-15m-golden-holdout-20250101-20260821`
- Artifact ID: `9487571958`
- Artifact Size: `12256350` bytes
- Artifact Digest: `sha256:d94b8041f7cfa1caac744b9e66ad85c283210c9c47724b7b5535195d889a3fea`
- Original File: `cquant-binance-spot-15m-golden-holdout-20250101-20260821.tar.gz`
- Original Size: `12214339` bytes
- Original SHA256: `01f00b9c63644e594f9d28482bc56e292309628adfd6baffb6967a9deeff6161`
- Part Count: `1`
- Created At: `2026-08-23T04:33:38Z`
- Expires At: `2026-11-21T04:30:49Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `raw/AAVEUSDT.csv` | `76b418f8629f930eb1b8b8f7d649e6bc192a98927a821191e780121dbc8fea7e` |
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `raw/ATOMUSDT.csv` | `4d590d1a1e48caa3d4656d13969aefabfa7e31a7e7fd4920b2c373030e2fe83e` |
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `raw/ETCUSDT.csv` | `12d6cc349dfb50bc7417558ec83cf6d94c94242832de6c65765f21c175e49e79` |
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `raw/FILUSDT.csv` | `8f0ab12a650fa7a3049ae6ab15f0ee0c67c2f1e5cc3686f8b2217008bd406a4a` |
| cquant Binance Spot 15m Golden Holdout | 2025-01-01_2026-08-21-15m-golden-holdout-v1 | Any | Any | `raw/UNIUSDT.csv` | `97d9765483b8b453dda783c11e18e714772b9c22edbb4b6d87ff76c732d0fd5d` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9487571958` | `cquant-binance-spot-15m-golden-holdout-20250101-20260821` | `12214339` | `01f00b9c63644e594f9d28482bc56e292309628adfd6baffb6967a9deeff6161` | `12256350` | `sha256:d94b8041f7cfa1caac744b9e66ad85c283210c9c47724b7b5535195d889a3fea` | `2026-08-23T04:33:38Z` | `2026-11-21T04:30:49Z` |

### Restore

Download the single Artifact, verify the inner tar.gz SHA256, extract, then run `sha256sum -c DATASET_MANIFEST.sha256`.

## cquant Binance USD-M Golden Derivatives 2025-01-01 to 2026-07-31

- Workflow: `.github/workflows/fetch-cquant-binance-um-golden-derivatives-20250101-20260731.yml`
- Run ID: `32641331696`
- Source: `https://data.binance.vision/data/futures/um/...`
- Dataset: Binance Public Data, USD-M perpetual 15m Klines + daily metrics + monthly funding rate
- Symbols: `AAVEUSDT ATOMUSDT ETCUSDT FILUSDT UNIUSDT`
- Range: `2025-01-01` through `2026-07-31`
- Frozen use: external Golden universe for protocol `short-only-ridge40-wf-v1`
- Requested Retention: `400 days`
- Storage Mode: `SINGLE`
- Artifact Name: `cquant-binance-um-golden-derivatives-20250101-20260731`
- Artifact ID: `9493764398`
- Artifact Size: `42554715` bytes
- Artifact Digest: `sha256:c6de2bdbfae2d1dada59630e6614f89b0434864a993f2adb2bfeb7e19545910d`
- Original File: `cquant-binance-um-golden-derivatives-20250101-20260731.tar.gz`
- Original Size: `41919490` bytes
- Original SHA256: `e1c335dd5da02b522573a24010f6f4370024460ba0ccaaadecf80520bf8b0bd3`
- Part Count: `1`
- Created At: `2026-08-23T13:13:37Z`
- Expires At: `2026-11-21T13:06:16Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/klines/AAVEUSDT.csv` | `66bab9dbbfd08d560b82b219ab37ee204de87dd9769afc87b9cd0fb2484afaec` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/klines/ATOMUSDT.csv` | `31cbc826944113ef8ff22df89e839635ff67c8879df141991cab5c2e53ee00f3` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/klines/ETCUSDT.csv` | `d08ef10fdfca388c76f50ad1abcb97f12cea098900bf726cbb7574d30524fc0d` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/klines/FILUSDT.csv` | `4ee598a0c92c82a97dc72d9a91d3d5b57dc4db65061b5d9ddffcd15402e13928` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/klines/UNIUSDT.csv` | `47dde92a199d7d8274a47c3dbdbab849dcd02e6d597583bee95bd6d8021f7bf6` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/metrics/AAVEUSDT.csv` | `907df6a8a40fa48f0ed2682addeb5d9c2bef8fdd8bc2977e97da33a1d2d3de7d` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/metrics/ATOMUSDT.csv` | `44981a58d5a9b910450494ca2ed01e26201baf90e37aabf88e9194a9c03f969a` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/metrics/ETCUSDT.csv` | `9fee054438d45951e0a99f164327f210823558a5c8d20ed3fd054024e8c8421a` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/metrics/FILUSDT.csv` | `d1c5c87c8032de6c71fac162ba8a22672437d1d512489021ac942098850e31ea` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/metrics/UNIUSDT.csv` | `1ff1b16a797ac2f99ef221822a7006127bc852f1a363c3ac4b57914b205cb086` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/funding/AAVEUSDT.csv` | `0d4afb45106897686ae4de3f8e5befbd45674a16c5630ffe0da9c3ac06440f2c` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/funding/ATOMUSDT.csv` | `9985cbecfc46cdaf13a2cd458eeee4afff73e0ddb0c627eda96e4f310ab5b890` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/funding/ETCUSDT.csv` | `7c63137756c398151307cae740b355ecbc8397fabf49a324be60a69ac4ec361a` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/funding/FILUSDT.csv` | `a37365bd529686863f8315c7dab2d8258fee4d075087c8081727a35a4095092b` |
| cquant Binance USD-M Golden Derivatives | 2025-01-01_2026-07-31-15m-um-golden-derivatives-v1 | Any | Any | `raw/funding/UNIUSDT.csv` | `f5ac7b4c549df42c054c920e86e82303259cb642d149411a49146a1cacb3d9ae` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9493764398` | `cquant-binance-um-golden-derivatives-20250101-20260731` | `41919490` | `e1c335dd5da02b522573a24010f6f4370024460ba0ccaaadecf80520bf8b0bd3` | `42554715` | `sha256:c6de2bdbfae2d1dada59630e6614f89b0434864a993f2adb2bfeb7e19545910d` | `2026-08-23T13:13:37Z` | `2026-11-21T13:06:16Z` |

### Restore

Download the single Artifact, verify the inner tar.gz SHA256, extract it, then run `sha256sum -c DATASET_MANIFEST.sha256`.


## QEMU user-static 1:7.2+dfsg-7+deb12u18+b3

- Workflow: `.github/workflows/fetch-qemu-user-static-bookworm.yml`
- Run ID: `32748029497`
- Source: `https://deb.debian.org/debian/pool/main/q/qemu/qemu-user-static_7.2+dfsg-7+deb12u18+b3_amd64.deb`
- Repository Visibility: `Public`
- Requested Retention: `90 days`
- Storage Mode: `SINGLE`
- Artifact Name: `qemu-user-static-7.2-deb12u18-amd64`
- Artifact ID: `9527836019`
- File: `qemu-user-static_7.2+dfsg-7+deb12u18+b3_amd64.deb`
- Artifact Archive Size: `62604562` bytes
- Artifact Archive SHA256 / Digest: `33fc072150ca5eb586aca5506b4a8c31226706f6b1f60cf68f94dc5ec6d89297`
- Original Size: `62603724` bytes
- Original SHA256: `c3e3ba2bd87f8c5b9a5da5ef21b5a3b82d7c63b89dd448d9ddaa4eabc5b6e402`
- Part Count: `1`
- Created At: `2026-08-24T15:57:46Z`
- Expires At: `2026-11-22T15:57:40Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| QEMU user-static Debian package | 1:7.2+dfsg-7+deb12u18+b3 | Debian 12 / Linux | x86_64 | `qemu-user-static_7.2+dfsg-7+deb12u18+b3_amd64.deb` | `c3e3ba2bd87f8c5b9a5da5ef21b5a3b82d7c63b89dd448d9ddaa4eabc5b6e402` |

The package contains the statically linked user-mode emulators, including `qemu-aarch64-static`, for running AArch64 Linux/Android user-space ELF binaries on an x86_64 host.

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9527836019` | `qemu-user-static-7.2-deb12u18-amd64` | `62603724` | `c3e3ba2bd87f8c5b9a5da5ef21b5a3b82d7c63b89dd448d9ddaa4eabc5b6e402` | `62604562` | `sha256:33fc072150ca5eb586aca5506b4a8c31226706f6b1f60cf68f94dc5ec6d89297` | `2026-08-24T15:57:46Z` | `2026-11-22T15:57:40Z` |

### Restore

Download Artifact `9527836019`, verify the Artifact ZIP SHA256 `33fc072150ca5eb586aca5506b4a8c31226706f6b1f60cf68f94dc5ec6d89297`, extract the Debian package, verify its SHA256 `c3e3ba2bd87f8c5b9a5da5ef21b5a3b82d7c63b89dd448d9ddaa4eabc5b6e402`, then extract it with `dpkg-deb -x`. The installed binary used for AArch64 testing is `usr/bin/qemu-aarch64-static`.


## nlohmann/json single header 3.12.0

- Workflow: `.github/workflows/fetch-nlohmann-json-3.12.0.yml`
- Workflow Name: `Fetch nlohmann json 3.12.0`
- Run ID: `32814216489`
- Run Number: `1`
- Run Conclusion: `success`
- Source: `https://raw.githubusercontent.com/nlohmann/json/v3.12.0/single_include/nlohmann/json.hpp`
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual GitHub `expires_at` governs validity)
- Storage Mode: `SINGLE`
- Artifact Name: `nlohmann-json-3.12.0-header`
- Artifact ID: `9550829984`
- File: `json.hpp`
- Artifact Archive Size: `141823` bytes
- Artifact Archive SHA256 / Digest: `06e8d874db0ab47a2915e097a000945ce6ed26c41e55e328bb5882800486ee7a`
- Original File: `json.hpp`
- Original Size: `953436` bytes
- Original SHA256: `aaf127c04cb31c406e5b04a63f1ae89369fccde6d8fa7cdda1ed4f32dfc5de63`
- Part Count: `1`
- Created At: `2026-08-25T05:47:22Z`
- Expires At: `2026-11-23T05:47:17Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| nlohmann/json single header | 3.12.0 | Any | Any | `json.hpp` | `aaf127c04cb31c406e5b04a63f1ae89369fccde6d8fa7cdda1ed4f32dfc5de63` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9550829984` | `nlohmann-json-3.12.0-header` | `953436` | `aaf127c04cb31c406e5b04a63f1ae89369fccde6d8fa7cdda1ed4f32dfc5de63` | `141823` | `sha256:06e8d874db0ab47a2915e097a000945ce6ed26c41e55e328bb5882800486ee7a` | `2026-08-25T05:47:22Z` | `2026-11-23T05:47:17Z` |

### Restore

Download Artifact `9550829984`, verify the Artifact ZIP SHA256 `06e8d874db0ab47a2915e097a000945ce6ed26c41e55e328bb5882800486ee7a`, extract `json.hpp` and `SHA256SUMS.txt`, then verify `json.hpp` SHA256 `aaf127c04cb31c406e5b04a63f1ae89369fccde6d8fa7cdda1ed4f32dfc5de63`.

## libUE4 GL 4.5 v1.0.1

- Workflow: `.github/workflows/tmp-fetch-libue4-gl45-20260827.yml` (temporary branch only; do not merge)
- Workflow Name: `Temporary libUE4 GL 4.5 Fetch`
- Run ID: `33073762454`
- Run Number: `1`
- Run Conclusion: `success`
- Source: `https://github.com/jepede/gpt-exten/releases/download/v1.0.1/libUE4-GL-4.5.so`
- Release: `v1.0.1`
- Release Asset ID: `473330078`
- Repository Visibility: `Public`
- Requested Retention: `90 days`
- Storage Mode: `SINGLE`
- Artifact Name: `libue4-gl-4.5-v1.0.1`
- Artifact ID: `9646923730`
- File: `libUE4-GL-4.5.so`
- Original Size: `247976280` bytes
- Original SHA256: `b5e68be0e06e52a81713c4241169ec493772bdcbca9b54b0845e89d08d2f8fdc`
- Artifact Archive Size: `247976629` bytes
- Artifact Digest: `sha256:42afa71f4ff1b1e20a161999c5ddde447352893109edb36fc9b7daea9e94b749`
- Created At: `2026-08-27T12:50:13Z`
- Expires At: `2026-11-25T12:50:04Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| libUE4 GL | 4.5-v1.0.1 | Android | AArch64 | `libUE4-GL-4.5.so` | `b5e68be0e06e52a81713c4241169ec493772bdcbca9b54b0845e89d08d2f8fdc` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9646923730` | `libue4-gl-4.5-v1.0.1` | `247976280` | `b5e68be0e06e52a81713c4241169ec493772bdcbca9b54b0845e89d08d2f8fdc` | `247976629` | `sha256:42afa71f4ff1b1e20a161999c5ddde447352893109edb36fc9b7daea9e94b749` | `2026-08-27T12:50:13Z` | `2026-11-25T12:50:04Z` |

### Restore

下载 Artifact `9646923730`，校验 Artifact ZIP SHA256 `42afa71f4ff1b1e20a161999c5ddde447352893109edb36fc9b7daea9e94b749`；解压得到 `libUE4-GL-4.5.so`，再校验 SHA256 `b5e68be0e06e52a81713c4241169ec493772bdcbca9b54b0845e89d08d2f8fdc`。

## VaultPony VeraCrypt-compatible CLI 0.1.0+fb4c460

- Workflow: `.github/workflows/build-vaultpony-android-arm64.yml`
- Workflow Name: `Build VaultPony Android ARM64`
- Run ID: `33089426736`
- Run Conclusion: `success`
- Source: `https://github.com/norsehorse-dev/VaultPonyCore.git`
- Source Commit: `fb4c460b84577543d4e90b9ede51dcdbd0b674e7`
- Build Target: `aarch64-linux-android`
- Minimum Android API: `24`
- Android NDK: `r28c` (`28.2.13676358`)
- Rust: `1.95.0`
- Storage Mode: `SINGLE`
- Artifact Name: `vaultpony-android-arm64`
- Artifact ID: `9653685980`
- File: `vaultpony-android-arm64`
- Original Size: `2022752` bytes
- Original SHA256: `4d72916de3be08e1485488f7b1ef246ee022488f64568e26be17fc1311f9834d`
- Artifact Archive Size: `1039037` bytes
- Artifact Archive SHA256 / Digest: `724b40575a8ba2a470aacd95cb77195d2a4f0ccd2c04017d2ba93bf33c896f0b`
- Created At: `2026-08-27T15:45:07Z`
- Expires At: `2026-11-25T15:43:58Z`
- Runtime ELF: `ELF64`, `AArch64`, `PIE`, interpreter `/system/bin/linker64`
- Runtime Shared Libraries: `libdl.so`, `libc.so`
- CLI License Declaration: `GPL-3.0-only`
- Core Workspace License Declaration: `Apache-2.0`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| VaultPony VeraCrypt-compatible CLI | 0.1.0+fb4c460 | Android (API 24+) | AArch64 | `vaultpony-android-arm64` | `4d72916de3be08e1485488f7b1ef246ee022488f64568e26be17fc1311f9834d` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9653685980` | `vaultpony-android-arm64` | `2022752` | `4d72916de3be08e1485488f7b1ef246ee022488f64568e26be17fc1311f9834d` | `1039037` | `sha256:724b40575a8ba2a470aacd95cb77195d2a4f0ccd2c04017d2ba93bf33c896f0b` | `2026-08-27T15:45:07Z` | `2026-11-25T15:43:58Z` |

### Restore

下载 Artifact `9653685980`，校验 Artifact ZIP SHA256 `724b40575a8ba2a470aacd95cb77195d2a4f0ccd2c04017d2ba93bf33c896f0b`；解压得到 `vaultpony-android-arm64`，再校验其 SHA256 `4d72916de3be08e1485488f7b1ef246ee022488f64568e26be17fc1311f9834d`。该文件是 Android/Bionic 原生 AArch64 PIE，可直接推送到 Android 设备执行。


## Debian 12 elfutils runtime 0.188-2.1

- Workflow: `.github/workflows/tmp-fetch-debian12-elfutils-0.188.yml` (temporary branch only; do not merge)
- Workflow Name: `Temporary fetch Debian 12 elfutils runtime`
- Run ID: `33241532212`
- Run Conclusion: `success`
- Source: `https://deb.debian.org/debian/pool/main/e/elfutils/`
- Repository Visibility: `Public`
- Requested Retention: `90 days`
- Storage Mode: `SINGLE`
- Artifact Name: `debian12-elfutils-runtime-0.188-amd64`
- Artifact ID: `9711497447`
- Artifact Archive Size: `409543` bytes
- Artifact Archive SHA256 / Digest: `12ca8957b89c7f684c21a1373279d267b7f9d8d17843e1dce086573c7da1d51e`
- Part Count: `1`
- Created At: `2026-08-29T07:44:30Z`
- Expires At: `2026-11-27T07:44:22Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | Size | SHA256 |
|---|---|---|---|---|---:|---|
| Debian libdw1 | 0.188-2.1 | Debian 12 / Linux | x86_64 | `libdw1_0.188-2.1_amd64.deb` | `234760` | `ffd7b1bad982ad1afd9c2b75ab2edd18e229508df731a8f4d8443f093a91442f` |
| Debian libelf1 | 0.188-2.1 | Debian 12 / Linux | x86_64 | `libelf1_0.188-2.1_amd64.deb` | `173796` | `619add379c606b3ac6c1a175853b918e6939598a83d8ebadf3bdfd50d10b3c8c` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `9711497447` | `debian12-elfutils-runtime-0.188-amd64` | `408556` (two DEBs combined) | see Contents | `409543` | `sha256:12ca8957b89c7f684c21a1373279d267b7f9d8d17843e1dce086573c7da1d51e` | `2026-08-29T07:44:30Z` | `2026-11-27T07:44:22Z` |

### Restore

下载 Artifact `9711497447`，校验 Artifact ZIP SHA256 `12ca8957b89c7f684c21a1373279d267b7f9d8d17843e1dce086573c7da1d51e`；解压后分别校验两个 DEB 的 SHA256，再用 `dpkg-deb -x` 解包到隔离的 GDB 根目录。该 Artifact 用于补齐 Debian 12 GDB 13.1 所需 `libdw.so.1` 与匹配的 `libelf.so.1`，不应覆盖宿主发行版库。

## Android SDK compile bundle API 35 / Build Tools 35.0.0

- Artifact Name: `android-sdk-api35-bt35.0.0-linux-x86_64`
- Artifact ID: `10299605918`
- Run ID: `34697680626`
- Workflow: `.github/workflows/cache-trustattestor-ui-toolchain.yml`
- File: `android-sdk-api35-bt35.0.0-linux-x86_64.tar.zst`
- Size: `236499853` bytes
- SHA256: `7ee54463a9abebf335d22e04533098ac4da3ec35e876108a6c81940675f3ca7c` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T13:57:08Z`
- Expires At: `2026-12-11T13:53:27Z`
- Storage Mode: `SINGLE`
- Original File: `android-sdk-api35-bt35.0.0-linux-x86_64.tar.zst`
- Original Size: `236498357` bytes
- Original SHA256: `d1625f8dde5ce737b376ee56e89089846056605aa3a0eb59ddf3b87c3ee24fcc`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android SDK Build-Tools | 35.0.0 | Linux | x86_64 | `build-tools/35.0.0` | `b6fde1805eea925b97994f39425996e5dffe78043f09d6005d6906c417ced802` |
| Android SDK Platform | API 35 rev 2 | Linux | x86_64 | `platforms/android-35` | `9de2ae1e84ee7cdf6867c6336ffde39136f267980b905192b1173a91ee34c1ee` |
| Android SDK Platform-Tools | 37.0.1 | Linux | x86_64 | `platform-tools` | `7d9bcebbc4547a7029e2a8637bab9d42d61d3f42042de097e3ed57561889f464` |
| Android SDK Command-line Tools | 12.0 | Linux | x86_64 | `cmdline-tools/latest` | `e6ac9ef5eb83365d84ff0a78a8af355811211935bf4c79e3a01230b32d1e0461` |
| Android SDK licenses snapshot | 2026-09-12 | Linux | x86_64 | `licenses` | `f401b51ef2920f7c8a4bae7e3141481b194236dbe7ed49627e44a604a0e17762` |

Directory entries use a deterministic SHA256 over sorted relative file hashes. The outer archive is the authoritative integrity check for restore.

### Restore

Download Artifact `10299605918`, verify the Artifact ZIP digest `7ee54463a9abebf335d22e04533098ac4da3ec35e876108a6c81940675f3ca7c`, extract the `.tar.zst`, verify original SHA256 `d1625f8dde5ce737b376ee56e89089846056605aa3a0eb59ddf3b87c3ee24fcc`, then extract it as `ANDROID_SDK_ROOT`.

## Temurin JDK 17.0.20.1+1

- Artifact Name: `temurin-jdk17-linux-x86_64`
- Artifact ID: `10298958603`
- Run ID: `34697680626`
- Workflow: `.github/workflows/cache-trustattestor-ui-toolchain.yml`
- File: `temurin-jdk17-linux-x86_64.tar.zst`
- Size: `170785749` bytes
- SHA256: `a408b6f11628fad2838cc1f29dbc00d4e81c2424208e537dd47a2f1c3eca4a7e` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T13:57:10Z`
- Expires At: `2026-12-11T13:53:27Z`
- Storage Mode: `SINGLE`
- Original File: `temurin-jdk17-linux-x86_64.tar.zst`
- Original Size: `170785268` bytes
- Original SHA256: `e1c2997df8e831452fe8cbec9b85c15565c9ad8ac1656966b2683b4c623b2b8e`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Eclipse Temurin JDK | 17.0.20.1+1 | Linux | x86_64 | `temurin-jdk17-linux-x86_64.tar.zst` | `e1c2997df8e831452fe8cbec9b85c15565c9ad8ac1656966b2683b4c623b2b8e` |

## Gradle 8.10.2

- Artifact Name: `gradle-8.10.2-bin`
- Artifact ID: `10299023549`
- Run ID: `34697680626`
- Workflow: `.github/workflows/cache-trustattestor-ui-toolchain.yml`
- File: `gradle-8.10.2-bin.zip`
- Size: `136715822` bytes
- SHA256: `cc0af2368404f92cd2f6363118b582aae86c8abe800040d7adee00c13dcc0a9e` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T13:57:13Z`
- Expires At: `2026-12-11T13:53:27Z`
- Storage Mode: `SINGLE`
- Original File: `gradle-8.10.2-bin.zip`
- Original Size: `136715430` bytes
- Original SHA256: `31c55713e40233a8303827ceb42ca48a47267a0ad4bab9177123121e71524c26`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Gradle binary distribution | 8.10.2 | Linux | x86_64 | `gradle-8.10.2-bin.zip` | `31c55713e40233a8303827ceb42ca48a47267a0ad4bab9177123121e71524c26` |

## TrustAttestor UI Gradle dependency cache

- Artifact Name: `gradle-modules2-ta-ui-linux-x86_64`
- Artifact ID: `10299307665`
- Run ID: `34697680626`
- Workflow: `.github/workflows/cache-trustattestor-ui-toolchain.yml`
- File: `gradle-modules2-ta-ui-linux-x86_64.tar.zst`
- Size: `171488247` bytes
- SHA256: `3e1d902f9206f04dbb084993aa0bc88203589c47b095d74cf05c12542773796f` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T13:57:15Z`
- Expires At: `2026-12-11T13:53:27Z`
- Storage Mode: `SINGLE`
- Original File: `gradle-modules2-ta-ui-linux-x86_64.tar.zst`
- Original Size: `171487726` bytes
- Original SHA256: `a1c95b74489951f93bc93a3e8a6f83f3eae0aba2fe1afbc434c9729de49263d7`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| TrustAttestor UI Gradle modules cache | AGP 8.7.2 + Kotlin 2.0.21 + exact UI dependencies | Linux | x86_64 | `caches/modules-2` | `a1c95b74489951f93bc93a3e8a6f83f3eae0aba2fe1afbc434c9729de49263d7` |

The cache was warmed by successfully assembling a minimal Android application with compileSdk 35 and the exact TrustAttestor UI dependency versions. Restore it under `GRADLE_USER_HOME`, then build with `--offline`.

## Android Build Tools 34.0.0

- Artifact Name: `android-build-tools-34.0.0-linux-x86_64`
- Artifact ID: `10298993889`
- Run ID: `34698130020`
- Workflow: `.github/workflows/cache-android-build-tools-34.yml`
- File: `android-build-tools-34.0.0-linux-x86_64.tar.zst`
- Size: `46918112` bytes
- SHA256: `b7e90503116a794e9c2a7a4076510f77d05745545a6c7d45e0cc10686b634be9` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T14:03:42Z`
- Expires At: `2026-12-11T14:02:53Z`
- Storage Mode: `SINGLE`
- Original File: `android-build-tools-34.0.0-linux-x86_64.tar.zst`
- Original Size: `46917333` bytes
- Original SHA256: `a87fb4da3df6d95eaa9f21b34fffb640ff7bbc5fdedb8dbc5e4ea9f749fcca2a`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android SDK Build-Tools | 34.0.0 | Linux | x86_64 | `build-tools/34.0.0` | `176da6c5eb438ebc9dcbfe078f4a02d352e39c37e43d3f65f0b29c67b15747e8` |

Directory entry SHA256 is a deterministic hash over sorted relative file hashes. The outer archive and original `.tar.zst` hashes are the authoritative restore checks.

### Restore

Download Artifact `10298993889`, verify the Artifact ZIP SHA256 `b7e90503116a794e9c2a7a4076510f77d05745545a6c7d45e0cc10686b634be9`, verify original SHA256 `a87fb4da3df6d95eaa9f21b34fffb640ff7bbc5fdedb8dbc5e4ea9f749fcca2a`, then extract into the same `ANDROID_SDK_ROOT` used by the API 35 bundle.

## TrustAttestor UI Kotlin compile dependency cache v2

- Artifact Name: `gradle-modules2-ta-ui-kotlincompile-linux-x86_64`
- Artifact ID: `10299541605`
- Run ID: `34698303924`
- Workflow: `.github/workflows/cache-ta-ui-kotlin-deps.yml`
- File: `gradle-modules2-ta-ui-kotlincompile-linux-x86_64.tar.zst`
- Size: `175412705` bytes
- SHA256: `8f93454a0b7ea4bad9993ff46aca7b91bd86deb8cbe141df631b310ea69e9b6b` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T14:07:27Z`
- Expires At: `2026-12-11T14:06:23Z`
- Storage Mode: `SINGLE`
- Original File: `gradle-modules2-ta-ui-kotlincompile-linux-x86_64.tar.zst`
- Original Size: `175412114` bytes
- Original SHA256: `05ad98f032233604c106b0d8dec061160d09a9ab212b8831abc9377728bd563c`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| TrustAttestor UI Gradle modules cache | AGP 8.7.2 + Kotlin 2.0.21 + exact UI dependencies + real Kotlin compile | Linux | x86_64 | `caches/modules-2` | `05ad98f032233604c106b0d8dec061160d09a9ab212b8831abc9377728bd563c` |
| Kotlin Build Tools implementation | 2.0.21 | Any | JVM | `org.jetbrains.kotlin/kotlin-build-tools-impl/2.0.21` | included in archive `05ad98f032233604c106b0d8dec061160d09a9ab212b8831abc9377728bd563c` |

This supersedes the v1 dependency cache for Kotlin source compilation. It was warmed by compiling an actual `.kt` source file with Kotlin 2.0.21, and contains `kotlin-build-tools-impl-2.0.21.jar`.

## TrustAttestor UI release-complete Gradle dependency cache v3

- Artifact Name: `gradle-modules2-ta-ui-releasecomplete-linux-x86_64`
- Artifact ID: `10299263954`
- Run ID: `34698530131`
- Workflow: `.github/workflows/cache-ta-ui-lint-deps.yml`
- File: `gradle-modules2-ta-ui-releasecomplete-linux-x86_64.tar.zst`
- Size: `269477263` bytes
- SHA256: `ab02f8ec568e6aa8985eb1d7afe770642a26ba2ed20d76d342fa51fea2c89434` (GitHub Artifact ZIP digest)
- Created At: `2026-09-12T14:12:08Z`
- Expires At: `2026-12-11T14:10:58Z`
- Storage Mode: `SINGLE`
- Original File: `gradle-modules2-ta-ui-releasecomplete-linux-x86_64.tar.zst`
- Original Size: `269476662` bytes
- Original SHA256: `b561966039c37b7bc2368a5895a1752523c150d3dd2c673c2162f8fb83fcd3b4`
- Part Count: `1`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual `expires_at` from GitHub)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| TrustAttestor UI Gradle modules cache | AGP 8.7.2 + Kotlin 2.0.21 + exact UI deps + Kotlin compile + Release Lint | Linux | x86_64 | `caches/modules-2` | `b561966039c37b7bc2368a5895a1752523c150d3dd2c673c2162f8fb83fcd3b4` |
| Android Lint Gradle integration | 31.7.2 | Any | JVM | `com.android.tools.lint/lint-gradle/31.7.2` | included in archive `b561966039c37b7bc2368a5895a1752523c150d3dd2c673c2162f8fb83fcd3b4` |

This supersedes the v2 dependency cache for full offline Debug/Release builds. It contains the Android Lint 31.7.2 transitive dependency graph required by AGP 8.7.2 `lintVitalRelease`, and was verified locally by a successful `--offline :app:assembleRelease` of TrustAttestor-UI.

### Restore

Download Artifact `10299263954`, verify the Artifact ZIP SHA256 `ab02f8ec568e6aa8985eb1d7afe770642a26ba2ed20d76d342fa51fea2c89434`, extract the `.tar.zst`, verify original SHA256 `b561966039c37b7bc2368a5895a1752523c150d3dd2c673c2162f8fb83fcd3b4`, then restore `caches/modules-2` beneath `GRADLE_USER_HOME`.

## Wine portable 11.16 amd64

- Workflow: `.github/workflows/fetch-wine-11.16-amd64.yml` (temporary branch `tmp/fetch-wine-11.16-amd64-20260913`)
- Workflow Name: `Fetch Wine 11.16 amd64`
- Run ID: `34743014984`
- Run Number: `1`
- Run Conclusion: `success`
- Source: `https://github.com/Kron4ek/Wine-Builds/releases/download/11.16/wine-11.16-amd64.tar.xz`
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: `90 days` (GitHub public-repository cap)
- Storage Mode: `SINGLE`
- Artifact Name: `wine-11.16-amd64-linux-x86_64`
- Artifact ID: `10313207613`
- File: `wine-11.16-amd64.tar.xz`
- Artifact Archive Size: `103741066` bytes
- Artifact Archive SHA256 / Digest: `7a6a123f3e5d0d286bd8687fa53c2fa6f06f33f500adff7d249a9cf47c096b65`
- Original File: `wine-11.16-amd64.tar.xz`
- Original Size: `103740540` bytes
- Original SHA256: `bb4d0eba24fb4ca8636b06f3d7786aa7fc50cb853f9255a0a376adf1f50bca53`
- Part Count: `1`
- Created At: `2026-09-13T06:32:58Z`
- Expires At: `2026-12-12T06:32:52Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Wine portable | 11.16 | Linux | x86_64 | `wine-11.16-amd64.tar.xz` | `bb4d0eba24fb4ca8636b06f3d7786aa7fc50cb853f9255a0a376adf1f50bca53` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `10313207613` | `wine-11.16-amd64-linux-x86_64` | `103740540` | `bb4d0eba24fb4ca8636b06f3d7786aa7fc50cb853f9255a0a376adf1f50bca53` | `103741066` | `sha256:7a6a123f3e5d0d286bd8687fa53c2fa6f06f33f500adff7d249a9cf47c096b65` | `2026-09-13T06:32:58Z` | `2026-12-12T06:32:52Z` |

### Restore

下载 Artifact `10313207613`，校验 Artifact ZIP SHA256 `7a6a123f3e5d0d286bd8687fa53c2fa6f06f33f500adff7d249a9cf47c096b65`；解压得到 `wine-11.16-amd64.tar.xz` 后校验 SHA256 `bb4d0eba24fb4ca8636b06f3d7786aa7fc50cb853f9255a0a376adf1f50bca53`。


## Ytbl build dependencies v1

- Name: Ytbl build dependencies
- Version: imgui1.91.9b+1.92.5-khronos-20260917-v1
- Platform: Any
- Architecture: Any
- Workflow: `.github/workflows/ytbl-deps-20260917.yml`
- Run ID: `35180975425`
- Artifact Name: `ytbl-build-deps-v1`
- Artifact ID: `10480406146`
- File: `ytbl-build-deps-v1.tar.gz`
- Size: `3966031` bytes (artifact ZIP)
- SHA256: `6443e75fcf2cf6f0a92309933be4df28d018815548d305cebcc7423c9268d5ad` (artifact digest)
- Created At: `2026-09-17T04:11:37Z`
- Expires At: `2026-12-16T04:11:29Z`
- Storage Mode: `SINGLE`
- Original File: `ytbl-build-deps-v1.tar.gz`
- Original Size: `3969507` bytes
- Original SHA256: `abe81599d03de3f37a1215bba236b824d7c733477a1ac68f5530be195d85e66e`
- Part Count: `1`

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Ytbl build dependencies | imgui1.91.9b+1.92.5-khronos-20260917-v1 | Any | Any | `ytbl-build-deps-v1.tar.gz` | `abe81599d03de3f37a1215bba236b824d7c733477a1ac68f5530be195d85e66e` |

Contains official ImGui sources with their MIT license and official Khronos API headers. Individual file hashes are in CONTENT_SHA256SUMS.txt.
## Fortune AI skills bundle 2026-09-19

- Workflow: `.github/workflows/fetch-fortune-skills-20260919.yml` (temporary fetch branch; artifact retained, workflow branch not intended as permanent source)
- Run ID: `35427966584`
- Run Number: `1`
- Run Conclusion: `success`
- Source repositories: `xuemian168/bazi-skill`, `mingze21/bazi-ziwei-skill`, `weizeW/mingli-skills`, `ShousenZHANG/chinese-fortune`, `ai-freer/fortune-skill`
- Storage Mode: `SINGLE`
- Artifact Name: `fortune-skills-20260919-v1`
- Artifact ID: `10579343266`
- Artifact ZIP Size: `9749419` bytes
- Artifact Digest: `sha256:2c389cfacf7675ff50cf3f2f424898f1bf7d75f7df4a2ac1af48c9b35ace0c97`
- Created At: `2026-09-19T06:56:35Z`
- Expires At: `2026-12-18T06:56:23Z`

### Restore

Download Artifact `10579343266`, verify the ZIP digest above, then extract the five upstream repositories. The delivered integrated package is `fortune-skills-integrated-20260919-v1.tar.gz` and is a derived local integration artifact, not the upstream source archive.


## 逃跑吧！少年 4399 channel APK 8.41.0

- Name: 逃跑吧！少年 4399 channel APK
- Version: 8.41.0
- Package: `com.bairimeng.dmmdzz.m4399`
- Version Code: `84100000`
- Game ID: `120610`
- Platform: Android
- Architecture: Multi-ABI APK
- Workflow: `.github/workflows/fetch-tpbsn-4399-latest.yml`
- Run ID: `36448082222`
- Run Conclusion: `success`
- Source Metadata API: `https://cdn.yxhapi.com/android/box/game/v6.3/apk.html?id=120610`
- Source Transport: official 4399 GameBox Zstandard APK transport, resolved dynamically from metadata API
- Required Download UA: `4399GameCenter/9.6.0.47 (Android 16)`
- Storage Mode: `SPLIT`
- Original File: `tpbsn-4399-latest.apk`
- Original Size: `1883026337` bytes
- Original MD5: `ff7d47d04ab5a95351fc433b19752447`
- Original SHA256: `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6`
- Part Count: `3`
- Split Size: `700 MiB` for parts 00/01
- Recombined SHA256: `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6`
- Created At: `2026-09-28T16:03:39Z` (metadata artifact; APK parts completed by 16:04:01Z)
- Expires At: `2026-12-27T16:02:11Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| 逃跑吧！少年 4399 channel APK | 8.41.0 | Android | Multi-ABI APK | `tpbsn-4399-latest.apk` (recombine parts 00+01+02) | `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Size | Artifact Size | Artifact Digest | Expires At |
|---:|---:|---|---:|---:|---|---|
| metadata | `10982240821` | `tpbsn-4399-latest-metadata` | small metadata set | `3041` | `sha256:971ee74b09ccf67053324626cf69432a4549d71d2b4c6da8556284fe0024ee6b` | `2026-12-27T16:02:11Z` |
| 1/3 | `10981791088` | `tpbsn-4399-latest-apk-part-00` | `734003200` | `734003372` | `sha256:d91ef4cf86675259ae079e85dac564c07d57aa2c11738df1f332c53b216c0707` | `2026-12-27T16:02:11Z` |
| 2/3 | `10981791119` | `tpbsn-4399-latest-apk-part-01` | `734003200` | `734003372` | `sha256:f4a947742574e49143ee91860b12150eee1167a6ba90344a2db30d988b2590c8` | `2026-12-27T16:02:11Z` |
| 3/3 | `10982205832` | `tpbsn-4399-latest-apk-part-02` | `415019937` | `415020109` | `sha256:197e2441fb16306c4769e55304e71b24a5cb85e4ab46532a825c3bb69dd0406b` | `2026-12-27T16:02:11Z` |

### Restore

下载并解压三个 APK part Artifact，得到 `tpbsn-4399-latest.apk.part.00`、`.01`、`.02`，然后：

```bash
cat tpbsn-4399-latest.apk.part.00 \
    tpbsn-4399-latest.apk.part.01 \
    tpbsn-4399-latest.apk.part.02 > tpbsn-4399-8.41.0.apk

echo '258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6  tpbsn-4399-8.41.0.apk' | sha256sum -c -
echo 'ff7d47d04ab5a95351fc433b19752447  tpbsn-4399-8.41.0.apk' | md5sum -c -
```

AAPT verification from the successful fetch run: package `com.bairimeng.dmmdzz.m4399`, versionName `8.41.0`, versionCode `84100000`, minSdk `24`, targetSdk `31`.


## ARM64 system lab Debian 13 v1

- Name: `ARM64 system lab`
- Version: `debian13-v1-qemu10.0.13-linux6.12.111`
- Platform: `Linux / Debian 13`
- Architecture: `x86_64 host + AArch64 guest`
- Workflow: `.github/workflows/fetch-arm64-system-lab-debian13.yml`
- Run ID: `36566866696`
- Artifact ID: `11032351529`
- Artifact Name: `arm64-system-lab-debian13-v1`
- File: `arm64-system-lab-debian13-v1.zip`
- Size: `122163597 bytes`
- SHA256: `64fdcf5d1843bedfe0012cb19667f4b2865f81b835033d6f296a01e3dce7599a`
- Created At: `2026-09-29T12:15:26Z`
- Expires At: `2026-12-28T12:15:02Z`
- Storage: `SINGLE`
- Original File: `arm64-system-lab-debian13-v1.tar`
- Original Size: `122163200 bytes`
- Original SHA256: `1819458934fb118d7b11bf9564aa8fb4c6882a932d6fada0dc76ac58dcf44ca1`
- Part Count: `1`

Public Debian packages only: QEMU system 10.0.13, Linux 6.12.111+deb13-arm64, ARM64 BusyBox, GDB server, strace, runtime libraries, and package hashes. Contains no user sample, Android rootfs, memory dump, or private research files.

Restore: download artifact 11032351529; verify ZIP, inner TAR, and meta/SHA256SUMS.txt hashes before use.
## 逃跑吧！少年 4399 channel APK 8.41.0 - 400MiB rechunk

- Workflow: `.github/workflows/rechunk-tpbsn-4399-apk-400m.yml`
- Workflow Name: `Rechunk TPBSN 4399 APK 400M`
- Run ID: `36716019163`
- Source Cache Run ID: `36448082222`
- Source Cache Storage: previous `SPLIT × 3` artifacts were valid on GitHub but `part-00/01` artifact archives exceeded the 512MB connector download ceiling, so this rechunk cache is the container-restorable record.
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Storage Mode: `SPLIT`
- Original File: `tpbsn-4399-8.41.0.apk`
- Original Size: `1883026337` bytes
- Original MD5: `ff7d47d04ab5a95351fc433b19752447`
- Original SHA256: `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6`
- Part Count: `5`
- Split Size: `400MiB`
- Created At: `2026-09-30T12:38:45Z`
- Expires At: `2026-12-29T12:38:04Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| 逃跑吧！少年 4399 channel APK | 8.41.0 | Android | Multi-ABI APK | `tpbsn-4399-8.41.0.apk` | `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| metadata | `11096017872` | `tpbsn-4399-8.41.0-rechunk-metadata` | small metadata set | n/a | `2712` | `sha256:352209b0e8fdf6d0e346f6ddae8a56d563c1ccead8456d840f1fe1fa7941c68b` | `2026-09-30T12:38:45Z` | `2026-12-29T12:38:04Z` |
| 1/5 | `11096586223` | `tpbsn-4399-8.41.0-apk-400m-part-00` | `419430400` | `82512e9997881652ce652ee9f0ea6505111c611c9b7d01120aead4299edc4dbd` | `419430572` | `sha256:de590ee2d1304e054541b63e292f005b3d246f4b4bdccd194c4f427ab914f6fc` | `2026-09-30T12:38:48Z` | `2026-12-29T12:38:04Z` |
| 2/5 | `11096481096` | `tpbsn-4399-8.41.0-apk-400m-part-01` | `419430400` | `233a257114372ea9716a65c6871e05947695fcf08845f6ac10f0c3751402e7b8` | `419430572` | `sha256:2a4269fa9440e6472956ad35f805023df8fd3bf1218792bb24a1ddfd6900f926` | `2026-09-30T12:38:50Z` | `2026-12-29T12:38:04Z` |
| 3/5 | `11096206959` | `tpbsn-4399-8.41.0-apk-400m-part-02` | `419430400` | `5121514a4018c0e7de8f3d5bc87e002a9b0a04a4292b7074d3357865861faf09` | `419430572` | `sha256:2bf1c63532e15e9aad3cc2cd0d2a407841ed10cfb4ae496986eb30af766260b0` | `2026-09-30T12:38:53Z` | `2026-12-29T12:38:04Z` |
| 4/5 | `11095434842` | `tpbsn-4399-8.41.0-apk-400m-part-03` | `419430400` | `6eab1859974f759e0578243894a7056d66cedb5542ec4fae140e17258c908ddf` | `419430572` | `sha256:a2a72d4665777d623556f5bc97f0e0e9574b3a80149903cd8db28f6edaafba1a` | `2026-09-30T12:38:56Z` | `2026-12-29T12:38:04Z` |
| 5/5 | `11096875511` | `tpbsn-4399-8.41.0-apk-400m-part-04` | `205304737` | `c25154e13cb978b4936027fe99d8c5ab0343e2e0b1ed5be446ceb33b94c7dab6` | `205304909` | `sha256:eebc471a1fedc7a63d9f6c6fdfe43208a6037db9e136f5d1a24c19a358a638bd` | `2026-09-30T12:38:57Z` | `2026-12-29T12:38:04Z` |

### Restore

下载 metadata Artifact `11096017872` 与 5 个 part Artifact `11096586223`, `11096481096`, `11096206959`, `11095434842`, `11096875511`；分别解压得到 `tpbsn-4399-8.41.0.apk.part-00` 到 `part-04`，按序拼接为 `tpbsn-4399-8.41.0.apk`，最后校验完整文件 SHA256 `258ac3675fc71fbc0b90d0d59d93658d844610e46964017a97dbfae3ec16a1a6`。


## 火影忍者 Tencent official APK 1.79.79.9 - verified 200MiB split

- Name: 火影忍者 Tencent official APK
- Version: 1.79.79.9
- Package: `com.tencent.KiHan`
- Version Code: `1079079009`
- Platform: Android
- Architecture: Multi-ABI APK (`arm64-v8a`, `armeabi-v7a`)
- Workflow: `.github/workflows/rechunk-naruto-200m.yml` (temporary branch `tmp/fetch-naruto-20261001`)
- Workflow Name: `Rechunk Verified Naruto APK 200MiB`
- Run ID: `36817118721`
- Source Fetch Run ID: `36815808636`
- Run Conclusion: `success`
- Source: Tencent 应用宝 official distribution for `com.tencent.KiHan`
- Source URL: `http://imtt.dd.qq.com/sjy.00022/sjy.00001/16891/apk/1CE28CDBBE7AE3EA5CDC9A083DFB9857.apk?fsname=com.tencent.KiHan_1.79.79.9.apk`
- Storage Mode: `SPLIT`
- Original File: `naruto-1.79.79.9.apk`
- Original Size: `1735650312` bytes
- Original MD5: `1ce28cdbbe7ae3ea5cdc9a083dfb9857`
- Original SHA256: `5582bd1394f1438537829cb65bb486688ca2addc305c7a9717a7cf20b7eaa1b9`
- Recombined SHA256: `5582bd1394f1438537829cb65bb486688ca2addc305c7a9717a7cf20b7eaa1b9`
- Part Count: `9`
- Split Size: `200 MiB` for parts 00-07
- Created At: `2026-10-01T04:53:03Z` (metadata artifact; part artifacts completed by `2026-10-01T04:53:31Z`)
- Expires At: `2026-12-30T04:52:19Z`
- Requested Retention: `90 days` (repository is public; existing cache records establish an effective 90-day cap)
- Effective Retention: `90 days` (actual GitHub `expires_at`)

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| 火影忍者 Tencent official APK | 1.79.79.9 | Android | arm64-v8a + armeabi-v7a | `naruto-1.79.79.9.apk` (recombine parts 00-08) | `5582bd1394f1438537829cb65bb486688ca2addc305c7a9717a7cf20b7eaa1b9` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| metadata | `11141359547` | `naruto-1.79.79.9-verified-metadata` | small metadata set | n/a | `4506` | `sha256:7cb9adaa65eb47808fd62013520d5e16c7e0add76e1e8e02a7ea3f9a0d1a95b7` | `2026-10-01T04:53:03Z` | `2026-12-30T04:52:19Z` |
| 1/9 | `11141309461` | `naruto-1.79.79.9-apk-200m-part-00` | `209715200` | `7402956f782b944df43412e04ec71fac49814889e3fb65a9e09a227b710e0b59` | `209715370` | `sha256:75578e684a4b272f3caef7c0b3c6968c309886f4bb4d6953769a913460b4f8db` | `2026-10-01T04:53:06Z` | `2026-12-30T04:52:19Z` |
| 2/9 | `11142255606` | `naruto-1.79.79.9-apk-200m-part-01` | `209715200` | `64c2848decf3b6ba34332afbb183e2d94010d02d8e277dfda7688c259bb137e7` | `209715370` | `sha256:b96edbec2b96ab4f171f5c0d5bab63a58cefca7ededce959469dce3059e99a0c` | `2026-10-01T04:53:09Z` | `2026-12-30T04:52:19Z` |
| 3/9 | `11141194843` | `naruto-1.79.79.9-apk-200m-part-02` | `209715200` | `37dc4782e2b849e5be00dd1d7d3bf444fc29592dfc8ffb6dc3bf3ec875bb2cd8` | `209715370` | `sha256:b2aab5dc4a597de3563b4e71f79b230dc7b7e4df4a0e6c1d084ab944dda4faf0` | `2026-10-01T04:53:13Z` | `2026-12-30T04:52:19Z` |
| 4/9 | `11141184990` | `naruto-1.79.79.9-apk-200m-part-03` | `209715200` | `bdc87d7b20bebcbe882d3d70ce13ee24b75e2df27bb4a9380b9a2186a1e5221c` | `209715370` | `sha256:d608d4a270eec97be7a755d2fb25b8ec8605ac3e7520988f9c721dde4952f2a3` | `2026-10-01T04:53:16Z` | `2026-12-30T04:52:19Z` |
| 5/9 | `11142245673` | `naruto-1.79.79.9-apk-200m-part-04` | `209715200` | `74bbd33c47b748b98d7d403d9c010cf5a85fb1a6a8a6bdbaaec05a267efb321f` | `209715370` | `sha256:52c00baa944d2fc7f86c435c83e335e9b684a49382726f906aba4854152c69df` | `2026-10-01T04:53:19Z` | `2026-12-30T04:52:19Z` |
| 6/9 | `11142240675` | `naruto-1.79.79.9-apk-200m-part-05` | `209715200` | `9721dc39f50c3db2189b8971c37e309d442ad9ce699836ee287e5a09ef6b79eb` | `209715370` | `sha256:efedb270ad04a8358f1241c1d3fc87cb487acdadd1149a8fa45e3ea05f4f4ea5` | `2026-10-01T04:53:23Z` | `2026-12-30T04:52:19Z` |
| 7/9 | `11142250687` | `naruto-1.79.79.9-apk-200m-part-06` | `209715200` | `354ad70526613bda0e60395c6fb50533e91a719f9a0d31537368ad346e34a280` | `209715370` | `sha256:aacbf58beb6cf19e86c11a2005288c5f13167349ce463a773162d65056bf12bd` | `2026-10-01T04:53:26Z` | `2026-12-30T04:52:19Z` |
| 8/9 | `11142305362` | `naruto-1.79.79.9-apk-200m-part-07` | `209715200` | `3a38a4533b382a3aceee7f323e713811055f088c6a5bd2d2261b6bd4fb78e238` | `209715370` | `sha256:8c3ad5a3411dab2e7b4d1c59e94b0874b61180b2794b6feac58f7e52cbd3e017` | `2026-10-01T04:53:29Z` | `2026-12-30T04:52:19Z` |
| 9/9 | `11142430023` | `naruto-1.79.79.9-apk-200m-part-08` | `57928712` | `2ef071f55491d919c8072ef68373b28c10b8116745ac66891c5981e6ca3b1b60` | `57928882` | `sha256:e673ac258915ba5289d219c27abb676fde73e206bbee74e273c42816b7c6675b` | `2026-10-01T04:53:31Z` | `2026-12-30T04:52:19Z` |

### Restore

下载 metadata Artifact `11141359547` 与 9 个 APK part Artifact `11141309461`, `11142255606`, `11141194843`, `11141184990`, `11142245673`, `11142240675`, `11142250687`, `11142305362`, `11142430023`。解压 part Artifact 后按 `part-00` 到 `part-08` 顺序拼接为 `naruto-1.79.79.9.apk`，最终校验 SHA256 `5582bd1394f1438537829cb65bb486688ca2addc305c7a9717a7cf20b7eaa1b9` 与 MD5 `1ce28cdbbe7ae3ea5cdc9a083dfb9857`。AAPT 已验证 package `com.tencent.KiHan`、versionName `1.79.79.9`、versionCode `1079079009`，native-code 为 `arm64-v8a` 与 `armeabi-v7a`。


## radare2 6.2.2 Linux x86_64

- Name: `radare2`
- Version: `6.2.2`
- Platform: `Linux / Debian`
- Architecture: `x86_64`
- Workflow: `.github/workflows/fetch-radare2-6.2.2-amd64.yml`
- Run ID: `36873712969`
- Run Number: `1`
- Run Conclusion: `success`
- Source: official radareorg/radare2 GitHub release asset
- Source File: `radare2_6.2.2_amd64.deb`
- Storage Mode: `SINGLE`
- Artifact Name: `radare2-6.2.2-linux-x86_64`
- Artifact ID: `11168472545`
- Artifact ZIP Size: `8582514` bytes
- Artifact ZIP SHA256 / Digest: `a627196da624e8aa7f1764d6ddb99c796e28f0b59ed5fae20fe492bc2212e90f`
- Original File: `radare2_6.2.2_amd64.deb`
- Original Size: `8579612` bytes
- Original SHA256: `09234e4139bf8dfcbb7fc1fdb2519859ad516e63c19d3c27d92aaecdf463b1ad`
- Part Count: `1`
- Created At: `2026-10-01T14:06:19Z`
- Expires At: `2026-12-30T14:06:12Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| radare2 | 6.2.2 | Linux / Debian | x86_64 | `radare2_6.2.2_amd64.deb` | `09234e4139bf8dfcbb7fc1fdb2519859ad516e63c19d3c27d92aaecdf463b1ad` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `11168472545` | `radare2-6.2.2-linux-x86_64` | `8579612` | `09234e4139bf8dfcbb7fc1fdb2519859ad516e63c19d3c27d92aaecdf463b1ad` | `8582514` | `sha256:a627196da624e8aa7f1764d6ddb99c796e28f0b59ed5fae20fe492bc2212e90f` | `2026-10-01T14:06:19Z` | `2026-12-30T14:06:12Z` |

### Restore

Download Artifact `11168472545`, verify the Artifact ZIP SHA256 `a627196da624e8aa7f1764d6ddb99c796e28f0b59ed5fae20fe492bc2212e90f`, extract `radare2_6.2.2_amd64.deb`, then verify its SHA256 `09234e4139bf8dfcbb7fc1fdb2519859ad516e63c19d3c27d92aaecdf463b1ad` before installing.


## Debian 13 binutils host repair 2.44-3

- Workflow: `.github/workflows/tmp-fetch-debian13-binutils-2.44-20261001.yml` on temporary branch `tmp/repair-debian13-binutils-20261001`
- Workflow Name: `Temporary fetch Debian 13 binutils 2.44 repair`
- Run ID: `36876468018`
- Run Conclusion: `success`
- Source: Debian trixie official package pool at `https://deb.debian.org/debian/pool/main/b/binutils/`
- Repository Visibility: `Public`
- Requested Retention: `90 days`
- Storage Mode: `SINGLE`
- Artifact Name: `debian13-binutils-2.44-repair-amd64`
- Artifact ID: `11169466690`
- Artifact Archive Size: `3044472` bytes
- Artifact Archive SHA256 / Digest: `8596cfe7c823d64bc2df16b8bd8720bad8110b5e03b31f948952d8600526aa33`
- Part Count: `1`
- Created At: `2026-10-01T14:27:34Z`
- Expires At: `2026-12-30T14:27:26Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | Size | SHA256 |
|---|---|---|---|---|---:|---|
| Debian binutils-common | 2.44-3 | Debian 13 / Linux | x86_64 | `binutils-common_2.44-3_amd64.deb` | `2508768` | `002da5d23f8757dee97a2c0a40e0e1d4d85a43da094488ee2ee7068d4d3691f9` |
| Debian libbinutils | 2.44-3 | Debian 13 / Linux | x86_64 | `libbinutils_2.44-3_amd64.deb` | `534440` | `4f4664c8a8f0ad0c8631c39fab02e3d8d86ccc6f4436a1d59f059dbcb0492679` |

### Restore

Download Artifact `11169466690`, verify ZIP SHA256 `8596cfe7c823d64bc2df16b8bd8720bad8110b5e03b31f948952d8600526aa33`, extract the two Debian packages, verify the per-file SHA256 values above, then install both with `dpkg -i`. This cache is for restoring Debian 13 host binutils 2.44 shared libraries after testing the isolated Debian 12 GDB bundle; it must not be mixed into the isolated GDB root.


## PUBG MOBILE Global Base APK 4.6.0 (21525)

- Name: PUBG MOBILE Global Base APK
- Version: 4.6.0
- Version Code: `21525`
- Package: `com.tencent.ig`
- Platform: Android
- Architecture: `arm64-v8a`
- Region: Global
- Workflow: `.github/workflows/fetch-pubg-global-arm64-apk.yml`
- Workflow Name: `Fetch PUBG Global ARM64 Base APK`
- Run ID: `37217716536`
- Run Conclusion: `success`
- Source: APKMirror / Level Infinite, latest PUBG MOBILE arm64-v8a OBB-bundle release; workflow selects its separate Base APK download and does not download the OBB
- Source Page: `https://www.apkmirror.com/apk/level-infinite/playerunknowns-battlegrounds-pubg-mobile/pubg-mobile-4-6-0-release/pubg-mobile-4-6-0-2-android-apk-download/`
- Storage Mode: `SINGLE`
- Artifact Name: `pubg-mobile-global-4.6.0-21525-arm64-v8a`
- Artifact ID: `11308584380`
- Artifact ZIP Size: `107406885` bytes
- Artifact Digest: `sha256:677af3e93aa55b485613352eb58f9eec93ae4d79d0803a6431ba4c80d2b68e58`
- Original File: `PUBG-MOBILE-Global-4.6.0-21525-arm64-v8a.apk`
- Original Size: `107399819` bytes
- Original MD5: `ac9ba3006c7c1dcdddf320f8e821f9c7`
- Original SHA256: `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`
- Part Count: `1`
- Created At: `2026-10-04T16:42:04Z`
- Expires At: `2027-01-02T16:41:47Z`
- OBB Downloaded: `no`
- Verification: AAPT confirmed `com.tencent.ig`, versionName `4.6.0`, versionCode `21525`; ZIP and AAPT both confirmed native ABI is only `arm64-v8a`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| PUBG MOBILE Global Base APK | 4.6.0 (21525) | Android | arm64-v8a | `PUBG-MOBILE-Global-4.6.0-21525-arm64-v8a.apk` | `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `11308584380` | `pubg-mobile-global-4.6.0-21525-arm64-v8a` | `107399819` | `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696` | `107406885` | `sha256:677af3e93aa55b485613352eb58f9eec93ae4d79d0803a6431ba4c80d2b68e58` | `2026-10-04T16:42:04Z` | `2027-01-02T16:41:47Z` |

### Restore

下载 Artifact `11308584380`，校验 Artifact ZIP digest `677af3e93aa55b485613352eb58f9eec93ae4d79d0803a6431ba4c80d2b68e58`；解压得到 `PUBG-MOBILE-Global-4.6.0-21525-arm64-v8a.apk`，再校验 APK SHA256 `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`。该缓存只包含 Base APK 和校验元数据，不包含 `.obb`。


## libUE4 GL 4.6 v1.0.1

- Name: `libUE4 GL`
- Version: `4.6-v1.0.1`
- PUBG Version: `4.6.0`
- PUBG Version Code: `21525`
- PUBG Package: `com.tencent.ig`
- Platform: Android
- Architecture: AArch64 / `arm64-v8a`
- Workflow: `.github/workflows/fetch-pubg-global-arm64-apk.yml`
- Workflow Name: `Sync PUBG Global ARM64 libUE4`
- Run ID: `37218608943`
- Run Attempt 1: `success` — detected missing release asset, downloaded the ARM64 Base APK, extracted and uploaded libUE4
- Run Attempt 2: `success` — detected the asset already existed and skipped APK download, extraction, release upload, and verification Artifact upload
- Release Tag: `v1.0.1`
- Release Asset: `libUE4-GL-4.6.so`
- Release Asset ID: `610224470`
- Release Asset Size: `252290584` bytes
- Release Asset SHA256: `abb9343f69735378b6aea4db97a66e9789664075b0196b1b99378514052454ce`
- Release Asset URL: `https://github.com/jepede/gpt-exten/releases/download/v1.0.1/libUE4-GL-4.6.so`
- Source APK: `PUBG-MOBILE-Global-4.6.0-21525-arm64-v8a.apk`
- Source APK Size: `107399819` bytes
- Source APK SHA256: `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`
- Extracted Path: `lib/arm64-v8a/libUE4.so`
- Verification: extracted file is ELF64, machine `AArch64`; APK package/version/ABI were verified before extraction
- Storage Mode: `SINGLE`
- Verification Artifact Name: `pubg-global-4.6.0-21525-libue4-sync`
- Verification Artifact ID: `11309845408`
- Verification Artifact ZIP Size: `359700188` bytes
- Verification Artifact Digest: `sha256:816ab7a7b41a2ae5c45a4d4c0373fde6eab42e561bd5c01eced4f8bd05a065ab`
- Created At: `2026-10-04T16:56:46Z`
- Expires At: `2027-01-02T16:56:20Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | Size | SHA256 |
|---|---|---|---|---|---:|---|
| libUE4 GL | 4.6-v1.0.1 | Android | AArch64 | `libUE4-GL-4.6.so` | `252290584` | `abb9343f69735378b6aea4db97a66e9789664075b0196b1b99378514052454ce` |
| PUBG MOBILE Global Base APK | 4.6.0 (21525) | Android | arm64-v8a | `PUBG-MOBILE-Global-4.6.0-21525-arm64-v8a.apk` | `107399819` | `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696` |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact Digest | Expires At |
|---:|---:|---|---:|---|---|
| 1/1 | `11309845408` | `pubg-global-4.6.0-21525-libue4-sync` | `359700188` | `sha256:816ab7a7b41a2ae5c45a4d4c0373fde6eab42e561bd5c01eced4f8bd05a065ab` | `2027-01-02T16:56:20Z` |

### Restore

优先直接使用 Release `v1.0.1` 的 `libUE4-GL-4.6.so`。若按联网缓存规则恢复，则下载 Artifact `11309845408`，校验 Artifact ZIP digest `816ab7a7b41a2ae5c45a4d4c0373fde6eab42e561bd5c01eced4f8bd05a065ab`，解压得到 `libUE4-GL-4.6.so` 后再校验 SHA256 `abb9343f69735378b6aea4db97a66e9789664075b0196b1b99378514052454ce`。


## Mozilla NSS TLS Root Store release-b9bd270cfa3e-20261005

- Name: Mozilla NSS TLS Root Store
- Version: release-b9bd270cfa3e-20261005
- Source: Mozilla Firefox release branch NSS `security/nss/lib/ckfw/builtins/certdata.txt`
- Firefox Release Commit: `b9bd270cfa3ea2f17871975ac8fa5a5afdf93842`
- certdata.txt SHA256: `beb7e6dfe6499926e52c075c27bcfbe4c957f8609c575b3860273ae2806f63eb`
- Selection: Mozilla NSS `SERVER_AUTH` + `TRUSTED_DELEGATOR`, cross-checked with curl 8.22.0 official `mk-ca-bundle.pl`
- TLS Server Trust Anchors: `121`
- Workflow: `.github/workflows/fetch-mozilla-nss-rootstore-20261005.yml`
- Run ID: `37253767754`
- Run Conclusion: `success`
- Requested Retention: `400 days`
- Storage Mode: `SINGLE`
- Artifact Name: `mozilla-nss-tls-rootstore-20261005`
- Artifact ID: `11321254343`
- Artifact ZIP Size: `514597` bytes
- Artifact ZIP SHA256 / Digest: `5a73a5d0fd3a57092367ddcdd8a0887f48b568ec21d111332232aa1a25a28145`
- Original File: `mozilla-nss-tls-rootstore-20261005.tar.gz`
- Original Size: `514175` bytes
- Original SHA256: `c0761aa6e48fd7c81852f0e7a1125bb4b89b212f32b4cf74742c834f8a754e97`
- Part Count: `1`
- Created At: `2026-10-05T02:02:16Z`
- Expires At: `2027-01-03T02:02:10Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Mozilla NSS certdata | Firefox release `b9bd270cfa3e` | Any | Any | `certdata.txt` | `beb7e6dfe6499926e52c075c27bcfbe4c957f8609c575b3860273ae2806f63eb` |
| Mozilla TLS Root Store DER pack | THCA2 / 121 roots | Any | Any | `mozilla-tls-roots.thca` | `ec2aeb1a6cbfcb9cad4a5842d8f24d9273c10596219d6559fb62910c433f486f` |
| Mozilla TLS Root Store PEM | 121 roots | Any | Any | `mozilla-tls-roots.pem` | `bc96d4f2521bed110477519f2c9695e120ca4ad3a2c9bf09fad947abc863517a` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `11321254343` | `mozilla-nss-tls-rootstore-20261005` | `514175` | `c0761aa6e48fd7c81852f0e7a1125bb4b89b212f32b4cf74742c834f8a754e97` | `514597` | `sha256:5a73a5d0fd3a57092367ddcdd8a0887f48b568ec21d111332232aa1a25a28145` | `2026-10-05T02:02:16Z` | `2027-01-03T02:02:10Z` |

### Restore

Download Artifact `11321254343`, verify Artifact ZIP SHA256 `5a73a5d0...`, extract `mozilla-nss-tls-rootstore-20261005.tar.gz`, verify SHA256 `c0761aa6...`, then verify `source.sha256` and `generated.sha256` inside the TAR before use.


## TinyHTTPS OpenSSL 4.0.3 + curl 8.22.0 reference sources

- Name: `TinyHTTPS OpenSSL + curl reference sources`
- Version: `OpenSSL 4.0.3 + curl 8.22.0`
- Platform: Any
- Architecture: Any
- Workflow: `.github/workflows/cache-tinyhttps-reference-sources.yml`
- Workflow Name: `Cache TinyHTTPS OpenSSL curl reference sources`
- Run ID: `37458536791`
- Run Conclusion: `success`
- Repository Visibility: `Public`
- Requested Retention: `400 days`
- Effective Retention: actual GitHub expiry below
- Storage Mode: `SINGLE`
- Artifact Name: `tinyhttps-openssl-4.0.3-curl-8.22.0-sources`
- Artifact ID: `11411116830`
- Artifact Archive Size: `59117818` bytes
- Artifact Archive SHA256 / Digest: `608684e7f70296d287fc33a3e673efb4c59588d9db72812f49af55e147ee172e`
- Original File: `openssl-4.0.3.tar.gz` + `curl-8.22.0.tar.gz`
- Original Size: `59116768` bytes combined
- Original SHA256: OpenSSL `29cbaaabad1f3b0e8f28274eb8445a1cb0c54af21a6f845882ee018763df7159`; curl `222c6b5c1f368ac63aed59bce2774eb5def9e8e67e46e800be182e684d2845a3`
- Source Manifest SHA256: `64ff386c25b282641db60c57e4ba19cec40becaf26deee322aacbbdbcc54deee`
- Part Count: `1`
- Created At: `2026-10-06T11:45:45Z`
- Expires At: `2027-01-04T11:45:33Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| OpenSSL source | 4.0.3 | Any | Any | `openssl-4.0.3.tar.gz` | `29cbaaabad1f3b0e8f28274eb8445a1cb0c54af21a6f845882ee018763df7159` |
| curl source | 8.22.0 | Any | Any | `curl-8.22.0.tar.gz` | `222c6b5c1f368ac63aed59bce2774eb5def9e8e67e46e800be182e684d2845a3` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `11411116830` | `tinyhttps-openssl-4.0.3-curl-8.22.0-sources` | `59116768` combined | per-file hashes above | `59117818` | `sha256:608684e7f70296d287fc33a3e673efb4c59588d9db72812f49af55e147ee172e` | `2026-10-06T11:45:45Z` | `2027-01-04T11:45:33Z` |

### Restore

Download Artifact `11411116830`, verify the Artifact ZIP SHA256 `608684e7f70296d287fc33a3e673efb4c59588d9db72812f49af55e147ee172e`, extract both source archives, then verify `SHA256SUMS.txt`. OpenSSL 4.0.3 must match `29cbaaabad1f3b0e8f28274eb8445a1cb0c54af21a6f845882ee018763df7159`; curl 8.22.0 must match `222c6b5c1f368ac63aed59bce2774eb5def9e8e67e46e800be182e684d2845a3`.


## Artifact Record: JNI Vulkan complete project vulkan1.1-imgui1.92.5-ndk28c-94b51d98a2f9

- Name: JNI Vulkan complete project
- Version: vulkan1.1-imgui1.92.5-ndk28c-94b51d98a2f9
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-full`
- Artifact ID: `11636698531`
- Run ID: `37973436668`
- Workflow: `.github/workflows/jni-vulkan-20261010.yml`
- File: `jni_vulkan_full.zip` (downloaded Artifact ZIP, project at archive root)
- Size: `6810583`
- SHA256: `e6fe83cb7c5d44b3f8b113897b94f828f474ba41d50fe9cc2edbcd1e5ca76ebe`
- Created At: `2026-10-09T18:29:31Z`
- Expires At: `2027-01-07T18:27:46Z`
- Storage Mode: SINGLE
- Original File: `jni_vulkan_full.zip` (delivery archive itself)
- Original Size: `6810583`
- Original SHA256: `e6fe83cb7c5d44b3f8b113897b94f828f474ba41d50fe9cc2edbcd1e5ca76ebe`
- Part Count: 1
- Verification: Android release/debug builds, host input sanitizer tests, host real Vulkan rendering, delivered ZIP CRC and internal SHA256 hashes passed. Android device presentation not tested.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan complete project | vulkan1.1-imgui1.92.5-ndk28c-94b51d98a2f9 | Android API 31+ | arm64-v8a | Artifact ZIP root | `e6fe83cb7c5d44b3f8b113897b94f828f474ba41d50fe9cc2edbcd1e5ca76ebe` |
| libAndroid.so | vulkan1.1-imgui1.92.5-ndk28c-94b51d98a2f9 | Android API 31+ | arm64-v8a | `prebuilt/arm64-v8a/libAndroid.so` | `0dba79d501e6c56322ff4c384de020b2b04ca1e03e7855cb936f83eae637cb33` |
| libdobby.a | vulkan1.1-imgui1.92.5-ndk28c-94b51d98a2f9 | Android API 31+ | arm64-v8a | `jni/Library/dobby/arm64-v8a/libdobby.a` | `0a13c9ed67cfa8c384397d10e28f351ee1165ca74bf1b6422264cdc9d57dc66a` |


## Artifact Record: JNI1 Vulkan-only Complete v1.0 (2026-10-10)

- Name: JNI1 Vulkan-only Complete
- Version: Vulkan-only-v1.0-jni1-20261010
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni1-vulkan-only-full-source-binaries`
- Artifact ID: `11652900609`
- Run ID: `38008777577`
- Workflow: `.github/workflows/jni-vulkan-direct-delivery.yml`
- File: `jni1-vulkan-only-full-arm64.zip`
- Size: `12687674` bytes
- SHA256: `cf6664b14254de267d26f8d4c991a793d527958823ec934348ce52b5d0774cda`
- Created At: `2026-10-10T00:22:45Z`
- Expires At: `2027-01-08T00:22:37Z`
- Storage Mode: SINGLE
- Original File: `jni1-vulkan-only-full-arm64.zip`
- Original Size: `12687674` bytes
- Original SHA256: `cf6664b14254de267d26f8d4c991a793d527958823ec934348ce52b5d0774cda`
- Part Count: 1
- Source: `jni1.zip` uploaded by the user; compiled ARM64 .so from GitHub Actions Run `37974144680`.
- Validation: original JNI ZIP CRC; migrated Android ARM64 compilation; ELF DT_NEEDED includes Vulkan but no EGL/GLES; flattened project content check; SHA256 manifest. Physical Android runtime not tested.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI1 Vulkan-only Complete | Vulkan-only-v1.0-jni1-20261010 | Android API 31+ | arm64-v8a | `jni1-vulkan-only-full-arm64.zip` | `cf6664b14254de267d26f8d4c991a793d527958823ec934348ce52b5d0774cda` |


## Artifact Record: JNI1 Vulkan Surface Lifecycle Fix v2

- Name: JNI Vulkan Surface Lifecycle Fix
- Version: v2-supervisor-backpressure-20261010
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-surface-lifecycle-fix-v1`
- Artifact ID: `11652034611`
- Run ID: `38010810572`
- Workflow: `.github/workflows/jni-vulkan-lifecycle-fix.yml`
- File: `jni-vulkan-surface-fix-v2-arm64.zip`
- Size: `12703450` bytes
- SHA256: `0b5621b3837e89324796362de8c8c89c566d9eff6afeaba5a5e8682a65260b49`
- Created At: `2026-10-10T00:52:01Z`
- Expires At: `2027-01-08T00:51:12Z`
- Storage Mode: SINGLE
- Original File: `jni-vulkan-surface-fix-v2-arm64.zip`
- Original Size: `12703450` bytes
- Original SHA256: `0b5621b3837e89324796362de8c8c89c566d9eff6afeaba5a5e8682a65260b49`
- Part Count: 1
- Source: cached complete project from Run `38008777577`, Artifact `11652900609`, originally derived from user `jni1.zip`.
- Verification: Android NDK r28c arm64 compilation success; Vulkan-only ELF dependencies; source SHA256SUMS pass; downloaded/uploaded Google Drive ZIP SHA256 independently verified with digest.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan Surface Lifecycle Fix | v2-supervisor-backpressure-20261010 | Android API 31+ | arm64-v8a | `jni-vulkan-surface-fix-v2-arm64.zip` | `0b5621b3837e89324796362de8c8c89c566d9eff6afeaba5a5e8682a65260b49` |



## Artifact Record: JNI Vulkan v3 Surface and Input Diagnostics

- Name: JNI Vulkan v3 Surface and Input Diagnostics
- Version: v3-rawtouch-suspendresume-compositor-20261010
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-v3-surface-input-diagnostics`
- Artifact ID: `11655401892`
- Run ID: `38013414598`
- Workflow: `.github/workflows/jni-vulkan-v3-fix.yml`
- File: `JNI-Vulkan-v3-Surface-Input-Diagnostics.zip`
- Size: `12711556` bytes
- SHA256: `af80014eab64d25a88dc5798dd3f80eb83ea694ab9c4e5295acea4ec5425b66b`
- Created At: `2026-10-10T01:31:05Z`
- Expires At: `2027-01-08T01:30:09Z`
- Storage Mode: SINGLE
- Original File: `JNI-Vulkan-v3-Surface-Input-Diagnostics.zip`
- Original Size: `12711556` bytes
- Original SHA256: `af80014eab64d25a88dc5798dd3f80eb83ea694ab9c4e5295acea4ec5425b66b`
- Part Count: 1
- Source: cached Vulkan v2 project from Run `38010810572`, Artifact `11652034611`.
- Verification: NDK r28c ARM64 API31 compile success; readelf dynamic dependencies include libvulkan and exclude EGL/GLES; full file SHA256SUMS checked. Physical Android runtime not tested.
- Changes: indefinite geometry suspension/resume; sampled ASurfaceTransaction onComplete diagnostics; TAG YS; local/raw touch traces and raw coordinates default.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan v3 Surface and Input Diagnostics | v3-rawtouch-suspendresume-compositor-20261010 | Android API 31+ | arm64-v8a | `JNI-Vulkan-v3-Surface-Input-Diagnostics.zip` | `af80014eab64d25a88dc5798dd3f80eb83ea694ab9c4e5295acea4ec5425b66b` |



## Artifact Record: JNI Vulkan v4 Window and Touch Fix (2026-10-10)

- Name: JNI Vulkan v4 Window and Touch Fix
- Version: v4-enodev-dedup-calibration-20261010
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-v4-input-layer-diagnostics`
- Artifact ID: `11655293904`
- Run ID: `38014372015`
- Workflow: `.github/workflows/jni-vulkan-v4-fix.yml`
- File: `JNI-Vulkan-v4-Window-Touch-Fix.zip`
- Size: `12722272` bytes
- SHA256: `112d319cb393fea7a9fd2d56d4df4f392535e725a2c10bccb1e76c77f7253756`
- Created At: `2026-10-10T01:45:45Z`
- Expires At: `2027-01-08T01:45:04Z`
- Storage Mode: SINGLE
- Original File: `JNI-Vulkan-v4-Window-Touch-Fix.zip`
- Original Size: `12722272` bytes
- Original SHA256: `112d319cb393fea7a9fd2d56d4df4f392535e725a2c10bccb1e76c77f7253756`
- Part Count: 1
- Build Inputs: cached Vulkan v3 Artifact ID `11655401892`, cached NDK r28c Artifact parts `9174697344` and `9174699121`.
- Verification: GitHub Actions ARM64 ndk-build success; libvulkan.so DT_NEEDED and no EGL/GLES; complete SHA256SUMS passed. Real game rendering / overlay visibility not verified.
- Changes: treats ANativeWindow negative width/height as fatal query errors (-19=-ENODEV); bounded zero-size wait; event timestamp+pointer dedup ring for MotionEvent::copyFrom; corrected pointerIndex logging; visual corner/crosshair calibration; YS logs.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan v4 Window and Touch Fix | v4-enodev-dedup-calibration-20261010 | Android API 31+ | arm64-v8a | `JNI-Vulkan-v4-Window-Touch-Fix.zip` | `112d319cb393fea7a9fd2d56d4df4f392535e725a2c10bccb1e76c77f7253756` |



## Artifact Record: JNI Vulkan v7.1 Clean Production ARM64 (2026-10-10)

- Name: JNI Vulkan v7.1 Clean Production ARM64
- Version: v7.1-clean-release-20261010
- Platform: Android API 31+ (tested baseline v7 on Android 16)
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-v7-1-clean-production-arm64`
- Artifact ID: `11661779126`
- Run ID: `38031262676`
- Workflow: `.github/workflows/jni-vulkan-v7-clean-release.yml`
- File: `JNI-Vulkan-v7.1-Clean-Production-ARM64.zip`
- Size: `8024700` bytes
- SHA256: `664fa501312644af384a151f3e14e992ffbe5a2c3b659300da04805f8274169c`
- Created At: `2026-10-10T06:33:10Z`
- Expires At: `2027-01-08T06:31:58Z`
- Storage Mode: SINGLE
- Original File: `JNI-Vulkan-v7.1-Clean-Production-ARM64.zip`
- Original Size: `8024700` bytes
- Original SHA256: `664fa501312644af384a151f3e14e992ffbe5a2c3b659300da04805f8274169c`
- Part Count: 1
- Production `libAndroid.so` SHA256: `fa3de56692d6ebf45232b34a7e5a71cb74cf2b91aadbc486bc6802508aeecaf7`
- Build source: verified v7 package SHA256 `e18bd5e2fabe214b785e9d602ef2ae7c18dbc8773381c35936c5c29477722ab6`, restored from GitHub blobs, then `tools/jni-vulkan-only/clean_v7_release.py`.
- Reused cached NDK r28c artifact parts `9174697344` and `9174699121`, original NDK SHA256 `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`.
- Verification: CLEAN_SOURCE_VERIFIED=PASS, PRODUCTION_VULKAN_ARM64_COMPILE=PASS, CLEAN_COMPLETE_PACKAGE=PASS; Vulkan DT_NEEDED present and EGL/GLES absent; 34 source/binary files hash-verified.
- Change: removes 5-second auto parent probing, calibration, debug properties, logs and present-receipts; retains user-tested v7 SurfaceView parent host, Vulkan and MotionEvent handling. Clean build **not yet user-device-tested**.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan v7.1 Clean Production ARM64 | v7.1-clean-release-20261010 | Android API31+ | arm64-v8a | `JNI-Vulkan-v7.1-Clean-Production-ARM64.zip` | `664fa501312644af384a151f3e14e992ffbe5a2c3b659300da04805f8274169c` |



## JNI Vulkan v7.2 Minimal Production — 2026-10-10

- Name: JNI Vulkan v7.2 Minimal Production
- Version: 7.2 clean production (v7 tested branch)
- Platform: Android API 31+
- Architecture: arm64-v8a
- Artifact Name: `jni-vulkan-v7-2-minimal-production-arm64`
- Artifact ID: `11662600874`
- Run ID: `38031782393`
- Workflow: `.github/workflows/jni-vulkan-v7-clean-release.yml`
- File: `JNI-Vulkan-v7.2-Minimal-Production-ARM64.zip`
- Size: `8023879` bytes
- SHA256: `f0e28cdf4907150a9c4bf1a3f8bcda692521867874c6abc9448533f6fdd7d38e`
- Created: `2026-10-10T06:42:09Z`
- Expires: `2027-01-08T06:41:01Z`
- Storage: SINGLE GitHub Actions Artifact, mirrored in ChatGPT Library at `/JNI-Vulkan-v7.2-Minimal-Production-ARM64.zip`
- Original File: `JNI-Vulkan-v7.2-Minimal-Production-ARM64.zip`
- Original Size: `8023879` bytes
- Original SHA256: `f0e28cdf4907150a9c4bf1a3f8bcda692521867874c6abc9448533f6fdd7d38e`
- Part Count: 1
- `libAndroid.so` SHA256: `fa3de56692d6ebf45232b34a7e5a71cb74cf2b91aadbc486bc6802508aeecaf7`.
- Cached Dependencies: Android NDK r28c Parts 00 & 01, Run `31684150811`, IDs `9174697344` and `9174699121`.
- Source: user-verified Vulkan v7 ZIP SHA256 `e18bd5e2fabe214b785e9d602ef2ae7c18dbc8773381c35936c5c29477722ab6`.
- Verification: `NO_DEBUG_HELPERS_REMAIN=PASS`, `CLEAN_SOURCE_VERIFIED=PASS`, `PRODUCTION_VULKAN_ARM64_COMPILE=PASS`, `CLEAN_COMPLETE_PACKAGE=PASS`; no EGL/GLES, Vulkan only. Output binary SHA256 equals v7.1 release, indicating more thorough dead-source removal produced the same ARM64 optimized binary. Original v7 real-device verified by user, v7.2 needs device regression test.

| Name | Version | Platform | Architecture | File | SHA256 |
|---|---|---|---|---|---|
| JNI Vulkan Minimal Production | v7.2 | Android API 31+ | arm64-v8a | `JNI-Vulkan-v7.2-Minimal-Production-ARM64.zip` | `f0e28cdf4907150a9c4bf1a3f8bcda692521867874c6abc9448533f6fdd7d38e` |



## Artifact Record: UPX KeyGuard v1 Linux x86_64 (2026-10-13)

- **Source:** official `upx/upx` tag `v5.2.1` (modified source and add-on runtime), branch `work/upx-keyguard-20261013`
- **Workflow:** `.github/workflows/upx-keyguard.yml`
- **Run ID:** `38333114942` (success)
- **Artifact Name:** `upx-keyguard-v1-linux-x86_64`
- **Artifact ID:** `11784260295`
- **Created At:** `2026-10-13T01:39:23Z`
- **Expires At:** `2027-01-11T01:38:45Z`
- **Storage Mode:** `SINGLE`
- **Original File:** `UPX_KeyGuard_Actions_Artifact.zip` (GitHub-generated ZIP packaging the `release/` directory)
- **Original Size:** `4626042` bytes
- **Original SHA256:** `bbe099a78444ca37fac1c4a15c1739dcb5f46c58be86681ab62b6c16d4cb4bcb`
- **Artifact Archive Size:** `4626042` bytes
- **Artifact Archive SHA256:** `bbe099a78444ca37fac1c4a15c1739dcb5f46c58be86681ab62b6c16d4cb4bcb`
- **Part Count:** `1` (well below 512MB)
- **Validation:** GitHub Actions passed correct/no/wrong key, ordinary UPX unpack rejection; local independent Linux re-run passed; authenticated decrypt recovered internal UPX compressed file and unpacking reproduced the original ELF byte-for-byte.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| UPX KeyGuard protected demo SO | v5.2.1-keyguard-v1-20261013 | Linux | x86_64 | `password_upx_keyguard_linux_x86_64.so` | `3ae60e1dc2806f389c76c73359ac1c5d9d5a06c91a0864def724a077fe8d41ac` |
| UPX KeyGuard modified UPX tool | v5.2.1-keyguard-v1-20261013 | Linux | x86_64 | `upx-keyguard-linux-x86_64` | `e18935fa16616eb655feda374195b8cc7cdb3f429dd8862ef0a0deaac5cb2a3e` |
| UPX KeyGuard outer ELF stub | v5.2.1-keyguard-v1-20261013 | Linux | x86_64 | `guard_stub_linux_x86_64.so` | `e0a7544fe2ebbaa272e679b10e652cd4c06bbd781c86067d23d1fdbdbcdc8269` |
| UPX KeyGuard original test ELF | v5.2.1-keyguard-v1-20261013 | Linux | x86_64 | `original_linux_x86_64` | `9acb77c83c3ee9b32e0ee31ea2a5478e057a65edd82f6b695a67aecdd1af918b` |
| UPX KeyGuard patched UPX source archive | v5.2.1-keyguard-v1-20261013 | Any | Any | `upx-keyguard-patched-upstream.tar.gz` | `56028854e1bdca97507338b7891c61032ebebeaae43cf5b7ff6ffc37ee446d45` |
| UPX KeyGuard add-on source archive | v5.2.1-keyguard-v1-20261013 | Any | Any | `upx-keyguard-src-addons.tar.gz` | `795f9b38ac1529247ff77426c87de307fad4009b8fd9fe3240722daacbcac75d` |
| UPX KeyGuard source patch | v5.2.1-keyguard-v1-20261013 | Any | Any | `upx-5.2.1-keyguard.patch` | `d36cac8297028d7addef8f9cbbd00f36954e18fa8b6c3dc52ee0c6e6841ad452` |

### Artifact

| Part | Artifact ID | Artifact Name | File/Path | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---|---:|---|---|---|
| 1/1 | `11784260295` | `upx-keyguard-v1-linux-x86_64` | `UPX_KeyGuard_Actions_Artifact.zip` | `4626042` | `bbe099a78444ca37fac1c4a15c1739dcb5f46c58be86681ab62b6c16d4cb4bcb` | `2026-10-13T01:39:23Z` | `2027-01-11T01:38:45Z` |

### Restore

Call `download_workflow_artifact` on artifact `11784260295` from run `38333114942`; verify ZIP SHA256 `bbe099a...`; unzip to get the nested ELF, packed UPX fork, source tarballs, patch and demo key; verify `SHA256SUMS` after removing the `release/` prefix, because GitHub upload-artifact flattens the source directory root. The 32-byte demo key is public testing material, **not a production secret and not Android hardware-backed**.


## Artifact Record: UPX KeyGuard ARM64 Linux (2026-10-13)

- **Name:** UPX KeyGuard ARM64 Linux
- **Version:** `v5.2.1-keyguard-v1-20261013`
- **Platform:** Linux
- **Architecture:** AArch64
- **Source:** cached UPX 5.2.1 modified source from artifact `11784260295` (no repeated source download), ARM-native modified build branch `work/upx-keyguard-arm64-20261013`
- **Workflow:** `.github/workflows/upx-keyguard-arm64.yml`
- **Run ID:** `38333914943` (success)
- **Artifact Name:** `upx-keyguard-native-linux-aarch64-v1`
- **Artifact ID:** `11784246824`
- **File:** `UPX_KeyGuard_ARM64_Actions_Artifact.zip`
- **Size:** `4594253` bytes
- **SHA256:** `8d0e705f28a290456005daaa50df89e199088acc9f083b377a3c928879ff7bd7`
- **Created At:** `2026-10-13T01:49:52Z`
- **Expires At:** `2027-01-11T01:48:51Z`
- **Storage Mode:** SINGLE
- **Original File:** `UPX_KeyGuard_ARM64_Actions_Artifact.zip`
- **Original Size:** `4594253` bytes
- **Original SHA256:** `8d0e705f28a290456005daaa50df89e199088acc9f083b377a3c928879ff7bd7`
- **Part Count:** 1
- **Validation:** Native GitHub Actions Linux AArch64 runner verified: correct key/password exit=0, wrong password exit=1, absent key exit=71, wrong key exit=73, ordinary UPX -d on encrypted outer exit=2. Independently authenticated AES-GCM recovered a 9748-byte UPX linux/arm64 inner ELF; UPX unpacked 70920-byte original with exact SHA256 match. **Not an Android/Bionic binary and not TEE bound.**

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| UPX KeyGuard ARM64 executable | v5.2.1-keyguard-v1 | Linux | AArch64 | `password_upx_keyguard_linux_arm64.so` | `fc1b8ee87f192517566b35d2a18a5ece886b260166b84c6aebe5b17805e2c56d` |
| UPX KeyGuard ARM64 modified packer | v5.2.1-keyguard-v1 | Linux | AArch64 | `upx-keyguard-linux-arm64` | `077425d284aa18c12e18edbeaa9d09150fb2e0df043b9fdeb37e7327adb24a12` |
| UPX KeyGuard ARM64 outer stub | v5.2.1-keyguard-v1 | Linux | AArch64 | `guard_stub_linux_arm64.so` | `492fa7844e2d179fb31661516a070465be9066311164a5ff696ceb8fe637adef` |
| UPX KeyGuard ARM64 original sample | v5.2.1-keyguard-v1 | Linux | AArch64 | `original_arm64` | `ca7a00971324b2971cfbebb57c77a3020d9de7999bcd36be2200db1845365df4` |

### Artifact

| Part | Artifact ID | Artifact Name | File/Path | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---|---:|---|---|---|
| 1/1 | `11784246824` | `upx-keyguard-native-linux-aarch64-v1` | `UPX_KeyGuard_ARM64_Actions_Artifact.zip` | `4594253` | `8d0e705f28a290456005daaa50df89e199088acc9f083b377a3c928879ff7bd7` | `2026-10-13T01:49:52Z` | `2027-01-11T01:48:51Z` |

### Restore

Use `mcp__GitHub__download_workflow_artifact` with repository `jepede/gpt-exten`, artifact `11784246824`, verify artifact ZIP SHA256 `8d0e705f28a290456005daaa50df89e199088acc9f083b377a3c928879ff7bd7`, then unzip and run SHA256SUMS verification. `demo.key` inside is a **public disposable test key**, not a production key; share the encrypted ELF separately from keys.


## Artifact Record: UPX KeyGuard Android ARM64 API28 (2026-10-13)

- Name: UPX KeyGuard Android ARM64
- Version: `5.2.1-keyguard-arm64-demo-20261013`
- Platform: Android/Bionic API 28+
- Architecture: ARM64 / arm64-v8a / AArch64
- Workflow: `.github/workflows/upx-keyguard-android-arm64.yml`
- Run ID: `38334950099` (success)
- Artifact Name: `upx-keyguard-android-arm64-bionic`
- Artifact ID: `11784720583`
- Artifact ZIP File: `UPX_KeyGuard_Android_ARM64_Actions_Artifact.zip`
- Artifact ZIP Size: `1287617` bytes
- Artifact ZIP SHA256: `25a033428a7618117d9c91d12c0dab4364efe58d7e7fda6ef376dc06eb6d3797`
- Created At: `2026-10-13T02:03:15Z`
- Expires At: `2027-01-11T02:01:54Z`
- Storage Mode: `SINGLE`
- Original File: `UPX_KeyGuard_Android_ARM64_Actions_Artifact.zip`
- Original Size: `1287617` bytes
- Original SHA256: `25a033428a7618117d9c91d12c0dab4364efe58d7e7fda6ef376dc06eb6d3797`
- Part Count: `1`
- Important: The `demo.key` in this artifact is a test software key, not hardware-backed. A physical Android phone has not been available for device-side verification.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| UPX KeyGuard encrypted outer executable SO | 5.2.1-keyguard-arm64-demo-20261013 | Android/Bionic API 28+ | arm64-v8a | `NGuard_UPX_Android_ARM64.so` | `31f60bbc41313c238d5784d2f915cfd0338e0edec2f95689eb8289f03940dda3` |
| UPX KeyGuard original inner ELF | 5.2.1-keyguard-arm64-demo-20261013 | Android/Bionic API 28+ | arm64-v8a | `original_android_arm64` | `b3c1302f183b1200783ff4b47fc494f9d7bc6d40a35126d2df7cf229d671e904` |

### Artifact

| Part | Artifact ID | Artifact Name | File/Path | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---|---:|---|---|---|
| 1/1 | `11784720583` | `upx-keyguard-android-arm64-bionic` | `UPX_KeyGuard_Android_ARM64_Actions_Artifact.zip` | `1287617` | `25a033428a7618117d9c91d12c0dab4364efe58d7e7fda6ef376dc06eb6d3797` | `2026-10-13T02:03:15Z` | `2027-01-11T02:01:54Z` |

### Restore

Use GitHub `download_workflow_artifact` on artifact `11784720583` (run `38334950099`); validate ZIP SHA256 `25a033428a7618117d9c91d12c0dab4364efe58d7e7fda6ef376dc06eb6d3797`, extract files, and check the enclosed `SHA256SUMS` manifest after removing any `release/` prefix. Verified independently: decrypt AES-256-GCM ciphertext with demo key and zlib decompress to byte-identical ARM64 ELF; invalid key and tampering rejected; under Android 16 Bionic rootfs and qemu-aarch64-static 7.2.22 outer no-key / wrong-key exited 71/73 with zero stdout. Correct-key QEMU execution reached second execve but QEMU linux-user did not re-execute the nested ELF; original inner ELF ran successfully on the same emulator. Real phone full-path execution remains unverified.

## Artifact Record: UPX KeyGuard ARM64 QEMU runtime verification v1.1

- Name: UPX KeyGuard Android ARM64 QEMU E2E build
- Version: `v1.1-testonly-20261013`
- Platform: Android/Bionic API28+ (emulated Android 16 rootfs)
- Architecture: arm64-v8a (loader), x86_64 (build tool)
- Workflow: `.github/workflows/upx-keyguard-android-arm64.yml`
- Run ID: `38335627167` (**workflow conclusion failure**: Python regression assertion used an incorrect escaped footer string; build binaries were produced; **independent local QEMU/Bionic 8/8 tests passed**)
- Artifact Name: `upx-keyguard-android-arm64-bionic`
- Artifact ID: `11785120751`
- Artifact ZIP File: `UPX_ARM64_QEMU_test_intermediate.zip`
- Artifact ZIP Size: `1353384` bytes
- Artifact ZIP SHA256: `1c17ff9b14802a321e3f8dcbece8f797e6a65e547174024fef63014f70d59543`
- Created At: `2026-10-13T02:11:52Z`
- Expires At: `2027-01-11T02:10:30Z`
- Storage Mode: `SINGLE`
- Original File: `UPX_ARM64_QEMU_test_intermediate.zip`
- Original Size: `1353384` bytes
- Original SHA256: `1c17ff9b14802a321e3f8dcbece8f797e6a65e547174024fef63014f70d59543`
- Part Count: `1`
- Validation: Real QEMU 7.2.22 with user-provided Android 16 Bionic rootfs; production no-key and wrong-key were silent on stdout (71/73); separately compiled **QEMU_TEST_ONLY** ARM64 variant with correct key and user password printed real login-success (exit 0) or wrong-password (exit 1); no key/wrong key/tampered data/strict-no-disk checked; 8/8 succeeded, no leaked temp files. No physical Android device execution or TEE/KeyMint tested.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| UPX KeyGuard production encrypted ELF | v1.1-testonly-20261013 | Android/Bionic API28+ | ARM64 | `NGuard_UPX_Android_ARM64.so` | `e1c91fee09cd8bf86eb8606813d7d9a6ae9d79d5728b66d231676b7a4271ee69` |
| UPX KeyGuard QEMU-only encrypted ELF | v1.1-testonly-20261013 | Android/Bionic API28+ | ARM64 | `NGuard_UPX_Android_ARM64_QEMU_TEST_ONLY.so` | `9c8c6e060a300a145b5300d0b214384e23283d7f2e9210b1e79a62df095c68ca` |
| UPX KeyGuard Android ARM64 QEMU loader | v1.1-testonly-20261013 | Android/Bionic API28+ | ARM64 | `guard_outer_android_arm64_QEMU_TEST_ONLY` | `65fd11e11c0c664b1706637256d6f9fd3de5f1a1bec2547c328b5ca714383c42` |
| UPX KeyGuard original ARM64 ELF (test only) | v1.1-testonly-20261013 | Android/Bionic API28+ | ARM64 | `original_android_arm64` | `b3c1302f183b1200783ff4b47fc494f9d7bc6d40a35126d2df7cf229d671e904` |
| UPX KeyGuard x86_64 packer | v1.1-testonly-20261013 | Linux | x86_64 | `upx-keyguard-5.2.1-host-x86_64` | `3cafb52fcad6e8b0f94e3d9a90b68ef0483378abaff8a278095ada4d1ded4158` |

### Artifact

| Part | Artifact ID | Artifact Name | File/Path | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---|---:|---|---|---|
| 1/1 | `11785120751` | `upx-keyguard-android-arm64-bionic` | `UPX_ARM64_QEMU_test_intermediate.zip` | `1353384` | `1c17ff9b14802a321e3f8dcbece8f797e6a65e547174024fef63014f70d59543` | `2026-10-13T02:11:52Z` | `2027-01-11T02:10:30Z` |

### Restore

Call GitHub `download_workflow_artifact` for artifact `11785120751` from run `38335627167`. Validate artifact ZIP SHA256 `1c17ff9b14802a321e3f8dcbece8f797e6a65e547174024fef63014f70d59543`. Extraction includes normal ARM64 ELF and separate QEMU-only variant. Do not ship `NGuard_UPX_Android_ARM64_QEMU_TEST_ONLY.so` as the production version. The public `demo.key` is for unit testing and is **not** a TEE hardware key.

## Artifact Record: Google Android Key Attestation trust reference 2026-10-13

- Name: Google Android Key Attestation trust reference
- Version: `2026-10-13`
- Platform: Any
- Architecture: Any
- Workflow: `.github/workflows/keyguard-v7-attestation-trust.yml`
- Run ID: `38354591700` (success)
- Artifact Name: `keyguard-v7-attestation-reference-20261013`
- Artifact ID: `11792870161`
- Created At: `2026-10-13T06:03:12Z`
- Expires At: `2027-01-11T06:03:07Z`
- Storage Mode: `SINGLE`
- File: `KeyGuard_V7_Google_Attestation_Reference.zip`
- Size: `29751` bytes
- SHA256: `47a3bb109fd6506200795de805a340c689a26c9f329a0e76d80b53d13ec8bc15`
- Original File: `KeyGuard_V7_Google_Attestation_Reference.zip`
- Original Size: `29751` bytes
- Original SHA256: `47a3bb109fd6506200795de805a340c689a26c9f329a0e76d80b53d13ec8bc15`
- Part Count: `1`
- Note: ZIP includes two pinned Google attestation root certificates, current revocation entries and retrieval timestamps. Revocation data is considered **fresh for only 24 hours** by the V7 issuer; a live issuer MUST refresh status after that regardless of Artifact lifetime.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Google attestation trust roots | 2026-10-13 | Any | Any | `root.json` | `7ff10488836c6c270bb09d48fc4d43c17ae35434a42e113fed1f22f7fc4ca2ff` |
| Google attestation revocation status | 2026-10-13 | Any | Any | `status.json` | `13e803c2dbef970961ca427951300274401813344326cbacde0a9ededfdc5433` |
| Trust snapshot metadata | 2026-10-13 | Any | Any | `metadata.json` | `eee68536f6efae11b5f5ba582ed619401b3b7e0c1f1c8d79f5fe207a39426876` |

### Artifact

| Part | Artifact ID | Artifact Name | File/Path | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---|---:|---|---|---|
| 1/1 | `11792870161` | `keyguard-v7-attestation-reference-20261013` | `KeyGuard_V7_Google_Attestation_Reference.zip` | `29751` | `47a3bb109fd6506200795de805a340c689a26c9f329a0e76d80b53d13ec8bc15` | `2026-10-13T06:03:12Z` | `2027-01-11T06:03:07Z` |

### Restore

Use GitHub `download_workflow_artifact` artifact `11792870161` from run `38354591700`. Verify outer ZIP SHA256 then verify each JSON SHA256. Google root pins also verified inside the V7 issuer code. This is **not** a permanent revocation-status cache; refresh the online status within 24 hours before approving a device.


## Artifact Record: Official AOSP Bionic Linker Android 15 + Android 16 (2026-10-13)

- **Name:** Official AOSP Bionic linker sources
- **Version:** `android-15.0.0_r36+android-16.0.0_r2`
- **Platform:** Android Bionic source / Any host
- **Architecture:** ARM64 / AArch64 (source includes cross-ABI code)
- **Source:** `https://android.googlesource.com/platform/bionic` (official Google AOSP); tag checkout, not arbitrary branch
- **AOSP Android 15 commit:** `8d67ca893c1523eb926b9080dbe4e2ffd2a27ba1`
- **AOSP Android 16 commit:** `09a271af557444c9a6b3f3146d6d474156fd6cdb`
- **Workflow:** `.github/workflows/aosp-linker-compat-snapshot.yml` (on `work/aosp-linker-analysis-20261013` branch)
- **Run ID:** `38422855360` (success)
- **Artifact Name:** `aosp-bionic-linker-15r36-16r2`
- **Artifact ID:** `11827525995`
- **Artifact ZIP:** `aosp-bionic-linker-15r36-16r2.zip`
- **Artifact ZIP Size:** `760791` bytes
- **Artifact ZIP SHA256:** `e1852fc5e8f1795a6187d2621a9ba7a54643328081cbd42c542fb8b2a851d2f6`
- **Created At:** `2026-10-13T15:32:09Z`
- **Expires At:** `2027-01-11T15:31:50Z` (actual returned GitHub value)
- **Storage Mode:** `SINGLE`
- **Original File:** `aosp-bionic-linker-15r36-16r2.tar.gz`
- **Original Size:** `762423` bytes
- **Original SHA256:** `849e05db5ec47e68a3ab7f1ec23edb860f635a2e38a499c8bca388b0f2f6c1c9`
- **Part Count:** `1`
- **Retention Requested:** `400 days`, actual GitHub expiry governs validity
- **Validation:** GitHub Actions checkout official tags, `sha256sum` of original tarball; cached artifact ZIP downloaded and independently SHA256 checked. Includes source `linker/`, `libc/include/`, `libc/private/` and `tests/dlfcn_test.cpp` for both Android versions.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Official AOSP Bionic linker sources | android-15.0.0_r36+android-16.0.0_r2 | Android Bionic source | ARM64 / All | `aosp-bionic-linker-15r36-16r2.tar.gz` | `849e05db5ec47e68a3ab7f1ec23edb860f635a2e38a499c8bca388b0f2f6c1c9` |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | `11827525995` | `aosp-bionic-linker-15r36-16r2` | 760791 | `e1852fc5e8f1795a6187d2621a9ba7a54643328081cbd42c542fb8b2a851d2f6` | 2026-10-13T15:32:09Z | 2027-01-11T15:31:50Z |

### Restore

Use `download_workflow_artifact` with repo `jepede/gpt-exten` and artifact `11827525995`, confirm artifact ZIP SHA256; unpack `aosp-bionic-linker-15r36-16r2.tar.gz`, verify original SHA256 and use pinned `COMMIT.txt` per release. Reuse this artifact while GitHub reports it present and unexpired.


## PUBG CTF GL APK 4.6.0 v1.0.1

- Name: `PUBG CTF GL APK`
- Version: `4.6.0-v1.0.1`
- PUBG Version: `4.6.0`
- PUBG Version Code: `21525`
- Package: `com.tencent.ig`
- Platform: Android
- Architecture: `arm64-v8a`
- Region: Global
- Workflow: `.github/workflows/fetch-pubg-global-arm64-apk.yml`
- Workflow Name: `Sync PUBG Global ARM64 libUE4`
- Run ID: `38431125316`
- Run Attempt 1: `success` — APKMirror live resolution returned 403, workflow fell back to `ARTIFACT_CACHE.md`, reused the existing valid Base APK Artifact, and uploaded the APK Release asset without re-downloading from APKMirror
- Run Attempt 2: `success` — both `libUE4-GL-4.6.so` and `PUBG-CTF-GL-4.6.0.apk` already existed, so all download/extract/upload work was skipped
- Release Tag: `v1.0.1`
- Release Asset: `PUBG-CTF-GL-4.6.0.apk`
- Release Asset ID: `637604009`
- Release Asset Size: `107399819` bytes
- Release Asset SHA256: `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`
- Release Asset URL: `https://github.com/jepede/gpt-exten/releases/download/v1.0.1/PUBG-CTF-GL-4.6.0.apk`
- Source Cache Artifact: `pubg-mobile-global-4.6.0-21525-arm64-v8a`
- Source Cache Artifact ID: `11308584380`
- Storage Mode: `SINGLE`
- Verification Artifact Name: `pubg-global-4.6.0-21525-libue4-sync`
- Verification Artifact ID: `11830109931`
- Verification Artifact ZIP Size: `107407879` bytes
- Verification Artifact Digest: `sha256:0baa17bb45dcebc39f719590725037ceef32e33403ec12bafa059a9f0ae6d18f`
- Original File: `PUBG-CTF-GL-4.6.0.apk`
- Original Size: `107399819` bytes
- Original SHA256: `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`
- Part Count: `1`
- Created At: `2026-10-13T16:31:19Z`
- Expires At: `2027-01-11T16:30:53Z`

### Contents

| Name | Version | Platform | Architecture | File/Path | Size | SHA256 |
|---|---|---|---|---|---:|---|
| PUBG CTF GL APK | 4.6.0-v1.0.1 | Android | arm64-v8a | `PUBG-CTF-GL-4.6.0.apk` | `107399819` | `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696` |

### Artifact

| Part | Artifact ID | Artifact Name | Original Size | Original SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `11830109931` | `pubg-global-4.6.0-21525-libue4-sync` | `107399819` | `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696` | `107407879` | `sha256:0baa17bb45dcebc39f719590725037ceef32e33403ec12bafa059a9f0ae6d18f` | `2026-10-13T16:31:19Z` | `2027-01-11T16:30:53Z` |

### Restore

优先直接使用 Release `v1.0.1` 中的 `PUBG-CTF-GL-4.6.0.apk`。若通过缓存恢复，则下载 Artifact `11830109931`，校验 Artifact ZIP digest `0baa17bb45dcebc39f719590725037ceef32e33403ec12bafa059a9f0ae6d18f`；解压后校验 APK SHA256 `9e28aa526caa748fc650a2f7b86f1ef545acf94f09811a5fa41414ca818e8696`。


## Artifact Record: Android ARM64 LLD APS2 real-ELF smoke 2026-10-13

- Name: Android ARM64 LLD APS2 real-ELF smoke evidence
- Version: ndk-r28c-api28-aps2-v1-20261013
- Platform: Android/Bionic API 28+ target, Linux x86_64 host
- Architecture: AArch64 / arm64-v8a
- Workflow: .github/workflows/android-arm64-compat-smoke.yml
- Run ID: 38435474384 (success)
- Artifact Name: android-arm64-ndk-real-aps2-evidence
- Artifact ID: 11833330555
- File: android-arm64-ndk-real-aps2-evidence.zip
- Size: 19393 bytes
- SHA256: 4207c689719b43ad1612bcf16bfbdcea556238cc511a0ecf28b11d62aab1b895
- Created At: 2026-10-13T17:03:41Z
- Expires At: 2027-01-11T17:02:52Z (actual GitHub value)
- Storage Mode: SINGLE
- Original File: android-arm64-ndk-real-aps2-evidence.zip
- Original Size: 19393 bytes
- Original SHA256: 4207c689719b43ad1612bcf16bfbdcea556238cc511a0ecf28b11d62aab1b895
- Part Count: 1
- Source toolchain: reused cached Android NDK r28c artifacts 9174697344 and 9174699121, split-part SHA256 and reassembled NDK zip SHA256 dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f verified. No new external NDK download.
- Results: Android NDK API28 cross-compiled APS2 / GNU version / ELF map-plan unit tests. Real NDK LLD --pack-dyn-relocs=android generated SO with DT_ANDROID_RELA = 0x450, DT_ANDROID_RELASZ = 147; APS2 decode validated 100 real AArch64 relocations.
- Scope: isolated compatibility evidence, not end-to-end Android/Bionic shell-loader runtime test.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android ARM64 LLD APS2 real-ELF smoke evidence | ndk-r28c-api28-aps2-v1-20261013 | Android API28+ target / Linux x86_64 host | ARM64 | android-arm64-ndk-real-aps2-evidence.zip | 4207c689719b43ad1612bcf16bfbdcea556238cc511a0ecf28b11d62aab1b895 |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | 11833330555 | android-arm64-ndk-real-aps2-evidence | 19393 | 4207c689719b43ad1612bcf16bfbdcea556238cc511a0ecf28b11d62aab1b895 | 2026-10-13T17:03:41Z | 2027-01-11T17:02:52Z |

### Restore

Call download_workflow_artifact for repo jepede/gpt-exten with artifact_id=11833330555; verify SHA256. The archive contains libaps2_real.so, dynamic.txt, result.txt, compiled ARM64 object files, host inspector, and SHA256SUMS.txt.


## Artifact Record: Custom linker ARM64 compatibility kit v2

- Name: Custom linker ARM64 compatibility kit v2
- Version: v2-20261013-android16-comparison
- Platform: Android/Bionic source compatibility, Linux host
- Architecture: AArch64 / arm64-v8a
- Workflow: .github/workflows/package-android-linker-compat.yml
- Run ID: 38436179725 (success)
- Artifact Name: custom-linker-arm64-compat-kit-v2
- Artifact ID: 11833176641
- File: custom-linker-arm64-compat-kit-v2.zip
- Size: 13562 bytes
- SHA256: 6d3491f064ab42ccef49fa742722c6685ca2a1a3dfa00d6610924d3ae62f61cf
- Created At: 2026-10-13T17:08:11Z
- Expires At: 2027-01-11T17:08:05Z (actual GitHub value)
- Storage Mode: SINGLE
- Original File: custom-linker-arm64-compat-kit-v2.tar.gz
- Original Size: 13165 bytes (verified by cached-artifact inspection, run 38436696056)
- Original SHA256: 6ae344dbc23945b3aaedfc34925f7e90a30ce15cdc1fe693f7c6e4cd3c768d52
- Part Count: 1
- Validation: GCC C11 APS2 decoder, ELF GNU version reader and 4K/16K PT_LOAD planner tests pass. Real ARM64 NDK r28c API28 compile and LLD-generated APS2 decoding independently passed in run 38435474384 (100 relocations).
- Note: The kit is independent public C11 source + tests + integration guide. The uploaded private custom linker project is NOT included, and this is not a fully integrated production loader.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| ARM64 linker compat source bundle | v2-20261013-android16-comparison | Android/Bionic source | AArch64 | custom-linker-arm64-compat-kit-v2.tar.gz | 6ae344dbc23945b3aaedfc34925f7e90a30ce15cdc1fe693f7c6e4cd3c768d52 |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|
| 1/1 | 11833176641 | custom-linker-arm64-compat-kit-v2 | 13562 | 6d3491f064ab42ccef49fa742722c6685ca2a1a3dfa00d6610924d3ae62f61cf | 2026-10-13T17:08:11Z | 2027-01-11T17:08:05Z |

### Restore

Download workflow artifact 11833176641 from jepede/gpt-exten, verify artifact ZIP SHA256, extract custom-linker-arm64-compat-kit-v2.tar.gz and verify SHA256, then extract compatibility/ components.


## Artifact Record: GDB Multiarch 15.1 x86_64 for QEMU AArch64 debugging (2026-10-14)

- **Name:** GDB Multiarch debugger for Android ARM64 QEMU
- **Version:** 15.1-1ubuntu1~24.04.1-python3.12-v3-20261014
- **Platform:** Ubuntu 24.04 / Linux
- **Architecture:** x86_64 host, AArch64 target remote
- **Workflow:** `.github/workflows/fetch-gdb-multiarch-arm64-debug.yml` on branch `work/aosp-linker-analysis-20261013`
- **Run ID:** `38516782411` (success)
- **Artifact Name:** `gdb-multiarch-ubuntu2404-x86_64`
- **Artifact ID:** `11871824237`
- **Artifact ZIP File:** `gdb-multiarch-x86_64-portable-v3.zip` (local artifact download name)
- **Artifact ZIP Size:** `33974608` bytes
- **Artifact ZIP SHA256:** `0b6674bd5241f169eada855d657f79554fbba1d061bc9304d1e2d0526ae6a857`
- **Created At:** `2026-10-14T05:28:26Z`
- **Expires At:** `2027-01-12T05:28:01Z` (actual GitHub value)
- **Storage Mode:** `SINGLE`
- **Original File:** `gdb-multiarch-ubuntu2404-x86_64.tar.gz`
- **Original Size:** `34214965` bytes
- **Original SHA256:** `e4cf124f92272c12eaca6b38663f58c5983244987855544985a661458fae9d4d`
- **Part Count:** `1`
- **Requested Retention:** `400 days` (actual expiry governs)
- **Source:** Official Ubuntu 24.04 `gdb-multiarch` distribution package and Python3.12 dependencies.
- **Validation:** `--version` GDB 15.1; `set architecture aarch64`; GDB Python works; connected to QEMU `-g PORT` and read PC/SP + stack of actual Android ARM64 packed custom-linker executable, continued to normal exit. Portable wrapper may depend on x86_64 glibc compatibility.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| GDB Multiarch portable bundle | 15.1 Python3.12 v3 | Ubuntu24.04 Linux | x86_64 host, AArch64 target | `gdb-multiarch-ubuntu2404-x86_64.tar.gz` | `e4cf124f92272c12eaca6b38663f58c5983244987855544985a661458fae9d4d` |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | `11871824237` | `gdb-multiarch-ubuntu2404-x86_64` | `33974608` | `0b6674bd5241f169eada855d657f79554fbba1d061bc9304d1e2d0526ae6a857` | `2026-10-14T05:28:26Z` | `2027-01-12T05:28:01Z` |

### Restore

Download artifact ID `11871824237` from repo `jepede/gpt-exten`, check ZIP SHA256, extract `gdb-multiarch-ubuntu2404-x86_64.tar.gz`, check its SHA256, unpack; validate included per-file `SHA256SUMS.txt` inside the extracted portable root. Run `./gdb-multiarch.sh`.

## Artifact Record: Official Google Android 36 AArch64 Bionic runtime libraries (2026-10-14)

- **Name:** Official Android API36 ARM64 Bionic runtime sysroot
- **Version:** android-36-default-arm64-v8a-r02-20261014
- **Platform:** Android API 36 SDK system image runtime (extracted Bionic libraries and loader)
- **Architecture:** arm64-v8a / AArch64 (emulated using x86_64 host QEMU)
- **Source:** `https://dl.google.com/android/repository/sys-img/android/arm64-v8a-36_r02.zip`
- **Source Archive Size:** `810736863` bytes (original image not uploaded because it exceeds 512MB single-artifact limit)
- **Source Archive SHA256:** `c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1` (validated against official SDK XML SHA1)
- **Extraction:** official Google image ZIP -> GPT `system.img` -> dynamic `super` -> logical `system` ext4 -> `com.android.runtime.apex` and `com.android.art.apex` -> ELF files. Extraction workflow uses `lpunpack` rebuilt from public Apache-licensed upstream source. Outputs REAL runtime .so binaries, not NDK stubs.
- **Workflow:** `.github/workflows/fetch-aosp-arm64-bionic-runtime.yml` and `compatibility/tools/extract_aosp_runtime.py` on `work/aosp-linker-analysis-20261013`
- **Run ID:** `38517156477` (success)
- **Artifact Name:** `aosp-arm64-bionic-runtime`
- **Artifact ID:** `11872515999`
- **Artifact ZIP File:** `aosp-arm64-bionic-runtime-android36.zip` (local download name)
- **Artifact ZIP Size:** `13982231` bytes
- **Artifact ZIP SHA256:** `b2318392c4b67c242de6bf8f49b5a00466d9b7386a7b0f848048211fa94e2db3`
- **Created At:** `2026-10-14T05:33:01Z`
- **Expires At:** `2027-01-12T05:32:10Z` (actual GitHub value)
- **Storage Mode:** `SINGLE`
- **Original File:** `aosp-arm64-bionic-runtime.tar.gz`
- **Original Size:** `14020506` bytes
- **Original SHA256:** `0d0c5c925cbee0c461b42a6df104e9316b52ca822c73bdb42fcd4100eae9ee8e`
- **Part Count:** `1`
- **Requested Retention:** `400 days` (actual expiry governs)
- **Validation:** Extracted 54 ARM64 runtime files, verified native ARM64 linker64, libc, libdl and libm. NDK r28c API35 executable boots under cached QEMU AArch64 static 7.2.22 with this runtime. The user private custom-linker 45-case packed-vs-native matrix passed defined runtime assertions. QEMU guest `-p 16384` separate 12/12 simulated page-size checks. Minimal runtime sysroot lacks Android device `/linkerconfig/ld.config.txt`; tests are not a device certification. App `libc++_shared.so` was added separately from the NDK for C++ tests, NOT part of this AOSP runtime artifact.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Bionic linker64 | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/system/bin/linker64` | `30ed9bea070250e0b080c8a84d8398baab1b4eb95a90bfced82a94d5f235144b` |
| Bionic libc | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/apex/com.android.runtime/lib64/bionic/libc.so` | `d3f8599b8b3f00101a31f94ac170ceb5875ee8446c201cb18382b2e02df84301` |
| Bionic libdl | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/apex/com.android.runtime/lib64/bionic/libdl.so` | `9f6447d910742a57b398a6a3f31746e02302ee9547da6d02757f001058a69df3` |
| Bionic libm | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/apex/com.android.runtime/lib64/bionic/libm.so` | `44433149f62eeb8f09f38ecd3566683fac01a0f89de6ea6d15f6e4deca1ba4bc` |
| Android system libc++ | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/system/lib64/libc++.so` | `2267f93b8b3c9d1967f1833d5f71c7312213c43bb291250cf772800763037fb9` |
| Android system liblog | Android API36 default r02 | Android 36 runtime | AArch64 | `sysroot/system/lib64/liblog.so` | `efcce90970ed85d61b9c05791ad76ff5f573035b1c0f7d2a3839063c7db5d1a0` |
| Minimal runtime archive | Android API36 default r02 | Linux host / Android 36 runtime | x86_64 extraction, AArch64 payload | `aosp-arm64-bionic-runtime.tar.gz` | `0d0c5c925cbee0c461b42a6df104e9316b52ca822c73bdb42fcd4100eae9ee8e` |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | `11872515999` | `aosp-arm64-bionic-runtime` | `13982231` | `b2318392c4b67c242de6bf8f49b5a00466d9b7386a7b0f848048211fa94e2db3` | `2026-10-14T05:33:01Z` | `2027-01-12T05:32:10Z` |

### Restore

Download artifact `11872515999` from repo `jepede/gpt-exten`; verify downloaded ZIP SHA256 `b2318392...`; unzip, check nested tar SHA256 via included `SHA256SUMS.txt`; extract to runtime root so `sysroot/system/bin/linker64` exists. For C++ tests separately add NDK r28c `libc++_shared.so`. Use `qemu-aarch64-static -L SYSROOT` with Android `LD_LIBRARY_PATH` and **remove host `LD_PRELOAD`**.


## Delta Force CN Android Official APK 1.201.37117.67 (2026-10-14)

- Name: **Delta Force CN Android APK**
- Version: `1.201.37117.67`
- Package: `com.tencent.tmgp.dfm`
- Platform: `Android`
- Architecture: `arm64-v8a` (inspected in APK `lib/` entries)
- Repository: `jepede/gpt-exten`
- Workflow: `.github/workflows/fetch-deltaforce-cn-android-apk.yml`
- Run ID: `38596903200`
- Run Conclusion: `success`
- Official Source Landing Page: `https://a.app.qq.com/o/simple.jsp?pkgname=com.tencent.tmgp.dfm`
- Source URL: `http://imtt.dd.qq.com/sjy.00022/sjy.00001/16891/apk/546F3D60B114DDD80E45A708D2D6E130.apk?fsname=com.tencent.tmgp.dfm_1.201.37117.67.apk`
- Source Notes: Tencent MyApp page published this HTTP APK URL; GitHub runner's HTTPS attempt timed out but HTTP Range requests succeeded. Published MD5 and Content-Length were checked.
- Requested Retention: `400 days`; **Effective Retention:** GitHub-reported expiration below (~90 days).
- Storage Mode: `SPLIT`
- Artifact Name Prefix: `deltaforce-cn-android-v1.201.37117.67-part-`
- Original File: `DeltaForce-CN-Android-v1.201.37117.67.apk`
- Original Size: `1519215938` bytes
- Original MD5 (Tencent and verified locally in Actions): `546f3d60b114ddd80e45a708d2d6e130`
- Original SHA256: `af03179c62ac57f05e4e6d425b2471bdf651b46c2f5a636f5a9e3fa94c78337d`
- Part Count: `4`
- Max Raw Part Size: `419430400` bytes (400 MiB); **each artifact ZIP below 512 MB**
- Created At: `2026-10-14T16:24:45Z` (first uploaded artifact)
- Expires At: `2027-01-12T16:18:07Z`
- Manifest: `metadata/manifest.json` and `metadata/SHA256SUMS.txt` are included with part 00.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Delta Force CN Android APK part 00 | 1.201.37117.67 | Android | arm64-v8a | `DeltaForce-CN-Android-v1.201.37117.67.apk.part.00` | `ff89045d63daf2101f83357729c6fd501c2623d6db87fb3dd973c6e48fdb03be` |
| Delta Force CN Android APK part 01 | 1.201.37117.67 | Android | arm64-v8a | `DeltaForce-CN-Android-v1.201.37117.67.apk.part.01` | `727fc9db85ce8e9df1d612d536b2c2919f05f94ae93f44141716d1f1a52655ef` |
| Delta Force CN Android APK part 02 | 1.201.37117.67 | Android | arm64-v8a | `DeltaForce-CN-Android-v1.201.37117.67.apk.part.02` | `1be7e7ef8ca01bdd6677095fb6e5c20b297d0c2386a9269e58a9f3cc59773639` |
| Delta Force CN Android APK part 03 | 1.201.37117.67 | Android | arm64-v8a | `DeltaForce-CN-Android-v1.201.37117.67.apk.part.03` | `ac3582fae315b8cc283df13dd1216df3f07245791f50cb90feecfc2ff74cb169` |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Part Size | Raw Part SHA256 | Artifact ZIP Size | Artifact ZIP Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/4 | `11912605268` | `deltaforce-cn-android-v1.201.37117.67-part-00` | `419430400` | `ff89045d63daf2101f83357729c6fd501c2623d6db87fb3dd973c6e48fdb03be` | `419433088` | `sha256:c6ffaca827e09cecf5a07f77724a28e3688998b61f00c271321257e76a5ab039` | `2026-10-14T16:24:45Z` | `2027-01-12T16:18:07Z` |
| 2/4 | `11912625263` | `deltaforce-cn-android-v1.201.37117.67-part-01` | `419430400` | `727fc9db85ce8e9df1d612d536b2c2919f05f94ae93f44141716d1f1a52655ef` | `419430612` | `sha256:97d7f9fbb177b4f4841c4752516a0aa99d39202656da9bb04e731ad2050f179f` | `2026-10-14T16:24:51Z` | `2027-01-12T16:18:07Z` |
| 3/4 | `11913085103` | `deltaforce-cn-android-v1.201.37117.67-part-02` | `419430400` | `1be7e7ef8ca01bdd6677095fb6e5c20b297d0c2386a9269e58a9f3cc59773639` | `419430612` | `sha256:80d92f97ebabc0f97cc6e69ee2fba6e27cac8b702b874626fff4035ebf4b6b17` | `2026-10-14T16:24:57Z` | `2027-01-12T16:18:07Z` |
| 4/4 | `11912650314` | `deltaforce-cn-android-v1.201.37117.67-part-03` | `260924738` | `ac3582fae315b8cc283df13dd1216df3f07245791f50cb90feecfc2ff74cb169` | `260924950` | `sha256:cb685ddaf4a10e0ca73a9503dae30b6143295f3cc2a9248952ba6738bd020db0` | `2026-10-14T16:25:01Z` | `2027-01-12T16:18:07Z` |

### Independent persisted-Artifact restore check (2026-10-14)

- Verification Workflow: `.github/workflows/verify-deltaforce-cn-android-apk.yml`
- Verification Run ID: `38639952423`
- Verification Conclusion: `success` / `PASS`
- Verification Method: **re-download all four stored ZIP Artifacts via GitHub API**; validate each Archive SHA256 against GitHub's recorded digest, extract and validate every raw part SHA256, concatenate in numeric order, validate original length `1519215938`, SHA256 `af03179c62ac57f05e4e6d425b2471bdf651b46c2f5a636f5a9e3fa94c78337d`, MD5 `546f3d60b114ddd80e45a708d2d6e130`, and APK `AndroidManifest.xml` plus `arm64-v8a` entries.
- Log: `https://github.com/jepede/gpt-exten/actions/runs/38639952423`
- Report Artifact: `deltaforce-cn-apk-restoration-verification` (Artifact ID `11928879281`, verification metadata only, expires at `2026-10-15T21:24:43Z`; this temporary report is not a replacement for the APK split archives).

### Restore

Download all four Artifact ZIPs from run `38596903200` (IDs above), using `download_workflow_artifact` or the GitHub CLI. Verify each downloaded Artifact ZIP SHA256 against **Artifact ZIP Digest**; extract each ZIP, find `DeltaForce-CN-Android-v1.201.37117.67.apk.part.00` through `DeltaForce-CN-Android-v1.201.37117.67.apk.part.03`; then concatenate **in numeric order** (00, 01, 02, 03) into `DeltaForce-CN-Android-v1.201.37117.67.apk`. Check every raw part SHA256 against the Contents table, then the reconstructed file SHA256 `af03179c62ac57f05e4e6d425b2471bdf651b46c2f5a636f5a9e3fa94c78337d` and MD5 `546f3d60b114ddd80e45a708d2d6e130`.

Direct CLI restore (requires authenticated `gh` and `sha256sum`):

```bash
gh run download 38596903200 -R jepede/gpt-exten -D ./deltaforce-cn-parts
prefix="DeltaForce-CN-Android-v1.201.37117.67.apk"
find_part() { find ./deltaforce-cn-parts -type f -name "${prefix}.part.$1" -print -quit; }
cat "$(find_part 00)" "$(find_part 01)" "$(find_part 02)" "$(find_part 03)" > "${prefix}"
echo 'af03179c62ac57f05e4e6d425b2471bdf651b46c2f5a636f5a9e3fa94c78337d  DeltaForce-CN-Android-v1.201.37117.67.apk' | sha256sum -c -
echo '546f3d60b114ddd80e45a708d2d6e130  DeltaForce-CN-Android-v1.201.37117.67.apk' | md5sum -c -
```


## Artifact Record: ARM64 NDK r28c C debugging validation (2026-10-15)

- **Name:** ARM64 NDK C debugging validation
- **Version:** r28c-run38642113778
- **Platform:** Ubuntu 24.04 Linux / Android API 36 Bionic on QEMU User 7.2.22
- **Architecture:** x86_64 host, AArch64 Android test binary
- **Workflow:** `.github/workflows/ndk-arm64-debug-validation.yml`
- **Run ID:** `38642113778`
- **Workflow Conclusion:** success
- **Artifact Name:** `arm64-ndk-r28c-debug-validation`
- **Artifact ID:** `11931276591`
- **File:** `arm64-ndk-r28c-debug-evidence.zip` (GitHub artifact ZIP archive; contains tests, logs, binaries)
- **Size:** `48966` bytes
- **SHA256:** `9b0c29cc200a5ae2d9f1880d065238dd5508cbd1fdeb4bd033c0a51865164d1d`
- **Created At:** `2026-10-14T21:41:50Z`
- **Expires At:** `2027-01-12T21:40:57Z` (actual GitHub value, verified)
- **Storage Mode:** SINGLE
- **Original File:** `arm64-ndk-r28c-debug-evidence.zip`
- **Original Size:** `48966` bytes
- **Original SHA256:** `9b0c29cc200a5ae2d9f1880d065238dd5508cbd1fdeb4bd033c0a51865164d1d`
- **Part Count:** 1
- **Requested Retention:** 400 days (actual repository max 90 days)
- **Source NDK:** previously cached Android NDK r28c artifact pair, run `31684150811`; SHA256 checked against original `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`.
- **Validation Summary:** 18 PASS, 3 UNSUPPORTED (User-mode hardware write, read, access watchpoints), 0 FAIL, across 21 tests, on GitHub Actions runner (NOT ChatGPT local container).
- **Sources:** `tooling/arm64-ndk-debug/probe.c`, `probe_plugin.c`, `runner.py`, `build.sh`, and `install_ndk_from_cache.sh`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android ARM64 C debug probe | NDK r28c build 38642113778 | Android API 28+ | AArch64 | `tooling/arm64-ndk-debug/build/probe` | `19f6263f1829adb9728654f9d2757ba8eaf625d8d5231ce259b298b5a6cbcf70` |
| Android ARM64 shared-library probe | NDK r28c build 38642113778 | Android API 28+ | AArch64 | `tooling/arm64-ndk-debug/build/libprobe_plugin.so` | `c21aba09005579b57f740bfd576266860ef6552a0c74a78ca67b3264f4d50789` |
| Raw debug tests and logs artifact ZIP | NDK r28c run 38642113778 | Linux/Android API 36 | x86_64/AArch64 | `arm64-ndk-r28c-debug-evidence.zip` | `9b0c29cc200a5ae2d9f1880d065238dd5508cbd1fdeb4bd033c0a51865164d1d` |

### Artifact

| Part | Artifact ID | Artifact Name | File Size | SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | `11931276591` | `arm64-ndk-r28c-debug-validation` | `48966` | `9b0c29cc200a5ae2d9f1880d065238dd5508cbd1fdeb4bd033c0a51865164d1d` | `2026-10-14T21:41:50Z` | `2027-01-12T21:40:57Z` |

### Restore

Call `download_workflow_artifact` with repo `jepede/gpt-exten`, Artifact ID `11931276591`. Verify the ZIP SHA256 above, unpack logs and binaries, and validate the compiled probe ELF and shared-library checksums before execution. No new NDK resource download was performed during this run; both existing NDK artifact parts were reused.

## r2ghidra 6.2.2 Linux x86_64 (radare2 6.2.2)

- Name: `r2ghidra`
- Version: `6.2.2`
- Platform: `Debian / Linux`
- Architecture: `x86_64`
- Workflow: `.github/workflows/tmp-fetch-r2ghidra-622.yml` (temporary branch `tmp/r2ghidra-622-20261016`)
- Run ID: `38850726295`
- Run Number: `1`
- Run Conclusion: `success`
- Sources: official `radareorg/r2ghidra` GitHub release/tag `6.2.2` (`.deb` and Sleigh archive)
- Requested Retention: `400 days`
- Effective Retention: `90 days` (actual GitHub expiration)
- Storage Mode: `SINGLE`
- Artifact Name: `r2ghidra-6.2.2-amd64-sleigh`
- Artifact ID: `12024094996`
- File: `r2ghidra-6.2.2-amd64-sleigh-artifact.zip` (ZIP emitted by upload-artifact)
- Size: `24255437 bytes` (artifact archive)
- SHA256: `2be8591084f0fd0507df31086551baa8eb7e65472322cd45495b55faa4e34776` (artifact archive)
- Created At: `2026-10-16T04:27:42Z`
- Expires At: `2027-01-14T04:27:37Z`
- Original File: `concat(r2ghidra_6.2.2_amd64.deb, r2ghidra_sleigh-6.2.2.zip)` (ordered, *not* an individual filename)
- Original Size: `24254838 bytes` (sum of both original asset sizes)
- Original SHA256: `90a82ffdf824e8f325b8c60fd3917c734b589009c6256a2196878967f96b891d` (SHA256 of ordered raw concatenation)
- Part Count: `1`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Native Ghidra radare2 plugin | 6.2.2 | Debian / Linux | x86_64 | `r2ghidra_6.2.2_amd64.deb` | `248f5f3f1a8ba67dac8209fa7ae0688c21d9c2802021bb77f1b9dcdf876c729f` |
| r2ghidra Sleigh language bundle | 6.2.2 | Any | Any | `r2ghidra_sleigh-6.2.2.zip` | `05ff67acce1f32e0d97aecb59f6f2a782cc9e37c4b40ede6b66386cd651086a0` |

### Artifact

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---:|---:|---|---:|---|---|---|
| 1/1 | `12024094996` | `r2ghidra-6.2.2-amd64-sleigh` | `24255437` | `2be8591084f0fd0507df31086551baa8eb7e65472322cd45495b55faa4e34776` | `2026-10-16T04:27:42Z` | `2027-01-14T04:27:37Z` |

### Restore

Check the actual artifact exists, is unexpired, and matches `Name+Version+Platform+Architecture`; download existing Artifact `12024094996` through `download_workflow_artifact`. Verify the outer ZIP SHA256, extract both files and `SHA256SUMS`, verify SHA256 for both assets, and optionally verify the original concatenated payload hash. The `.deb` contains `core_ghidra.so`, r2fidb, sleighc, and embedded Sleigh files. For isolated radare2 installation, extract with `dpkg-deb -x`, symlink the plugin and Sleigh directory under the radare2 library plugin prefix, and export `SLEIGHHOME` to that real Sleigh path. Current user-mode ARM64 sample passed `pdg` and `pdgj` under radare2 6.2.2.


## PRoot runtime bundle 5.1.0-1.3

- Artifact Name: `proot-debian12-amd64-bundle-20261017`
- Artifact ID: `12088830875`
- Run ID: `38999498688`
- Workflow: `.github/workflows/fetch-proot-deb12-amd64.yml`
- Artifact File: `proot-debian12-amd64-artifact.zip`
- Artifact Size: `169181` bytes
- Artifact SHA256: `60b7ea6d26348f8dedfcee81ff8afc53255ee68b0adbeaf8b151f86379f168ae`
- Original File: `proot-debian12-amd64.tar.gz`
- Original Size: `168882` bytes
- Original SHA256: `f6a7542a47d74a23954f066c3238a0c39685ef7bcc969e16e78f60b155303f92`
- Created At: `2026-10-17T03:37:37Z`
- Expires At: `2027-01-15T03:37:28Z` (actual GitHub response, requested retention-days=400)
- Storage Mode: `SINGLE`
- Part Count: `1`
- Download: `download_workflow_artifact` from `jepede/gpt-exten`, Artifact ID `12088830875`; verify ZIP SHA256, extract inner archive, then verify original SHA256.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| PRoot executable and local runtime libraries | 5.1.0-1.3 | Debian 12 / Linux | x86_64 | `proot-debian12-amd64.tar.gz` | `f6a7542a47d74a23954f066c3238a0c39685ef7bcc969e16e78f60b155303f92` |


## AOSP GKI ARM64 kernels 6.6 / 6.12, 4 KB / 16 KB v1

- Name: `AOSP GKI ARM64 kernels`
- Version: `6.6-6.12-4k-16k-v1`
- Platform: `Android / Linux`
- Architecture: `AArch64`
- Workflow: `.github/workflows/fetch-aosp-gki-arm64-kernels-v1.yml`
- Run ID: `39000440004`
- Artifact ID: `12088643253`
- Artifact Name: `aosp-gki-arm64-kernels-6.6-6.12-4k-16k-v1`
- File: `aosp-gki-kernels.zip`
- Size: `59660969 bytes`
- SHA256: `d376f7d45300e489c553f1018facb67c447d6b7a1a8e98804e2fa7d66ae9d19a`
- Created At: `2026-10-17T03:52:48Z`
- Expires At: `2027-01-15T03:52:30Z`
- Storage: `SINGLE`
- Original File: `aosp-gki-arm64-kernels-6.6-6.12-4k-16k-v1.tar.gz`
- Original Size: `59660524 bytes`
- Original SHA256: `dcfebd4ba27c221a743f5b879e5a65ad96ee6420ca67922cf926a8f215863a27`
- Part Count: `1`
- Source 6.6: `https://android.googlesource.com/kernel/prebuilts/6.6/arm64`, commit `6104d37087c872b8183f8483ba32e3bc165d3517`
- Source 6.12: `https://android.googlesource.com/kernel/prebuilts/6.12/arm64`, commit `ba5af8825f23428021efb670c0ad025d6b1e0966`

Public AOSP prebuilt kernels, embedded build configurations, source metadata and SHA256 checksums only. No user program or private target included. ZIP, original TAR.GZ and per-file hashes independently verified after restoration. Boot/runtime compatibility validation is separate from cache integrity.


## QEMU AArch64 User Static 10.0.13

- Name: QEMU AArch64 User Static
- Version: `1:10.0.13+ds-0+deb13u1`
- Platform: Debian 13 / Linux
- Architecture: x86_64 host + AArch64 guest
- Artifact Name: `qemu-aarch64-static-debian13-20261017`
- Artifact ID: `12089252099`
- Run ID: `39001231108`
- Workflow: `.github/workflows/fetch-qemu-trixie-aarch64-static.yml`
- File: `qemu10-debian13-aarch64-artifact.zip` (outer artifact archive)
- Size: `3706833` bytes (outer artifact archive)
- SHA256: `01c9b8fdd33d31473abc3caec9655ebaab093e31e505363aa8b8ff8550c1dfa4` (outer artifact archive)
- Created At: `2026-10-17T04:05:20Z`
- Expires At: `2027-01-15T04:05:09Z` (actual GitHub result; requested 400 days)
- Storage Mode: `SINGLE`
- Original File: `qemu-aarch64-static`
- Original Size: `16661520` bytes
- Original SHA256: `73cc2584f119f9e74c85c0a8549dbb6fd104ae3897a06a7500797f9e5b4d0943`
- Part Count: `1`
- Repository: `jepede/gpt-exten`
- GitHub Actions artifact status at creation: expired=false

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| QEMU AArch64 Static PIE | 1:10.0.13+ds-0+deb13u1 | Debian 13 / Linux | x86_64 | `qemu-aarch64-static` | `73cc2584f119f9e74c85c0a8549dbb6fd104ae3897a06a7500797f9e5b4d0943` |

### Restore

Use GitHub connector `download_workflow_artifact` with Artifact ID `12089252099` in `jepede/gpt-exten`. Verify outer ZIP SHA256, extract the included `qemu-aarch64-static` and verify original file SHA256 before installing or invoking. Do not re-download while artifact remains available and its `expires_at` is in the future.


## AOSP API35 ARM64 native runtime 35_r02 v1

- Name: `AOSP API35 ARM64 native runtime`
- Version: `35_r02-native-v1`
- Platform: `Android 15 / API 35`
- Architecture: `AArch64`
- Workflow: `.github/workflows/fetch-aosp-api35-arm64-runtime-v1.yml`
- Run ID: `39001884393`
- Artifact ID: `12088924872`
- Artifact Name: `aosp-api35-arm64-native-runtime-v1`
- File: `aosp-api35-native-runtime.zip`
- Size: `148807332 bytes`
- SHA256: `ba198b5de382ac74f787b0a470f8f73f91ac73536b8ed070ea7ca32a97e76b65`
- Created At: `2026-10-17T04:16:52Z`
- Expires At: `2027-01-15T04:15:30Z`
- Storage: `SINGLE`
- Original File: `aosp-api35-arm64-native-runtime-v1.tar.xz`
- Original Size: `148806908 bytes`
- Original SHA256: `d91c053b71f4776253d8402ecd88382e892aef907110bfa6e09f64df999f2e44`
- Part Count: `1`
- Source: `https://dl.google.com/android/repository/sys-img/android/arm64-v8a-35_r02.zip`
- Source Size: `769099654 bytes`
- Source SHA256: `1e6ae4fca6449c07278a333311f0ef29c5101d1e3e18ba48fbe9bd2dc5006926`
- Source SHA1 (official SDK repository metadata): `2026a06409db630b56711afdbffb457c1dbaed49`

Contains public AOSP native bin/lib64/etc trees, authentic build properties, and expanded APEX native runtime directories. APK/framework content and full boot images are excluded. No private user program is included. ZIP, original TAR.XZ and 2253 per-file SHA256 hashes were independently verified after restoration. Runtime validation is separate from cache integrity.


## AOSP API35 full ARM64 SDK image 35_r02 v1

- Name: `AOSP API35 full ARM64 SDK image`
- Version: `35_r02-full-v1`
- Platform: `Android 15 / API35`
- Architecture: `AArch64`
- Workflow: `.github/workflows/cache-aosp-api35-full-image-r02-v1.yml`
- Run ID: `39002974865` (success)
- Repository: `jepede/gpt-exten` (public)
- Source: `https://dl.google.com/android/repository/sys-img/android/arm64-v8a-35_r02.zip`
- Source File: `arm64-v8a-35_r02.zip`
- Source Size: `769099654` bytes
- Source SHA256: `1e6ae4fca6449c07278a333311f0ef29c5101d1e3e18ba48fbe9bd2dc5006926`
- Official SDK metadata SHA1: `2026a06409db630b56711afdbffb457c1dbaed49`
- Storage Mode: `SPLIT`
- Part Count: `2` equal raw chunks, each `384549827` bytes
- Part 00 SHA256: `6768eda6f66b296079146983e85d28f47d1efb9123e0653b2a60c7040fd6201d`
- Part 01 SHA256: `0fa1f44ae8c6f148657068051c693a8ce674ec07ecc94b5420a7a0a6081e2e1b`
- Metadata Artifact: `FULL_IMAGE_SOURCE.json`, `SHA256SUMS.txt`
- Requested Retention: `90 days`; actual GitHub expires_at governs.

| Part | Artifact ID | Artifact Name | Artifact ZIP Size | Artifact Digest | Created At | Expires At |
|---|---:|---|---:|---|---|---|
| metadata | `12090245193` | `aosp-api35-full-image-r02-metadata-v1` | `4841` | `sha256:8f937de317a736488e80e9d5f9e83a780417301050ef6e41dba085b2a913aeba` | `2026-10-17T04:33:09Z` | `2027-01-15T04:32:52Z` |
| 2/2 | `12090155626` | `aosp-api35-full-image-r02-part-01-v1` | `384549977` | `sha256:a952775e21cbfcdc484436fb1863a55a8fa82681e6998945671af78459c5af62` | `2026-10-17T04:33:16Z` | `2027-01-15T04:32:52Z` |
| 1/2 | `12090026892` | `aosp-api35-full-image-r02-part-00-v1` | `384549977` | `sha256:80ed7d62dd83de3bd9717de96219181995926f9557179667213bc49c454e117c` | `2026-10-17T04:33:13Z` | `2027-01-15T04:32:52Z` |

### Restore

Use the GitHub connector to download all three artifact ZIPs. Each archive is below 512 MB. Verify every outer ZIP against its Artifact Digest; extract metadata and the two raw chunks, verify each raw SHA256, concatenate `full-api35.part.00` then `full-api35.part.01`, and verify final size/SHA256 before extracting the SDK ZIP. CI verified the official SDK checksum, ZIP CRCs, equal chunk sizes and reconstructed SHA256; local restoration independently verified all outer archives, raw chunks and reconstructed image. Includes original public kernel, ramdisk, system/vendor images and SDK metadata. No private target program is included. Image integrity does not certify any user program execution result.


## AOSP API36 full ARM64 SDK image 36_r02 v1

- Name: `AOSP API36 full ARM64 SDK image`
- Version: `36_r02-full-v1`
- Platform: `Android 16 / API36`
- Architecture: `AArch64`
- Workflow: `.github/workflows/cache-aosp-api36-full-image-r02-v1.yml`
- Run ID: `39003325276`
- Repository: `jepede/gpt-exten` (public)
- Source: `https://dl.google.com/android/repository/sys-img/android/arm64-v8a-36_r02.zip`
- Source File: `arm64-v8a-36_r02.zip`
- Source Size: `810736863` bytes
- Source SHA256: `c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1`
- Official SDK metadata SHA1: `62ad6714df790f89c8a8ad32552ffe20bb16fe87`
- Storage Mode: `SPLIT`
- Part Count: `3` equal raw chunks, each `270245621` bytes
- Part 00 SHA256: `017b944a5e8182f4b502c94708ec933a6d280e98f428243a451ed4a870906776`
- Part 01 SHA256: `0385c38d8ddf768783ac4ff222bb1aae199492a44d4ab320ea2ffd20f58cde8a`
- Part 02 SHA256: `9ffbe1506140dd355d97a321d8b70cd7a49d95eef9d7f424e536e82d62b4c5a0`
- Metadata Artifact: `FULL_IMAGE_SOURCE.json`, `SHA256SUMS.txt`
- Requested Retention: `90 days`; actual GitHub expires_at governs.

| Part | Artifact ID | Artifact Name | Artifact ZIP Size | Artifact Digest | Created At | Expires At |
|---|---:|---|---:|---|---|---|
| NaN/3 | `12090325568` | `aosp-api36-full-image-r02-part-00-v1` | `270245771` | `sha256:745c47f39cd31d1385d21de0585a890b3974a88ff08f2682713cf49a389220de` | `2026-10-17T04:38:57Z` | `2027-01-15T04:38:31Z` |
| NaN/3 | `12090186116` | `aosp-api36-full-image-r02-part-01-v1` | `270245771` | `sha256:ef23f75cf7bd10f5f79043e4a83118778886686939d45563cde2c468297c9c32` | `2026-10-17T04:39:00Z` | `2027-01-15T04:38:31Z` |
| metadata | `12089942877` | `aosp-api36-full-image-r02-metadata-v1` | `4405` | `sha256:b51b9dc25f3c3408e39c012d6971879292979438de614dc80ed98368de76786c` | `2026-10-17T04:38:53Z` | `2027-01-15T04:38:31Z` |
| NaN/3 | `12089883391` | `aosp-api36-full-image-r02-part-02-v1` | `270245771` | `sha256:8f91cae29adacf9b0c6f6ffc513effddf4e422e0b3cc1b93075c413e78bb3422` | `2026-10-17T04:39:04Z` | `2027-01-15T04:38:31Z` |

### Restore

Use the GitHub connector to download all four artifact ZIPs. Every archive is below 512 MB. Verify outer ZIPs against Artifact Digest values, extract the metadata and raw chunks, verify individual raw SHA256 values, concatenate parts 00/01/02 in order, then verify the final size/SHA256 before extracting the original SDK ZIP. CI verified the official SDK checksum, ZIP CRCs, equal chunk sizes and reconstructed SHA256. All outer archives, raw chunks and reconstructed source image were independently verified locally. Contains only the original public SDK images, kernel, ramdisk and metadata; no private user program. Image integrity does not certify successful execution of any user program.


## QEMU 10.0.13 TCG plugin toolchain (2026-10-17)

- **Name:** QEMU TCG Plugins: execlog/hotblocks/vmptrace
- **Version:** v10.0.13-plugin-api4-20261017
- **Platform:** Ubuntu 24.04 Linux / Debian 13 QEMU
- **Architecture:** x86_64 host, AArch64 guest
- **Repository:** `jepede/gpt-exten`
- **Workflow:** `.github/workflows/build-qemu10-tcg-plugins-20261017.yml`
- **Run ID:** `39003891690`
- **Artifact ID:** `12089733087`
- **Artifact Name:** `qemu10-tcg-plugins-upstream-execlog-hotblocks`
- **File:** `qemu10-tcg-plugins-vmptrace.zip` (download name, archive includes plugins and source/header)
- **Size:** `61605` bytes
- **SHA256:** `698bcf2f2cb1c18ef1c99834c824acc8f5d32f3d4e80406c36e4007c9c4eacba`
- **Created At:** `2026-10-17T04:47:54Z`
- **Expires At:** `2027-01-15T04:47:37Z` (GitHub actual result, expired=false, retention-days requested 400)
- **Storage Mode:** `SINGLE`
- **Original File:** `qemu10-tcg-plugins-vmptrace.zip` (the original artifact ZIP payload, no extra nested TAR)
- **Original Size:** `61605` bytes
- **Original SHA256:** `698bcf2f2cb1c18ef1c99834c824acc8f5d32f3d4e80406c36e4007c9c4eacba`
- **Part Count:** `1`
- **Validation:** SHA256 of downloaded archive and inner `SHA256SUMS.txt` verified; QEMU 10.0.13 loads plugins; live ARM64 guest traced instruction execution and memory accesses without changing register state.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| QEMU libexeclog.so | 10.0.13 API4 | Linux | x86_64 | `libexeclog.so` | `87a167f4eb08a26d1b9136f6be07cdaf74977db545f13c7613a9ed528303a8e9` |
| QEMU libhotblocks.so | 10.0.13 API4 | Linux | x86_64 | `libhotblocks.so` | `696e30377b3af26c9c017c42bb1ceae640f332246d98ff93c790ad3479ca69d7` |
| QEMU passive VMP trace plugin | 10.0.13 API4 | Linux | x86_64 | `libvmptrace.so` | `7fb3b4eb9b7d22f9f1d6dd19b251b36254a4ab537dd6c99e4cb8bcb5080101df` |
| QEMU plugin SDK header | 10.0.13 API4 | Any | Any | `qemu-plugin.h` | `ceca12f3ba448340b38223617b1c66d7b92e0e0d78687d1e108c42287542836e` |
| Passive VMP plugin source | 20261017 | Any | Any | `vmptrace.c` | `6ca2778a11211f2753e7eebf2eeace469b43432ef3534bab70fde786e657f7f9` |

### Restore

Use `download_workflow_artifact` with repo `jepede/gpt-exten`, ID `12089733087`. Check outer ZIP SHA256 `698bcf2f...`; unpack files and run `sha256sum -c SHA256SUMS.txt`. The `vmptrace` source is located in repository path `tools/tcg_plugins/vmptrace.c`. This plugin is passive; any GDB register modification is a separate experiment and not a plugin feature.

## Artifact Record: Android 36 ARM64 graphics/framework sysroot (2026-10-17)

- Name: Android 36 ARM64 graphics/framework sysroot
- Version: android36-r02-graphics-20261017
- Platform: Android API36 SDK runtime
- Architecture: AArch64 / arm64-v8a (x86_64 host)
- Workflow: .github/workflows/tmp-android36-graphics.yml on branch tmp/android36-egl-20261017
- Run ID: 39007458676 (success)
- Source: https://dl.google.com/android/repository/sys-img/android/arm64-v8a-36_r02.zip
- Source SHA256: c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1
- Artifact Name: android36-graphics-00
- Artifact ID: 12090878722
- Metadata Artifact: android36-graphics-meta, ID 12091043204
- Storage Mode: SINGLE (one original file in part 00; separate metadata artifact)
- Original File: android36-arm64-graphics-sysroot.tar.gz
- Original Size: 80764977 bytes
- Original SHA256: 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4
- Part Count: 1
- Artifact Size: 80765123 bytes
- Artifact ZIP SHA256: 0a1fb9f79e6049ac29090bfefee7ddfe16a40e4c342c3ca6cfdddd403c359a93
- Metadata Artifact Size: 10204 bytes
- Metadata ZIP SHA256: 0baed2a10a244737b573f834b2d078a65695d5d5d4623d76997409472b2b3714
- Created At: 2026-10-17T05:46:54Z
- Expires At: 2027-01-15T05:45:59Z (actual GitHub expires_at)
- Retention Requested: 400 days; actual expiry is authoritative
- Validation: Outer ZIP and inner archive SHA256 checked, extracted 737 runtime files.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Graphics/framework archive | android36-r02-graphics-20261017 | Android API36 | AArch64 | android36-arm64-graphics-sysroot.tar.gz | 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4 |
| libEGL.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libEGL.so | c967542bdb196f84deecc6a65d754a6fd6e18aa18b5039fed1b6d5dbf9016de7 |
| libGLESv2.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libGLESv2.so | b81e8b3c754ad96e7495217e55dcd7c67d3e7ba6da99d503ea4e9e1a254e2200 |
| libGLESv3.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libGLESv3.so | 36de13cedc528931144a503f94b56d216b935cfcf05eebd87a29d6ee9a08c846 |
| libgui.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libgui.so | 3cccdaf945764512a7f896cc8407b8c4a500713a254cb71bfcac8915c393a445 |
| libui.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libui.so | c97cec2cce586bfe42c82a7a265533fe0d7e572e04e9f1074bcde38e723092c8 |
| libbinder.so | Android 36 r02 | Android | AArch64 | sysroot/system/lib64/libbinder.so | 9b5800819be6fe3f7b66c9507cc408b9d2a8daf5dc7af63baaea940d1a43c009 |

### Artifacts

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | 12090878722 | android36-graphics-00 | 80764977 | 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4 | 80765123 | sha256:0a1fb9f79e6049ac29090bfefee7ddfe16a40e4c342c3ca6cfdddd403c359a93 | 2026-10-17T05:46:54Z | 2027-01-15T05:45:59Z |
| metadata | 12091043204 | android36-graphics-meta | 74025 | n/a | 10204 | sha256:0baed2a10a244737b573f834b2d078a65695d5d5d4623d76997409472b2b3714 | 2026-10-17T05:46:52Z | 2027-01-15T05:45:59Z |

Restore: download_workflow_artifact IDs 12090878722 and 12091043204, verify ZIP digests, extract graphics.part.00 as the full TAR.GZ, verify inner SHA256, extract to Android sysroot.

## Artifact Record: Android 36 ARM64 i18n ICU APEX (2026-10-17)

- Name: Android 36 ARM64 i18n ICU APEX
- Version: android36-r02-i18n-20261017
- Platform: Android API36 SDK APEX
- Architecture: AArch64 / arm64-v8a
- Workflow: .github/workflows/tmp-android36-i18n.yml on branch tmp/android36-egl-20261017
- Run ID: 39007941479 (success)
- Source: https://dl.google.com/android/repository/sys-img/android/arm64-v8a-36_r02.zip
- Source SHA256: c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1
- Artifact Name: android36-arm64-i18n-icu
- Artifact ID: 12091780944
- Storage Mode: SINGLE
- Original File: android36-arm64-i18n-icu.tar.gz
- Original Size: 12730942 bytes
- Original SHA256: ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49
- Part Count: 1
- Artifact Size: 12608751 bytes
- Artifact ZIP SHA256: 7e3592f26e217b10325ce9c34c64998840226e32fc5f48d479f9989c41cc4900
- Created At: 2026-10-17T05:54:53Z
- Expires At: 2027-01-15T05:54:10Z (actual GitHub expires_at)
- Retention Requested: 400 days; actual expiry is authoritative
- Validation: Outer ZIP and inner archive SHA256 checked. Android ELF test static DT_NEEDED closure becomes zero-missing (243 resolved ELF files).

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| i18n ICU APEX archive | android36-r02-i18n-20261017 | Android API36 APEX | AArch64 | android36-arm64-i18n-icu.tar.gz | ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49 |
| libicu.so | Android 36 r02 | Android APEX | AArch64 | sysroot/apex/com.android.i18n/lib64/libicu.so | 7a6a0e8f8e55dfae5a2c789c95eda01e05dfa6ad5ae599e567e40b9ffb0c50f9 |
| libandroidicu.so | Android 36 r02 | Android APEX | AArch64 | sysroot/apex/com.android.i18n/lib64/libandroidicu.so | 188794585b34624aead7db7e8a62859c7035108765ffef7d9e71ab28652654aa |
| ICU data | Android 36 r02 | Android APEX | AArch64 | sysroot/apex/com.android.i18n/etc/icu/icudt76l.dat | c5450087565eb20ca37d70af5ef53a99a4c8e2e3da17c9140582b685f06d980f |

### Artifact

| Part | Artifact ID | Artifact Name | Raw Size | Raw SHA256 | Artifact Size | Artifact Digest | Created At | Expires At |
|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | 12091780944 | android36-arm64-i18n-icu | 12730942 | ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49 | 12608751 | sha256:7e3592f26e217b10325ce9c34c64998840226e32fc5f48d479f9989c41cc4900 | 2026-10-17T05:54:53Z | 2027-01-15T05:54:10Z |

Restore: download_workflow_artifact ID 12091780944, verify ZIP and inner archive SHA256, extract sysroot/apex/com.android.i18n. Add /apex/com.android.i18n/lib64 to the Guest LD_LIBRARY_PATH.


## Artifact Record: Android 36 ARM64 graphics and ICU runtime 2026-10-17

- Source: Official Google Android SDK default ARM64-v8a API 36 r02 system image; Source SHA256: c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1.
- Platform: Android 36; Architecture: ARM64/AArch64 guest; Version: android36-r02-20261017; Requested Retention: 400 days (GitHub actual expires_at is authoritative).
- Graphics Name: Android 36 ARM64 graphics Framework runtime. Workflow: .github/workflows/tmp-android36-graphics.yml; Run ID: 39007458676; Storage Mode: SPLIT (1 part + metadata); Original File: android36-arm64-graphics-sysroot.tar.gz; Original Size: 80764977 bytes; Original SHA256: 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4; Part Count: 1; Created At: 2026-10-17T05:46:52Z to 2026-10-17T05:46:54Z; Expires At: 2027-01-15T05:45:59Z.
- ICU Name: Android 36 ARM64 i18n ICU APEX. Workflow: .github/workflows/tmp-android36-i18n.yml; Run ID: 39007941479; Storage Mode: SINGLE; Original File: android36-arm64-i18n-icu.tar.gz; Original Size: 12730942 bytes; Original SHA256: ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49; Part Count: 1; Created At: 2026-10-17T05:54:53Z; Expires At: 2027-01-15T05:54:10Z.
- Graphics path manifest: graphics metadata artifact release/FILE_LIST.txt enumerates all 737 extracted files.
- The Android runtime libraries are real API36 ARM64 binaries, not stubs. Display rendering, Framework ABI compatibility and SurfaceFlinger require additional services and verified graphics backend.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android 36 Graphics Sysroot archive | android36-r02-20261017 | Android 36 | ARM64 | android36-arm64-graphics-sysroot.tar.gz | 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4 |
| Android 36 libEGL | android36-r02-20261017 | Android 36 | ARM64 | sysroot/system/lib64/libEGL.so | c967542bdb196f84deecc6a65d754a6fd6e18aa18b5039fed1b6d5dbf9016de7 |
| Android 36 libGLESv2 | android36-r02-20261017 | Android 36 | ARM64 | sysroot/system/lib64/libGLESv2.so | b81e8b3c754ad96e7495217e55dcd7c67d3e7ba6da99d503ea4e9e1a254e2200 |
| Android 36 libgui | android36-r02-20261017 | Android 36 | ARM64 | sysroot/system/lib64/libgui.so | 3cccdaf945764512a7f896cc8407b8c4a500713a254cb71bfcac8915c393a445 |
| Android 36 ANGLE EGL | android36-r02-20261017 | Android 36 | ARM64 | sysroot/system/lib64/libEGL_angle.so | b96e3e57c13008203c6785689568d5b43fcb9be901c59c343af1423e93a437d5 |
| Android 36 ANGLE GLESv2 | android36-r02-20261017 | Android 36 | ARM64 | sysroot/system/lib64/libGLESv2_angle.so | 5da7bb9ec6cf0b40d302d64559a96c4e4af5b8a9afd7d0484866d9b073bc08b6 |
| Android 36 i18n APEX archive | android36-r02-20261017 | Android 36 | ARM64 | android36-arm64-i18n-icu.tar.gz | ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49 |
| Android 36 libicu | android36-r02-20261017 | Android 36 i18n | ARM64 | sysroot/apex/com.android.i18n/lib64/libicu.so | 7a6a0e8f8e55dfae5a2c789c95eda01e05dfa6ad5ae599e567e40b9ffb0c50f9 |
| Android 36 libandroidicu | android36-r02-20261017 | Android 36 i18n | ARM64 | sysroot/apex/com.android.i18n/lib64/libandroidicu.so | 188794585b34624aead7db7e8a62859c7035108765ffef7d9e71ab28652654aa |

### Artifacts

| Part | Artifact ID | Artifact Name | Artifact Size | Artifact SHA256 | Created At | Expires At |
|---|---|---|---|---|---|---|
| Graphics metadata | 12091043204 | android36-graphics-meta | 10204 | 0baed2a10a244737b573f834b2d078a65695d5d5d4623d76997409472b2b3714 | 2026-10-17T05:46:52Z | 2027-01-15T05:45:59Z |
| Graphics 1/1 | 12090878722 | android36-graphics-00 | 80765123 | 0a1fb9f79e6049ac29090bfefee7ddfe16a40e4c342c3ca6cfdddd403c359a93 | 2026-10-17T05:46:54Z | 2027-01-15T05:45:59Z |
| i18n 1/1 | 12091780944 | android36-arm64-i18n-icu | 12608751 | 7e3592f26e217b10325ce9c34c64998840226e32fc5f48d479f9989c41cc4900 | 2026-10-17T05:54:53Z | 2027-01-15T05:54:10Z |

### Restore

Download artifacts using GitHub download_workflow_artifact. Verify each outer ZIP against the Artifact SHA256 above. Extract graphics.part.00; size must be 80764977 bytes; SHA256 must be 963b4123e91e5bad16463115b4ca201fa3b54907fa474feda0fb82a3fd070ee4; rename it to android36-arm64-graphics-sysroot.tar.gz. Verify ICU inner tar.gz SHA256 ff8e006de1fabdb98cccfcffdb3393410245d9336190ca0821d86e78f089eb49. Unpack preserving sysroot/system and sysroot/apex paths. The graphics metadata Artifact provides the complete 737-file path manifest.

One-day temporary vendor probe: Workflow .github/workflows/tmp-android36-vendor.yml; Run ID 39010004799; Artifact ID 12092650991; name android36-vendor-graphics-temporary; Expires At 2026-10-18T06:28:41Z; SHA256 de4469d3889474e81a13650019b28ec531fb1df5d83dccf3134a904c54ba3038. Per temporary-download exception, it is not treated as a long-term cache.


## AOSP API36 95 MB split recovery (2026-10-18)

- Name: `AOSP API36 full ARM64 SDK image (~95 MB partitions)`
- Version: `36_r02-full-v1-95MB`
- Platform: Android 16 / API36 SDK Runtime
- Architecture: AArch64 (arm64-v8a), x86_64 transfer host
- Workflow: `.github/workflows/repack-aosp-api36-95mb-20261018.yml`
- Run ID: `39119724365` ([Actions run](https://github.com/jepede/gpt-exten/actions/runs/39119724365), conclusion success)
- Source workflow Run ID: `39003325276`, reuse of three unexpired original artifacts; **no re-download from Google**
- Artifact Name: `aosp-api36-r02-95mb-part-00` through `-08`, plus `aosp-api36-r02-95mb-manifest`
- Artifact ID: individual per-part IDs below; metadata ID `12133453926`
- File: `full-api36.chunk.00` through `full-api36.chunk.08`, `MANIFEST.json`, `SHA256SUMS.txt`
- Size: parts 00–07 = 95,000,000 raw bytes each; part 08 = 50,736,863 raw bytes
- SHA256: individual part hashes below; original file SHA256 `c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1`
- Created At: `2026-10-18T10:34:17Z` (first chunk); metadata `2026-10-18T10:34:36Z`
- Expires At: `2027-01-16T10:33:28Z` (checked against GitHub API; expires_at governs)
- Storage Mode: `SPLIT`
- Original File: `arm64-v8a-36_r02.zip`
- Original Size: `810736863` bytes
- Original SHA256: `c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1`
- Part Count: `9` (+ 1 manifest Artifact)
- Metadata Artifact: ID `12133453926`, size `4814` bytes, outer ZIP digest `sha256:88c84d2e020ef82b9ce7ce18eb0b7e8936c183f4a22aeb1116da80208c876424`
- Retention: requested `400` days; GitHub reported expires_at `2027-01-16T10:33:28Z` (effectively about 90 days; honor actual expiry)

| Part | Artifact ID | Artifact Name | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---:|---|---:|---|---|---|
| 00 | `12133677845` | `aosp-api36-r02-95mb-part-00` | `95000152` | `sha256:6a3ebb139326920c86fa6ce670e62064e906ec41cc60889cbe9e8b7ffee8ff8f` | `2026-10-18T10:34:17Z` | `2027-01-16T10:33:28Z` |
| 01 | `12133677851` | `aosp-api36-r02-95mb-part-01` | `95000152` | `sha256:1f50a12a0ca8dc535a0a90acf6f283696ead22a23644f19fe7117bf51349e90e` | `2026-10-18T10:34:19Z` | `2027-01-16T10:33:28Z` |
| 02 | `12133533564` | `aosp-api36-r02-95mb-part-02` | `95000152` | `sha256:328c7f7b48bddcf437116804fce2e232b6d497bd6e76706ec464373fb7190b5b` | `2026-10-18T10:34:21Z` | `2027-01-16T10:33:28Z` |
| 03 | `12133608269` | `aosp-api36-r02-95mb-part-03` | `95000152` | `sha256:5287c5710d674b5197d35cd4104c55357b30b73da9c4905b67743d170fba20f7` | `2026-10-18T10:34:24Z` | `2027-01-16T10:33:28Z` |
| 04 | `12133309620` | `aosp-api36-r02-95mb-part-04` | `95000152` | `sha256:9a29901ba2a37f30490e56567f56d3d27721b28d43f8470070433ffddc32b1f8` | `2026-10-18T10:34:26Z` | `2027-01-16T10:33:28Z` |
| 05 | `12133657891` | `aosp-api36-r02-95mb-part-05` | `95000152` | `sha256:7202bb6cee628b768bbbbeaafde050f2ae2f67cd1068bb8a90042c4a3dd76405` | `2026-10-18T10:34:28Z` | `2027-01-16T10:33:28Z` |
| 06 | `12133623161` | `aosp-api36-r02-95mb-part-06` | `95000152` | `sha256:76e37042c01f22a330243ea02c4b11e69602c3f3c8cf3585116997b22d01168f` | `2026-10-18T10:34:31Z` | `2027-01-16T10:33:28Z` |
| 07 | `12133473855` | `aosp-api36-r02-95mb-part-07` | `95000152` | `sha256:7ddfdc89656f16b5ce135530ab30dd63eb2c945dece0d7bf8b7f2766cec3deb7` | `2026-10-18T10:34:33Z` | `2027-01-16T10:33:28Z` |
| 08 | `12133638131` | `aosp-api36-r02-95mb-part-08` | `50737015` | `sha256:8dcc55567a23d43de78e711ce2b9bf560d07c380b1b6ecb210460ebf5720d64a` | `2026-10-18T10:34:35Z` | `2027-01-16T10:33:28Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android 36 ARM64 AOSP source chunk 00 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.00` | `5d5a7dab507283f337db1960e717016cd3acd6dd663781d7d3d6b8e6c1b0d628` |
| Android 36 ARM64 AOSP source chunk 01 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.01` | `e99ac48ef8791d56577f7e0d1ac5119a843197c22c18a98e1b6e87273c82ab39` |
| Android 36 ARM64 AOSP source chunk 02 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.02` | `77ee411e03586659a8d00bf0e1720784a210994c828807de0dd0f4441e3eaaed` |
| Android 36 ARM64 AOSP source chunk 03 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.03` | `fe2695e340aae6237e8ba24a36fae9f320ede836c8848e8767aa17235ab4f272` |
| Android 36 ARM64 AOSP source chunk 04 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.04` | `820bef5417c4f0f6eee78c68ab77bd473a66f5399419e1baac648bb609d328d8` |
| Android 36 ARM64 AOSP source chunk 05 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.05` | `0df7f2fb170a55c63b711fe929b2a668d7fe37355b5b6278f9f96d2193301178` |
| Android 36 ARM64 AOSP source chunk 06 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.06` | `731491c097d20ff106a301e0cae64d866129dd4a38d6fc7f625de5e0fa4c56d1` |
| Android 36 ARM64 AOSP source chunk 07 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.07` | `30e0b86d488c778a43da0753757490ab28a57e4965bcff85e1c830e72ac174e0` |
| Android 36 ARM64 AOSP source chunk 08 | 36_r02-full-v1-95MB | Android 16 / API36 | AArch64 | `full-api36.chunk.08` | `319f861fc28fde186e6fda0c4ddd37bbb7999b3bccb4e5602837fd6b7ff9dfc7` |

### Restore & verified test

Check each Artifact ID against GitHub Actions `expires_at` before downloading. Download the manifest and parts `00` through `08` **individually** with `download_workflow_artifact` (each outer Artifact ≤95,000,152 bytes, final one 50,737,015 bytes). Verify each outer archive SHA256 against the table, extract each raw chunk and compare SHA256 with the raw-file table, concatenate in numerical order, and check reconstructed byte count `810736863` plus SHA256 `c6194eb8ace128b174ea86b5fbc0c78204147123b3b5ce6d0e3d615a06ad31d1`. Prefer internal directories such as `/opt/arm64-lab/sdk-cache` for the 811 MB assembled file, avoiding durable conversation attachment uploads over 512 MB. Locally tested on 2026-10-18: all 9 outer Artifact downloads returned successfully, all raw SHA256 checks passed, assembled source matched, all 20 ZIP internal entries passed CRC, Android 36 SDK image extracted; no `ClientError` or OOM. A different generated-attachment upload error occurred when placing the assembled 811 MB ZIP under `/mnt/data` and was resolved by using the internal `/opt` path. This does not imply the Android guest or `test_elf` can run on QEMU virt without Android Emulator/Ranchu devices.

## Artifact Record: Android NDK r28c minimal Clang/LLD (2026-10-18)

- Name: Android NDK minimal Clang/LLD
- Version: r28c-minimal-v1 (Clang 19.0.1; NDK r28c/r530567e)
- Platform: Linux
- Architecture: x86_64 host + AArch64 Android target
- Workflow: .github/workflows/arm64-lab-clang-r28c-minimal-20261018.yml
- Run ID: 39121838147
- Run URL: https://github.com/jepede/gpt-exten/actions/runs/39121838147
- Source: verified, unexpired five-part NDK r28c cache Run 39019800471; no upstream Google re-download
- Source SHA256: dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f
- Artifact Name: arm64-lab-clang-r28c-95mb-00, arm64-lab-clang-r28c-95mb-01
- Artifact ID: 12135105748, 12135080934
- File: ndk-clang-r28c.part.00, ndk-clang-r28c.part.01
- Size: raw parts 95000000 and 72910784 bytes; ZIP sizes 95000158 and 72910942 bytes
- SHA256: per-part raw and outer ZIP hashes in the table below
- Created At: 2026-10-18T11:10:12Z to 2026-10-18T11:10:16Z
- Expires At: 2027-01-16T11:05:31Z (actual GitHub expires_at; expired=false)
- Storage Mode: SPLIT
- Original File: ndk-clang-r28c.tar.xz
- Original Size: 167910784 bytes
- Original SHA256: b0d693a2b69a0bf218135e07abfed0350c3c5ab317b42fe40a16e8324ec6d81c
- Part Count: 2
- Requested Retention: 400 days; effective expiry is authoritative
- Metadata Artifact Name: arm64-lab-clang-r28c-meta
- Metadata Artifact ID: 12135105757
- Metadata ZIP Size: 17175 bytes
- Metadata ZIP SHA256: c6629148293e3014b2bd3f6793a82e2a3cc558a318124fb00a48014a7d5d2c2b
- Metadata File: MANIFEST.json
- Metadata File SHA256: e86218a7f9e1402a226114f9a5d67d3925628c894c62e653e5343f35fc3d8a37
- Scope: minimal compiler, LLD, shared compiler libraries and Clang resource headers/runtimes. This is not the complete NDK sysroot. It supports the ARM64 lab's supplied -nostdlib C/assembly example build recipes.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android NDK minimal compiler bundle | r28c-minimal-v1 | Linux | x86_64 host + AArch64 target | ndk-clang-r28c.tar.xz | b0d693a2b69a0bf218135e07abfed0350c3c5ab317b42fe40a16e8324ec6d81c |
| NDK Clang native executable | 19.0.1/r530567e | Linux | x86_64 | ndk-clang/bin/clang-19 | 6156dd4e5e466333197a00b8d20bca72c292186643b749dcaaa3aa9164afb1de |
| NDK LLD native executable | r28c/r530567e | Linux | x86_64 | ndk-clang/bin/lld | 0bb0398c038e4c8b5e01e61061f6d9349961fb495efb4cbf2552e36058acf0be |

| Part | Artifact ID | Artifact Name | Raw File | Raw Size | Raw SHA256 | Artifact Size | Artifact ZIP SHA256 | Created At | Expires At |
|---|---:|---|---|---:|---|---:|---|---|---|
| 00 | 12135105748 | arm64-lab-clang-r28c-95mb-00 | ndk-clang-r28c.part.00 | 95000000 | a3e7ccf417f6bbfef8e50096314c5523783ce0d725d14a9b8a2e4f1b41b9ca01 | 95000158 | 9413b8cb72e65dd57da165b636af9fc50dc550b79fdf7856cfd0f141d5476718 | 2026-10-18T11:10:12Z | 2027-01-16T11:05:31Z |
| 01 | 12135080934 | arm64-lab-clang-r28c-95mb-01 | ndk-clang-r28c.part.01 | 72910784 | 877f9733e726b49fc50d32a01ea8186ed94d7bde67ff4dceb02bb2e9fd7dac20 | 72910942 | d2c7bcdd6d7e08d153ec92653594f3eafe6683da8fe0733e84957e1999da1949 | 2026-10-18T11:10:15Z | 2027-01-16T11:05:31Z |

Restore: check actual existence and expires_at, download each artifact separately with download_workflow_artifact, verify outer ZIP and raw part SHA256, concatenate 00 then 01, verify original size/SHA256, and extract ndk-clang. Every outer ZIP is below 100 MB and 512 MB. MANIFEST.json records the full extracted path/hash list; hashes of symlink entries represent link target bytes.


## Android Emulator 37.2.12 ARM64 TCGraphics repair (2026-10-18)

- Name: Android Emulator (Ranchu/GLES)
- Version: 37.2.12.0 (build 16428233, stable)
- Platform: Linux
- Architecture: x86_64 host, ARM64-v8a guest (cross-ISA TCG)
- Workflow: `.github/workflows/cache-android-emulator-37_2_12-90mb-20261018.yml`
- Run ID: `39122587987` ([Actions run](https://github.com/jepede/gpt-exten/actions/runs/39122587987))
- Source: `https://dl.google.com/android/repository/emulator-linux_x64-16428233.zip`
- Artifact Name: `android-emulator-37_2_12-x64-part-00` through `-03`, metadata `android-emulator-37_2_12-x64-metadata`
- Artifact ID: listed below; metadata Artifact ID `12133754942`
- File: `emulator-37.2.12.part.00` through `-03`, `MANIFEST.json`, `SHA256SUMS.txt`
- Size: each of parts 00-02 = 90,000,000 bytes; part 03 = 79,654,171 bytes
- SHA256: per part listed below; original source SHA256 `b08fc43d8608d2955f607f1b287beb525041e730086bdca3af152accac3af9c1`
- Created At: `2026-10-18T11:16:56Z` (first part)
- Expires At: `2027-01-16T11:16:44Z` (actual GitHub API expiry, not requested retention)
- Storage Mode: SPLIT
- Original File: `emulator-linux_x64-16428233.zip`
- Original Size: 349654171 bytes
- Original SHA256: `b08fc43d8608d2955f607f1b287beb525041e730086bdca3af152accac3af9c1`
- Part Count: 4
- Metadata outer ZIP SHA256: `sha256:26cf288fbb2212a9a9714361efd8f3f2d89b633bfd61219dbc52ae8c1c040147`; expires `2027-01-16T11:16:44Z`

| Part | Artifact ID | Artifact Name | Artifact Size | Outer SHA256 | Expires At |
|---|---:|---|---:|---|---|
| 00 | `12135255704` | `android-emulator-37_2_12-x64-part-00` | 90000162 | `sha256:1fb562e6bd38ad1df6d9443150ccd4931495cf190e1699a26b172c87c223ff77` | `2027-01-16T11:16:44Z` |
| 01 | `12135071739` | `android-emulator-37_2_12-x64-part-01` | 90000162 | `sha256:2a004ef603759d06f51ef47a143ed56731ec1fa0ae2136690cb7ed8be957d860` | `2027-01-16T11:16:44Z` |
| 02 | `12135036812` | `android-emulator-37_2_12-x64-part-02` | 90000162 | `sha256:c0c4f10166fa9981e4495e8a668bb626b33652638ea7127cb94a12ecccaa0602` | `2027-01-16T11:16:44Z` |
| 03 | `12135146417` | `android-emulator-37_2_12-x64-part-03` | 79654333 | `sha256:bb8f904323ddb22c0ad1a79bdb536878bbb25c1d769c9dbcb4f2fa969194f963` | `2027-01-16T11:16:44Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android Emulator source chunk 00 | 37.2.12.0 | Linux | x86_64 | `emulator-37.2.12.part.00` | `c06b59081fb40c1ed3161612f6d63c870afca38f00441b828d6609d8d6bedb80` |
| Android Emulator source chunk 01 | 37.2.12.0 | Linux | x86_64 | `emulator-37.2.12.part.01` | `f1c50cde1af94cd91778fab6a0152bbc612cbd9513df49e89299afb79e8d1345` |
| Android Emulator source chunk 02 | 37.2.12.0 | Linux | x86_64 | `emulator-37.2.12.part.02` | `9cab730bd6d4f4eb7a69f72a7ab739d655e0d1433201c175df5897489f366489` |
| Android Emulator source chunk 03 | 37.2.12.0 | Linux | x86_64 | `emulator-37.2.12.part.03` | `d4d9e2fe5df31da0544f6b6b4df66aeeec5802524a87d6cc0816357678c98960` |

### Restore

Download four part Artifacts plus metadata from GitHub, check archive SHA256, extract in part order, verify raw-part SHA256, concatenate into emulator source ZIP, then verify exact original size and SHA256. ZIP CRC tested locally, extracted to `/opt/arm64-lab/android-sdk/emulator`, executable `emulator -version` verified. Standard emulator launcher blocks ARM64 API36 on x86_64. Direct engine `qemu/linux-x86_64/qemu-system-aarch64-headless` with `ANDROID_I_WANT_MY_TCG=yes`, `-feature -VirtioSndCard`, `-qemu -machine virt` booted official Android 16 init/service-manager on TCG. This is experimental, slow, and does not certify full Android boot or app execution.

## Android Platform-Tools ADB cached subset (2026-10-18)

- Name: Android Platform-Tools ADB cached subset
- Version: 37.0.1
- Platform: Linux
- Architecture: x86_64
- Workflow: `.github/workflows/repack-cached-adb-20261018.yml`
- Run ID: `39123346053`, source Run ID `34697680626` (cache reuse, no download from Google)
- Artifact ID: `12135192496`
- Artifact Name: `android-adb-37_0_1-cached-small`
- File: `platform-tools-37.0.1.tar.gz`
- Size: outer Artifact `8791019` bytes; extracted tarball `8790360` bytes
- SHA256: outer ZIP `sha256:c80d9a38e94fd642a019a5e93acdfd450790163f81145490cc5e425a3ac534d4`, inner tar.gz `3358695e1c060ae59cfd137651a7c0ba4d7685a9cc4465e473e1982ed99dc88d`
- Created At: `2026-10-18T11:28:20Z`
- Expires At: `2027-01-16T11:28:02Z`
- Storage Mode: SINGLE
- Original File: `platform-tools-37.0.1.tar.gz`
- Original Size: 8790360 bytes
- Original SHA256: `3358695e1c060ae59cfd137651a7c0ba4d7685e473e1982ed99dc88d`
- Part Count: 1

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android ADB / Platform-Tools | 37.0.1 | Linux | x86_64 | `platform-tools-37.0.1.tar.gz` | `3358695e1c060ae59cfd137651a7c0ba4d7685a9cc4465e473e1982ed99dc88d` |

### Restore

Download Artifact `12135192496` via GitHub connector, verify outer ZIP SHA256, unpack tar.gz and verify inner SHA256, then extract `platform-tools/` to SDK root. Cached bundle was repacked from still-active prior SDK artifact `10299605918` and its original compressed SHA256 independently checked. Installed ADB was tested with `adb version` and `adb devices`.

## Artifact Record: Lua recovery tools (2026-10-24)

- Artifact Name: `lua-recovery-tools-x86_64-v1`
- Artifact ID: `12550289662`
- Run ID: `40069691962`
- Workflow: `.github/workflows/lua-recovery-tools-20261024.yml`
- File: `lua-recovery-tools-v1.tar.gz` (plus SHA256SUMS.txt inside Artifact ZIP)
- Size: `17307390` bytes (Artifact ZIP)
- SHA256: `d2681339cd0cd6f1194c64e8d7404c8a1d0a468d5b147e58856d1317ca614849` (Artifact ZIP)
- Created At: `2026-10-24T06:19:00Z`
- Expires At: `2027-01-22T06:18:37Z` (actual GitHub expires_at)
- Storage Mode: `SINGLE`
- Original File: `lua-recovery-tools-v1.tar.gz`
- Original Size: `17307005` bytes
- Original SHA256: `9bebb43bee2e903b6837d008585b7470208b0d2b899db1191ac0cc0b44a2e459`
- Part Count: `1`
- Requested retention-days: `400`; actual expiry above governs.
- Verified locally: outer ZIP SHA256, inner TAR.GZ SHA256, and all 24 manifest file hashes.
- Version: `luajit-ubuntu24-stylua2.6.0-ruff0.14.3-v1`
- Platform: `Linux`; Architecture: `x86_64`

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| LuaJIT | 2.1.0+git20231223.c525bcb+dfsg-1ubuntu0.1 | Linux | x86_64 | bin/luajit | 0a700d653c9f38b8bfbc732707815b2833eb65b2c9af5d4f7eb706278f0859ed |
| StyLua | 2.6.0 | Linux | x86_64 | bin/stylua | 58f2f3056700c3a3c34b50da1c1e6316a24dc5713ecef436f01e77364e561270 |
| ruff | 0.14.3 | Linux | x86_64 | bin/ruff | fe1e096f493c1fc66f23914dd4c6ac79c580f5ebff959690efafa9184dfdd186 |

Restore: check Artifact existence and actual expires_at, download Artifact 12550289662, verify ZIP and inner archive SHA256, extract the TAR.GZ and validate MANIFEST.json. Set LD_LIBRARY_PATH to tools/lib and LUA_PATH to tools/share/?.lua when running the bundled LuaJIT. The Artifact is below 100 MB and the 512 MB single-download limit.


## Artifact Record: clang-format 19.1.7 Linux x86_64 (2026-10-24)

- Artifact Name: `clang-format-19_1_7-linux-x86_64`
- Artifact ID: `12553130239`
- Run ID: `40074754345`
- Workflow: `.github/workflows/cache-clang-format-20261024.yml`
- File: `clang-format-19.1.7-linux-x86_64.tar.gz`
- Size: `3454899` bytes (Artifact ZIP)
- SHA256: `475b18624be86b3ad47d30d4b62e78753cdee26b401595a730b6b99375abdefb` (Artifact ZIP)
- Created At: `2026-10-24T07:35:47Z`
- Expires At: `2027-01-22T07:35:41Z` (GitHub actual expiry)
- Storage Mode: `SINGLE`
- Original File: `clang-format-19.1.7-linux-x86_64.tar.gz`
- Original Size: `1727754` bytes
- Original SHA256: `0f0fcf5c623dd67fd0fbec294cd4b59321b0d473e54d055027778f07f83282d9`
- Part Count: `1`
- Requested retention-days: `400`; actual expiry above governs.
- Locally verified: outer ZIP SHA256/CRC, inner TAR.GZ SHA256, formatter version, executed to format C++17 sources.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| clang-format | 19.1.7 | Linux | x86_64 | tools/bin/clang-format | 70966c7d32d605aaccd043dd59bd3ee2173531043918a9714b78ebf8eb8e4028 |

Restore: verify Artifact 12553130239 still exists and is unexpired, download with download_workflow_artifact, check ZIP and inner TAR SHA256, extract tools/, and verify tools/bin/clang-format --version. Original pinned PyPI wheel is also included for provenance. Archive is below 100 MB.


## Artifact Record: ARM64 system lab 95 MB cache reuse (2026-10-25)

- Name: ARM64 system lab
- Version: debian13-v1-qemu10.0.13-linux6.12.111-95MB
- Platform: Linux / Debian 13
- Architecture: x86_64 host + AArch64 guest
- Workflow: `.github/workflows/reuse-arm64-system-lab-95mb-20261025.yml`
- Run ID: `40152956031`
- Source: verified, unexpired Artifact `11032351529`, Run `36566866696`; no upstream re-download
- Source Artifact ZIP SHA256: `64fdcf5d1843bedfe0012cb19667f4b2865f81b835033d6f296a01e3dce7599a`
- Artifact Name: `arm64-system-lab-reuse-95mb-00`, `arm64-system-lab-reuse-95mb-01`
- Artifact ID: `12582993616`, `12582729069`
- File: `arm64-system.part.00`, `arm64-system.part.01`
- Size: raw parts `95000000` and `27163200` bytes; outer ZIP sizes `95000154` and `27163354` bytes
- SHA256: per-part hashes below
- Created At: `2026-10-25T02:03:01Z` through `2026-10-25T02:03:04Z`
- Expires At: `2027-01-23T02:02:53Z` (actual GitHub expires_at, expired=false)
- Storage Mode: SPLIT
- Original File: `arm64-system-lab-debian13-v1.tar`
- Original Size: `122163200` bytes
- Original SHA256: `1819458934fb118d7b11bf9564aa8fb4c6882a932d6fada0dc76ac58dcf44ca1`
- Part Count: 2 (+ 1 manifest Artifact)
- Requested retention-days: 400; actual expiry above governs
- Metadata Artifact Name: `arm64-system-lab-reuse-95mb-manifest`
- Metadata Artifact ID: `12582978637`
- Metadata File: `MANIFEST.json`
- Metadata ZIP Size: `494` bytes
- Metadata ZIP SHA256: `48f77e90db0ca0d8bba7bc0493b987db8d271f6535f3629fa5f4f625f005cdc2`
- Verified locally: all three outer ZIP hashes, both raw part sizes/SHA256, reconstructed TAR size/SHA256, and every packaged DEB against meta/SHA256SUMS.txt.

| Part | Artifact ID | Artifact Name | Raw File | Raw Size | Raw SHA256 | ZIP Size | ZIP SHA256 | Created At | Expires At |
|---|---:|---|---|---:|---|---:|---|---|---|
| 00 | 12582993616 | arm64-system-lab-reuse-95mb-00 | arm64-system.part.00 | 95000000 | 415fa9a67382e5bcf029496d81d19e688d9e6a52423b0c003ce6c325f484383c | 95000154 | 950b75e67aacfce9f27e6d79f4a1a61f4c65002a0b3e426b2f4d0bf9d29fbe2e | 2026-10-25T02:03:01Z | 2027-01-23T02:02:53Z |
| 01 | 12582729069 | arm64-system-lab-reuse-95mb-01 | arm64-system.part.01 | 27163200 | 57d1039dd4c499c41348217464809e406ad9e9ee8dffb9d3a63717d84f306377 | 27163354 | 4cedb32efe7021d949e55dcdc6ea4743f4efec5131137d7d52cd26fc78b46cf8 | 2026-10-25T02:03:03Z | 2027-01-23T02:02:53Z |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| e2fsprogs | 1.47.2-3+b12 | Linux / Debian 13 | amd64 | host/e2fsprogs_1.47.2-3+b12_amd64.deb | e9e638eb3e22b5f14d01ce0b28aa512a5a22fcc0e70d1c733444579b67ea236b |
| qemu-system-arm | 1:10.0.13+ds-0+deb13u1 | Linux / Debian 13 | amd64 | host/qemu-system-arm_1%3a10.0.13+ds-0+deb13u1_amd64.deb | babb8ab3c9f5f045184bd8c20604237d28c1b5e6a578d7f400566b9f257b59e7 |
| qemu-system-common | 1:10.0.13+ds-0+deb13u1 | Linux / Debian 13 | amd64 | host/qemu-system-common_1%3a10.0.13+ds-0+deb13u1_amd64.deb | 3a99dc23c42c66bb7e96dc1f2ba12b1797d154a472fbdb1cfcd822d9fb69e85b |
| qemu-system-data | 1:10.0.13+ds-0+deb13u1 | Linux / Debian 13 | all | host/qemu-system-data_1%3a10.0.13+ds-0+deb13u1_all.deb | a0e03c526cc09d4c2ab20aa19a8c12e916cdc49a170acb16a6563c28f70eafd3 |
| busybox-static | 1:1.37.0-6+b9 | Linux / Debian 13 | arm64 | guest/busybox-static_1%3a1.37.0-6+b9_arm64.deb | c833be48abfa16bc19c4966ec93e289ff1ce5d2f1476cad3a57bd105378cd15c |
| gdbserver | 16.3-1 | Linux / Debian 13 | arm64 | guest/gdbserver_16.3-1_arm64.deb | b749a29afca991a43f82b04b42f8dedc2ad3182a020cd776a327568a3660e1bb |
| linux-image-6.12.111+deb13-arm64 | 6.12.111-1 | Linux / Debian 13 | arm64 | guest/linux-image-6.12.111+deb13-arm64_6.12.111-1_arm64.deb | 981370389cb9f6241b41f66ea5c8a0e7bdd28b9e959cec4d3bac97b1eb1248bf |
| strace | 6.13+ds-1 | Linux / Debian 13 | arm64 | guest/strace_6.13+ds-1_arm64.deb | d793af70a104eb0bd5be466c3043b512f549e7cb27971320a7c9b8f4c6165e55 |

Restore: verify current existence and expires_at, download each Artifact separately with download_workflow_artifact, verify outer ZIP and raw-part hashes, concatenate part 00 then 01, verify the original TAR, and extract the DEBs. No individual Artifact exceeds 100 MB or the 512 MB tool limit. This is the same verified source bundle as the older SINGLE cache, repacked for safer transfers.


## Artifact Record: OSS NDK r28c AArch64 cJSON / zlib / xxHash (2026-10-25)

- Name: OSS Android ARM64 NDK r28c cJSON+zlib+xxHash
- Version: cJSON 1.7.19 + zlib 1.3.1 + xxHash 0.8.3
- Platform: Android API35 (Bionic) / Linux x86_64 Actions host
- Architecture: arm64-v8a
- Workflow: `.github/workflows/arm64-ndk-oss-github-actions-20261025.yml`
- Run ID: `40162461240`
- Run Conclusion: success
- Build NDK: r28c, Clang 19.0.1; reused valid verified NDK cache run `39019800471` (no new upstream NDK download)
- Artifact Name: `oss-ndk-r28c-arm64-api35-20261025`
- Artifact ID: `12587265634`
- File: `oss-ndk-r28c-arm64-api35-20261025-actions.zip`
- Size: `206346` bytes
- SHA256: `7362bb7209be4ee272d17a00cb4488b8121af3676ce837310fb7cfceab997a48` (actual downloaded Artifact ZIP digest)
- Created At: 2026-10-25T04:35:49Z
- Expires At: 2027-01-23T04:35:49Z (actual GitHub result, expired=false)
- Storage Mode: SINGLE
- Original File: `release/` (19 files; GitHub Actions artifact payload)
- Original Size: `612727` bytes (uncompressed entries)
- Original SHA256: `3c727b2567050a1fac5a3bf352c2c453c9872ca5dde9d9b6b6dfa40c8843be0d` (SHA256 of payload's `SHA256SUMS.txt` manifest; original is a directory, so this is **not** an overall directory hash)
- Part Count: 1
- Source revisions: cJSON `c859b25da02955fef659d658b8f324b5cde87be3`, zlib `51b7f2abdade71cd9bb0e7a373ef2610ec6f9daf`, xxHash `e626a72bc2321cd320e953a0ccf1584cad60f363`
- Verified in local QEMU System 10.0.13 TCG + ARM64 kernel 6.12.111 + Android 15 Bionic linker64: `smoke_link` real JSON parse, compression/decompression, XXH64/XXH3 checks; `smoke_dlopen` loads and executes exported functions from all three SO; both Guest target exit codes = 0, QEMU host RC = 0; `-nic none`.
- Upstream sources are obtained by Actions from their public repositories at the immutable release tags. Build task first failed on missing `unistd.h` declaration for zlib, then rebuilt successfully with `-include unistd.h`; no upstream source modification.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cJSON | 1.7.19 | Android API35 | arm64-v8a | `lib/liboss_cjson.so` | `bd6adf9af21f3b717cbf9fd0548595b7525fe63c17734d5b85692d7f5b0ed75d` |
| zlib | 1.3.1 | Android API35 | arm64-v8a | `lib/liboss_zlib.so` | `779583a3584cf49fda8729b8526b8c8ab9f59a084ab9c610350d4c06060b4bf1` |
| xxHash | 0.8.3 | Android API35 | arm64-v8a | `lib/liboss_xxhash.so` | `c6233adf8c8abdcfc7ffb0b1168e6a5f9206200491bd2202358da63ad65341dc` |
| Linked ELF test | v1 | Android API35 | arm64-v8a | `bin/smoke_link` | `3833d58e367d3422f58dc8578f54ce4970b320ed6ecec17c8bc6ec09e8c4becb` |
| dlopen/dlsym ELF test | v1 | Android API35 | arm64-v8a | `bin/smoke_dlopen` | `5c2f751e3b55c96b5dc4523d56f67afc1031b5292778e6912ecc756a5da099a9` |



## Artifact Record: OSS ARM64 NDK build pinned upstream source snapshot (2026-10-25)

- Artifact Name: `oss-ndk-r28c-upstream-sources-20261025`
- Artifact ID: `12586738612`
- Run ID: `40162823267`
- Workflow: `.github/workflows/arm64-ndk-oss-full-source-20261025.yml`
- Name: OSS NDK r28c pinned source snapshot
- Version: cJSON 1.7.19 + zlib 1.3.1 + xxHash 0.8.3
- Platform: Portable C sources / GitHub Actions Linux
- Architecture: Any (used to build Android arm64-v8a)
- File: `oss-ndk-r28c-upstream-sources-complete-20261025.zip`
- Size: `3330692` bytes
- SHA256: `ed5edfd5dd622e0069db2b254591071e5474c3557b79911c4dfb147ba3d0996e` (GitHub artifact archive)
- Created At: `2026-10-25T04:41:50Z`
- Expires At: `2027-01-23T04:41:50Z` (actual GitHub result; expired=false)
- Storage Mode: SINGLE
- Original File: `release/upstream/` directory with `UPSTREAM_COMMITS.txt` + `SOURCES_SHA256SUMS.txt`
- Original Size: `11184297` bytes (uncompressed ZIP contents)
- Original SHA256: `a22401a39d6d89b56a760f678f5ac611712dc70bbf4c61264b4cd621927877de` (SHA256 of source manifest `SOURCES_SHA256SUMS.txt`, not a directory aggregate hash)
- Part Count: 1
- Source file count: 573 upstream files + two metadata files.
- Verification: downloaded GitHub artifact ZIP SHA256 matched, ZIP CRC passed, all 574 manifest entries passed `sha256sum -c`. The first source run `40162740958` omitted 30 hidden files because `actions/upload-artifact@v4` defaults; corrected with `include-hidden-files: true` in run `40162823267`. Use the corrected artifact.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| cJSON source snapshot | 1.7.19 | Portable source | Any | `upstream/cJSON/` | `a22401a39d6d89b56a760f678f5ac611712dc70bbf4c61264b4cd621927877de` (combined manifest hash, not individual directory hash) |
| zlib source snapshot | 1.3.1 | Portable source | Any | `upstream/zlib/` | `a22401a39d6d89b56a760f678f5ac611712dc70bbf4c61264b4cd621927877de` (combined manifest hash) |
| xxHash source snapshot | 0.8.3 | Portable source | Any | `upstream/xxHash/` | `a22401a39d6d89b56a760f678f5ac611712dc70bbf4c61264b4cd621927877de` (combined manifest hash) |


## Honor of Kings CN Unity IL2CPP coordinate kit v12.1.1.1 (2026-10-26)

- Original APK: Tencent MyApp remote ZIP, version 12.1.1.1, package `com.tencent.tmgp.sgame`, claimed source 1,748,020,376 bytes.
- Source checksum caveat: ZIP member CRC32 and extracted SO SHA256 verified; entire APK MD5/SHA256 **not** verified.
- Workflow: `.github/workflows/hok-coordinate-engine.yml`, GitHub Run ID `40311637215`.
- All per-member ZIPs individually below 100MB; `Storage Mode: SINGLE` for every Artifact.
- Requested retention: 400 days. Actual GitHub expires_at governs: `2027-01-24T10:59:21Z`.
- Part Count: 1 for each individually packaged file; each original binary is inside its own ZIP.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| HoK IL2CPP native | 12.1.1.1 | Android | arm64-v8a | `lib/arm64-v8a/libil2cpp.so` | `6e00c3ac8ac129d7b6dd5bdd5c8c72777d70a91a317d193bf5f422505d9bafd5` |
| HoK GameCore native | 12.1.1.1 | Android | arm64-v8a | `lib/arm64-v8a/libGameCore.so` | `dc034883ea2fc5c6be42d2e3b068652a7e1829f73450bb732fceebbd8f75d4c8` |
| HoK Unity native | 12.1.1.1 | Android | arm64-v8a | `lib/arm64-v8a/libunity.so` | `6f862b245e048e8062b71c747d817bbb942276039bf6991adea60046b19b68a8` |
| HoK global-metadata | 12.1.1.1 | Android / Unity IL2CPP Metadata | arm64-v8a | `assets/bin/Data/Managed/Metadata/global-metadata.dat` | `5e66b7a0597679b6ef0383755eee4adb60a71f15a87a6fab91582eaa7f85a3a7` |

### Artifacts

| Artifact Name | Artifact ID | Run ID | File | Artifact Size | Artifact Digest | Created At | Expires At | Storage Mode | Original File | Original Size | Original SHA256 | Part Count |
|---|---:|---:|---|---:|---|---|---|---|---|---:|---|---:|
| `hok-coordinate-v12.1.1.1-il2cpp-arm64` | `12644338989` | `40311637215` | `hok-12.1.1.1-il2cpp.zip` | 77648291 | `sha256:7fb40761b492dd94d98687b42aa415b0a230dad9cc2d8bebb10dec854a0904fa` | `2026-10-26T11:00:17Z` | `2027-01-24T10:59:21Z` | SINGLE | `lib/arm64-v8a/libil2cpp.so` | 227661664 | `6e00c3ac8ac129d7b6dd5bdd5c8c72777d70a91a317d193bf5f422505d9bafd5` | 1 |
| `hok-coordinate-v12.1.1.1-gamecore-arm64` | `12644064463` | `40311637215` | `hok-12.1.1.1-gamecore.zip` | 21200618 | `sha256:867d29d1b57fb7b2fb2d670a1670dd89adc11a5a69592aee45779ec81590f708` | `2026-10-26T11:00:19Z` | `2027-01-24T10:59:21Z` | SINGLE | `lib/arm64-v8a/libGameCore.so` | 86426392 | `dc034883ea2fc5c6be42d2e3b068652a7e1829f73450bb732fceebbd8f75d4c8` | 1 |
| `hok-coordinate-v12.1.1.1-unity-arm64` | `12644788311` | `40311637215` | `hok-12.1.1.1-unity.zip` | 13956892 | `sha256:e3005dff66484e8f3aa591e19730345b94bae1e302f4050ff91a07a3c41fb3e5` | `2026-10-26T11:00:21Z` | `2027-01-24T10:59:21Z` | SINGLE | `lib/arm64-v8a/libunity.so` | 30220440 | `6f862b245e048e8062b71c747d817bbb942276039bf6991adea60046b19b68a8` | 1 |
| `hok-coordinate-v12.1.1.1-global-metadata` | `12644384544` | `40311637215` | `hok-12.1.1.1-metadata.zip` | 17343114 | `sha256:7d820c83f0715afe5e5a18b102c6f876b6ab86ea00cf6aa79301e7a081724b1a` | `2026-10-26T11:00:23Z` | `2027-01-24T10:59:21Z` | SINGLE | `assets/bin/Data/Managed/Metadata/global-metadata.dat` | 60322264 | `5e66b7a0597679b6ef0383755eee4adb60a71f15a87a6fab91582eaa7f85a3a7` | 1 |

### Restore

Use the four GitHub artifact IDs above; download each individually with `download_workflow_artifact`. Check its outer ZIP against `Artifact Digest`, extract its inner `hok-12.1.1.1-*.zip`, check against `portable_archive_sha256` in `reports/hok_20261026/portable_archive_manifest.json` of branch `work/hok-coordinate-study-20261026`, extract ELF/metadata, verify original SHA256 and ZIP CRC32. These are individual binary files; no 1.75GB whole APK is included.

## Artifact Record — Prettier 3.6.2 (2026-10-28)

- Artifact Name: `prettier-3_6_2-node-any`
- Artifact ID: `12784231033`
- Run ID: `40613352471`
- Workflow: `.github/workflows/cache-prettier-3-6-2-20261028.yml`
- Run URL: https://github.com/jepede/gpt-exten/actions/runs/40613352471
- File: `prettier-3.6.2-node-any.zip`
- Size: `2151341` bytes
- SHA256: `0e2f3bb06ff000765d8d234408eeb50d2695ad974d781dc1ce259f739cec4eb1`
- Created At: `2026-10-28T01:10:04Z`
- Expires At: `2027-01-26T01:09:52Z`
- Storage Mode: `SINGLE`
- Original File: `prettier-3.6.2.tgz`
- Original Size: `2152632` bytes
- Original SHA256: `bc81ab83674f175a8601b7d013786f48ec2507dd4a5fcf3415831ff13a875bdf`
- Part Count: `1`
- Verification: Official npm tarball SHA-512 integrity verified in Actions; artifact ZIP and package SHA-256 verified after download. CLI entry: `package/bin/prettier.cjs`. Requested retention 400 days; actual expiry above is authoritative.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Prettier | 3.6.2 | any (Node.js) | any | `prettier-3.6.2.tgz` | `bc81ab83674f175a8601b7d013786f48ec2507dd4a5fcf3415831ff13a875bdf` |

## ARM64 offline reverse analysis wheels (Python 3.13 x86_64, 2026-11-02)

- Artifact Name: `python313-arm64-analysis-unicorn-capstone-pyelftools-20261102`
- Artifact ID: `13128646263`
- Run ID: `41417939591`
- Workflow: `.github/workflows/cache-re-arm64-wheels-20261102.yml`
- Platform: Linux manylinux2014; Architecture: x86_64 host / AArch64 emulation
- File: `re-arm64-python313-wheels-artifact.zip`
- Size: `18108191` bytes
- SHA256: `7e67a7660e0789c61fe12de74c306cdb16436d1d60ed3882ba666c41886736ab`
- Created At: `2026-11-02T09:06:23Z`
- Expires At: `2027-01-31T09:06:13Z` (actual API)
- Storage Mode: SINGLE
- Original File: `wheels/*.whl` (three separate wheels in one artifact)
- Original Size: `18107016` bytes (sum of wheel sizes)
- Original SHA256: N/A (no concatenated original file; per-wheel SHA256 below)
- Part Count: 1
- Source: PyPI binary wheels downloaded by GitHub Actions; validated locally using `WHEELS.sha256` and ZIP SHA256.

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| unicorn | 2.1.4 | Linux CPython abi3 manylinux2014 | x86_64 / ARM64 emulation | `unicorn-2.1.4-cp37-abi3-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` | `9d6e6dea140560de4ebd8446661f7ef84a357d428c14a3ef09dacd306ec8c239` |
| capstone | 5.0.6 | Linux manylinux2014 | x86_64 / ARM64 decoding | `capstone-5.0.6-py3-none-manylinux_2_17_x86_64.manylinux2014_x86_64.whl` | `0358855773100bb91ae6681fabce7299df83156945ba943f6211061a592c54a6` |
| pyelftools | 0.32 | Any Python 3.13 | Portable | `pyelftools-0.32-py3-none-any.whl` | `013df952a006db5e138b1edf6d8a68ecc50630adbd0d83a2d41e7f846163d738` |

### Restore

Call `download_workflow_artifact` for artifact `13128646263` from `jepede/gpt-exten`. Verify outer ZIP SHA256 and each inner wheel using `WHEELS.sha256`. Install using `python -m pip install --no-index --find-links wheels unicorn==2.1.4 capstone==5.0.6 pyelftools==0.32`. Reuse while artifact remains available.

## Cpp2IL tools for Linux (2026-11-15)

### Artifact Record

- Artifact Name: `cpp2il-2022.1.0-pre21-linux-x64-arm64`
- Artifact ID: `14160930720`
- Run ID: `43711759007`
- Workflow: `.github/workflows/cache-cpp2il-20261115.yml`
- File: `cpp2il-2022.1.0-pre21-linux-x64-arm64.zip` (GitHub artifact archive)
- Size: 19984692 bytes
- SHA256: `3e0d55274ac4ead071f86133f658288272be595ae56a909ac1bf0d85f84e7315`
- Created At: `2026-11-15T12:01:54Z`
- Expires At: `2027-02-13T12:01:48Z`
- Storage Mode: SINGLE
- Original File: `cpp2il-linux.tar.gz`
- Original Size: 19984540 bytes
- Original SHA256: `69d1b576872029e962e60a08b812af55bd06c2b5816aa944fad713ae0154e67f`
- Part Count: 1
- Source: https://github.com/SamboyCoding/Cpp2IL/releases/tag/2022.1.0-pre-release.21

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Cpp2IL | 2022.1.0-pre-release.21 | Linux / glibc | x86_64 | `cpp2il/x86_64/Cpp2IL` | `526998e593c52c029c5a6215c5c6c9f9d963706bfc409fc9ff80a95c4c500349` |
| Cpp2IL | 2022.1.0-pre-release.21 | Linux / glibc | aarch64 | `cpp2il/aarch64/Cpp2IL` | `2d8e76b11f52fd85440ec60abf87d5c3455ea54f5104e0af51da15ba4440871b` |
| Cpp2IL.Plugin.StrippedCodeRegSupport | 2022.1.0-pre-release.21 | Cpp2IL | AnyCPU | `cpp2il/Plugins/Cpp2IL.Plugin.StrippedCodeRegSupport.dll` | `2cc4f8c66541f18b4daed5410149ee7859c3190454d30bda5ccd0895d2989ee6` |

Verified on Linux x86_64 with the matching Cpp2IL upstream Unity 2022.3.35f1 Windows fixture. 12409 method pointers were mapped and 36 DLLs were produced with the `dll_empty` output mode.


## IL2CPP managed Linux tools and runtime (2026-11-15)

- Artifact Name: `il2cpp-managed-linux-x64-arm64-20261115`
- Artifact ID: `14160494403`
- Run ID: `43712010762`
- Workflow: `.github/workflows/cache-il2cpp-managed-20261115.yml`
- File: `il2cpp-managed.zip`
- Size: `76769442` bytes
- SHA256: `f49cf4e9ea75bc706407c05d8eb87ec427a52a344ccbdd03f93b67c046f822cb`
- Created At: `2026-11-15T12:04:59Z`
- Expires At: `2027-02-13T12:04:50Z` (actual GitHub API)
- Storage Mode: SINGLE
- Original File: `il2cpp-managed-tools.tar`
- Original Size: `76769280` bytes
- Original SHA256: `1b32d53b1a364c5080ba1563235dc1846bb1371a18da61ffa220f61eab352516`
- Part Count: 1

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Il2CppDumper | 6.7.46 | .NET | Any | Il2CppDumper-net7-v6.7.46.zip | c7f365347ce6bd816cdf774830e44ac46aea59c391c94f388605667394d6aba2 |
| .NET Runtime | 10.0.15 | Linux glibc | x86_64 | dotnet-runtime-10.0.15-linux-x64.tar.gz | 6fd6f9029008e0985271f3bd285de9efe249e38438cd2ea431e3f8a5b2420815 |
| .NET Runtime | 10.0.15 | Linux glibc | AArch64 | dotnet-runtime-10.0.15-linux-arm64.tar.gz | 1e963b7c51de5fd51fbd8b7059a8e5b7c19351f46fc5cea8723adf2e458cf4b1 |
| ILSpy CLI portable | 11.2.0.10050 | .NET 10 | Any | ilspycmd.any.11.2.0.10050.nupkg | d4015f1c63aa2211c1c692321ecc28f3c241ae586d441f50c5ac50383ad00388 |
| Keystone Engine | 0.9.2 | Linux glibc | x86_64 | keystone_engine-0.9.2-py2.py3-none-manylinux1_x86_64.whl | 5a5316a34323620b1bba31dcfe9e4b4ca6f0c030e82fc7a151da7c8fbe81a379 |
| ILSpy license | 11.2 | Any | Any | ILSpy-LICENSE.txt | 5527fe802347740da8ec2b510cffa4d22939c7f0773ae342a85a2e2b64e4a34b |

## Il2CppDumper pinned source (reused 2026-11-15)

- Artifact Name: `il2cppdumper-source-v6.7.46`
- Artifact ID: `11822369575`
- Run ID: `38414524682`
- Workflow: `.github/workflows/fetch-il2cppdumper-v6.7.46.yml`
- File: `il2cppdumper-source.zip`
- Size: 569288 bytes
- SHA256: `aa8736ed7ff7d65a3497d4c377df7f7fadaa9de9e691e0902a331dfdbda49592`
- Created At: `2026-10-13T14:34:35Z`
- Expires At: `2027-01-11T14:34:29Z`
- Storage Mode: SINGLE
- Original File: `Il2CppDumper-v6.7.46.tar.gz` (also expanded in artifact)
- Original Size: 76249 bytes
- Original SHA256: `a23ba541d2b085c5c1ca94c9c72cf217b88c8600589c4554285778ae4f4df2a8`
- Part Count: 1

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Il2CppDumper source | v6.7.46 (8a521b9c180cf13499253f0818cbc729dca767cb) | Any | Any | Il2CppDumper-v6.7.46.tar.gz | a23ba541d2b085c5c1ca94c9c72cf217b88c8600589c4554285778ae4f4df2a8 |

## Native AArch64 Python RE wheels (2026-11-15)

### Artifact Record

- Artifact Name: `python-re-linux-aarch64-capstone-unicorn-keystone-20261115`
- Artifact ID: `14161221260`
- Run ID: `43712201463`
- Workflow: `.github/workflows/cache-python-retools-linux-aarch64.yml`
- File: `python-re-linux-aarch64-capstone-unicorn-keystone-20261115.zip` (GitHub artifact archive)
- Size: 20822035 bytes
- SHA256: `fbd2b266ccc560b3c18ce2a4efe08c7ee82a07a7a82833e747592d1d0eb3e3f5`
- Created At: `2026-11-15T12:07:58Z`
- Expires At: `2027-02-13T12:07:03Z`
- Storage Mode: SINGLE
- Original File: `python-re-aarch64.tar.gz`
- Original Size: 20821873 bytes
- Original SHA256: `e3c04d03d5e01a58cbd5153e82285eadf0da64de865bd24c88e24619a6764cc2`
- Part Count: 1

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Capstone | 5.0.6 | Linux / manylinux2014 | AArch64 | `wheels/capstone-5.0.6-py3-none-manylinux_2_17_aarch64.manylinux2014_aarch64.whl` | `fa7892f0c89455078c18f07d2d309fb07baa53061b8f9a63db1ea00d41a46726` |
| Unicorn | 2.1.4 | Linux CPython abi3 / manylinux2014 | AArch64 | `wheels/unicorn-2.1.4-cp37-abi3-manylinux_2_17_aarch64.manylinux2014_aarch64.whl` | `bd1fb0c9af5f57e356d8a96928b4fe045b2e18f308ef23b481d5f970008aa722` |
| Keystone Engine | 0.9.2 | Linux / Ubuntu 24.04 native build | AArch64 | `wheels/keystone_engine-0.9.2-py2.py3-none-linux_aarch64.whl` | `bb0eed43da2644c7d19e4c4ff934cc5eb0e1431f952d2e3fbf1b106b2b61b3a5` |
| Keystone Engine sdist | 0.9.2 | PyPI source | Any | `source/keystone-engine-0.9.2.tar.gz` | `2f7af62dab0ce6c2732dbb4f31cfa2184a8a149e280b96b92ebc0db84c6e50f5` |

On a native AArch64 runner, Keystone assembled two instructions, Capstone decoded them and Unicorn executed them to produce x0=42. Reuse the pure-Python pyelftools 0.32 wheel in existing artifact 13128646263.

## Artifact Record: Linux AArch64 radare2 and native r2ghidra (2026-11-15)

- Name: radare2 + native r2ghidra + Sleigh
- Version: 6.2.2
- Platform: Linux / glibc (native Ubuntu 24.04 ARM64 runner)
- Architecture: AArch64 host, multiarchitecture analysis targets
- Artifact Name: `linux-arm64-radare2-r2ghidra-6.2.2`
- Artifact ID: `14161251322`
- Run ID: `43712258073` (success)
- Workflow: `.github/workflows/elf-so-r2ghidra-arm64-20261115.yml` on branch `build/elf-so-r2ghidra-arm64-20261115`, commit `aa924fd53a56d63e6f1360d71615c0954db0a29a`
- File: `linux-arm64-radare2-r2ghidra-6.2.2.zip` (Actions ZIP)
- Size: 19920966 bytes
- SHA256: `a9ebc71914ebd885a5c764db12786c4db5335e88e8b44af395d96d5afda256a0`
- Created At: `2026-11-15T12:09:07Z`
- Expires At: `2027-02-13T12:07:42Z` (actual GitHub expires_at, expired=false)
- Storage Mode: SINGLE
- Original File: `native-arm64-r2ghidra-6.2.2.tar.xz`
- Original Size: 19847728 bytes
- Original SHA256: `7e8f4eadbd684caf75305ba785ce332f0bcd315566234163a4fec998db7a0ca6`
- Part Count: 1
- Upstream runtime/dev/source SHA256s in `SOURCES.sha256`. Sources were radareorg/radare2 ARM64 debs and the official radareorg/r2ghidra release source tarball. The previously cached platform-independent Sleigh data, Artifact ID 12024094996, was reused and byte-verified.
- Runner validation covered native execution and full Ghidra C pseudocode (linked-list counter). Evidence includes compiled shared object, source, pseudocode, loaded dependencies, version, and all file hashes. Runtime requires glibc 2.38 and libstdc++ with GLIBCXX_3.4.32.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Runtime bundle | 6.2.2 | Linux / glibc | AArch64 | `native-arm64-r2ghidra-6.2.2.tar.xz` | `7e8f4eadbd684caf75305ba785ce332f0bcd315566234163a4fec998db7a0ca6` |
| radare2 CLI | 6.2.2 | Linux / glibc | AArch64 | `usr/bin/radare2` inside runtime bundle | `d8cb9d27035bf6bf6238b6d2d28690dffcf9fb0aa23d4c3900029fed3db27e6c` |
| Native r2ghidra plugin | 6.2.2 | Linux / glibc | AArch64 | `usr/lib/radare2/6.2.2/core_ghidra.so` inside runtime bundle | `7b5ce33d60306deba1c0fed793ab55cfae7dfdec0c84a76c277f94758e114966` |

Restore by calling `download_workflow_artifact` with ID 14161251322, verifying the ZIP SHA256, checking its `SHA256SUMS` file and extracting the runtime tarball. Use `bin/r2` inside the chosen installation prefix.


## Artifact Record: APK DEX analysis tools Linux x86_64 Python 3.12 / Android ARM64 (2026-11-18)

- Artifact Name: `apk360-tools-20261118-part-00`, `apk360-tools-20261118-part-01`; metadata `apk360-tools-20261118-metadata`
- Artifact IDs: `14410417894`, `14410417900`; metadata `14411435276`
- Run ID: `44267070294`
- Workflow: `.github/workflows/cache-apk360-tools-20261118.yml`
- File: `apk360-tools-linux-x86_64-python312-v1.tar.gz`
- Original File: `apk360-tools-linux-x86_64-python312-v1.tar.gz`
- Original Size: `170608847` bytes
- Original SHA256: `9984d4711ebd0aae64df9572907005e907b85ecf707e63a605adbea283a7d2e4`
- Size: Artifact ZIP sizes `94372008` + `76237175` bytes, metadata `325` bytes
- SHA256: see per-artifact ZIP and raw-part digests below
- Created At: `2026-11-18T08:27:47Z` through `2026-11-18T08:27:50Z`
- Expires At: `2027-02-16T08:27:01Z` (actual GitHub value)
- Storage Mode: `SPLIT`
- Part Count: `2` (90 MiB first part, each separate Artifact below 100 MB)
- Requested retention-days: `400`; actual expiry above governs
- Local verification: Artifact ZIP SHA256/CRC, raw-part SHA256, reconstructed original size/SHA256, Android build tools and Python imports checked

| Part | Artifact ID | Artifact Name | File | Raw Size | Raw SHA256 | Artifact ZIP SHA256 |
|---:|---:|---|---|---:|---|---|
| 1/2 | 14410417894 | apk360-tools-20261118-part-00 | apk360-tools.tar.gz.part.00 | 94371840 | ed556376ae0c9b6e5d4c5ce3cb2f3f3496ba0ad0d408f09a5ec118445977c4dd | d477368fce917b4820d85f16f219ff270ea9beaca212041b0d04ddbe2eafae3d |
| 2/2 | 14410417900 | apk360-tools-20261118-part-01 | apk360-tools.tar.gz.part.01 | 76237007 | 0efe22a4c10ece3f333c912bbd3a9c2f4c7b38d4db7beb156881dd974cd44a60 | 07096a6b1048db475bf3c529e0eb98b3196fe4b420ea635757c626988d6e4eff |
| metadata | 14411435276 | apk360-tools-20261118-metadata | SHA256SUMS | see ZIP | see original hashes | e05988b8bb705f3d29b64c2e338ecd06874100a0aee7519ede07af492a59eab5 |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Apktool | 2.12.1 | Java / Linux | Any JVM | bin/apktool_2.12.1.jar | 66cf4524a4a45a7f56567d08b2c9b6ec237bcdd78cee69fd4a59c8a0243aeafa |
| Frida server | 16.5.9 | Android | arm64-v8a | bin/frida-server-16.5.9-android-arm64.xz | ed557802fedeef4155f25fea61f55041e629811c9cb6571a161ed9629162caed |
| Frida Python client | 16.5.9 | Linux / Python 3.12 | x86_64 | python/frida | 9cf85c839055e94e6130f5ec5f1e00281e5a5dc04388f85f9b868425614b3272 |
| Androguard | 4.1.3 | Linux / Python 3.12 | x86_64 environment | python/androguard | 6de63f77c5ad3feb76cf8c3fd8c0e576671886871373d98d7670a7b24d163c03 |
| zstandard | 0.23.0 | Linux / Python 3.12 | x86_64 | python/zstandard | 0fde12666e62df479effb79bfabd77f8ebd3c554c687e5052270ab2e36c54184 |

Directory hashes use SHA256 of sorted manifest lines `FILE_SHA256  RELATIVE_PATH\n` for files inside that directory. The bundle also includes all pinned-tool Python dependencies and a complete MANIFEST.json. Restore both part Artifacts in order and verify the reconstructed TAR.GZ SHA256 before extraction. Do not re-download these upstream tools while these Artifacts remain valid.


## Artifact Record: APK360 read-only DEX acquisition helper v1

- Name: APK360 read-only DEX acquisition helper v1
- Version: 20261118-v1
- Platform: Android API23+ / Linux AArch64 target
- Architecture: arm64-v8a / AArch64
- Artifact Name: `apk360-memdex64-v1`
- Artifact ID: `14411034472`
- Run ID: `44270379866`
- Workflow: `.github/workflows/build-apk360-memdex-20261118.yml`
- File: `apk360-memdex64-v1.zip` (GitHub Artifact archive)
- Size: 6367 bytes
- SHA256: `2fb6d5c37d812a25118f297d14a12eafa9abb2070ccde0bb7485cba2bada8782`
- Created At: `2026-11-18T08:50:08Z`
- Expires At: `2027-02-16T08:50:01Z` (actual GitHub value; verified unexpired)
- Storage Mode: SINGLE
- Original File: `memdex64`
- Original Size: 7432 bytes
- Original SHA256: `64e26265f4b989d4487ede613e509e96adc5812a7c5ae95c231ec20b5d333449`
- Part Count: 1
- Requested retention-days: 400; effective expiry above governs.
- Verification: downloaded through download_workflow_artifact; Artifact ZIP and per-file SHA256SUMS verified.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| APK360 read-only DEX acquisition helper v1 | 20261118-v1 | Android / Linux | AArch64 | `memdex64` | `64e26265f4b989d4487ede613e509e96adc5812a7c5ae95c231ec20b5d333449` |
| Source | 20261118-v1 | Portable C source | AArch64 target | `memdex64.c` | `42fc12d9b6384a0557284ce33bb779b9f7e40aca3428f984efcb780c0a1f5aa7` |


## Artifact Record: APK360 read-only DEX acquisition helper v2 complete mappings

- Name: APK360 read-only DEX acquisition helper v2 complete mappings
- Version: 20261118-v2
- Platform: Android API23+ / Linux AArch64 target
- Architecture: arm64-v8a / AArch64
- Artifact Name: `apk360-memdex64-v2`
- Artifact ID: `14411674794`
- Run ID: `44271302855`
- Workflow: `.github/workflows/build-apk360-memdex-v2-20261118.yml`
- File: `apk360-memdex64-v2.zip` (GitHub Artifact archive)
- Size: 6361 bytes
- SHA256: `a14b7865e726e07f41e56ce986f55ec32d29aebc45ed0995642adeed1c095deb`
- Created At: `2026-11-18T08:56:35Z`
- Expires At: `2027-02-16T08:56:23Z` (actual GitHub value; verified unexpired)
- Storage Mode: SINGLE
- Original File: `memdex64`
- Original Size: 7328 bytes
- Original SHA256: `a083bc01a6fcfc39c7176a10fb53be4c63483c5557f7c3efd412be82e214c294`
- Part Count: 1
- Requested retention-days: 400; effective expiry above governs.
- Verification: downloaded through download_workflow_artifact; Artifact ZIP and per-file SHA256SUMS verified.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| APK360 read-only DEX acquisition helper v2 complete mappings | 20261118-v2 | Android / Linux | AArch64 | `memdex64` | `a083bc01a6fcfc39c7176a10fb53be4c63483c5557f7c3efd412be82e214c294` |
| Source | 20261118-v2 | Portable C source | AArch64 target | `memdex64.c` | `1564c6cfa0e636fbea081838b55723299d1ee7a8fb67dbdec5fe66611ccaa351` |


## Artifact Record: APK360 exact-build DTC multidex compatibility helper

- Name: APK360 exact-build DTC multidex compatibility helper
- Version: 20261118-v1
- Platform: Android API23+ / Linux AArch64 target
- Architecture: arm64-v8a / AArch64
- Artifact Name: `apk360-dtc-guard-20261118-v1`
- Artifact ID: `14416784535`
- Run ID: `44282955881`
- Workflow: `.github/workflows/build-apk360-dtc-guard-20261118.yml`
- File: `apk360-dtc-guard-20261118-v1.zip` (GitHub Artifact archive)
- Size: 9739 bytes
- SHA256: `05f3a27c6b56f9acd974b264d7f8546bab69b796bc31201eb3f0772d48115d8b`
- Created At: `2026-11-18T10:11:55Z`
- Expires At: `2027-02-16T10:11:07Z` (actual GitHub value; verified unexpired)
- Storage Mode: SINGLE
- Original File: `librestore_dtc_guard.so`
- Original Size: 9160 bytes
- Original SHA256: `03f791482a1df84227ac6b90654597d161363c6843fb571534528249626627bf`
- Part Count: 1
- Requested retention-days: 400; effective expiry above governs.
- Verification: downloaded through download_workflow_artifact; Artifact ZIP and per-file SHA256SUMS verified.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| APK360 exact-build DTC multidex compatibility helper | 20261118-v1 | Android / Linux | AArch64 | `librestore_dtc_guard.so` | `03f791482a1df84227ac6b90654597d161363c6843fb571534528249626627bf` |
| Source | 20261118-v1 | Portable C source | AArch64 target | `restore_dtc_guard.c` | `1be5b317e2381826febc221e57729d2eb071b7969bbf31b455003731ea91666a` |

Compiled with the runner's preinstalled Android NDK r30 (30.0.16248370), API23. No additional NDK download was performed. Artifact includes BUILD.txt and llvm-objdump disassembly. This compatibility helper targets the instruction signature of the supplied libjgdtc build; it is not a general unpacker.


## Artifact Record: APK360 DTC compatibility helper direct-syscall reader v2

- Name: APK360 exact-build DTC multidex compatibility helper
- Version: 20261118-v2
- Platform: Android API23+
- Architecture: arm64-v8a / AArch64
- Artifact Name: `apk360-dtc-guard-20261118-v2`
- Artifact ID: `14417753283`
- Run ID: `44284875147`
- Workflow: `.github/workflows/build-apk360-dtc-guard-v2-20261118.yml`
- File: `apk360-dtc-guard-v2.zip`
- Size: 11472 bytes
- SHA256: `b8bc735cd36bbe1ecc733b80ad858262c6f7b054af2d165586758b64a320f68f`
- Created At: `2026-11-18T10:23:18Z`
- Expires At: `2027-02-16T10:23:00Z` (actual GitHub value, verified unexpired)
- Storage Mode: SINGLE
- Original File: `librestore_dtc_guard.so`
- Original Size: 8960 bytes
- Original SHA256: `01de9cc724998d9ff39a4aaec8a02de21e767c06a6c70660cf8f2661a1729ac3`
- Part Count: 1
- Requested retention-days: 400; effective expiry above governs.
- Verification: Artifact ZIP and every SHA256SUMS entry verified. Compiler is the runner's preinstalled Android NDK r30, 30.0.16248370, target API23; no NDK download.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| DTC compatibility helper | 20261118-v2 | Android API23+ | arm64-v8a | `librestore_dtc_guard.so` | `01de9cc724998d9ff39a4aaec8a02de21e767c06a6c70660cf8f2661a1729ac3` |
| Source | 20261118-v2 | C source | AArch64 target | `restore_dtc_guard.c` | `a4b95515fb66ac4a46308dd0449041aaa740af06d90d333aae1e8f0063d2238e` |

Uses direct AArch64 kernel file reads and a strict instruction signature for the supplied DTC build. Scope is compatibility testing of recovered DEX; not a general unpacker. Includes BUILD.txt and llvm-objdump evidence.


## Artifact Record: APK360 DTC executable-signature compatibility helper v3

- Name: APK360 exact-build DTC multidex compatibility helper
- Version: 20261118-v3
- Platform: Android API23+
- Architecture: arm64-v8a / AArch64
- Artifact Name: `apk360-dtc-guard-20261118-v3`
- Artifact ID: `14420170249`
- Run ID: `44286526588`
- Workflow: `.github/workflows/build-apk360-dtc-guard-v3-20261118.yml`
- File: `apk360-dtc-guard-v3.zip`
- Size: 13088 bytes
- SHA256: `4d6eb29094446703c94b3e1c37cd15b64f2645d842274a2a7d2de752b45766d6`
- Created At: `2026-11-18T10:33:51Z`
- Expires At: `2027-02-16T10:33:27Z` (actual GitHub value)
- Storage Mode: SINGLE
- Original File: `librestore_dtc_guard.so`
- Original Size: 9368 bytes
- Original SHA256: `bf797ec701a1152146cea1bff97f2744463a47dc160e9d3ab386893426432d38`
- Part Count: 1
- Requested retention-days: 400; effective expiry above governs.
- Verification: ZIP digest and all SHA256SUMS entries verified. Uses runner preinstalled Android NDK r30 30.0.16248370, API23; no NDK download.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| DTC compatibility helper | 20261118-v3 | Android API23+ | arm64-v8a | `librestore_dtc_guard.so` | `bf797ec701a1152146cea1bff97f2744463a47dc160e9d3ab386893426432d38` |
| Source | 20261118-v3 | C source | AArch64 target | `restore_dtc_guard.c` | `2e6abadb374704a34b635f4c34045f3f32164132222be9a44687c37681affbe4` |

Requires the observed executable library base, scans the exact private-image range for a strict 32-byte instruction signature, validates executable mapping and logs readback. Sample-specific recovered-DEX compatibility experiment, not a general unpacker.


## Artifact Record — APK360 ARM64 hardware execution breakpoint observer v1

- Artifact Name: `apk360-perf-break64-20261118-v1`
- Artifact ID: `14423338228`
- Run ID: `44297757608`
- Workflow: `.github/workflows/build-apk360-perf-break64-20261118.yml`
- File: `apk360-perf-break64-v1.zip`
- Size: `8547` bytes
- SHA256: `bba419cb2dea64a4c5455ca03181115f4bb5596529e11badce786c42a698c19e`
- Created At: `2026-11-18T11:46:59Z`
- Expires At: `2027-02-16T11:46:45Z`
- Storage Mode: `SINGLE`
- Original File: `apk360-perf-break64-v1.zip`
- Original Size: `8547` bytes
- Original SHA256: `bba419cb2dea64a4c5455ca03181115f4bb5596529e11badce786c42a698c19e`
- Part Count: `1`
- Build: preinstalled Android NDK r30 / API23; no upstream toolchain download; only our observer source sent to Actions.
- Validation: ARM64 guest perf hardware execution self-test 3 calls / 3 register samples, TracerPid not used; no target code mutation.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| apk360-perf-break64 | v1 | Android API23+ / Linux perf | aarch64 | perf_break64 | c45e4658dc28202a46725782989ea1c4169c92169b397adb3ca58be47f94bcf5 |
| apk360-perf-break64-source | v1 | source | portable C / ARM64 sample ABI | perf_break64.c | a6aa28143bdc96a66391ac2bf36a29934da51182540bc22a414ee11923cd898d |
| apk360-perf-break64-build | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 configurable ARM64 hardware execution observer v2

- Artifact Name: `apk360-perf-break64-20261118-v2`
- Artifact ID: `14429037596`
- Run ID: `44308743665`
- Workflow: `.github/workflows/build-apk360-perf-break64-v2-20261118.yml`
- File: `apk360-perf-break64-v2.zip`
- Size: `9353` bytes
- SHA256: `adca29419d00fa6f0a5b6716c186cf013dd1dd488d6c2d4cc7b0f30f06a09f08`
- Created At: `2026-11-18T12:56:53Z`
- Expires At: `2027-02-16T12:56:37Z`
- Storage Mode: SINGLE
- Original File: `apk360-perf-break64-v2.zip`
- Original Size: `9353` bytes
- Original SHA256: `adca29419d00fa6f0a5b6716c186cf013dd1dd488d6c2d4cc7b0f30f06a09f08`
- Part Count: 1
- Build: runner preinstalled NDK r30 / API23, Wall/Wextra/Werror; no upstream toolchain download.
- Validation: ZIP and every SHA256SUMS entry verified. Actual ARM64 hardware execution self-test 3 calls / 3 hits. Accepts 1–4 module RVAs, prints full x0..x30/SP/PC register samples, optionally reads selected register-address memory asynchronously through /proc/PID/mem. Memory reads are not atomic at breakpoint time; no target-code mutation/ptrace.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| apk360-perf-break64 | v2 | Android API23+ / Linux perf | aarch64 | perf_break64 | 7ac409f5967a90efb1b8db8ca026d6b24a04e314d9c4de6e58cb6d38e7f394d0 |
| apk360-perf-break64-source | v2 | source | portable C / ARM64 sample ABI | perf_break64.c | c9b23d56b8acb384506241a1ec1f476d2f19cd4a9fed5854a7c91c586779ba6a |
| apk360-perf-break64-build | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 sample-local JNI bootstrap v1

- Artifact Name: `apk360-native-bootstrap-20261118-v1`
- Artifact ID: `14431486121`
- Run ID: `44312727158`
- Workflow: `.github/workflows/build-apk360-native-bootstrap-v1-20261118.yml`
- File: `apk360-native-bootstrap-v1.zip`
- Size: `9377` bytes
- SHA256: `e0a346a639cb4257d4cde82b344314d330217d4f046c265648ac32b54977c8cf`
- Created At: `2026-11-18T13:20:46Z`
- Expires At: `2027-02-16T13:20:34Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-bootstrap-v1.zip`
- Original Size: `9377` bytes
- Original SHA256: `e0a346a639cb4257d4cde82b344314d330217d4f046c265648ac32b54977c8cf`
- Part Count: 1
- Build: preinstalled NDK r30 / API23, Wall/Wextra/Werror; no upstream toolchain download. Only own bootstrap source was sent to Actions.
- Verification: artifact ZIP SHA256 and all SHA256SUMS members verified. Runtime validation is separate; no claim of restored APK success.
- Purpose: app-local JNI bootstrap + durable startup journal, invokes genuine original vendor JNI after app-local public-certificate input setup; retains original primary DEX and manifest. No fabricated business methods.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| APK360 JNI bootstrap | v1 | Android API23+ | aarch64 | libjiagu_vip_64.so | e7f45679aaa4c4ad1d7c9ec51e9dac8fba82456b2ed05ca77f99f247f453ad3f |
| APK360 JNI bootstrap source | v1 | C source | Android aarch64 target | vip_bootstrap.c | 5077fa0702c718152a0c834643dd0d29ed81fad0a889d1864070cd7a6fa29e94 |
| Android NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 configuration-object hardware write observer v1

- Artifact Name: `apk360-watch-config-20261118-v1`
- Artifact ID: `14432315781`
- Run ID: `44314263932`
- Workflow: `.github/workflows/build-apk360-watch-config-v1-20261118.yml`
- File: `apk360-watch-config-v1.zip`
- Size: `10049` bytes
- SHA256: `c3dbd81fca647bcbc34816f058acfff3e28be508e9e8e7af13dcd9d5010e059b`
- Created At: `2026-11-18T13:29:57Z`
- Expires At: `2027-02-16T13:29:42Z`
- Storage Mode: SINGLE
- Original File: `apk360-watch-config-v1.zip`
- Original Size: `10049` bytes
- Original SHA256: `c3dbd81fca647bcbc34816f058acfff3e28be508e9e8e7af13dcd9d5010e059b`
- Part Count: 1
- Build: runner preinstalled NDK r30/API23, own source only; no upstream download.
- Verification: ZIP SHA256 and every member SHA256SUMS verified. Actual ARM64 self-test: EXEC3/3, WRITE3/3.
- Purpose: sample-local read-only observer of execution and memory-write events; never changes target memory. After observed constructor write, arms main-thread 8-byte hardware write watches on object vtable and sample singleton slot. Async memory snapshots are explicitly not atomic.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| config-write observer | v1 | Android API23+ / Linux perf | aarch64 | perf_break64 | 5b8646be97d16c458a6314c8c7c24ea5c620a98cb84dce3bf75d4a7c88f7ab9f |
| config-write observer source | v1 | portable C | AArch64 target | perf_break64.c | 4fcde6589f2f3a7da35598f216f14975d7f9265514c98b72ff338337da4972dc |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 all-thread configuration write observer v2

- Artifact Name: `apk360-watch-config-20261118-v2`
- Artifact ID: `14432061664`
- Run ID: `44315021764`
- Workflow: `.github/workflows/build-apk360-watch-config-v2-20261118.yml`
- File: `apk360-watch-config-v2.zip`
- Size: `10679` bytes
- SHA256: `bb258ef9e7cbd309e30120f0bf9d705ae514eecf3ea669308be50bb93fa66657`
- Created At: `2026-11-18T13:34:23Z`
- Expires At: `2027-02-16T13:34:07Z`
- Storage Mode: SINGLE
- Original File: `apk360-watch-config-v2.zip`
- Original Size: `10679` bytes
- Original SHA256: `bb258ef9e7cbd309e30120f0bf9d705ae514eecf3ea669308be50bb93fa66657`
- Part Count: 1
- Build: preinstalled NDK r30/API23, Wall/Wextra/Werror. Own observer source only; no upstream download. ZIP and all SHA256SUMS verified.
- Validation: Runtime self-test: EXEC3/3, inherited per-task mmap fails EINVAL; unsupported version retained for reproducibility.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| config-write observer | v2 | Android API23+ / Linux perf | aarch64 | perf_break64 | c095b1ae1758038e39c38abd62521580b959d3044156aeb5342bfef5899153e6 |
| config-write source | v2 | C source | AArch64 target | perf_break64.c | 2c678560f8ec6f1d66aeabae83a6011cf9f9671dbf7aa1d336fbcb20c35ac1bc |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 all-thread configuration write observer v3

- Artifact Name: `apk360-watch-config-20261118-v3`
- Artifact ID: `14431214208`
- Run ID: `44315345393`
- Workflow: `.github/workflows/build-apk360-watch-config-v3-20261118.yml`
- File: `apk360-watch-config-v3.zip`
- Size: `11463` bytes
- SHA256: `dbbb4e5bc2786fae657e6951a4181ef021b5aec26dba8ee021d23ae8bd1aea8f`
- Created At: `2026-11-18T13:36:30Z`
- Expires At: `2027-02-16T13:36:00Z`
- Storage Mode: SINGLE
- Original File: `apk360-watch-config-v3.zip`
- Original Size: `11463` bytes
- Original SHA256: `dbbb4e5bc2786fae657e6951a4181ef021b5aec26dba8ee021d23ae8bd1aea8f`
- Part Count: 1
- Build: preinstalled NDK r30/API23, Wall/Wextra/Werror. Own observer source only; no upstream download. ZIP and all SHA256SUMS verified.
- Validation: Runtime self-test: EXEC3/3, SET_OUTPUT fails EINVAL because destination ring was not mapped yet; failed prototype, not valid write evidence.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| config-write observer | v3 | Android API23+ / Linux perf | aarch64 | perf_break64 | 1ee2fea1b73df0c6daa4985c08998e0f79292d3108116ddd6b4bb2bc2ae19f25 |
| config-write source | v3 | C source | AArch64 target | perf_break64.c | 3eeac2ca8f7d4b568e66ebda4ea4fb8c1ec1a1bbc122f6f532d4f604c69b3b58 |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |

## Artifact Record — APK360 all-thread configuration write observer v4

- Artifact Name: `apk360-watch-config-20261118-v4`
- Artifact ID: `14432906148`
- Run ID: `44315838617`
- Workflow: `.github/workflows/build-apk360-watch-config-v4-20261118.yml`
- File: `apk360-watch-config-v4.zip`
- Size: `11554` bytes
- SHA256: `27e80d0e8aef9b19cd6ae3287fc23586b557c6fcd872cb95fdd5cb5303b64f55`
- Created At: `2026-11-18T13:39:22Z`
- Expires At: `2027-02-16T13:38:55Z`
- Storage Mode: SINGLE
- Original File: `apk360-watch-config-v4.zip`
- Original Size: `11554` bytes
- Original SHA256: `27e80d0e8aef9b19cd6ae3287fc23586b557c6fcd872cb95fdd5cb5303b64f55`
- Part Count: 1
- Build: preinstalled NDK r30/API23, Wall/Wextra/Werror. Own observer source only; no upstream download. ZIP and all SHA256SUMS verified.
- Validation: Actual ARM64 runtime self-test: EXEC3/3, main-thread WRITE3/3, new inherited-thread WRITE3/3 (total6/value9). Output ring mapped before SET_OUTPUT; all current TIDs instrumented, future threads inherit. Target-run validation is separate.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| config-write observer | v4 | Android API23+ / Linux perf | aarch64 | perf_break64 | ce69c98db9de60f3951edbd0eff3823aaccb62737d447f134ac77523eebb8e17 |
| config-write source | v4 | C source | AArch64 target | perf_break64.c | c569ba73ac4d037f64b07895f1f4697fbfb19931b3eda74663bd2abd34225ac3 |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 app-local native bootstrap v2

- Artifact Name: `apk360-native-bootstrap-20261118-v2`
- Artifact ID: `14433780704`
- Run ID: `44317467067`
- Workflow: `.github/workflows/build-apk360-native-bootstrap-v2-20261118.yml`
- File: `apk360-native-bootstrap-v2.zip`
- Size: `13068` bytes
- SHA256: `212f0b4e21efe24f81b1e3a43e63ff225b07084a0702ff76c11d065e643a07ab`
- Created At: `2026-11-18T13:48:42Z`
- Expires At: `2027-02-16T13:48:25Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-bootstrap-v2.zip`
- Original Size: `13068` bytes
- Original SHA256: `212f0b4e21efe24f81b1e3a43e63ff225b07084a0702ff76c11d065e643a07ab`
- Part Count: 1
- Build: preinstalled NDK r30/API23, own source only; no upstream download. Artifact ZIP and every SHA256SUMS member verified.
- Validation: Compilation succeeded. Runtime validation pending; not a completed recovered business APK. Direct Binder bridge restricted to own process/package, original native entry validated against executable libandroid_runtime mapping.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| native bootstrap | v2 | Android API23+ | aarch64 | libjiagu_vip_64.so | d0ed4b73b3e67b337bf68f2ab6a6290ed22d42ec9cf303392d94633e22b418f7 |
| bootstrap source | v2 | C source | AArch64 target | vip_bootstrap.c | 7a948c2b3147915601ee8ef68b63c2a50cce2f77f70602f33ab4a0064ffadbba |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 app-local native bootstrap v3

- Artifact Name: `apk360-native-bootstrap-20261118-v3`
- Artifact ID: `14432948407`
- Run ID: `44318754497`
- Workflow: `.github/workflows/build-apk360-native-bootstrap-v3-20261118.yml`
- File: `apk360-native-bootstrap-v3.zip`
- Size: `12773` bytes
- SHA256: `a6e729114c885e9b5c7ad960b1d88400bbcc5eafedc932d4fb45838869ed6e8b`
- Created At: `2026-11-18T13:56:02Z`
- Expires At: `2027-02-16T13:55:50Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-bootstrap-v3.zip`
- Original Size: `12773` bytes
- Original SHA256: `a6e729114c885e9b5c7ad960b1d88400bbcc5eafedc932d4fb45838869ed6e8b`
- Part Count: 1
- Build: preinstalled NDK r30/API23, own source only; no upstream download. ZIP and every member SHA256SUMS verified.
- Validation: Runtime pending. ART-owned vendor load and explicit DTC exception journal. Original v3 first build failed unused parameter Werror; corrected before this artifact.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| native bootstrap | v3 | Android API23+ | aarch64 | libjiagu_vip_64.so | 9d888b2c3a37c33df9f26176b142bbc0d416abee087375b48af7d6bbef041b5c |
| bootstrap source | v3 | C source | AArch64 target | vip_bootstrap.c | 6422397fc5c93195a1fce39fc572f4a74b2d8affcd18c610b8d9ed7373317162 |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 separate native certificate input bridge v1

- Artifact Name: `apk360-native-input-20261118-v1`
- Artifact ID: `14435010835`
- Run ID: `44320238799`
- Workflow: `.github/workflows/build-apk360-native-input-v1-20261118.yml`
- File: `apk360-native-input-v1.zip`
- Size: `8726` bytes
- SHA256: `effede6a36c05a8e14d20fae135f45795e8402afd686a6b300bd4543ec3c4e34`
- Created At: `2026-11-18T14:04:42Z`
- Expires At: `2027-02-16T14:04:12Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v1.zip`
- Original Size: `8726` bytes
- Original SHA256: `effede6a36c05a8e14d20fae135f45795e8402afd686a6b300bd4543ec3c4e34`
- Part Count: 1
- Build: preinstalled NDK r30/API23, own source only, no upstream download. ZIP and every member SHA256SUMS verified.
- Validation: Runtime pending. Separate helper does not load/wrap vendor libraries; original StubApp handles native loads. Packaging/bootstrap behavior must be independently verified.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| native input bridge | v1 | Android API23+ | aarch64 | librestore_input_v1.so | 7db3a3519eda25e9af16b7f727bc73e320c710b3df8a0bc690c8cc8f88a28498 |
| native input source | v1 | C source | AArch64 target | vip_bootstrap.c | 79e276344682918b77ba2c15e3291e6cb9e992bfa1e69ccf5f28294f2ef9e7b2 |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 scoped native original-file input bridge v2

- Artifact Name: `apk360-native-input-20261118-v2`
- Artifact ID: `14436852223`
- Run ID: `44326647650`
- Workflow: `.github/workflows/build-apk360-native-input-v2-20261118.yml`
- File: `apk360-native-input-v2.zip`
- Size: `40045` bytes
- SHA256: `df74ec60516abb6b73512322a1d66e7101dad5617753e4fd350a1ad8cb8adc38`
- Created At: `2026-11-18T14:39:49Z`
- Expires At: `2027-02-16T14:39:27Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v2.zip`
- Original Size: `40045` bytes
- Original SHA256: `df74ec60516abb6b73512322a1d66e7101dad5617753e4fd350a1ad8cb8adc38`
- Part Count: 1
- Build: preinstalled NDK r30/API23, own source only, no upstream download. ZIP and all SHA256SUMS verified.
- Validation: Build and static disassembly only, runtime pending. Clang musttail path verified to restore LR/frame then BR original function. NDK-assembled jump template; original file-open prefixes audited with LLVM. This is an APK input adapter, not restored business implementations or completed devirtualization.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| native original-file adapter | v2 | Android API23+ | aarch64 | librestore_input_v2.so | 1f6c39524c530fea8d62facd40e299196e4c5f9173676907e47c48a9e89db426 |
| native adapter source | v2 | C source | AArch64 target | vip_bootstrap.c | f0a032a6c12bc90f2f7b64dd8ba1b709c98c7807b2d9021ced7af1168c965f62 |
| LLVM disassembly | v2 | LLVM objdump | aarch64 | disassembly.txt | 2a6796a41e6a21687fdaed57699034b2ad354e473de434a71cd9fbfda43e3edc |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 scoped original-file input bridge v3

- Artifact Name: `apk360-native-input-20261118-v3`
- Artifact ID: `14437174108`
- Run ID: `44328480777`
- Workflow: `.github/workflows/build-apk360-native-input-v3-20261118.yml`
- File: `apk360-native-input-v3.zip`
- Size: `42732` bytes
- SHA256: `10144180057b6ee5dc00f813f944836e76aedf590211562802b780553f6a0af0`
- Created At: `2026-11-18T14:49:37Z`
- Expires At: `2027-02-16T14:49:16Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v3.zip`
- Original Size: `42732` bytes
- Original SHA256: `10144180057b6ee5dc00f813f944836e76aedf590211562802b780553f6a0af0`
- Part Count: 1
- Build: own helper source only, preinstalled NDK r30/API23, no sample APK uploaded. All archive/member hashes verified.
- Runtime: v30b genuinely captured decoded executable transition, installed two verified native input hooks, redirected two real own-APK file reads to byte-exact original. Genuine inner JNI still returned -1. NOT a working restored APK or completed devirtualization.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| scoped original-file input helper | v3 | Android API23+ | aarch64 | librestore_input_v3.so | d31c83055e7a3c9ade9abc69cc1f4bab384268255c3bd2995d09760a3df8f857 |
| helper source | v3 | C source | AArch64 target | vip_bootstrap.c | 2d84d11740c6cfbecb23cdbbda311ce842ea055fc0ec15d4f8c9205243c26a8e |
| LLVM disassembly | v3 | LLVM objdump | aarch64 | disassembly.txt | 43782a5f7ef1201bdfd9f07c1aec3ea0fca98658c2dcfdea628087555e87db3a |
| NDK build metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 input-stage diagnostic bridge v4

- Artifact Name: `apk360-native-input-20261118-v4`
- Artifact ID: `14440451255`
- Run ID: `44332995493`
- Workflow: `.github/workflows/build-apk360-native-input-v4-20261118.yml`
- File: `apk360-native-input-v4.zip`
- Size: `43808` bytes
- SHA256: `48c15947da37b1fdbe89680ddbf6bc812159854c8acd4521a01791272d9f11f8`
- Created At: `2026-11-18T15:13:13Z`
- Expires At: `2027-02-16T15:12:50Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v4.zip`
- Original Size: `43808` bytes
- Original SHA256: `48c15947da37b1fdbe89680ddbf6bc812159854c8acd4521a01791272d9f11f8`
- Part Count: 1
- Build: only own helper source, existing Actions NDK r30/API23; sample APK never uploaded. ZIP and all member SHA256SUMS verified, compiled source equals local source.
- Validation: v4 runtime pending; its stage controls isolate the v3 regression. Full v3 hooks still failed genuine inner JNI under the app-private ROOT original-file control; not a completed repair.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| input-stage control helper | v4 | Android API23+ | aarch64 | librestore_input_v4.so | 3f96fe16d3c2a730770f45f3d9132a892ba118a7f97a5d84bbeddca84a8c2109 |
| helper source | v4 | C source | AArch64 target | vip_bootstrap.c | 23ac98c8a468f2d4b343a7a56e2e557690acab7bc9db50ac80d9c0c78752884b |
| LLVM disassembly | v4 | LLVM objdump | aarch64 | disassembly.txt | 185c9740f8605a3a35fb475fe4730238b863b55eeea699cb139a1ac6c57e8f49 |
| NDK metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 passthrough and syscall-input diagnostic v5

- Artifact Name: `apk360-native-input-20261118-v5`
- Artifact ID: `14441011833`
- Run ID: `44334857290`
- Workflow: `.github/workflows/build-apk360-native-input-v5-20261118.yml`
- File: `apk360-native-input-v5.zip`
- Size: `65256` bytes
- SHA256: `fe27ee8f2e9edf91352efca5724da42ce6e149f88c8ae5970a4307b7b4a8a235`
- Created At: `2026-11-18T15:22:40Z`
- Expires At: `2027-02-16T15:22:20Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v5.zip`
- Original Size: `65256` bytes
- Original SHA256: `fe27ee8f2e9edf91352efca5724da42ce6e149f88c8ae5970a4307b7b4a8a235`
- Part Count: 1
- Build: own source only, preinstalled NDK r30/API23. All members hash-verified, source equals exact local formatted source. No target APK uploaded.
- Validation: diagnostic prototype, genuine APK runtime not yet validated. Stage controls preserve original vendor methods; syscall adapter adds a local filter and NO_NEW_PRIVS, retaining all inherited restrictions. Does not constitute completed devirtualization or repaired APK.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| input diagnostic helper | v5 | Android API23+ | aarch64 | librestore_input_v5.so | c2f45489dd2e591f77e4fc71be5677a1b632dacdb078f5cd704f688eb0811e96 |
| nonroot CLI selftest | v5 | Android API23+ | aarch64 | archive_input_selftest | 7943d07c67d575119d9bbdf4d7ce42e6a58da5a502ccb48250e6de20a360e1e4 |
| source | v5 | C source | AArch64 target | vip_bootstrap.c | 76537c1bf1303c397517975ca3c676c35ffc526393d4d02977e9004d6a5723ce |
| LLVM disassembly | v5 | LLVM objdump | aarch64 | disassembly.txt | da6f5b0de27d7e8e004701fa9550321ab9ceeb11e054218bd2b2d4a87c6068ce |
| NDK metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — APK360 syscall-input diagnostic v6

- Artifact Name: `apk360-native-input-20261118-v6`
- Artifact ID: `14440388599`
- Run ID: `44335472636`
- Workflow: `.github/workflows/build-apk360-native-input-v6-20261118.yml`
- File: `apk360-native-input-v6.zip`
- Size: `66100` bytes
- SHA256: `d034ec2335525765ff68b2133509e6bd5a01485fa30b32f3953766ac7165d547`
- Created At: `2026-11-18T15:25:43Z`
- Expires At: `2027-02-16T15:25:29Z`
- Storage Mode: SINGLE
- Original File: `apk360-native-input-v6.zip`
- Original Size: `66100` bytes
- Original SHA256: `d034ec2335525765ff68b2133509e6bd5a01485fa30b32f3953766ac7165d547`
- Part Count: 1
- Build: own source only, existing Actions NDK r30/API23, no upstream download or sample upload. Every member hash verified; compiled source byte-equals canonical local source.
- Validation: v5 UID19999 selftest setup exited5. v6 temporarily enables dumpability only to open own /proc/self/mem, restores prior state before input filtering, and exposes selftest diagnostics on stderr; runtime test pending. No completed APK claim.
- Limitation: adds NO_NEW_PRIVS to its own process; privileged descendants and full app features require separate validation.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| diagnostic helper | v6 | Android API23+ | aarch64 | librestore_input_v6.so | 9edcdaccc9ba8df4fdfd73313ace235fee0126e18fd9ff10b4ed64a990602d58 |
| nonroot CLI selftest | v6 | Android API23+ | aarch64 | archive_input_selftest | 367e2c0006589e3b38116a751587f70d1c29bda7a13d3fb615aae1317bf6027c |
| source | v6 | C source | AArch64 target | vip_bootstrap.c | 5f7e44d5a1c453fce9b66ee111c399597198f0fa3b1565c8a2ed01c143b9bbd4 |
| LLVM disassembly | v6 | LLVM objdump | aarch64 | disassembly.txt | 05a6522864fd737fb4239c4041b89051195713cbf7f819b8e03219a50e3c6c09 |
| NDK metadata | r30 30.0.16248370 | Actions ubuntu-24.04 | linux-x86_64 | BUILD.txt | e73b7dc557cea2da9212c09ee1795434957d62e63b7550eef69fd1887a355d94 |


## Artifact Record — Ember licensed firearm source candidates v05

- Artifact Name: `ember-weapons-v05-part00`
- Artifact ID: `14602182482`
- Run ID: `44675812342`
- Workflow: `.github/workflows/ember-v05-weapons.yml` on `work/ember-realism-v05-20261120`
- File: `bundle.part00` (complete inner ZIP; rename to `ember-weapon-candidates-v05.zip`)
- Size: `67217689` bytes (outer artifact ZIP)
- SHA256: `562525a768aad77f27a5af05f3d58314e707aaa7376efc60dacc59d18e3899fa` (outer artifact ZIP)
- Created At: `2026-11-20T04:39:11Z`
- Expires At: `2027-02-18T04:38:54Z` (actual GitHub expires_at)
- Storage Mode: SINGLE
- Original File: `ember-weapon-candidates-v05.zip`
- Original Size: `67217549` bytes
- Original SHA256: `cbd3cf99ccfc39d78cabb0f4527425adf14fdd30ca163aa2a13a495a456b035f`
- Part Count: 1
- Requested retention-days: 400; actual expiry above is authoritative.
- Manifest Artifact: `14602162458`, `ember-weapons-v05-manifest`, 4302 bytes, SHA256 `d9d03a41261f0e48fea0e9026d1be9a8f1435f835a5d464238e8b1f47b21fa70`, same Run/Expiry.
- Verification: outer artifact ZIP SHA256, inner ZIP CRC32, original SHA256, and individual model file SHA256 passed locally. Includes Objaverse license annotations and original source licenses. Not every candidate is used by the final game. The audio pack was not downloaded in this run and is NOT a cache hit.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| SCAR-L | 20261120-v05 | Any | Any | `scar/scarl_reloadable.glb` | `13f03b7d9e6cd2c50a85b5fa5e3c803530ab8ac165a1cb70cb296ac0bb8188bc` |
| SCAR-L credits | 20261120-v05 | Any | Any | `scar/LICENSE.md` | `2113382a4ee6af33d617a956a5a29a637cde31bbc005e68b1c8328870d1629de` |
| AK47 | 20261120-v05 | Any | Any | `ak47/ak47_reloadable.glb` | `d121eb62491e7f2cc573cd7bdb04e4a482f1eca3b16df7976b2ee2306ea4e1c1` |
| AK47 credits | 20261120-v05 | Any | Any | `ak47/LICENSE.md` | `2732d0d34c18bc4eb83248d9dff1226cac1892a0a0f682d3027d349fba08a959` |
| Derivative source license | 20261120-v05 | Any | Any | `source-LICENSE` | `6795e9bfe7d67b87c0233b4fca631435982341efadc55702af61cfb3a71d717e` |
| hk416_tastytony | 20261120-v05 | Any | Any | `hk416_tastytony/model.glb` | `f59b52e30fd26e249d5483320517b3a76afd67d66c844c5457e54d24c7e18a3c` |
| hk416_a7_r4m | 20261120-v05 | Any | Any | `hk416_a7_r4m/model.glb` | `072ba303f2a3986c7c49a6bed1c21b29a79ceaab0f72ca0bd9d989c920a037ec` |
| hk416_a7_burner | 20261120-v05 | Any | Any | `hk416_a7_burner/model.glb` | `d87c618afe8ec8a0c135503e36b439856c8a09e2a9da7ed2523aac26223ab8dd` |
| kar98_berk | 20261120-v05 | Any | Any | `kar98_berk/model.glb` | `49ce8915e6b744dfb7ad5b557f535f959afd3afdd55e5323ddf18339110c2df1` |
| kar98_danscrivy | 20261120-v05 | Any | Any | `kar98_danscrivy/model.glb` | `3efcc2fe427cbeb4aacd97df8ceb4838665efc03a9e3c9f4e3457e624749c22f` |
| Objaverse object-paths index | archive-20261120 | Any | Any | `object-paths.json.gz` | `db88ff78942613f10566ec4723fb8b8f558c37ffe8e78a8fc5428a20b93886a0` |


## Artifact Record — Ember realism inputs v05 (hair, detailed SCAR, recorded audio)

- Artifact Name: ember-realism-inputs-v05
- Artifact ID: 14601893765
- Run ID: 44676453079
- Workflow: .github/workflows/ember-v05-inputs.yml
- File: ember-realism-inputs-v05.zip (GitHub artifact wrapper)
- Size: 47848770 bytes
- SHA256: 4c1c04d0a7913379bd0e10a6521babd59378b61beed2a3feaf32c1029d5917e5
- Created At: 2026-11-20T04:45:53Z
- Expires At: 2027-02-18T04:44:54Z (actual GitHub expiry; requested 400 days)
- Storage Mode: SINGLE
- Original File: ember-realism-inputs-v05.zip
- Original Size: 47848600 bytes
- Original SHA256: 8bd6e676ddc60da4649516d755ff5544c2b38056b237e33e1b56b03c8ea06776
- Part Count: 1
- Part 1: Artifact ID 14601893765, name ember-realism-inputs-v05, sequence 1/1, original payload 47848600 bytes, SHA256 8bd6e676ddc60da4649516d755ff5544c2b38056b237e33e1b56b03c8ea06776
- Manifest Artifact: 14602448058, ember-realism-inputs-v05-manifest, wrapper 9227 bytes, SHA256 7686a5a88e8a0eb01612636bf13fed47ee1ea9826d47a8fc6ef3eda757c74e0b, Created At 2026-11-20T04:45:54Z, Expires At 2027-02-18T04:44:54Z
- Verification: GitHub artifact existence confirmed, wrapper SHA256, inner ZIP CRC and every recorded member SHA256 verified locally on 2026-11-20. No failed inputs.
- Notes: MakeHuman CC0 archive fetched with verified byte ranges for selected hair only. SCAR model embedded asset.extras confirms DelthorGames CC-BY-4.0. Audio original author pack includes manifest.csv and SOURCES_CC0.txt.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| hair/short03/short03.thumb | 2026-11-20-source | cross-platform | any | hair/short03/short03.thumb | aba276c3ddbcb6b2c5dc29eef595bd2e447bfd8ff530731454319ce301b1b782 |
| hair/short03/short03_diffuse.png | 2026-11-20-source | cross-platform | any | hair/short03/short03_diffuse.png | fe6ed0bb14498a48a2e8fc07e80e2a6f62c8b67686fcd0a7a570d345faec97da |
| hair/short03/short03.obj | 2026-11-20-source | cross-platform | any | hair/short03/short03.obj | 4a9fc385718f2c46fb328ab99d33e3a946cecdb717987c8b324cf2466b59bd9c |
| hair/short03/short03.mhclo | 2026-11-20-source | cross-platform | any | hair/short03/short03.mhclo | d80bbb8fd9b06721c481756fb3e1d6dce04fcfc9ca8a379edd4ea3c0d81ed17f |
| hair/short03/short03.mhmat | 2026-11-20-source | cross-platform | any | hair/short03/short03.mhmat | 8dcf42b677301ab6a66f96ff41751ecf88fba6c6cd7c564e6953f9c78e40a8fd |
| hair/ponytail01/ponytail01.obj | 2026-11-20-source | cross-platform | any | hair/ponytail01/ponytail01.obj | d9f5fe96fbedbc8006220d87aad0e4a33d15286eb6b21f5929661cdc490ebf5a |
| hair/ponytail01/ponytail01_diffuse.png | 2026-11-20-source | cross-platform | any | hair/ponytail01/ponytail01_diffuse.png | dcb364300cac06ce8bef91b2f7c0970baf310898bbdd06b0c6b884ee9306eb97 |
| hair/ponytail01/ponytail01.mhclo | 2026-11-20-source | cross-platform | any | hair/ponytail01/ponytail01.mhclo | 97fc50b12bcb3b1c7b33edddd8d427a2604ffb06fe79b31132bf47f82d7afbac |
| hair/ponytail01/ponytail01.thumb | 2026-11-20-source | cross-platform | any | hair/ponytail01/ponytail01.thumb | 1dd14d9ce1c7bb7368f49757e3299a961190ea374c8dc140ff964b5f437d3383 |
| hair/ponytail01/ponytail01.mhmat | 2026-11-20-source | cross-platform | any | hair/ponytail01/ponytail01.mhmat | b145f5a7c9606859ad523f5113482a1cf989cf0e26dccc2ea95c377cb1c2557f |
| hair/short02/short02.thumb | 2026-11-20-source | cross-platform | any | hair/short02/short02.thumb | af21a0e84bfcc294b9840d90a04f1b6655ad909bc09328251886adffbc0727e8 |
| hair/short02/short02.obj | 2026-11-20-source | cross-platform | any | hair/short02/short02.obj | 48f979114adfa712165a69cc55c45a70831af1fb3cba8e2a89120f0c87407b64 |
| hair/short02/short02.mhclo | 2026-11-20-source | cross-platform | any | hair/short02/short02.mhclo | 625736cdb73e6d094df6e5a2df18f371781f1d2cd37b0ae15795c5d7051c3ec2 |
| hair/short02/short02.mhmat | 2026-11-20-source | cross-platform | any | hair/short02/short02.mhmat | 2ed04c8aad9c1a35d858ca72091525d32b1da3b61b5a031634dd528fd8530f6d |
| hair/short02/short02_diffuse.png | 2026-11-20-source | cross-platform | any | hair/short02/short02_diffuse.png | 47fe33831a3929567c733356dd66243116e05df2ace1f884ddca0080b728229f |
| hair/short02/short02_normal.png | 2026-11-20-source | cross-platform | any | hair/short02/short02_normal.png | 2cfac7619f8eec77dd90df979d912415058f4f0fc16940cba40a8eb1ae6d74b5 |
| hair/short04/short04.mhmat | 2026-11-20-source | cross-platform | any | hair/short04/short04.mhmat | 7a3ac74db8478aa0afdb8a596c6fe3997d1a8a09d12211d70e8f1e9f0b7e0e97 |
| hair/short04/short04.obj | 2026-11-20-source | cross-platform | any | hair/short04/short04.obj | 676964a133ee35ffcea1195382bf75542da7a298931e4001bc7b0d7b707225de |
| hair/short04/short04.mhclo | 2026-11-20-source | cross-platform | any | hair/short04/short04.mhclo | d60640aa4c4ffce1aa269647ba436b6ee0bb21bb948f927b84e27a48d2107157 |
| hair/short04/short04_diffuse.png | 2026-11-20-source | cross-platform | any | hair/short04/short04_diffuse.png | 0bef7fc0e403db5a40fabb2111ebfa6f7e8158e204c6e56b8da98e9ef527846e |
| hair/short04/short04.thumb | 2026-11-20-source | cross-platform | any | hair/short04/short04.thumb | a7db8f3db6e2a53194993de73b875d000f928b66a8ac4d6efab51bfd8e6664fd |
| SCAR L by Daniel Abeleira | 2026-11-20-source | cross-platform | any | scar_detailed/model.glb | a435e0d3f28f2b1b71ac9250113ec48b8154f6b40aa8b277113f4af702b367cc |
| Modern Military Weapons Sound Pack v0.2 | v0.2 | cross-platform | any | audio/military_sfx_pack_v0.2.zip | 82fba2bc98d3ee1361b9aeac35d41fd2dcf9c78747752ac4f22f81061f764015 |


## Artifact Record — Ember CC0 AR15 field recording v05

- Artifact Name: ember-ar15-v05
- Artifact ID: 14603065365
- Run ID: 44677263585
- Workflow: .github/workflows/ember-v05-ar15.yml
- File: ember-ar15-v05.zip (GitHub artifact wrapper)
- Size: 3302689 bytes
- SHA256: 6af5d2bc3bb5e85e22445d56cca94d9f5b0bc2c3cb06918cdedec55acaf54ead
- Created At: 2026-11-20T04:52:27Z
- Expires At: 2027-02-18T04:52:22Z (actual; requested 400 days)
- Storage Mode: SINGLE
- Original File: ember-ar15-v05.zip
- Original Size: 3302539 bytes
- Original SHA256: 7a00b8d1ace95a55d2125e10af92b60d66e8f822ad9a1410d40ca5e2a578df93
- Part Count: 1
- Part 1: Artifact ID 14603065365, ember-ar15-v05, sequence 1/1, 3302539 bytes, SHA256 7a00b8d1ace95a55d2125e10af92b60d66e8f822ad9a1410d40ca5e2a578df93
- Manifest Artifact: 14602024991, ember-ar15-v05-manifest, 884 bytes, SHA256 bb21236f6cb9b7e8a64d33ae042a5a5c79ecdd51206a23c968f66c7015492e3c, Created At 2026-11-20T04:52:27Z, Expires At 2027-02-18T04:52:22Z
- Validation: Actual artifact existence and expiry checked; wrapper and inner SHA256, ZIP CRC, and all member hashes verified locally.
- Source: https://opengameart.org/content/the-free-firearm-sound-library ; CC0 by Ben Jaszczak, Brian Nelson, Kevin Heras and Matthew Nanney. File downloaded from public fps-asset-kit mirror. AR15 source, not a literal SCAR-L/HK416 recording.

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Free Firearm Sound Library AR-15 D_32P | 2014-prepared / 2026-11-20-mirror | cross-platform | any | AR15-D_32P.wav | acee9d2106b68fe5956225a19d7aedf943d97793817f9bda9d486a2b74b0a812 |
| fps-asset-kit mirror license description | 2026-11-20 | cross-platform | any | mirror-README.md | 2718226f4134568f3bb214f2858865cb6e2ae662fd8979c3edc97867282e16e8 |

## Godot 4.7.2 Editor — Ember biomechanics validation

- Artifact Name: `godot-472-linux-x86_64-editor`
- Artifact ID: `14608196249`
- Run ID: `44689846405`
- Workflow: `.github/workflows/ember-godot472-relay.yml` (branch `work/ember-godot472-20261120`)
- File: `godot-editor.zip`
- Size: `77860424` bytes
- SHA256: `cadd3204e728a35d3f13adb7fd0d7902636b79f6b95c40c265eb73b6c35329e4`
- Created At: `2026-11-20T06:43:52Z`
- Expires At: `2027-02-18T06:43:45Z`
- Storage Mode: SINGLE
- Original File: `Godot_v4.7.2-stable_linux.x86_64.zip`
- Original Size: `77860424` bytes
- Original SHA256: `cadd3204e728a35d3f13adb7fd0d7902636b79f6b95c40c265eb73b6c35329e4`
- Part Count: 1
- Artifact Archive Size: `77860783` bytes
- Artifact Archive SHA256: `85ba2d80ed116b33f0b992b24e391247e717a592f508081bf0adcc26dc137007`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Godot Editor | 4.7.2-stable | Linux | x86_64 | `godot-editor.zip` | `cadd3204e728a35d3f13adb7fd0d7902636b79f6b95c40c265eb73b6c35329e4` |



## Artifact Record: Android NDK ARM64 API35 sysroot r28c-api35-v1 (2026-11-20)

- Artifact Name: `ndk-r28c-arm64-api35-sysroot-v1`
- Artifact ID: `14623866983`
- Run ID: `44725688545`
- Workflow: `.github/workflows/cache-ndk-arm64-sysroot-20261120.yml` on `work/ydw5-ndk-sysroot-20261120`
- File: `ndk-r28c-arm64-api35-sysroot-v1.zip` (outer Artifact)
- Size: `9095330` bytes
- SHA256: `sha256:6ae33473dc5a6015c1c12675657a594812ed638b4b0fc72a09488d9ed060722e` (outer Artifact digest)
- Created At: `2026-11-20T11:13:19Z`
- Expires At: `2027-02-18T11:12:33Z` (actual GitHub response)
- Storage Mode: SINGLE
- Original File: `ndk-r28c-arm64-api35-sysroot.tar.xz`
- Original Size: `8619872` bytes
- Original SHA256: `466450d800b12146db0b2b633793e1cda723c50d8fdfea020a1bd8356c036489`
- Part Count: 1
- Source: existing verified NDK r28c Run `39019800471`; NO upstream download; source SHA256 `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`
- Requested retention-days: 400; actual expiry above governs

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android NDK ARM64 API35 sysroot | r28c-api35-v1 | Android API35 / Linux | AArch64 target, any host | `ndk-r28c-arm64-api35-sysroot.tar.xz` | `466450d800b12146db0b2b633793e1cda723c50d8fdfea020a1bd8356c036489` |

Includes NDK headers, libc++ headers, ARM64 target support libraries and API35 link stubs; not Android runtime libraries. Per-file hashes in MANIFEST.json. Compiler/LLD separately cached in Run 39121838147. All files are public toolchain files; no private target or reconstructed source is uploaded.


## Artifact Record: unluac pinned source and Java bytecode 20261121

Artifact Name: unluac-9c59af46483a-java-any
Artifact ID: 14691304567
Run ID: 44866037342
Workflow: .github/workflows/luasafe-semantic-tools-20261121.yml
File: unluac-9c59af46483a-java-any.zip
Size: 448958
SHA256: add3c8a809485b51e69e57b9e026c4fd3e0be7c8e4b1578bbebe629d7b50d045
Created At: 2026-11-21T04:25:35Z
Expires At: 2027-02-19T04:25:26Z
Storage Mode: SINGLE
Original File: unluac-9c59af46483a.jar + pinned source tar.gz
Original Size: 767356
Original SHA256: per-member table below
Part Count: 1

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| unluac JAR | 9c59af46483a932a47224bf2ac84ad8a63094da5 | Java 25 class69 | Any | unluac-9c59af46483a.jar | 360f2020a6b9602ffa6f29d4f16c7886551c8f819abfba80232fe814568b40a7 |
| unluac source | 9c59af46483a932a47224bf2ac84ad8a63094da5 | Java source | Any | unluac-9c59af46483a-source.tar.gz | a45b975ab54a159d13baa48180fdf0387c5ca159dd79f39e44b86add0fbf89d2 |

Requested retention 400 days; actual expires_at above. Jar was compiled by runner default Java25. For older runtimes, reuse the included source and compile locally; do not download upstream again. The LuaSafe semantic reconstruction task rebuilt it with the installed Java21 compiler module.


## Artifact Record: Android NDK ARM64 unwind link support r28c-unwind-v1 (2026-11-21)

- Artifact Name: `ndk-r28c-arm64-unwind-v1`
- Artifact ID: `14692642171`
- Run ID: `44867458349`
- Workflow: `.github/workflows/cache-ndk-arm64-unwind-20261121.yml`
- File: `ndk-r28c-arm64-unwind-v1.zip`
- Size: `79297`
- SHA256: `sha256:de49283229c7421da3e0d5cd69704b3de0f33a6f753b7ea608a6ac77519b255b`
- Created At: `2026-11-21T04:43:16Z`
- Expires At: `2027-02-19T04:43:05Z`
- Storage Mode: `SINGLE`
- Original File: `ndk-r28c-arm64-unwind.tar.xz`
- Original Size: `77324`
- Original SHA256: `45c18212fd4eb70ebd5227e5ce36a9f88507b81299b59e969b200c4057d9413c`
- Part Count: `1`

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Android NDK ARM64 link support | r28c-unwind-v1 | Android / Linux | AArch64 target | `ndk-clang/lib/aarch64-unknown-linux-musl/libunwind.a` | `4eee3306883d27c9fb3d296995d06bd7ca33b8378641a51aaaa9fd1d822ef914` |
| Android NDK ARM64 link support | r28c-unwind-v1 | Android / Linux | AArch64 target | `ndk-clang/lib/clang/19/lib/linux/aarch64/libunwind.a` | `cee1176cb585dbd90891470f8c40ae913922515edb225698d819290fc0132787` |
| Android NDK ARM64 link support | r28c-unwind-v1 | Android / Linux | AArch64 target | `ndk-clang/lib/clang/19/lib/linux/aarch64/libatomic.a` | `64247f041b2bab4fc609e5189e9e19f67810a20f2ebec7c86654160ab22e8de1` |

Source: verified existing NDK Run 39019800471, SHA256 `dfb20d396df28ca02a8c708314b814a4d961dc9074f9a161932746f815aa552f`; no upstream download. Requested retention 400 days; use actual expires_at above. Complements compiler Run 39121838147 and sysroot Run 44725688545. Contains only public toolchain files; no private sample or reconstructed program.

## AOSP Clang 12.0.5 — AOSP r416183b / build 7284624 — Linux AArch64/glibc

- Name: `AOSP Clang 12.0.5 Linux ARM64`
- Version: `12.0.5-r416183b-7284624`
- Platform: `Linux / glibc (not Android/Bionic)`
- Architecture: `AArch64 host; code generation AArch64/ARM/BPF/X86`
- Repository: `jepede/build-aosp-clang`
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64.yml`
- Run ID: `44970015495`; Run URL: https://github.com/jepede/build-aosp-clang/actions/runs/44970015495
- Workflow commit: `7e85a694acf84f7ef9138edd01850d310baf61a8`
- Conclusion: `success` (2,613 Ninja targets, 84/84 smoke checks)
- Storage Mode: `SPLIT` (1 raw part plus separate manifest artifact); Part Count: `1`
- Original File: `aosp-clang-r416183b-7284624-linux-aarch64.tar.xz`
- Original Size: `92199348` bytes
- Original SHA256: `5d9d615c0a39c606ba2cc2f28e5f579b17f194b8c15c66fe581ce201890eca31`
- Built with GNU/Linux AArch64/glibc 2.35; ELF uses `/lib/ld-linux-aarch64.so.1` and requires GLIBC symbols up to 2.34 (verified from extracted binaries). This is not an Android/Bionic executable.
- Original archive, individual raw part, outer Artifact ZIPs verified by SHA256 locally on 2026-11-22; extracted archive checked for required tools, AArch64 ELF, CFI blacklist file.
- GitHub retention-days requested `400`, but repository effective limit `90`; actual `expires_at` reported by GitHub is authoritative: `2027-02-20T01:08:19Z`.
- Source pins:
  - `llvm-project` `c935d99d7cf2016289302412d708641d52d2f7ee`
  - `llvm_android` `07e984be2f6074fb044e0ae06b9027f350fe8844`
  - `toolchain-utils` `f5cc9231be5ecd6d0159b352dfb014926bfa77e6`

### Contents

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| Clang/Clang++ 12.0.5 + LLD 12.0.5 + LLVM binutils + resource headers | 12.0.5 / 7284624 | Linux / glibc | AArch64 | `clang-r416183b-linux-aarch64/` in `aosp-clang-r416183b-7284624-linux-aarch64.tar.xz` | `5d9d615c0a39c606ba2cc2f28e5f579b17f194b8c15c66fe581ce201890eca31` |

### Artifacts

| Part | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Artifact ZIP Size | Artifact ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| 1/1 | `aosp-clang-r416183b-linux-aarch64-part-00` | `14734680922` | `44970015495` | `aosp-clang-r416183b-7284624-linux-aarch64.tar.xz.part.00` | `92199348` | `5d9d615c0a39c606ba2cc2f28e5f579b17f194b8c15c66fe581ce201890eca31` | `92199574` | `a59ea83680dee0a95ea8996a057f7d084b66c1757c1701d21cf8443c302c23c4` | `2026-11-22T01:43:00Z` | `2027-02-20T01:08:19Z` |
| Manifest | `aosp-clang-r416183b-linux-aarch64-manifest` | `14733959171` | `44970015495` | `*.tar.xz.sha256`, `*.tar.xz.parts.sha256`, `*.tar.xz.size` | `883` (ZIP) | N/A | `883` | `e37a857fc0aabd56770ec43536c54d0374d7c448cf2af5e5492c47a4e6bfb5b3` | `2026-11-22T01:42:57Z` | `2027-02-20T01:08:19Z` |
| Evidence | `aosp-clang-r416183b-linux-arm64-build-evidence` | `14734725810` | `44970015495` | `build-linux-arm64.log`, `BUILD_INFO.json`, `smoke-results.json`, `CMakeCache.txt`, `patch-manager.log` | `65151` (ZIP) | N/A | `65151` | `ee6281e2e1ddb72179a281f57febe2030a898249434518e42dfa4a2af4231b0b` | `2026-11-22T01:43:02Z` | `2027-02-20T01:08:19Z` |

### Restore

Call `download_workflow_artifact` for Artifact ID `14733959171` (manifest) and `14734680922` (part 00); do not re-download from upstream source when unexpired. Verify both outer ZIP SHA256 checksums above, extract their contents to the same directory, then:

```sh
base=aosp-clang-r416183b-7284624-linux-aarch64.tar.xz
sha256sum -c "$base.parts.sha256"
cat "$base".part.* > "$base"
test "$(stat -c%s "$base")" = "$(cat "$base.size")"
sha256sum -c "$base.sha256"
tar -xf "$base"
export PATH="$PWD/clang-r416183b-linux-aarch64/bin:$PATH"
clang --version
ld.lld --version
```

Check Artifact existence and actual `expires_at` before reuse. On Linux AArch64/glibc with compatible standard libraries, run the smoke-test script from `jepede/build-aosp-clang` to reproduce all 84 checks.


## Artifact Record: AOSP Clang 14.0.7 Linux ARM64 (2026-11-22)
- Name: `AOSP Clang 14.0.7 Linux ARM64`
- Version: `14.0.7-r450784e-8508608`
- Platform: Linux / glibc 2.35
- Architecture: native AArch64; not Android/Bionic
- Run ID: `44999143557`; https://github.com/jepede/build-aosp-clang/actions/runs/44999143557
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64-multi.yml`
- Source Lock: `source-locks/r450784e.json`
- llvm-project SHA: `4c603efb0cca074e9238af8b4106c30add4418f6`
- llvm_android SHA: `207c6bec0197283db14f4ab1b52c4f062aaa050e`
- toolchain-utils SHA: `c9cb1157f1f9cc5cd081941ba83c8d63657160d0`
- Official Manifest SHA256: `dfee93dc7eafbec5e1cf9c2ce9ad6ba48c610196602a8184355293d77af64b8b`
- Storage Mode: `SPLIT`
- Original File: `aosp-clang-r450784e-8508608-linux-aarch64.tar.xz`
- Original Size: `103131080` bytes
- Original SHA256: `8a825818fdabf54c6433020b028dd3fb59e7992b4556c030936873a84c9c11ad`
- Part Count: `2`
- Created At: `2026-11-22T08:37:19Z` (manifest); per-part below
- Expires At: `2027-02-20T07:38:21Z` (actual GitHub API; repository limited 400-day request to 90 days)
- Verified: all 4 outer ZIP SHA256 values equal GitHub API digests; part raw SHA256/size check against downloadable manifest; 2-part reconstructed XZ matches original SHA256 and size; TAR decompression succeeds; 16 native AArch64 ELF binaries have Linux/glibc `/lib/ld-linux-aarch64.so.1` loader. `BUILD_INFO.json` matches immutable source locks and glibc 2.35; 84/84 smoke checks passed including LLVM AArch64/ARM/BPF/X86 targets, C/C++ execution, LLD, llvm-ar/nm/objdump/objcopy, full/thin LTO+CFI.

| Kind | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| part-00 | `aosp-clang-r450784e-linux-aarch64-part-00` | `14746758395` | `44999143557` | `aosp-clang-r450784e-8508608-linux-aarch64.tar.xz.part.00` | 99614720 | `44c675f087927491cbe45a7a76d9e21721d42e015c0a6b95a7ff527f831e4f3c` | 99614946 | `c5a0931a2e6f0a2d8262905c2533d54d8d178c443d75842d925e8a0b8353fd12` | `2026-11-22T08:37:22Z` | `2027-02-20T07:38:21Z` |
| part-01 | `aosp-clang-r450784e-linux-aarch64-part-01` | `14747085806` | `44999143557` | `aosp-clang-r450784e-8508608-linux-aarch64.tar.xz.part.01` | 3516360 | `2ae7271212162a9f22d43d02af23bc179b371a92158c5113d973b5d916add6b3` | 3516586 | `aa4e0b3494e1b59465e0bbd6688556dba5cc934814355ee20c7dfd8f07857352` | `2026-11-22T08:37:23Z` | `2027-02-20T07:38:21Z` |
| manifest | `aosp-clang-r450784e-linux-aarch64-manifest` | `14746813443` | `44999143557` | GitHub ZIP | — | — | 1007 | `85391989a719f3f1de93248f64c66adc446de5ab40376a97a3f0acfb98bba98a` | `2026-11-22T08:37:19Z` | `2027-02-20T07:38:21Z` |
| evidence | `aosp-clang-r450784e-linux-aarch64-evidence` | `14746808337` | `44999143557` | GitHub ZIP | — | — | 86943 | `f30d828eb427791d4b4c045788ab0a4b82f0592a26b10a2247f2b0b0331a72fc` | `2026-11-22T08:37:25Z` | `2027-02-20T07:38:21Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| `llvm-symbolizer` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-symbolizer` | `9ca1e2cc946ed0da286560f3c7531929c6426162a6dcce5dc22147fefb61b07d` |
| `llvm-readobj` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-readobj` | `3ec8e1f05731be3d815e1bbde0953051ab235878ab7aeecc1853c278e7a65a01` |
| `lld` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/lld` | `1f77b1c3edc37325b6143f871230570b2f22050782293017d58dc3cbdb6890c2` |
| `clang` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/clang` | `9fe3b58b6fd72b84405613884d33ebf7c23c901ad84b3d60e5fd86a59a80883b` |
| `llvm-cov` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-cov` | `3d27948abd6eb9272588e6347d17568457960759fb246d6cb75fa74323da2132` |
| `llc` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llc` | `05ad0a925b71119dd6b62d16a88525100e0d3affb995dad89469e8afaa63dc7b` |
| `llvm-objcopy` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-objcopy` | `cb674e824e2d00552b81212797960f97e27406b7fbc39be41e2d4accb68c5b27` |
| `llvm-dis` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-dis` | `d1eb96b7b00b3e506f5f4ca800aaf9b9356758384035ba28e376e4458c59ad2d` |
| `opt` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/opt` | `4be15b784a76b5a25b5c99d80e9e37c6e97e2194d4ec4f193e655142289f79f5` |
| `llvm-strings` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-strings` | `5f79ab8e1139a6ec3d921bf9df8d2d8c168c4245afe0f640c4cbff7721ce63eb` |
| `llvm-nm` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-nm` | `4bc47855d9b3842a09c8e8e86d1f4ad758687f9672b8e477932ed4e947b11e67` |
| `llvm-size` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-size` | `a3a94a58144cbf75083a450c3d80587d084341dab66baad6352bc48b191519d3` |
| `llvm-ar` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-ar` | `6201c589b375d27a457d1df630c5ca8d758a43775165cb7e4590a8c4917709d4` |
| `llvm-link` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-link` | `3d07dd2988a00b0658b4409d46f5fd88852ab6f97f647aa2f5723edf2389ede2` |
| `llvm-profdata` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-profdata` | `9f3385f1c19a6dafa28ae1317e27211c913ccdd6e6b4acee2ab33a5056ef8100` |
| `llvm-objdump` | `14.0.7` | Linux / glibc | AArch64 | `clang-r450784e-linux-aarch64/bin/llvm-objdump` | `73a83ac80eb0a21208df9b2b8dd3747a37fb73afcc9bfef3b5edb7ea69711bb7` |

Restore on Linux AArch64 with GitHub CLI: download the 3 named Artifacts `aosp-clang-r450784e-linux-aarch64-manifest`, `...-part-00`, `...-part-01` from Run `44999143557`; run `sha256sum -c aosp-clang-r450784e-8508608-linux-aarch64.tar.xz.parts.sha256`, concatenate both `.part.00`/`.part.01`, check `sha256sum -c aosp-clang-r450784e-8508608-linux-aarch64.tar.xz.sha256` and `.size`, then `tar -xJf aosp-clang-r450784e-8508608-linux-aarch64.tar.xz`. Repeat only if cache expired or corrupted. 

## Artifact Record: AOSP Clang 17.0.2 Linux ARM64 (2026-11-22)
- Name: `AOSP Clang 17.0.2 Linux ARM64`
- Version: `17.0.2-r487747c-10087095`
- Platform: Linux / glibc 2.35
- Architecture: native AArch64; not Android/Bionic
- Run ID: `44999143557`; https://github.com/jepede/build-aosp-clang/actions/runs/44999143557
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64-multi.yml`
- Source Lock: `source-locks/r487747c.json`
- llvm-project SHA: `d9f89f4d16663d5012e5c09495f3b30ece3d2362`
- llvm_android SHA: `8443a75fcd5c80245b194f6510b98a11098fe7fe`
- toolchain-utils SHA: `584b8e46d146a2bcfeffd64448a2d8e92904168d`
- Official Manifest SHA256: `de574a9a4e03f46ad8ad83fbe3bdc7ade5a8599d1031481bb1dc1d4e3bf9de92`
- Storage Mode: `SPLIT`
- Original File: `aosp-clang-r487747c-10087095-linux-aarch64.tar.xz`
- Original Size: `110287280` bytes
- Original SHA256: `bb269c5d477977ace1cccf73d91e81138ee9387c790da6a3e34cea632e509986`
- Part Count: `2`
- Created At: `2026-11-22T08:46:23Z` (manifest); per-part below
- Expires At: `2027-02-20T07:38:21Z` (actual GitHub API; repository limited 400-day request to 90 days)
- Verified: all 4 outer ZIP SHA256 values equal GitHub API digests; part raw SHA256/size check against downloadable manifest; 2-part reconstructed XZ matches original SHA256 and size; TAR decompression succeeds; 16 native AArch64 ELF binaries have Linux/glibc `/lib/ld-linux-aarch64.so.1` loader. `BUILD_INFO.json` matches immutable source locks and glibc 2.35; 84/84 smoke checks passed including LLVM AArch64/ARM/BPF/X86 targets, C/C++ execution, LLD, llvm-ar/nm/objdump/objcopy, full/thin LTO+CFI.

| Kind | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| part-00 | `aosp-clang-r487747c-linux-aarch64-part-00` | `14746869249` | `44999143557` | `aosp-clang-r487747c-10087095-linux-aarch64.tar.xz.part.00` | 99614720 | `10ae2832c8522c3f2fb3d5cac9113d54324d935ef5b0d9de7f5a9a8fbf3f55eb` | 99614948 | `697af9b4a6848c0b7146143e1c87fedf2af45a3914212de43e559729831a2ab3` | `2026-11-22T08:46:26Z` | `2027-02-20T07:38:21Z` |
| part-01 | `aosp-clang-r487747c-linux-aarch64-part-01` | `14747510543` | `44999143557` | `aosp-clang-r487747c-10087095-linux-aarch64.tar.xz.part.01` | 10672560 | `ee8c8bb367cb0f470f8ecf94a1def1d0d432a0e3e08b431f3eb088ab30006524` | 10672788 | `4a9b54fe7f5b4a9986119b7b5b319c32d3eec37630d9d402f472d1782ba0b215` | `2026-11-22T08:46:28Z` | `2027-02-20T07:38:21Z` |
| manifest | `aosp-clang-r487747c-linux-aarch64-manifest` | `14746849415` | `44999143557` | GitHub ZIP | — | — | 1016 | `c14ddfe8bec67258430c73b6d89af6ae3ebedd2cb0d2aaf40374dd45887d47fc` | `2026-11-22T08:46:23Z` | `2027-02-20T07:38:21Z` |
| evidence | `aosp-clang-r487747c-linux-aarch64-evidence` | `14747525514` | `44999143557` | GitHub ZIP | — | — | 73788 | `236cc6be9903ef9326c56d4c46be6100784408c6fa87157cba099f4fdd3a4a4f` | `2026-11-22T08:46:30Z` | `2027-02-20T07:38:21Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| `llvm-symbolizer` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-symbolizer` | `0494300ecdc7b6029e8a0f844e6fe8f6f2eb287e65656ebef2ec0ad13544947c` |
| `llvm-readobj` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-readobj` | `b16a02f2ae00421ac2c5e8272f1e227c849f43f80791e4bbd81e716c5504f5ce` |
| `lld` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/lld` | `6a1d0a76a150586927724a59949cc89673b2119a9c86d49bd227f75f4d6b48fb` |
| `clang` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/clang` | `a15a5fb4856b34718319bf49e6e9a5c1364a68cb16a4f336e2edd77b8c26df5a` |
| `llvm-cov` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-cov` | `ad7761be05550ba26ca6f22c89b7e11b1f233caa3a2810ab502fe95e3bc2031b` |
| `llc` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llc` | `b77a7de849bc26e98c1803b6166fcba797d78b0d860ec262261785c8d8878732` |
| `llvm-objcopy` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-objcopy` | `0c39beda1785472952212502d266573b95863b3b524c5a4af3dc2c0df695fab2` |
| `llvm-dis` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-dis` | `8de28916948d8df614636f3d09fbb032b5fa077ca470bf65974f8650375b5c78` |
| `opt` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/opt` | `69668fd00c734d5bac0544f62e9683c5c5d8ca36eb8056193e54e12171ed5fff` |
| `llvm-strings` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-strings` | `20bd6bb4a17e3177611b53ba18f2d5c41768496c64ac47e8de7fce7b67e437f5` |
| `llvm-nm` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-nm` | `0a543abb606835d96a847845cd5e8d6a5e00d7471ff35086e739a31000392496` |
| `llvm-size` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-size` | `39b5cfae3b70188fa2000c9cca989fe33883e723df8ef488532643315078b2be` |
| `llvm-ar` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-ar` | `f853ece38552b2d763d25d430a9277e763425de56a3b378406801df76132b859` |
| `llvm-link` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-link` | `2e4686be901d96ac822b00232624b1fae52a42027d2ffc6c64f80924071da733` |
| `llvm-profdata` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-profdata` | `23c74b1a8ce8242ce4682d3900c9340e7838f2175883172b55bc0815541fdf11` |
| `llvm-objdump` | `17.0.2` | Linux / glibc | AArch64 | `clang-r487747c-linux-aarch64/bin/llvm-objdump` | `27ae09aa35fce210bbfff2178a69c8ee38128eec8f0face63eb6625f746d2baa` |

Restore on Linux AArch64 with GitHub CLI: download the 3 named Artifacts `aosp-clang-r487747c-linux-aarch64-manifest`, `...-part-00`, `...-part-01` from Run `44999143557`; run `sha256sum -c aosp-clang-r487747c-10087095-linux-aarch64.tar.xz.parts.sha256`, concatenate both `.part.00`/`.part.01`, check `sha256sum -c aosp-clang-r487747c-10087095-linux-aarch64.tar.xz.sha256` and `.size`, then `tar -xJf aosp-clang-r487747c-10087095-linux-aarch64.tar.xz`. Repeat only if cache expired or corrupted. 

## Artifact Record: AOSP Clang 18.0.0 Linux ARM64 (2026-11-22)
- Name: `AOSP Clang 18.0.0 Linux ARM64`
- Version: `18.0.0-r510928-11368308`
- Platform: Linux / glibc 2.35
- Architecture: native AArch64; not Android/Bionic
- Run ID: `44999143557`; https://github.com/jepede/build-aosp-clang/actions/runs/44999143557
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64-multi.yml`
- Source Lock: `source-locks/r510928.json`
- llvm-project SHA: `477610d4d0d988e69dbc3fae4fe86bff3f07f2b5`
- llvm_android SHA: `32255e163e2fad02be80c2308344c9f9b5acc7ed`
- toolchain-utils SHA: `8eed62767c6a80c3c26359d38d4961069da83813`
- Official Manifest SHA256: `3a800a445142b3f7cc1d027e51070c3da4824407efe763cd1ff443c2f464a791`
- Storage Mode: `SPLIT`
- Original File: `aosp-clang-r510928-11368308-linux-aarch64.tar.xz`
- Original Size: `112869784` bytes
- Original SHA256: `f0dcd5a6d6fc16fd050cae7f30e112d19eab44fd505ee05f4934bff5815d8f90`
- Part Count: `2`
- Created At: `2026-11-22T08:48:15Z` (manifest); per-part below
- Expires At: `2027-02-20T07:38:21Z` (actual GitHub API; repository limited 400-day request to 90 days)
- Verified: all 4 outer ZIP SHA256 values equal GitHub API digests; part raw SHA256/size check against downloadable manifest; 2-part reconstructed XZ matches original SHA256 and size; TAR decompression succeeds; 16 native AArch64 ELF binaries have Linux/glibc `/lib/ld-linux-aarch64.so.1` loader. `BUILD_INFO.json` matches immutable source locks and glibc 2.35; 84/84 smoke checks passed including LLVM AArch64/ARM/BPF/X86 targets, C/C++ execution, LLD, llvm-ar/nm/objdump/objcopy, full/thin LTO+CFI.

| Kind | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| part-00 | `aosp-clang-r510928-linux-aarch64-part-00` | `14746963870` | `44999143557` | `aosp-clang-r510928-11368308-linux-aarch64.tar.xz.part.00` | 99614720 | `8995d656a2278233876bea200464b069a1126ee8b34abcc8f6af79477857d864` | 99614946 | `0eef8f1b0e6de383076fcadef376e32b7437a706244f6931b928d4ceb71f8863` | `2026-11-22T08:48:17Z` | `2027-02-20T07:38:21Z` |
| part-01 | `aosp-clang-r510928-linux-aarch64-part-01` | `14746924241` | `44999143557` | `aosp-clang-r510928-11368308-linux-aarch64.tar.xz.part.01` | 13255064 | `0cd59cda59de9ce67aedaf84691030af9fe2304dbc94d9b68fe9f0f2c2311fc1` | 13255290 | `98c871b66ffbda57e47d7fb62bafdf26cdd8a0056c8138ff3ed933763974cc14` | `2026-11-22T08:48:20Z` | `2027-02-20T07:38:21Z` |
| manifest | `aosp-clang-r510928-linux-aarch64-manifest` | `14746884579` | `44999143557` | GitHub ZIP | — | — | 1007 | `64424b6f2f3dfa93d62f2ff89cfd9a8d6853563393ad90441a7c71e40214f1f7` | `2026-11-22T08:48:15Z` | `2027-02-20T07:38:21Z` |
| evidence | `aosp-clang-r510928-linux-aarch64-evidence` | `14746904405` | `44999143557` | GitHub ZIP | — | — | 74411 | `5d282dfe819dcf7d16f960978ba25545019aa2a041b547d7f59baa3ca3c06c5b` | `2026-11-22T08:48:22Z` | `2027-02-20T07:38:21Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| `llvm-symbolizer` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-symbolizer` | `78c26d7c62861ce06bc640be8189040b7bec698062aac59e4ea210ba872f4348` |
| `llvm-readobj` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-readobj` | `3100e1872dc9eb1aa6004fc403c7f34ff901d16b21dd664701fef89a8e70084c` |
| `lld` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/lld` | `37dd26560cc6f2ca6e94fee53b006cd97e8e21aaea641ac54a134633e0923b5b` |
| `clang` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/clang` | `c1a65c5fb62fdcba505e79c975c2640f0afabbf43ab317badc8a48d5dbfe86c3` |
| `llvm-cov` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-cov` | `ee9f2dd3e98b023efa72c73f33a625cc297e62e997f4d83084acb11c0a53eb06` |
| `llc` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llc` | `6b23864f5dfb90db7d3a2283e084ac94635a062cb754b8f4f2f4ca803b622baa` |
| `llvm-objcopy` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-objcopy` | `f756c91e15f953b6d10c35b1c792088cd21003397fbb298286388304203c6964` |
| `llvm-dis` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-dis` | `7621fa5c1f3565f8e6c17b02f6335cbfd73894c678c81d94f2c3cef6b66edd9f` |
| `opt` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/opt` | `e7093cb5d22988ea80f42ca23d1d923448c8ca8e498f852860f08b9331b14d48` |
| `llvm-strings` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-strings` | `71b1e78b315a8cb4fff6e5bd41592e4a6e06504db0891d36db806b1017351a98` |
| `llvm-nm` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-nm` | `45f377d49720cc799ebfbba239db2d66d093f610599ea27212ebfb9ae80de8cd` |
| `llvm-size` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-size` | `cfdce0bd7e36f4d21ff36af768d41f75f83ba2cfb64c8be7b2186016debc121e` |
| `llvm-ar` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-ar` | `0c3f70eb8d417dfc34c4c50d646d608b8ed6a5f0fad38813a6ca239917ae843c` |
| `llvm-link` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-link` | `242505dc726e25ab7f7cd30d0b79763e8a8c467942a4b0a54a178fcccff0ae5b` |
| `llvm-profdata` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-profdata` | `afb2470fefa2363e036234fadc29e4adc844c11cb4b4b5def13e12fe82d81ee1` |
| `llvm-objdump` | `18.0.0` | Linux / glibc | AArch64 | `clang-r510928-linux-aarch64/bin/llvm-objdump` | `4cf8988d0509ad22a8009f0acffa082a4bb691938a94985d0795c1ac895184de` |

Restore on Linux AArch64 with GitHub CLI: download the 3 named Artifacts `aosp-clang-r510928-linux-aarch64-manifest`, `...-part-00`, `...-part-01` from Run `44999143557`; run `sha256sum -c aosp-clang-r510928-11368308-linux-aarch64.tar.xz.parts.sha256`, concatenate both `.part.00`/`.part.01`, check `sha256sum -c aosp-clang-r510928-11368308-linux-aarch64.tar.xz.sha256` and `.size`, then `tar -xJf aosp-clang-r510928-11368308-linux-aarch64.tar.xz`. Repeat only if cache expired or corrupted. 

## Artifact Record: AOSP Clang 19.0.1 Linux ARM64 (2026-11-22)
- Name: `AOSP Clang 19.0.1 Linux ARM64`
- Version: `19.0.1-r536225-12833971`
- Platform: Linux / glibc 2.35
- Architecture: native AArch64; not Android/Bionic
- Run ID: `44999143557`; https://github.com/jepede/build-aosp-clang/actions/runs/44999143557
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64-multi.yml`
- Source Lock: `source-locks/r536225.json`
- llvm-project SHA: `b3a530ec6537146650e42be89f1089e9a3588460`
- llvm_android SHA: `43ef7af1325b43e13d926d74a89741d4ace5fcf8`
- toolchain-utils SHA: `760c253c1ed00ce9abd48f8546f08516e57485fe`
- Official Manifest SHA256: `55a69b9d07388f2f834c211481c3a5a687b9eabfd438a9644faabd976203feb5`
- Storage Mode: `SPLIT`
- Original File: `aosp-clang-r536225-12833971-linux-aarch64.tar.xz`
- Original Size: `123311708` bytes
- Original SHA256: `fd240d1af741e0ee748807a89cd4205b0f0df09630f2cd8ea6681822d583b047`
- Part Count: `2`
- Created At: `2026-11-22T08:51:24Z` (manifest); per-part below
- Expires At: `2027-02-20T07:38:21Z` (actual GitHub API; repository limited 400-day request to 90 days)
- Verified: all 4 outer ZIP SHA256 values equal GitHub API digests; part raw SHA256/size check against downloadable manifest; 2-part reconstructed XZ matches original SHA256 and size; TAR decompression succeeds; 16 native AArch64 ELF binaries have Linux/glibc `/lib/ld-linux-aarch64.so.1` loader. `BUILD_INFO.json` matches immutable source locks and glibc 2.35; 84/84 smoke checks passed including LLVM AArch64/ARM/BPF/X86 targets, C/C++ execution, LLD, llvm-ar/nm/objdump/objcopy, full/thin LTO+CFI.

| Kind | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| part-00 | `aosp-clang-r536225-linux-aarch64-part-00` | `14747635907` | `44999143557` | `aosp-clang-r536225-12833971-linux-aarch64.tar.xz.part.00` | 99614720 | `8f12ae6fb2c19bf8d082b5d77acf2e75a95c52f6ffd512a3e9be8cd31343fd57` | 99614946 | `c19b0d387edd59285a8df3cc36f5e923e6fdfff91cb44e2f9e94c1475ebea875` | `2026-11-22T08:51:27Z` | `2027-02-20T07:38:21Z` |
| part-01 | `aosp-clang-r536225-linux-aarch64-part-01` | `14747556124` | `44999143557` | `aosp-clang-r536225-12833971-linux-aarch64.tar.xz.part.01` | 23696988 | `f934549493c4132e6998eb0680c6576bee8fe57ee8bbf91ea389f1ad7c26a978` | 23697214 | `7db58919c908b8f068b37019284dcb6971e1421db943c62f655212fda91199c4` | `2026-11-22T08:51:29Z` | `2027-02-20T07:38:21Z` |
| manifest | `aosp-clang-r536225-linux-aarch64-manifest` | `14747890276` | `44999143557` | GitHub ZIP | — | — | 1007 | `6edc8b845dca35b5f7f44b8e96d6855a533975316509079f8ad1f0d7a16b799b` | `2026-11-22T08:51:24Z` | `2027-02-20T07:38:21Z` |
| evidence | `aosp-clang-r536225-linux-aarch64-evidence` | `14747391591` | `44999143557` | GitHub ZIP | — | — | 77854 | `c958de7ca3172160591f07d9a81d5dfe3aa831b8cffdcf6b571aa9b7f5ef80a2` | `2026-11-22T08:51:31Z` | `2027-02-20T07:38:21Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| `llvm-symbolizer` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-symbolizer` | `e6f29474551a9d6c243a9c40dfae2e48b5383525f2a1f21af2c12cffe78d9dce` |
| `llvm-readobj` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-readobj` | `68467464616df01ce75924a47859fb49ba8164c393ccebafe39f7b26d9493865` |
| `lld` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/lld` | `63bbc2b00b5e487b0a132651646418acb904711e388b679b730c44f0407349bc` |
| `clang` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/clang` | `3a23a008189e20176186bc0c7d06ca89ad6439f953acab7cc2fa025697391bcf` |
| `llvm-cov` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-cov` | `6bc107eef85fdd0804f3fa87db337cf764ee9af855db4c3f664b6354a1951e54` |
| `llc` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llc` | `1163f49b00d8638b7ad4acec9dee3e1d32a493677aad520ea7e3b2d9c6da1b98` |
| `llvm-objcopy` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-objcopy` | `d756875785241ebc27755ac8aee2bf3385c46a1645b3f82fd2f5081293db85a9` |
| `llvm-dis` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-dis` | `7e4dc595b5f5f428eebaae3e96454378699fd8df1c8e506224f4ab68571c2bb7` |
| `opt` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/opt` | `f34186d293c66ba6d75a6172d761fd6164a9e8c42aa552dadcb68dd6f7999692` |
| `llvm-strings` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-strings` | `a460048aaf7001485f45a03250a01c034ee369494df9517e887442f60c223eef` |
| `llvm-nm` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-nm` | `9ce1a463db34f52c578d140886aba7dcb214570bba25c7f3c6a448a037932535` |
| `llvm-size` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-size` | `d85bd48c7a1e7845ae406aab122bf55be8d6adacc2100c11c1fe393fd89df10c` |
| `llvm-ar` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-ar` | `e089da36ccb2afdf80e49321f81e6d8ec1287db91e4f5e0eb25ace230b75d2c7` |
| `llvm-link` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-link` | `05a6cd4f62e3f925f293b17fde528050e1c54266e0c1fa84e0f1e48a19198618` |
| `llvm-profdata` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-profdata` | `babe7161ad11637b7eda085e23e394f566bf6812f108099163e44da006e955e8` |
| `llvm-objdump` | `19.0.1` | Linux / glibc | AArch64 | `clang-r536225-linux-aarch64/bin/llvm-objdump` | `c66b3691dd21edf84558f4b754e766beb23122b69afa7f7f8980f88b5025faab` |

Restore on Linux AArch64 with GitHub CLI: download the 3 named Artifacts `aosp-clang-r536225-linux-aarch64-manifest`, `...-part-00`, `...-part-01` from Run `44999143557`; run `sha256sum -c aosp-clang-r536225-12833971-linux-aarch64.tar.xz.parts.sha256`, concatenate both `.part.00`/`.part.01`, check `sha256sum -c aosp-clang-r536225-12833971-linux-aarch64.tar.xz.sha256` and `.size`, then `tar -xJf aosp-clang-r536225-12833971-linux-aarch64.tar.xz`. Repeat only if cache expired or corrupted. 

## Artifact Record: AOSP Clang 22.0.1 Linux ARM64 (2026-11-22)
- Name: `AOSP Clang 22.0.1 Linux ARM64`
- Version: `22.0.1-r584948c-15323222`
- Platform: Linux / glibc 2.35
- Architecture: native AArch64; not Android/Bionic
- Run ID: `44999143557`; https://github.com/jepede/build-aosp-clang/actions/runs/44999143557
- Workflow: `.github/workflows/build-aosp-clang-linux-arm64-multi.yml`
- Source Lock: `source-locks/r584948c.json`
- llvm-project SHA: `2d65e4108033380e6fe8e08b1f1826cd2bfb0c99`
- llvm_android SHA: `3d140cfa9eff0772fb63084a8313cdf144d1a2dc`
- toolchain-utils SHA: `9b4f94761eea83b6edd1b59f485cddff6bd01b38`
- Official Manifest SHA256: `7b0f0e2efb697612b6226ed78752f209287ff10a8ab486b22ff725246b5c575b`
- Storage Mode: `SPLIT`
- Original File: `aosp-clang-r584948c-15323222-linux-aarch64.tar.xz`
- Original Size: `134384844` bytes
- Original SHA256: `f1bc84005936d0f87b628b937557e7e85365c0573daed7c812c0598b5c6a8869`
- Part Count: `2`
- Created At: `2026-11-22T09:04:43Z` (manifest); per-part below
- Expires At: `2027-02-20T07:38:21Z` (actual GitHub API; repository limited 400-day request to 90 days)
- Verified: all 4 outer ZIP SHA256 values equal GitHub API digests; part raw SHA256/size check against downloadable manifest; 2-part reconstructed XZ matches original SHA256 and size; TAR decompression succeeds; 16 native AArch64 ELF binaries have Linux/glibc `/lib/ld-linux-aarch64.so.1` loader. `BUILD_INFO.json` matches immutable source locks and glibc 2.35; 84/84 smoke checks passed including LLVM AArch64/ARM/BPF/X86 targets, C/C++ execution, LLD, llvm-ar/nm/objdump/objcopy, full/thin LTO+CFI.

| Kind | Artifact Name | Artifact ID | Run ID | File | Raw Size | Raw SHA256 | Outer ZIP Size | Outer ZIP SHA256 | Created At | Expires At |
|---|---|---:|---:|---|---:|---|---:|---|---|---|
| part-00 | `aosp-clang-r584948c-linux-aarch64-part-00` | `14747752572` | `44999143557` | `aosp-clang-r584948c-15323222-linux-aarch64.tar.xz.part.00` | 99614720 | `88d7187550c0a9d941361b0ca7744305c1bc1d961ed406e39cb9756a8b97e9c8` | 99614948 | `229f8fd2ba562b84dda60f40c37834343fb12c55a856d05380bd464eb446e24d` | `2026-11-22T09:04:45Z` | `2027-02-20T07:38:21Z` |
| part-01 | `aosp-clang-r584948c-linux-aarch64-part-01` | `14747553056` | `44999143557` | `aosp-clang-r584948c-15323222-linux-aarch64.tar.xz.part.01` | 34770124 | `08b6311cdf614205fd5ec37d6619f645a238f30a5ee81233ccbc59ba83e4a515` | 34770352 | `41f29f7f7d9719fbd51abe21d7b7a2eda44dd10304dbdf2fe9accb1442eb7378` | `2026-11-22T09:04:47Z` | `2027-02-20T07:38:21Z` |
| manifest | `aosp-clang-r584948c-linux-aarch64-manifest` | `14747687610` | `44999143557` | GitHub ZIP | — | — | 1016 | `3246e39f5e1746d7430e0f98692231a139e6a4f0a6d1e03622f0abf3d2e9ef73` | `2026-11-22T09:04:43Z` | `2027-02-20T07:38:21Z` |
| evidence | `aosp-clang-r584948c-linux-aarch64-evidence` | `14748235173` | `44999143557` | GitHub ZIP | — | — | 73798 | `6e95cd55dcbb5b0f05841d74d4baa28f6330e80fc3cbaeda8f78ff3abbd753ad` | `2026-11-22T09:04:50Z` | `2027-02-20T07:38:21Z` |

| Name | Version | Platform | Architecture | File/Path | SHA256 |
|---|---|---|---|---|---|
| `llvm-symbolizer` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-symbolizer` | `21b980dd457d94338fc2a42fa1c9ef4418bc26b1fae1b726bfdea926904ef3ea` |
| `llvm-readobj` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-readobj` | `170b2be66394b8750330eebe20e27787ff327e34c35edccc6b305768d080bb42` |
| `lld` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/lld` | `04ce60b78698ad6975416c8b3bf1cb4d43b76ea831038d358bb4df6fd55a8195` |
| `clang` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/clang` | `1ef50d6a8d4b067df0bd0807365617d5a85caa0fda5b1b31b6129a052630b062` |
| `llvm-cov` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-cov` | `76694da7e10773064b5ae84b976128eef7ec4832310cd7d9cbeeb84e24e263d5` |
| `llc` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llc` | `57e0de2df7b0f1c0534b8bdc3299fe0ec7d0f8fe46188e760274464413a4860b` |
| `llvm-objcopy` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-objcopy` | `a82ace3911919c2d9a7789fec2149083875529ab325e58bc7a71b908822c3513` |
| `llvm-dis` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-dis` | `ced529751d6191960125c11c7f40882339f5521922aff5934f8b8f1aa9f1ef25` |
| `opt` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/opt` | `4b57b3fd835f1121a5deb635c324ff7dd523e97ec568143e5ecf06c9304f31df` |
| `llvm-strings` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-strings` | `e2869d36681809298d19a2825fa17056e6c5394a3a897736accdfc52eb6c85f7` |
| `llvm-nm` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-nm` | `b7fcb2836cd620d7b91903552d2d2474d1de7ed3fc408af5e59d416c1f768924` |
| `llvm-size` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-size` | `7a6c10d5c141744b81f12677ddaa0b8a92e727b9b3fd5358389cdd089ec06c02` |
| `llvm-ar` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-ar` | `a668376ec78ca55587d2b65680e8f79bf4c98f05563b6d4e06eec17adba42a0f` |
| `llvm-link` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-link` | `f736c1818066f5fd0802afb42bd41edff874b9981e5446c801487c201cac68f4` |
| `llvm-profdata` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-profdata` | `5ea9d8ae77e2ee04230f4e771369943f19c29a54bb1dcd396b267611737984aa` |
| `llvm-objdump` | `22.0.1` | Linux / glibc | AArch64 | `clang-r584948c-linux-aarch64/bin/llvm-objdump` | `ca515aeaa5365fc6e48bb5c000b4266a383a6b70657b6e805518a7960833fd63` |

Restore on Linux AArch64 with GitHub CLI: download the 3 named Artifacts `aosp-clang-r584948c-linux-aarch64-manifest`, `...-part-00`, `...-part-01` from Run `44999143557`; run `sha256sum -c aosp-clang-r584948c-15323222-linux-aarch64.tar.xz.parts.sha256`, concatenate both `.part.00`/`.part.01`, check `sha256sum -c aosp-clang-r584948c-15323222-linux-aarch64.tar.xz.sha256` and `.size`, then `tar -xJf aosp-clang-r584948c-15323222-linux-aarch64.tar.xz`. Repeat only if cache expired or corrupted. 

