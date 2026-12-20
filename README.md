# mowa

[![CI](https://github.com/tomiwu/mowa/actions/workflows/ci.yml/badge.svg)](https://github.com/tomiwu/mowa/actions/workflows/ci.yml)
![Swift / SwiftUI](https://img.shields.io/badge/Swift-iOS%2026%2B-f05138)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

mowa is an iOS app and keyboard extension (Swift, SwiftUI, iOS 26 or later) for on-device voice dictation in Polish and English. When you tap the microphone key, the keyboard opens the main app, records speech, transcribes it locally with Parakeet TDT 0.6B v3 (FluidAudio) or WhisperKit as fallback, and returns the text to the active app.

## Key features

- **Automatic bilingual dictation:** Recognizes Polish and English automatically without a manual language switch, including mixed-language sentences.
- **System-wide keyboard extension:** Minimal dictation keyboard (record controls, space, delete, return, globe) that shares transcripts with the main app through an App Group (`group.com.tomiwu.mowa`).
- **Personal word list and optional clean-up:** Custom vocabulary improves recognition of specific names and technical terms. A text clean-up toggle is available and stays off by default.
- **On-device privacy:** All audio stays on the iPhone. There is no cloud speech recognition, no user account, no analytics, and no crash reporting. The only network calls are model downloads from Hugging Face, and secure text fields are never stored in history.
- **Memory-safe model lifecycle:** Caps audio buffers at 15 seconds per utterance, keeps a single in-flight model load (`LoadOnce`), loads only the active engine, refuses loads when free memory is low, and releases models on memory warnings or background entry.
- **Automated CI and TestFlight delivery:** Every push to `main` runs `format`, `lint`, `build`, `test`, and `crap` on `macos-26`, then signs and uploads to TestFlight via `fastlane beta`.

## Quick start

### Local checks (macOS)

Requires Xcode 26.6, iOS 26.5 Simulator, and SwiftLint:

```sh
scripts/precommit.sh
scripts/crap-local.sh
```

### Signing and TestFlight setup

The app (`com.tomiwu.mowa`) and keyboard (`com.tomiwu.mowa.keyboard`) each need an App Store provisioning profile and the App Group `group.com.tomiwu.mowa`. No secret is stored in the repository.

1. Enroll in the Apple Developer Program and create both App IDs with the App Group enabled.
2. Create the `mowa` app record in App Store Connect and add yourself as an internal TestFlight tester.
3. Create an App Store Connect Team API key (App Manager role) and download the `.p8` file.
4. Create a private certificates repository and run `fastlane match appstore` once.
5. Add these GitHub Actions secrets (`scripts/check_secrets.sh` validates all seven at job start):

| Secret | Content |
| --- | --- |
| `ASC_KEY_ID` | App Store Connect API key ID |
| `ASC_ISSUER_ID` | App Store Connect API issuer ID |
| `ASC_KEY_P8` | Base64 content of the `.p8` key file |
| `MATCH_GIT_URL` | URL of the private certificates repository |
| `MATCH_GIT_BASIC_AUTHORIZATION` | Base64 `user:token` with read access |
| `MATCH_PASSWORD` | Encryption password for fastlane `match` |
| `APPLE_TEAM_ID` | 10-character Apple Team ID |

6. Install the build from TestFlight on iPhone and enable the keyboard with Full Access (used only for the shared App Group).

## How it was built

mowa progressed from a strict macOS CI pipeline to real-device memory hardening:

1. **App targets, CI gates, and TestFlight (PRs #22–#25):** Created the public repository, Xcode app and keyboard targets, five required CI checks (`format`, `lint`, `build`, `test`, `crap`), and automated read-only `fastlane match` TestFlight uploads on `main`.
2. **Attribution and user controls (PRs #44–#46):** Added the in-app Licenses screen, an opt-in clean-up toggle (off by default), and App Store preparation documentation.
3. **Device memory hardening (PRs #55–#63):** Logged free memory across model load, recording, and transcription. Switched to loading only the selected engine, blocked loads when free memory is low, selected the smaller Parakeet default and device-specific Whisper variant, released models on memory warnings and background entry, enforced a single in-flight `LoadOnce`, and capped audio buffers at 15 seconds per utterance.

```mermaid
flowchart LR
  KB["Keyboard extension"] -- open URL --> APP["Main app (audio capture, max 15 s)"]
  APP --> MEM["Memory guard + LoadOnce"]
  MEM --> ASR["On-device ASR (Parakeet TDT / WhisperKit)"]
  ASR --> CLEAN["Word list + optional clean-up"]
  CLEAN --> GRP["Shared App Group store"]
  GRP --> KB
  KB --> FIELD["Insert text into active app"]
```

## Licenses and documentation

- **Code:** MIT ([LICENSE](LICENSE))
- **Models & engines:** Parakeet TDT 0.6B v3 ([CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), NVIDIA, unmodified), Whisper large-v3 turbo (MIT, OpenAI), FluidAudio (Apache-2.0), WhisperKit (MIT).

Further documentation in `docs/`:

- [Product requirements (PRD)](docs/PRD.md)
- [CI plan](docs/CI_PLAN.md)
- [Coding standards](docs/CODING_STANDARDS.md)
- [Device measurements](docs/DEVICE_MEASUREMENTS.md)
- [Biasing methods](docs/BIASING_METHODS.md)
- [VAD selection](docs/VAD_SELECTION.md)
- [WER test set](docs/WER_TEST_SET.md)
- [Foundation Models spike](docs/FOUNDATION_MODELS_SPIKE.md)
- [App Store notes](docs/APP_STORE.md)
