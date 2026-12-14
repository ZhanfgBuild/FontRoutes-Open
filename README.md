# FontRoutes Open

> **Development has moved private.** Active development of this project continues in a private repository. This public repository is kept as a snapshot record; future public updates, when available, will arrive as versioned releases rather than incremental commits.
>
> 本项目的主要开发已转入私有仓库持续进行。本公开仓保留为阶段性快照，后续公开更新将以版本发布形式同步，不再逐提交推送。

Independent, open-input font builder for **OnePlus 13 Full** and **OnePlus 6
Slim** profiles. It does not import source, fonts, releases, ROM files, or Git
history from any private project. Project code is MIT; unmodified font bytes
retain their SIL Open Font License 1.1 and upstream notices. This is not a
vendor product or a drop-in replacement for a private root module.

| Profile | Locked public inputs | Candidate device range |
| --- | --- | --- |
| `op13-full` | Noto Sans 2.015 Regular/Bold, Mono 2.014 Regular, CJK SC Sans2.004 Regular, STIX Two Math 2.13b171, LXGW WenKai 1.530 Regular | Listed OnePlus 13 product identifiers, SDK 35–37 |
| `op6-slim` | Noto Sans 2.015 Regular and CJK SC Sans2.004 Regular | Listed OnePlus 6 product identifiers, SDK 37 |

The CJK Sans pin stays on Sans2.004; the newer release in the CJK repository
is the separate Serif family. Slim uses two faces; the broad CJK face accounts
for most of its size. These allowlists are **gates, not proven compatibility**.
No private Apple/OEM fonts, OEM or community logo assets, boot binaries, custom
default Emoji or forced system-wide fallback are included.

## Build public inputs and optional app libraries

Python 3.11+; building from upstream needs HTTPS.

```sh
python3 -m unittest discover -s tests -v
python3 build.py inputs --profile op13-full
python3 build.py inputs --profile op6-slim
python3 build.py logos   # optional Font Awesome Free Brands 7.3.1
python3 build.py emoji   # optional Noto Emoji 2D, Unicode 18
```

The four commands produce independent ZIPs and SHA-256 sidecars in `dist/`.
**None can be flashed.** Each contains original public font bytes, upstream
notices and a source manifest. GitHub Actions runs all four builds plus the Unicode 18 audit/supplement; it uploads
only these inputs and never creates releases. The lock pins raw files to
commits; where upstream ships generated binaries only in release assets, it
pins archive and selected member digests. The two downloads are not trusted by
tag name alone. See [the source lock](fonts.lock.json).

