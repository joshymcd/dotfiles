# Hermes Agent config

Model-routing baseline for [Hermes Agent](https://hermesagent.com) using the
OpenCode Go provider.

## Install

```bash
mkdir -p ~/.hermes
ln -sf "$PWD/.hermes/config.yaml" ~/.hermes/config.yaml
```

Add the key to `~/.hermes/.env` (never commit it):

```bash
OPENCODE_GO_API_KEY=oc_sk_...
```

## Routing

| Slot | Model |
| --- | --- |
| Main | `kimi-k3.1-pro` |
| Fallback | `glm-5.4` |
| Vision | `gemini-4-argon` |
| Compression | `glm-5.3-flash` |
| Titles / approval | `claude-haiku-5-5` |
| Skills Hub / MCP | `qwen3.8-flash` |
| Curator / triage / delegation / background review | `deepseek-v4.1-flash` |
| Kanban decomposer | `glm-5.4` |
| Profile describer | `hy4-flash` |
| Session search | `glm-5.3-flash` |
| Voice / TTS tags | `gemini-4-argon` |
| MoA aggregator | `kimi-k3.1-pro` |
| MoA references | `deepseek-v4-pro`, `qwen4-max` |

Use bare OpenCode Go model IDs (no `opencode-go/` prefix) in Hermes config.
Avoid `-free` models: Hermes gets HTTP 403 for OpenCode's free chat tier.
`-contributor` models may train on your prompts; do not use them for private
or unattended workloads.

## Validate

```bash
hermes config check
hermes doctor
```
