# OpenCode

[OpenCode](https://opencode.ai) is an open source (MIT) coding agent. It runs
as a terminal UI, a desktop app, and a web app. It reads its provider and model
catalog from [models.dev](https://models.dev) and accepts custom providers, so
the harness does not depend on one model vendor. That is why it is my default:
Claude Code, Codex, and Command Code are tied to the companies that publish
them, while OpenCode lets me change providers and models without leaving the
agent.

## Install

```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

Or use a package manager:

```sh
brew install anomalyco/tap/opencode-v2
npm install -g @opencode/cli
```

## Connect a provider

Run `/connect`, choose a provider, and enter its credentials. Then run
`/models` to pick a model. The catalog is from models.dev. To add a provider
that is not in the catalog, define it in `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "name": "Acme",
      "env": ["ACME_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.acme.example/v1"
      },
      "models": {
        "qwen3-coder": { "name": "Qwen 3 Coder" }
      }
    }
  }
}
```

This is the part that matters to me: the provider is configuration, not a
different agent. I can move between an Anthropic model, an OpenRouter model, a
local Ollama model, and an OpenCode Go model with `/models`.

## Agents and workflow

OpenCode ships a `build` agent and a read-only `plan` agent, switched with
`Tab`. I use `plan` to read an unfamiliar codebase and agree on an approach,
then `build` to make the changes. `@general` is a subagent for searches and
multi-step side tasks. I run OpenCode in a cmux pane next to the editor, like
the other agents in this repository.

## Skills

Skills are the reason OpenCode is more than a generic harness for me. A skill
is a directory with a `SKILL.md` and, optionally, scripts, references, and
templates. OpenCode advertises each skill to the model by name and description.
The model loads the body with the `skill` tool only when the skill is relevant,
so the full instructions do not sit in every prompt.

### Where it looks

OpenCode discovers skills automatically in these locations:

| Scope | Sources |
| --- | --- |
| Global | `~/.config/opencode/skills` |
| Global compatibility | `~/.claude/skills`, `~/.agents/skills` |
| Project | `.opencode/skills` |
| Project compatibility | `.claude/skills`, `.agents/skills` |

For project sources, it searches from the current directory up to the project
root. A skill is either a root-level `*.md` file or a directory containing
`SKILL.md`; the directory form is recommended because it gives supporting files
a private base directory.

The compatibility rows are the useful part. Skills I installed for Claude Code
or for the shared `.agents` format show up in OpenCode without a second install.
When the source changes, OpenCode reloads the skill.

### Extra sources and remote catalogs

Add more directories or HTTP catalogs with the `skills` array in
`opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "./team-skills",
    "~/shared/opencode-skills",
    "https://example.com/opencode/skills/"
  ]
}
```

An HTTP catalog is a base URL with an `index.json`:

```json
{
  "skills": [
    {
      "name": "git-release",
      "version": "3",
      "files": ["git-release.md", "references/release-policy.md"]
    }
  ]
}
```

OpenCode downloads each file from `<base-url>/git-release/<file>` and refreshes
its cache when `version` changes. That is the closest thing to an agent
updating its own skill set: point it at a catalog, publish a new version, and
the next run uses the new skill. It still loads skills on demand and does not
rewrite its own instructions.

### Permissions

Skills are selected by ID. Use the `skill` permission action to allow, ask, or
deny them, either globally or per agent:

```jsonc
{
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ]
}
```

## OpenCode Go

OpenCode Go is OpenCode's optional subscription for open coding models. I do
not subscribe to it, so this is a note on what it offers rather than a
recommendation from daily use. It is easy to confuse with OpenRouter, but they
are different layers: OpenCode is an agent that runs tools in a repository,
OpenRouter is a router that forwards requests to model providers, and OpenCode
Go is a plan that gives the agent access to models.

OpenRouter bills per token, with a processing fee on deposits. OpenCode Go is a
flat monthly price, and its team negotiates bulk discounts and reserved GPU
capacity, then passes the savings on as a larger monthly allowance rather than
a lower per-token price.

| Plan | Price | Included usage |
| --- | --- | --- |
| Go | $10/month | Lower-cost access to the models below |
| Go Plus | $40/month | Higher usage limits across the models below |
| Go Teams | $20/member/month | Each member gets their own limits, 2-member minimum |

On Go and Go Plus, one allowance covers every paid model. The 5-hour limit is
20% of the monthly allowance, and the window starts when the allowance is first
used. The weekly limit is 50% and resets on Monday at 00:00 UTC. The monthly
allowance resets when a new paid period starts. Go Teams gives each member
their own allowance.

The plans cover models that OpenCode has tested and benchmarked, such as Kimi
K3, GLM-5.3, DeepSeek V4.1 Flash, Qwen 3.8, and MiniMax M3. The list changes as
models come and go. Subscribe in the OpenCode Console, connect with `/connect`,
and pick a model with the `opencode-go/` prefix. It is optional and there is no
lock-in: OpenCode still works with any other provider.

The plan also exposes an API at `https://opencode.ai/inference/go`. Other
harnesses such as Claude Code, Codex, and Hermes can use it. Clients should
identify themselves with their own user agent and send a stable session ID in
`x-opencode-session` so OpenCode can route and cache the requests.

## Notes

- The skill ID comes from the path, not the frontmatter name. A skill at
  `.opencode/skills/release/SKILL.md` has the ID `release`.
- `metadata.opencode/autoinvoke: false` hides a skill from the model's list but
  keeps it loadable by ID.
- A skill without a `description` is not advertised. Put the trigger conditions
  in the description, not only in the body.
