# Magpie

[Magpie](https://github.com/yetone/magpie) is a local model gateway and agent
model manager. It does two jobs for me on Ava:

- It serves one OpenAI-compatible endpoint at `http://127.0.0.1:3425/v1` and
  keeps the provider accounts, keys, model lists, routing groups, and usage
  history behind that endpoint.
- It finds the agent CLIs installed on the machine and writes each agent's
  model and provider settings into that agent's own configuration file. I can
  switch a model once with the `magpie` command instead of editing OpenCode,
  Pi, Goose, and Hermes configs separately.

Magpie itself is the single binary at `~/.local/bin/magpie` (version 0.1.4878
when this note was written). I run it headless on Ava as a systemd user
service, with the web page available on the network.

## Service

The user service is `~/.config/systemd/user/magpie.service`, written by
`magpie daemon install`. It runs:

```sh
/home/avo/.local/bin/magpie serve --web=0.0.0.0:3430
```

That gives three things on Ava:

- Gateway: `http://127.0.0.1:3425/v1`, loopback only. Local clients do not
  need a real key; their configs use a placeholder key.
- Web page: `http://127.0.0.1:3430`, bound to all interfaces with
  `--web=0.0.0.0:3430`. It needs the `MAGPIE_WEB_KEY` from the service file.
- Plugin host: Magpie starts a Bun host for the provider plugin, currently
  `@magpie-community/opencode-commandcode-auth`.

Useful commands:

```sh
systemctl --user status magpie
systemctl --user restart magpie
journalctl --user -u magpie -f
magpie ls
magpie providers
magpie accounts
magpie groups
```

The service logs a warning that the web page carries `MAGPIE_WEB_KEY` in the
URL, anyone with the link can change Magpie and see its keys, and the page is
plain HTTP unless given `--tls-cert` and `--tls-key`. Keep the link private,
or add TLS before exposing the page beyond a trusted network.

## Providers

`magpie providers` shows the current provider accounts and model counts.
On Ava that is:

| Provider | What it is | Models | Notes |
| --- | --- | --- | --- |
| `commandcode-plan` | Command Code plan, through the community plugin | 120 | Signed in. Includes DeepSeek V4.1 Flash and Pro, Kimi K3 and K3.1 Pro, GLM 5.3 and 5.4, Qwen, MiniMax, MiMo, StepFun, Gemini, GPT, and Claude. |
| `copilot` | GHCP | 29 | Signed in. Claude, Gemini, GPT, and Grok families, with premium-request quota. |
| `ollama` | Ollama on `localhost:11434` | 11 | Local models, including `qwen3.8:27b`, `gemma4:26b-a4b`, `gemma4:e4b`, `qwen3:30b`, `llama3.1:70b`, and `phi3:medium`. |
| `colibri-qwen36` | Custom OpenAI-compatible endpoint at `127.0.0.1:8001` | 1 | `qwen3.6-colibri`. |
| `colibri-qwen3coder` | Custom endpoint at `127.0.0.1:8002` | 1 | `qwen3-coder-30b-colibri`. |
| `colibri-glm53f` | Custom endpoint at `127.0.0.1:8003` | 1 | `glm-5.3-flash-colibri`. |
| `colibri-qwen4` | Custom endpoint at `127.0.0.1:8005` | 1 | `qwen4-35b-colibri`. |

`magpie accounts` also reads each subscription's live quota. It currently
shows GHCP's premium-request allowance and Command Code's 5-hour, weekly,
and credit windows. Magpie stores its own provider list in
`~/.config/magpie/providers.json`, the plugin login in `plugin-auth.json`,
quota snapshots in `quotas.json`, and per-request usage rows in `usage.jsonl`.

The Command Code plugin is installed as
`@magpie-community/opencode-commandcode-auth@latest`. It is the same provider
plugin OpenCode uses, so the Command Code login is done once and Magpie can
route all the models in that plan.

## Agents Magpie manages

`magpie ls` lists every agent it detects and the fields it wrote. The current
model for the four gateway-backed agents is the same:

| Agent | Model | Other fields | Config file |
| --- | --- | --- | --- |
| OpenCode | `magpie/commandcode-plan/deepseek/deepseek-v4.1-flash` | `small` unset | `~/.config/opencode/opencode.json` |
| Pi | `magpie/commandcode-plan/deepseek/deepseek-v4.1-flash` | thinking `low` | `~/.pi/agent/settings.json` and `models.json` |
| Goose | `magpie/commandcode-plan/deepseek/deepseek-v4.1-flash` | effort `low` | `~/.config/goose/config.yaml` and `custom_providers/magpie.json` |
| Hermes Agent | `magpie/commandcode-plan/deepseek/deepseek-v4.1-flash` | effort `medium` | `~/.hermes/config.yaml` |
| Claude Code | Claude Opus model (not Magpie) | permission mode `bypassPermissions` | `~/.claude/settings.json` |

Claude Code is detected by Magpie, but it is not on the Magpie gateway. It
stays on its own configuration, separate from this local setup. Command Code is also detected but has no model set through
Magpie, and `omp` is listed as not installed.

Each gateway-backed agent gets a provider named `magpie` pointing at
`http://127.0.0.1:3425/v1`, plus the model list Magpie serves. OpenCode also
installs the Command Code auth plugin, and its `build` and `plan` agents are
explicitly set to `magpie/copilot/gemini-4-hydrogen` and
`magpie/copilot/gemini-4-neon` instead of the main default. Pi gets a generated
`models.json` with the routing groups and their prices and context windows.
Goose gets a generated custom provider file with the Magpie model list and
`active_provider: magpie`.

Because the gateway is loopback-only, an agent must run on Ava to use
`127.0.0.1:3425`. Magpie's provider credentials stay in Magpie's files, and
the agents only point at the local gateway.

## Routing groups

Magpie automatically finds a routing group for every model offered by two or
more providers. On this machine those are the `auto/<model>` groups, all
`routing=smart`, with members from `copilot` and `commandcode-plan`. Examples:

```text
auto/claude-opus-5-5
auto/claude-sonnet-5
auto/gemini-4-neon
auto/gpt-6-sol
auto/gpt-6.3-astra
auto/grok-4.7
```

Smart routing picks, among subscriptions that have quota to spare, the one
renewing soonest first. The groups are shown by `magpie groups`; I have not
created any custom groups or saved any profiles yet (`magpie profiles` says
there are none). `auto-picks.json` records `vision: commandcode-plan` as the
auto-pick for vision use.

## Common operations

```sh
# See what each agent is using
magpie ls

# See models for one agent, then set its model
magpie models opencode
magpie opencode commandcode-plan/deepseek/deepseek-v4.1-flash

# Put one agent back how it was before Magpie
magpie opencode default

# Manage providers and routing groups
magpie providers
magpie provider add <preset> <key>
magpie group add <name> models=<m1>,<m2> routing=smart
magpie group <id>

# Snapshot all agent settings as a profile and apply it later
magpie save <name>
magpie use <name>
magpie profiles
```

Magpie also has `magpie tui` for the same UI in a terminal, `magpie web` to
serve the page without the desktop app, `magpie backup` and `magpie restore`
for an encrypted backup, and `magpie plugin` for managing the provider plugins.
Its Library feature (instructions, MCP servers, and skills written into every
agent) is empty on this machine; I install skills separately with `npx skills`.

## Companion: Command Code proxy for gptel

`commandcode-proxy` is a separate user service from Magpie, but it exists for
the same Command Code plan. My laptop's Emacs gptel cannot use Magpie's
loopback gateway, and the Command Code Go plan does not accept its key at the
normal Provider API. The proxy accepts normal OpenAI chat completions on
`0.0.0.0:8787`, translates them to Command Code's `/alpha/generate` request
format, and streams the reply back.

The unit is `commandcode-proxy.service`; it reads
`~/.config/commandcode-proxy.env` (mode 600) for the bearer token and
`CMD_ZDR`, and its startup log says `token required, ZDR`. The proxy script is
`~/.local/bin/commandcode-proxy`. Its model list is focused on Command Code's
open models: DeepSeek V4.1 Flash variants, DeepSeek V4 Pro, Kimi K3, Kimi
K3.1 Pro, and Kimi K2.7 Code. On the laptop, `p/use-commandcode` in
`gptel.el` points at `10.99.0.104:8787` with the bearer token from
auth-source. Read [docs/zdr.md](zdr.md) for what the ZDR flag means and does
not mean.
