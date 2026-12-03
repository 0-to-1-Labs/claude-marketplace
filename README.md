# 0 to 1 Labs — Claude Code Plugin Marketplace

A catalog of Claude Code plugins maintained by 0 to 1 Labs.

## Add this marketplace

In Claude Code:

```
/plugin marketplace add 0-to-1-Labs/claude-marketplace
```

Then browse and install:

```
/plugin                                         # interactive browser
/plugin install codex-pr-review@0-to-1-labs
/plugin install claude-code-prompt-optimizer@0-to-1-labs
```

The marketplace name is `0-to-1-labs`. Use it after the `@` for every plugin.
Plugins are cloned over HTTPS, so no SSH key is needed.

## Keep plugins updated

Claude Code can update these plugins automatically. Auto-update is off by default
for third-party marketplaces, so turn it on once:

1. Run `/plugin`.
2. Open the **Marketplaces** tab and select `0-to-1-labs`.
3. Choose **Enable auto-update**.

Claude Code then checks for new versions after each session start and installs
them. Restart Claude Code to load an update.

To update by hand:

```
claude plugin marketplace update 0-to-1-labs
claude plugin update <plugin>@0-to-1-labs
```

## What's in here

The catalog lives in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).
Each entry has a `name`, a `source`, and a description.

| Plugin | Source | Description |
|--------|--------|-------------|
| `codex-pr-review` | `0-to-1-Labs/codex-pr-review` | PR review via a dual-family pipeline (OpenAI Codex + Claude) with a cross-family verifier and a deterministic lint/typecheck/test floor |
| `claude-code-prompt-optimizer` | `0-to-1-Labs/claude-code-prompt-optimizer` | Wrap a prompt in `<optimize>…</optimize>` to rewrite it into a sharper prompt with the same model your session is running |
| `frontend-design` | `0-to-1-Labs/claude-frontend-design` | Drop-in replacement for the stock frontend-design skill, built on the current upstream, plus a design-direction statement, font-loading mechanics, and an accessibility/responsive quality floor |
| `gemini` | `0-to-1-Labs/gemini` | Gemini media skills: images (Nano Banana Pro, Nano Banana 2.1), video (Omni 1.2), music (Lyria 3.5), text-to-speech with voice remixing, and media understanding (Gemini 4). Was `nanobanana` |
| `iac-tools` | `0-to-1-Labs/iac-tools` | IaC toolkit: `security-scan` (Checkov floor, NIST 800-53 / FedRAMP mapping, validated fixes, SARIF), `threat-model` (STRIDE threats and attack paths from the resource graph), `diagram-generator` (architecture diagrams with Nano Banana). Was `iac-security-scan` and `iac-diagram-generator` |
| `codex-dispatch` | `0-to-1-Labs/codex-dispatch` | Route a prompt to OpenAI Codex (GPT-6.2 sol/astra, GPT-6.1 terra, GPT-6 luna) via `/codex` and get a synthesized answer back; read-only by default |
| `memex` | `0-to-1-Labs/memex` | Context-aware documentation: a hook that retrieves and injects the most relevant doc sections under a token budget |
| `elevenlabs` | `0-to-1-Labs/elevenlabs` | Text-to-speech, speech-to-text (Scribe v2), and sound effects with the ElevenLabs API; `/say` command plus an auto-triggering skill |
| `xcode-development` | `0-to-1-Labs/xcode-development` | Factory for personal and family iPhone/iPad apps and games with Xcode 27: `/xcode-development:init` scaffolds a workspace, `new-app` creates an XcodeGen app or SpriteKit game with tests, lint, hooks, and CI; skills for build, simulator, device install, TDD loop, review, and remote Macs |

## Adding a plugin

A plugin's `source` can point anywhere — it does **not** need to live in this repo
or even this org:

```jsonc
{
  "plugins": [
    // 1. Any Git repo over HTTPS (any host, owner, or org) — how the current plugins are referenced
    {
      "name": "my-tool",
      "source": { "source": "url", "url": "https://github.com/some-owner/my-tool-plugin.git" }
    },

    // 2. In this repo (the path must start with "./")
    { "name": "in-repo-tool", "source": "./plugins/in-repo-tool" },

    // 3. GitHub shorthand — clones over SSH, so it fails for users without a GitHub SSH key
    {
      "name": "ssh-tool",
      "source": { "source": "github", "repo": "some-owner/ssh-tool" }
    }
  ]
}
```

For in-repo plugins, each plugin directory needs its own
`.claude-plugin/plugin.json`. Commands, agents, skills, and hooks are
auto-discovered from `commands/`, `agents/`, `skills/`, and `hooks/`.

> Note: if a referenced plugin repo is **private**, anyone installing it still
> needs read access to that repo.

## Renamed plugins

`iac-security-scan` and `iac-diagram-generator` merged into `iac-tools` 2.0.0 (one
plugin, skills `security-scan`, `threat-model`, `diagram-generator`).
`nanobanana` became `gemini` in 2.0.0. The top-level `renames` map tells
Claude Code (2.1.193 or later) about the change, and `/plugin` marks the old
install as renamed. To finish the move:

```
/plugin marketplace update 0-to-1-labs
/plugin install gemini@0-to-1-labs
/plugin install iac-tools@0-to-1-labs
```

## License

This catalog is MIT licensed. See [LICENSE](LICENSE). Each plugin has its own
license in its own repo.
