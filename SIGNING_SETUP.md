# GitHub Actions build signing instructions

## Dependencies

The app uses ICS OpenVPN from JitPack:
```
implementation 'com.github.schwabe.ics-openvpn:openvpn:0.7.8'
```

JitPack repository is already configured in `settings.gradle`.

## To build a SIGNED AAB in GitHub Actions

Add these secrets to your repository:
**Settings > Secrets and variables > Actions > New repository secret**

| Secret | Description |
|--------|-------------|
| `ANDROID_KEYSTORE_BASE64` | Base64-encoded contents of your `release-keystore.jks` |
| `ANDROID_KEYSTORE_PASSWORD` | The store password you chose |
| `ANDROID_KEY_ALIAS` | The key alias (e.g. `upload`) |
| `ANDROID_KEY_PASSWORD` | The key password you chose |

### Generate a keystore locally

```powershell
keytool -genkeypair -v -keystore release-keystore.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
```

### Encode to base64

**Linux/Mac:**
```bash
base64 -w0 release-keystore.jks
```

**PowerShell:**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release-keystore.jks"))
```

Paste the output into `ANDROID_KEYSTORE_BASE64`.

Debug APK is built automatically without any secrets.

## One-time local setup (Gradle wrapper JAR)

The `gradlew` script needs `gradle/wrapper/gradle-wrapper.jar`. Generate it once:

```bash
gradle wrapper
```

Then commit everything and push. GitHub Actions will handle the rest.

## Artifacts

After the workflow runs, download from **Actions → select a run → Artifacts**:
- `japan-vpn-debug-apk` — `app-debug.apk`
- `japan-vpn-signed-aab` — `app-release.aab`
