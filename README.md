# browside-config

Remote settings the Browside iOS app reads at launch (`RemoteConfig.swift`). Changes reach installed apps
without a new build. Anything left out uses the app's built-in default.

| Key | Meaning |
| --- | --- |
| `routing` | `true`: simple tasks run on Claude Haiku 5.5, the rest on Claude Sonnet 5.5. `false`: Sonnet for everything. |
| `model` | Main model ID (default `claude-sonnet-5-5`). |
| `maxTurns` | Most steps per task (default 30). |
| `systemPrompt` | Replaces the built-in assistant instructions. Leave out unless needed. |
| `minVersion` | Oldest app version that should keep working. |
| `announcement` | Short message shown in the app. |

This repo is public: never put keys or private data here.
