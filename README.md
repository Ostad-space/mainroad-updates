# MainRoad Updates

Official Android release distribution repository for MainRoad.

This repository hosts Android APK releases and digitally signed update metadata. The application source code is maintained separately in a private repository.

## Update Security

MainRoad's update mechanism implements multiple verification layers:

- **Metadata Authentication:** Ed25519 digital signatures.
- **File Integrity:** SHA-256 checksum verification for downloaded APK files.
- **APK Authenticity:** Signing certificate fingerprint validation.
- **Transport Security:** HTTPS-only downloads with host allowlisting and redirect validation.
- **Package Validation:** Application ID and version validation before installation.
- **User Control:** Updates require explicit user approval before installation.

## Distribution

- Platform: Android
- Release channel: Stable
- Update delivery: GitHub Releases
- Installation: Android system package installer

## Project

MainRoad is an Android habit-tracking application with cloud synchronization and a manually approved update mechanism.
