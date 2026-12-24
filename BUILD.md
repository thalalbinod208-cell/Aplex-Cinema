# Local build and release signing

## Verify source

Use the JDK and Android SDK versions configured for this project, then run:

```sh
./gradlew :app:testDebugUnitTest :app:lintRelease :app:assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. It is
debug-signed and is a local preview, not an update-compatible replacement for a
release-signed installation.

## Build a locally signed release

Release signing reads `KEYSTORE_PATH`, `KEY_ALIAS`, `STORE_PASSWORD` and
`KEY_PASSWORD` from environment variables first, then from the ignored
project-root file `local-signing.properties`. Start from
`local-signing.properties.example` and fill in the existing upload-key values
on this device. Do not put passwords in source, README files, build logs,
screenshots or chat. Do not commit the real properties file or keystore.

```sh
./gradlew :app:assembleRelease
```

The signed release output is `app/build/outputs/apk/release/app-release.apk`.
Verify it locally with Android's `apksigner`; do not replace the existing
`Aplex.apk` unless a separate, explicit release operation is intended.

## Local-only policy

Build outputs and signing material stay on this machine. A GitHub/public release
is a separate operation and is not performed by these build commands.
