## APK signing guide

This guide explains how to configure the APK signing identity used by the GitHub Actions workflow.

## Contents

- [APK signing](#apk-signing)
- [Build and verify](#build-and-verify)
- [Troubleshooting](#troubleshooting)
- [Sources](#sources)

## APK signing

### How signing works

The workflow restores `signing.pk8` and `signing.der` from the `RESEAM_SIGNING_KEYPAIR` Actions secret. Reseam uses this ECDSA P-256 identity to sign the patched APKs.

Keep the same key and certificate across releases. Android generally requires the same signing identity to update an installed app. A new identity may require uninstalling the old app, which can remove its data. Back up important app data before uninstalling.

If your repository already has a working signing secret, keep it. Generate a new pair only when setting up a new identity. Forks do not automatically inherit repository secrets.

The APK signing key is separate from the public key used to verify a `.reseam` patch bundle. The build script obtains the bundle signer’s public key from the patch index.

### Generate a new key pair

Use Git Bash, Linux, or macOS Terminal with OpenSSL, `base64`, and `jq` installed. Run the following in a terminal. It creates a new directory in your home folder and stops if that directory already exists.

```bash
(
  set -eu
  umask 077
  mkdir "$HOME/.reseam-signing"
  cd "$HOME/.reseam-signing"

  openssl genpkey -algorithm EC \
    -pkeyopt ec_paramgen_curve:prime256v1 \
    -out signing.pem

  openssl pkcs8 -topk8 -nocrypt \
    -in signing.pem -outform DER -out signing.pk8

  openssl req -new -x509 -sha256 \
    -key signing.pem -days 10950 \
    -subj "/CN=Reseam APK Signing" \
    -outform DER -out signing.der

  jq -n \
    --arg pk8 "$(base64 < signing.pk8 | tr -d '\r\n')" \
    --arg der "$(base64 < signing.der | tr -d '\r\n')" \
    '{pk8: $pk8, der: $der}' > signing-keypair.json
)
```

The JSON contains the private key in Base64. Base64 is not encryption. Keep the directory private, restrict its permissions on Windows, and store a secure backup of the key and certificate. Never add these files to Git or paste them into issues or chat.

To check the key’s curve without displaying the private key, run

```bash
openssl pkey -inform DER -in "$HOME/.reseam-signing/signing.pk8" -pubout |
  openssl pkey -pubin -text -noout
```

Look for `ASN1 OID: prime256v1`.

### Configure GitHub Actions

1. Open your repository on GitHub.
2. Go to **Settings → Secrets and variables → Actions**.
3. Choose **New repository secret**, or edit the existing secret.
4. Name it `RESEAM_SIGNING_KEYPAIR`.
5. Paste the entire contents of `signing-keypair.json` as the value and save.

Alternatively, with an authenticated GitHub CLI and permission to manage repository secrets, run

```bash
gh secret set RESEAM_SIGNING_KEYPAIR --repo OWNER/REPO \
  < "$HOME/.reseam-signing/signing-keypair.json"
```

Replace `OWNER/REPO` with your repository. If another workflow calls `build.yml`, pass the secret to the reusable workflow as well.

### Separate WebView signing identities

The WebView YouTube and YouTube Music builds each require a separate P-256 key pair. The workflow rejects reused keys. Generate two additional pairs using the instructions above, changing the private directory name each time, for example to `~/.reseam-signing-webview-youtube` and `~/.reseam-signing-webview-music`.

Save the complete JSON for each pair as its own repository Actions secret.

- `RESEAM_WEBVIEW_YOUTUBE_KEYPAIR` for YouTube
- `RESEAM_WEBVIEW_MUSIC_KEYPAIR` for YouTube Music

Keep each key private and use it only for its intended WebView app. Never reuse the regular signing key for a WebView build. See [VARIANTS.md](VARIANTS.md) for the sign-in and module choices.
## Build and verify

1. Confirm your build settings in `config.toml`.
2. Confirm all three signing secrets exist under Actions secrets.
3. Open **Actions → Build Modules → Run workflow** and select the intended branch.
4. Inspect the run. The workflow restores the key, builds the configured profiles, and uploads a release on success. It also updates the `update` branch.
5. Download the matching APK from the release. For a non-root YouTube or YouTube Music build, install a compatible GmsCore as described in the release notes.

The normal workflow publishes releases and updates repository branches. Review the configuration before running it.

## Troubleshooting

| Message or symptom | What to check |
| --- | --- |
| Missing `RESEAM_SIGNING_KEYPAIR` | Create the repository Actions secret and verify the workflow can access it. |
| Signing key is not ECDSA P-256 | Generate or restore a P-256 pair. RSA keys are incompatible with this workflow. |
| Key and certificate do not match | Restore both files from the same backup and update the secret. |
| Android refuses an update | Check the package name and signing identity of the installed app. A differently signed APK cannot normally update it in place. |

## Sources

- [Build script](build.sh) and [build utilities](utils.sh)
- [GitHub Actions build workflow](.github/workflows/build.yml)
- [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [GitHub CLI secret set](https://cli.github.com/manual/gh_secret_set)
- [OpenSSL key generation](https://docs.openssl.org/3.0/man1/openssl-genpkey/), [PKCS#8 conversion](https://docs.openssl.org/3.0/man1/openssl-pkcs8/), and [certificate creation]
