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
| `models` | Non-Claude models offered to people with an OpenRouter key (Settings → Assistant model, shown as Experimental). Each: `id` (OpenRouter slug), `name`, `input`/`output`/`cacheRead` price in $ per million tokens. Only models that pass the eval set go here; remove one to pull it (those users fall back to Claude). Needs app 1.1+. |

This repo is public: never put keys or private data here.