The Font Awesome Brands archive is a **standalone, opt-in app asset**. The
font's open license does not grant rights to third-party trademarks. Use
individual marks only to represent their owners; do not imply affiliation.
See [Font Awesome's license](https://github.com/FortAwesome/Font-Awesome/blob/14c65a3747d0f3b751f15831fc719236aea8729d/LICENSE.txt).
Neither the full Brands font nor Noto Emoji 2D is included in either
phone profile or mounted module. Local assembly derives only the single
compatibility mark described below; there is no system-wide logo library or
default Emoji replacement.
The 3D build and manufacturer-specific logo/fallback libraries are out of scope.

## Optional: assemble a private local test module

The test module contains a configuration **derived from the phone's own ROM**.
Keep it and all ROM inputs off GitHub and unshared. The local module builder
never runs in hosted CI. Backup and recovery access are prerequisites; disable
competing font modules and reboot first.

**Target: KernelSU Manager app only, with a working system mount backend.**
Current KernelSU needs a working metamodule such as meta-overlayfs to mount
`system/`. The installer checks the expected active metamodule marker; this
does not prove that the actual mount works. For a device already known to use a
legacy KernelSU built-in mount, explicitly select
`--mount-backend ksu-legacy-unverified`. That backend is unverified and does
not skip product, SDK, ROM identity or hash checks. Magisk, APatch, custom
recovery flashing, and physical-device acceptance were not tested.

### 1. Capture and preflight

Use these commands only if you already have authorized ADB access. These commands
read the phone; they do not install anything.

```sh
mkdir -p rom
adb pull /system/etc/font_fallback.xml rom/font_fallback.xml
adb shell getprop ro.build.fingerprint > rom/fingerprint.txt
adb shell getprop ro.product.device
adb shell getprop ro.build.version.sdk
adb shell sha256sum /system/etc/font_fallback.xml
```

Use the returned device, SDK and 64-digit digest below:

```sh
python3 build.py doctor --profile op6-slim \
  --inputs-zip dist/FontRoutes-Open-op6-slim-inputs-0.2.0.zip \
  --product DEVICE_FROM_GETPROP --sdk SDK_FROM_GETPROP \
  --rom-xml rom/font_fallback.xml --rom-xml-sha256 ROM_SHA256 \
  --fingerprint-file rom/fingerprint.txt
```

For OnePlus 13 use `op13-full` and its matching ZIP. The read-only doctor
validates the supplied snapshot, selected profile and optional public ZIP. Its
report does not include the fingerprint or device hashes and cannot claim
actual kernel mounting. It fails on a mismatched digest, unknown XML layout
or conflicting family, alias target or `fallbackFor` relationship.

On Android 15 / SDK 35, [AOSP chooses through a runtime flag](https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-15.0.0_r1/graphics/java/android/graphics/fonts/SystemFonts.java).
Verify which file your build **actually reads** and add
`--confirm-api35-active-config` to doctor and assembly. File presence is not
proof, even when both exist. Android 16/17 AOSP uses the modern path for normal
startup, not an automatic fallback to legacy if that file is absent.

If a custom ROM **actually reads legacy `/system/etc/fonts.xml`** and the
modern file is absent, capture and hash that legacy path instead and add
`--rom-config fonts.xml --confirm-legacy-rom-path` to both doctor and assembly.
Do not infer active routing merely from the presence of `fonts.xml`. The
installer rejects the legacy route if modern `font_fallback.xml` exists.
The builder will not overlay product/vendor font configs or blindly replace
both files.

### 2. Assemble, then verify separately

Only after preflight, prepare the optional Python environment for the default
logo fallback:

```sh
python3 -m venv .logo-venv
.logo-venv/bin/python -m pip install -r requirements-logo.txt
```

Then rerun the same preflight arguments with `.logo-venv/bin/python build.py
local-module` in place of `python3 build.py doctor`, and add
`--i-accept-local-rom-overlay`. The output is an explicit
`local-dist/*-LOCAL-DO-NOT-SHARE-*.zip`. Do not install it unless you accept
local test risk and can recover. The installer stages only and verifies the
selected ROM, manager, compatible product/SDK, backend marker, distinct
font paths and staged file hashes. No whole-directory replacement, no hot
install, boot scripts, system partition writes, SELinux changes or Google Play
changes. Disable the module **and reboot before any OTA or ROM switch**.

After a deliberate test install and reboot, compare read-only `adb shell
sha256sum` results for only the exact absolute paths listed in the ZIP's
`MOUNTED-SHA256SUMS.txt`. Matching the mounted bytes is not proof of rendering:
check app font selection, two reboots, and Google/Play cold starts separately.
If needed use KernelSU disable/uninstall or your preverified recovery route.

The XML edit appends only new **named** families, preserving OEM XML bytes,
existing file links/fallback order and variable axes. An app must select
`fontroutes-open-sans` or `fontroutes-open-cjk-sc`; Full also offers
`fontroutes-open-mono`, `fontroutes-open-math` and `fontroutes-open-wenkai`.
System defaults are unchanged, and OEM customization may still affect app
registration. Both local paths were tested on synthetic snapshots; none was
flashed.

References: [AOSP font fallback](https://source.android.com/docs/core/fonts/custom-font-fallback),
[KernelSU module guide](https://kernelsu.org/guide/module.html), and
[KernelSU mounting requirements](https://kernelsu.org/guide/metamodule.html).

### Local U+F8FF compatibility mark

Both profiles append one **unnamed** fallback family after the existing ROM
families by default. The font contains only U+F8FF in its two Unicode cmaps and
comes from the exact pinned Font Awesome Free Brands 7.3.1 U+F179 outline.
Neither U+F179 nor ASCII is routed through the generated font. Existing ROM
XML and family order are kept, so an earlier OEM glyph can win. Apps may also
choose their own fonts or a different fallback route. Confirm on-device with
a normal text app and representative ASCII, missing-glyph and U+F8FF samples;
a successful pack is not a rendering test.

The subset has a new FontRoutes name, bundled upstream OFL notice and separate
trademark and modification notice. No official Apple font is used, and no
trademark right or affiliation is implied. Only the local ROM-bound ZIP
contains this subset; no derivative font or ROM file is uploaded by CI.

To assemble without network, provide both the matching `--inputs-zip` and
`--logos-zip dist/FontRoutes-Open-logos-brand-use-0.2.0.zip`, and add
`--offline` in local-module mode. To leave U+F8FF behavior untouched (and avoid
the Python dependency), add `--no-logo-fallback` and omit `--logos-zip`.

### Optional Unicode 18 delta supplement

From the same pinned Python environment used for local logo assembly:

```sh
.logo-venv/bin/python unicode18.py
```

The separate **non-flashable** Unicode 18 input ZIP includes unmodified OFL
Alari Xuwasun Jurchen, Fairfax HD, GNU Unifont 18.0.01 (OFL selected per
the exact upstream release), LXGW Seal v0.001-alpha.10.8, the original author-released Archaic Cuneiform
Numerals and a renamed Kaiyuan derivative with their notices. The separate
Tangut trial face composes two glyphs from pinned OFL Noto parts using the
published IDS; both are provisional until specialist review. Kaiyuan is built from 1,197 human-approved historical outlines only:
the archive identifies the source edition and scan page for each glyph and
includes the upstream approval table. No unreviewed alignments or upstream
build script are executed. It also includes
`UNICODE18-AGE-DELTA-AUDIT.json`: the official, checksum-pinned UCD
`Age == 18.0` set, per-codepoint status and providers, per-block totals and
all gaps. The audit reads actual font cmaps and decomposed outlines, rejecting
missing, empty, known tofu and high-duplicate placeholder-like outlines.
No charts or private font files are used. This is new-in-18 coverage, **not**
the entire Unicode repertoire or a font rendering certification. It does not
test variation/emoji sequences, typography accuracy, script shaping or Android
runtime fallback. A diagnostic run with `--require-complete` exits nonzero
until every graphic code point reaches that static outline threshold.

Public Full + supplement measured **3,004 / 13,007** accepted outlines
(**10,003 missing**) in the locked snapshot, compared with **59**
from unmodified Full; 965 are Jurchen and its radicals. Of the total, **2,854**
are present in the Full files plus the optional Android named app faces.
The remaining static gaps are **10,003 Seal characters**. All 311 Archaic
Cuneiform Numerals have exact original-font outlines. The two Tangut
Supplement entries are counted separately as provisional in the JSON. One can separately compare the upstream AGPL Seal Sans
reference with `unicode18.py --seal-reference`; this only writes a local cache
and prints a separate outline count. It does not build an archive, include
that font in the public result, mount it, or certify its shapes/provenance.

For local **OP13 Full** assembly only, you may pass
`--unicode18-zip dist/FontRoutes-Open-unicode18-supplement-0.2.0.zip` to both
`doctor` and `local-module`. Hashes of selected font and license payloads
are checked. The new app-selectable named families are appended:
`fontroutes-open-jurchen`, `fontroutes-open-symbols-u18` (Fairfax), and
`fontroutes-open-seal-reviewed` (reviewed Kaiyuan only), and
`fontroutes-open-seal-lxgw` (unmodified LXGW Seal),
`fontroutes-open-cuneiform-numerals`, and `fontroutes-open-tangut-trial`.
LXGW provides 165 checked
Seal glyphs, 84 of which were absent from the previous package. None of the
named fonts become the default system fallback.
Unifont is available as a standalone app font in the input ZIP; it is not
mounted to avoid broad fallback effects. OEM family order remains untouched,
and neither Full nor Slim is automatically converted to system-wide Unicode
18 coverage. Slim inputs and assembly defaults are unchanged.

## Standalone KernelSU ZIPs (0.3.1)

The **standalone KernelSU** workflow builds two complete install ZIPs, distinct from
the earlier non-installable `*-inputs` and `*-supplement` archives. Unpack the
outer Actions artifact and choose the single inner ZIP for your phone in KernelSU
Manager. No companion add-on, Python, network or ROM upload is needed on-device.

| Standalone archive | Profile & Android API | Additional fonts |
| --- | --- | --- |
| `*-op13-full-PUBLIC-KSU-*` | OnePlus 13, 36–37 | Six base fonts, named Noto 2D Emoji, and five validated named Unicode 18 faces (Jurchen, Fairfax symbols, two Seal faces and Archaic Cuneiform Numerals) |
| `*-op6-slim-PUBLIC-KSU-*` | OnePlus 6, 28–34 or 36–37 | Noto Sans Regular and Simplified Chinese Noto Sans CJK; no large extras or Unicode 18 pack |

Both require ARM64 and an active system mount provider compatible with
[KernelSU's documented metamodule contract](https://kernelsu.org/guide/metamodule.html).
No support is claimed for Magisk/TWRP, older inline-only KernelSU, every
custom provider, or every vendor ROM. API 35 is refused because Android 15 can
select either font config by feature flag. For API 36–37, the package requires
`font_fallback.xml` rather than guessing; for API 28–34 it requires `fonts.xml`
and no modern fallback file. Unsupported or unreadable layouts fail closed.

Disable/remove competing font overlay modules and reboot before installation or
upgrading from another package. The module makes one byte-preserving additive
edit to your local XML **in KernelSU's staging directory only**; it never writes
the physical system partition or publishes your XML. It leaves existing OEM
routes and system defaults alone. Fonts, including Emoji and Unicode 18, are
named and require apps to select them; this is not a global substitution or
complete Unicode 18 repertoire. Broad audit-only Unifont, trial Tangut and
unreviewed Seal are not routed. Public ZIPs do not add a trademark fallback.
Use KernelSU Manager to disable or remove this module and reboot to roll back.
Disable it before an OTA/ROM change; the documented pre-mount boot guard also
sets `skip_mount` on a detected stock or staged XML/fingerprint/provider mismatch, which
requires removal and reinstall on the new ROM. Do not install both editions.

Actions checks the final ZIP and simulates on Linux with the packaged ARM64
helper under QEMU and synthetic OEM XML. This validates ZIP integrity, staging,
coexistence and failure guards, not Android SELinux, actual KernelSU mounting or
app rendering on a phone. Reboot is required for a live mount.

For a local developer build:

```sh
python3 -m pip install -r requirements-logo.txt
GO111MODULE=off CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build \
  -trimpath -ldflags='-s -w -buildid=' -o fr-xml.arm64 ./installer
python3 portable.py --profile op13-full --helper fr-xml.arm64
```

`--private-logo` with an explicit output directory outside this repository is
for personal devices only, not public Actions or redistribution. It builds the
independently checked one-codepoint U+F8FF fallback from licensed Font Awesome
data, appends it after OEM fallbacks, and includes the OFL and modification
notices; existing OEM coverage retains priority.
