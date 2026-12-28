# Build variants

Each release is configured to build YouTube and YouTube Music APKs for four sign-in choices, plus root modules for both apps.

| APK variant | Sign-in method | Dependency |
| --- | --- | --- |
| ReVanced GmsCore | ReVanced GmsCore or MicroG-RE | [ReVanced GmsCore](https://github.com/ReVanced/GmsCore/releases) or [MicroG-RE](https://github.com/WSTxda/MicroG-RE/releases) |
| Reseam GmsCore | Reseam GmsCore | [Reseam GmsCore](https://github.com/Reseam/gmscore/releases) |
| Reseam Keyring | Reseam Keyring | [Reseam downloads](https://reseam.app/download/) |
| WebView | Google WebView sign-in | The WebView sign-in patch is enabled. Select Google WebView under the app's **Sign in with** setting if prompted. |

The APK variants use distinct package names. Keep the matching signing identity for updates. Reseam Keyring builds use the package names required by Keyring. The Keyring can be installed by the patched app at first sign-in.

The WebView patch carries an upstream warning that other apps signed with the same key could access your Google account without asking. These builds use a dedicated signing identity for each WebView app. Do not use those identities to sign other apps. Only install apps and patches you trust.

## Root modules

The root builds use the stock package names and disable GmsCore support. They use the device's Google Play services. There is one YouTube module profile and one YouTube Music module profile. Music is built for arm64 and armv7 separately.

The four APK sign-in variants do not translate into four distinct root modules because the module builder mounts a patched stock app and disables the GmsCore patch. Install only one module for each stock app.

## Configure signing before building

Set these three repository Actions secrets before running the workflow.

- `RESEAM_SIGNING_KEYPAIR` signs the regular APKs and modules.
- `RESEAM_WEBVIEW_YOUTUBE_KEYPAIR` signs only the YouTube WebView APK.
- `RESEAM_WEBVIEW_MUSIC_KEYPAIR` signs only the YouTube Music WebView APK.

Each secret must contain a different ECDSA P-256 key and matching certificate in the JSON format described in [SIGNING.md](SIGNING.md). The workflow checks that the keys are distinct. Keep private backups and never commit them.

## Choose builds

Edit the app tables in [config.toml](config.toml). Set `enabled = false` on any profile you want to skip. The workflow currently requires all three signing secrets even if a WebView profile is disabled.

The WebView profiles use `signing-profile = "webview-youtube"` or `"webview-music"`. For local builds, set `RESEAM_WEBVIEW_YOUTUBE_SIGNING_DIR` and `RESEAM_WEBVIEW_MUSIC_SIGNING_DIR` to private directories containing `signing.pk8` and `signing.der`. Set `RESEAM_SIGNING_DIR` for the regular identity.

## Sources

- [Anddea v5.0.0 release and patch index](https://github.com/anddea/revanced-patches/releases/tag/v5.0.0)
- [Anddea GmsCore and WebView patch implementation](https://github.com/anddea/revanced-patches/blob/v5.0.0/shared/common/patch/src/main/kotlin/app/morphe/patches/shared/gms/GmsCoreSupportPatch.kt)
- [Reseam patch documentation](https://reseam.app/docs/cli/patch/)
