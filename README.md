# SysAdmin Hub

**A personal workspace for system administrators.** Keep infrastructure notes, server hardware profiles, maintenance routines, scripts, and tasks together in one Android app.

> SysAdmin Hub is designed to work locally on your device. It does not require an account or a hosted backend.

## Features

- **Tasks & projects** — organize work into sections, set priorities, track progress, and search tasks and notes.
- **Server inventory** — create detailed profiles for servers and network devices, including CPU, RAM, motherboard, GPU, storage, OS, IP address, services, and notes.
- **Maintenance routines** — document recurring and manual maintenance tasks.
- **Script library** — store and organize PowerShell, CMD, and other operational snippets.
- **Backup & restore** — export and import your workspace as a JSON backup.
- **Share to import** — send text from another Android app into the import flow.
- **Local-first storage** — your workspace stays in the app's local storage unless you export or share it.

## Download

Open the [Releases](../../releases) page and download the latest APK.

For test builds, open **Actions**, select the latest successful **Build Android APK** run, and download the `sysadmin-hub-apk` artifact.

## Screenshots

Screenshots will be added here as the public UI is finalized.

## Getting started

1. Install the APK on an Android device (Android 7.0 / API 24 or newer).
2. Open **SysAdmin Hub**.
3. Add your first task, server, maintenance routine, or script.
4. Use **Backup** to export your workspace regularly.

The public edition starts with an empty workspace. No company infrastructure, server names, addresses, scripts, or personal task data are included in its default dataset.

## Build from source

Requirements:
- JDK 17
- Android SDK 35
- Gradle 8.7

Build a debug APK:

```bash
gradle assembleDebug
```

The APK is created at:

```
app/build/outputs/apk/debug/app-debug.apk
```

GitHub Actions builds the APK automatically on pushes and can publish a GitHub Release when a version tag such as `v1.0.0` is pushed.

## Privacy

SysAdmin Hub is local-first. The app does not include analytics, advertising SDKs, account registration, or a remote sync service. Data is stored locally by the Android WebView and can be exported by the user.

**Important:** JSON backups may contain sensitive infrastructure details. Store exported backups securely and share them only with trusted people.

## Language

The repository documentation is in English. The current app interface is in Russian; English UI localization is planned.

## Contributing

Bug reports, feature ideas, and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## License

Released under the [MIT License](LICENSE).
