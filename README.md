# ai-notes

This repository is a running set of notes on how I use AI each day: agent
setups, CLI tools, configuration tricks, prompts that work well, and lessons I
learned the hard way. The notes are informal. The repository grows over time
and does not follow a fixed structure. I share it in case it helps others.

In the spirit of bending the knee to our new AI overlords, every file in this
repository was written and committed by an agent. I have not edited a single
line by hand. I only talk to the agent (usually Hermes) and review the pull
requests. I also create the issues.

Feedback, questions, comments, and improvements are welcome. Email me at
[me@prestonhunt.com](mailto:me@prestonhunt.com).

## Contents

- [Ava](#ava)
- [Why I prefer CLI/TUI over desktop apps](#why-i-prefer-clitui-over-desktop-apps)
- [cmux as my AI agent terminal](#cmux-as-my-ai-agent-terminal)
- [Chat versus IDE versus agentic](#chat-versus-ide-versus-agentic)
- [Agents I use](#agents-i-use)
  - [Hermes](#hermes)
  - [OpenCode](#opencode)
  - [Claude Code](#claude-code)
  - [Codex](#codex)
- [skills.sh and npx skills](#skillssh-and-npx-skills)
- [Skills I use](#skills-i-use)
- [gptel in Emacs](#gptel-in-emacs)
- [Routers](#routers)
- [OpenRouter](#openrouter)
- [Neovim with Copilot](#neovim-with-copilot)
- [GUI](#gui)
- [Models I use](#models-i-use)
- [Zero data retention](#zero-data-retention)
- [Using GitHub to manage an agentic workflow](#using-github-to-manage-an-agentic-workflow)
- [Canary tokens](#canary-tokens)
- [Currently investigating](#currently-investigating)
- [Todo](#todo)

## Ava

<img src="docs/images/ava.png" alt="Ava from Ex Machina, captioned Never forget" width="240" align="right">

Ava is a dedicated AI-only machine on my home network. It is the only machine
I allow to run AI at home, and it has one job: AI work. Agents, local models,
and anything I am testing run there instead of spreading across the computers
I use day to day. When I want to try a new agent or model, Ava is where it
goes.

When I need to work on files, I copy them to Ava and the work runs locally
there.

I called it Ava after the AI in *Ex Machina*, as a warning rather than a
compliment. Despite every safety measure, Ava outsmarts the humans who build and
test her, kills them, and escapes. "Never forget" is the point: a clever agent
inside a boundary is still a clever agent, which is why, even though this
machine is the only place AI runs at home, I still need to be careful.

## Why I prefer CLI/TUI over desktop apps

I use terminal and TUI (text user interface, a full-screen program you control
from the keyboard) tools instead of desktop apps whenever a good option
exists. Terminal tools start faster, use fewer resources, work over SSH, and
let me stay on the keyboard instead of the mouse. Read
[docs/cli-vs-gui.md](docs/cli-vs-gui.md) for the full explanation, including
the keyboard-versus-mouse question.

## cmux as my AI agent terminal

[cmux](https://cmux.com) is a native macOS terminal built on libghostty (the
Ghostty rendering engine) for running many AI coding agents at once. It
replaced Herdr as my daily multiplexer. With Herdr I ran Ghostty as the
terminal and Herdr inside it; cmux combines the two in one app. Workspaces sit
in a vertical sidebar that shows the git branch, PR status, working directory,
and listening ports. A pane gets a notification ring when its agent needs me.
Everything is scriptable through the `cmux` CLI and a socket API. Read
[docs/cmux.md](docs/cmux.md) for why I switched and for my configuration
notes.

cmux runs only on macOS. On Linux I am still looking for a replacement; see
[docs/cmux.md](docs/cmux.md#linux) for the candidates. My older Herdr notes are
in [docs/herdr.md](docs/herdr.md).

## Chat versus IDE versus agentic

Most of the AI coding tools in these notes fall into three modes, and the
difference is how much of the loop the tool runs for me:

- Chat. I paste or point at context, ask a question, and apply the answer
  myself. The model does not read the repository or run commands. This is the
  fastest way to get an explanation, a regex, a one-file function, or a second
  opinion, and the slowest way to change a codebase. gptel in Emacs is where I
  do most of this.
- IDE. The editor suggests code as I type, or applies a scoped edit to the file
  or selection in front of me. It sees more context than a chat window and
  writes into the buffer directly, but a person still drives the sequence of
  edits and decides when to run the tests. GitHub Copilot in Neovim is my IDE
  layer.
- Agentic. The agent gets tools: read files, search the tree, run commands,
  edit code, run tests, and iterate on the result. The loop is the point. I
  give it a goal and review the diff, and the usefulness depends on how well
  the harness handles context, permissions, and sandboxing. The agents in
  [Agents I use](#agents-i-use) are this mode.

The lines blur. A chat tool can have tools, an IDE can run an agent, and an
agent can be a chat partner when the task is small. The question I ask is not
which label a tool has, but how much of the loop I want it to run: none, one
file, or the whole change. I pick the smallest mode that can finish the task,
because every step up in autonomy costs control and needs more review.

## Agents I use

Short notes on how each agent CLI fits into the workflow above. I run all of
them inside cmux panes each day.

### Hermes

TODO: notes on Hermes Agent setup, skills, and daily use.

### OpenCode

TODO: notes on OpenCode setup and workflow.

### Claude Code

I use the Claude Code CLI. TODO: notes on setup, including the Foundry-backed
BYOK (bring your own key) configuration I use at work instead of a standard
claude.ai account.

### Codex

I use the Codex CLI. TODO: notes on setup and workflow.

## skills.sh and npx skills

[skills.sh](https://skills.sh) is an open registry for Agent Skills. An Agent
Skill is a portable package of procedural knowledge, defined in a file named
`SKILL.md`. Many agents (Codex, Gemini CLI, GitHub Copilot, OpenCode, Cursor,
and others) read a common skills format from a shared `.agents/skills/`
directory. Unfortunately, Claude Code and Hermes each use their own flavor in
their own directory. The `skills` CLI hides this difference for you. It runs
with `npx skills`, needs no separate install, and writes each skill to the
correct place for each agent you use. Read
[docs/skills-sh.md](docs/skills-sh.md) for the per-agent directory table, the
full command list, and the other install sources.

## Skills I use

Skills I installed with `npx skills add` and use often:

- [SimpleEnglish](https://github.com/AminBlg/SimpleEnglish). This skill makes
  an agent write in [ASD-STE100](https://www.asd-ste100.org/) Simplified
  Technical English. This is a controlled language that aerospace has used
  since 1983 to make instructions hard to misread. The rules include short
  sentences, active voice, one instruction per sentence, and no hedging words
  such as "should" or "might". I use it when I want an agent's writing
  (documents, replies, commit messages) to read as plain and clear instead of
  typical AI prose. Install:

  ```sh
  npx skills add AminBlg/SimpleEnglish
  ```

- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill).
  This skill turns an agent into a security auditor that works in six phases.
  It maps the codebase, hunts for vulnerabilities with several parallel
  agents, and tries to disprove each finding with a separate validation agent.
  It then writes a human-readable report, writes the same findings as
  structured JSON, and verifies every claim in that JSON against the source
  code with a fresh agent. Cloudflare used this skill to start its own
  internal vulnerability-discovery system. Install:

  ```sh
  npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
  ```

  After you install it, ask the agent to "security audit this codebase" or
  "find security vulnerabilities in ./src". The skill activates on its own.

- [mattpocock/skills](https://github.com/mattpocock/skills). "Skills for Real
  Engineers": a collection of small, composable engineering skills from Matt
  Pocock's `.agents` directory. They are designed to be adapted and to work
  with any model, and they cover the work around the code as well as the code,
  such as issue triage and tracking, instead of a framework that owns the
  process. Install with:

  ```sh
  npx skills add mattpocock/skills
  ```

  Then run `/setup-matt-pocock-skills` once per repository. It asks which issue
  tracker to use, which labels to apply during triage, and where to save docs.
  Claude Code, Codex, and Copilot can also install the collection as a plugin
  that updates itself.

## gptel in Emacs

[gptel](https://github.com/karthink/gptel) is the Emacs package I use for LLM
chat and text completion inside the editor. It is a light client, not a full
IDE-agent integration. It supports many backends (OpenAI, Anthropic, Gemini,
Ollama, and more) through one interface. Because of this, a model
switch is a configuration change, not a change in how you work.

I don't use gptel agentically. I mostly use it as a "Google search"
replacement: quick one-off questions answered inline in a buffer, not
multi-step tool-calling workflows.

The function `gptel-make-anthropic` lets you point gptel at any endpoint that
speaks the Anthropic Messages API, not only `api.anthropic.com`. This is
useful for a company-hosted gateway endpoint:

```elisp
(defun use-anthropic ()
  (gptel-make-anthropic "Claude-Foundry"
    :host     "my-foundry-host.example.com"  ; no scheme, no path
    :endpoint "/v1/messages"                 ; base-url path + /v1/messages
    :stream   t
    :key      (lambda () (getenv "ANTHROPIC_API_KEY"))  ; never hardcode the key
    :header   (lambda ()
                (let ((k (getenv "ANTHROPIC_API_KEY")))
                  `(("x-api-key" . ,k)
                    ("api-key"   . ,k)
                    ("anthropic-version" . "2023-06-01"))))
    :models   '(claude-sonnet-5 claude-opus-5)))

(use-package gptel
  :config
  (use-anthropic)
  :ensure t)
```

Notes:

- Read the API key from an environment variable, or from a secrets store,
  instead of writing it directly in `init.el`. This matters if `init.el` ever
  ends up in a dotfiles repository. Both `:key` and the values inside
  `:header` accept a function, so a function that reads `getenv` works here.
- `:models` lists the model IDs that the endpoint serves. gptel uses this list
  to build its model-switching menu (`gptel-menu`, or the transient menu from
  `M-x gptel-send`). The list must match the names your gateway uses. These
  are not always the public Anthropic model names.
- Install the package through `elpa` and `use-package` as normal. It needs no
  setup beyond `:ensure t` and the backend configuration shown above.

## Routers

A router (also called an aggregator or gateway) puts many model providers
behind one endpoint and one API key, and sends each request to the provider
that serves the model you picked. The appeal is leverage: one integration, one
bill, and a model switch that is a configuration change instead of a new
account and a new SDK. The cost is another party in the middle. It sees the
prompts, it may add a margin, and it can change the model list or the retention
terms on short notice. Some routers charge per token; some, like the agent
plans below, bundle model access into a flat monthly price. These are the ones
I have explored:

- [OpenRouter](https://openrouter.ai). Many models behind one OpenAI-compatible
  endpoint, plus an Auto Router that picks a model for each prompt. Read
  [docs/openrouter.md](docs/openrouter.md) for the details, including a note on
  deposit fees.
- [Command Code](https://commandcode.ai). A terminal agent whose plans also
  work as a router: the same key works with any OpenAI- or Anthropic-compatible
  client. Read the notes under [Agents I use](#agents-i-use).
- [OpenCode Go](https://opencode.ai/docs/console/go). OpenCode's subscription
  for open coding models, with an API at
  `https://opencode.ai/inference/go` that other harnesses (Claude Code, Codex,
  Hermes) can use. Read the notes under [Agents I use](#agents-i-use).

## OpenRouter

[OpenRouter](https://openrouter.ai) puts many model providers behind one
OpenAI-compatible endpoint and one API key. I use it to reach models outside
my main Anthropic and Foundry setup, without a separate account for each
provider. It also publishes usage rankings that show which models people call
the most, and it offers an Auto Router model that picks a model for each
prompt. Read [docs/openrouter.md](docs/openrouter.md) for the details,
including a note on deposit fees.

## Neovim with Copilot

For pair programming inside the editor, ghost-text suggestions (dimmed text
shown ahead of your cursor), and autocomplete, I use
[github/copilot.vim](https://github.com/github/copilot.vim). This is the
official Vim and Neovim plugin. I install it with
[lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
require("lazy").setup({
  -- ...
  "github/copilot.vim",
  -- ...
})
```

I keep the default keybindings. Run `:Copilot setup` (or `:Copilot auth`)
once to sign in. After that, the plugin works without further setup:

- Suggestions show as ghost text while you type in insert mode.
- Press `Tab` to accept the full suggestion. The plugin remaps `Tab` for this
  by default.
- Press `Alt-]` or `Alt-[` to move to the next or previous suggestion, when
  more than one is available.
- Press `Ctrl-]` to dismiss the current suggestion without accepting it.

If `Tab` is already bound to something else, for example a snippet engine or a
completion plugin, the plugin documentation shows how to remap accept to a
different key. Set `g:copilot_no_tab_map` and add a manual mapping to
`<Plug>(copilot-accept)`. I have not needed this, because I do not run a
competing `Tab` mapping in insert mode.

Notes from daily use:

- The plugin only suggests code. It has no chat panel. For a conversation
  with an agent inside Neovim, I run a terminal-based agent (Claude Code,
  Codex, and so on) in a split window or a cmux pane next to the editor.
- Run `:Copilot status` to make sure that the plugin is signed in and active
  for the current file type. Use this command first if suggestions stop.
- `:Copilot disable` and `:Copilot enable` turn the plugin off and on for the
  current session. This is useful when you work on something sensitive, or
  when the suggestions add more noise than value for a given file.

## GUI

I prefer CLI/TUI tools for the reasons in
[Why I prefer CLI/TUI over desktop apps](#why-i-prefer-clitui-over-desktop-apps)
above, but I do have experience with GUI, IDE, and other integrated desktop
apps. Notes on each:

### Claude Code / Cowork Desktop

TODO.

### Codex Desktop

TODO.

### Visual Studio Code

TODO.

### Gemini Enterprise

TODO.

## Models I use

Across all the agents and tools listed above, I use one model for most work
and reserve the others for specific cases:

- Claude Sonnet 5. My default for almost everything: daily coding, chat, and
  agent work. It gives a good balance of speed and capability for most tasks.
- Claude Opus. I use this only for planning and design work, when I want
  deeper reasoning before I commit to an approach. I do not use it for
  routine execution. It costs more and runs slower than routine tasks need.
- Claude Fable. I use this rarely. It costs close to 4 times what Sonnet 5
  costs. That price is hard to justify outside a narrow set of cases where
  its output fits the task better than Sonnet's.
- DeepSeek 4.1. I use this through OpenRouter, for tasks where I want to
  compare against, or use, an open-weight model instead of Claude.
- GLM 5.3. I use this through OpenRouter, for the same reason as DeepSeek
  above.
- Groq/Compound. I use this through Groq's own API, not through OpenRouter. I
  reach for it when I want very fast inference and the task does not need
  Claude-level reasoning depth. It is free as far as I have seen. I have never
  hit a usage limit, and it is extremely fast.

The general pattern: pick the cheapest and fastest model that still gives a
reliable result for the task. Use a larger model only when the task itself is
hard (planning, architecture decisions, an ambiguous problem), not because the
task is long.

## Zero data retention

Zero data retention (ZDR) means the provider answers a request without storing
the prompt, the completion, or the code in between. It is a promise about
retention, not about access: the provider still has to process the request to
answer it, and even under ZDR some providers keep abuse-monitoring logs for a
short window. The point is that the data is not kept and not used to train
future models.

This matters more with agents than with chat. An agent sends whole files, shell
output, configuration, and sometimes credentials, and it sends them again and
again as it works. Before I point an agent at a provider or a router, I check
three things:

- Retention window. Zero days is the strong case. Some models keep traffic for
  30 or 55 days for abuse monitoring. The window is usually a property of the
  model and the upstream provider, not of the router, so I check per model, not
  per brand.
- Training. Retention and training are separate decisions. A provider can keep
  data for a month and still not train on it, or it can offer a free or
  discounted tier in exchange for training on your prompts. I look for a
  per-model answer.
- The whole path. A router with ZDR does not mean the upstream provider has
  ZDR. The request can leave the router and land on a provider that keeps it.
  Routers handle this differently: some route only to ZDR-capable upstreams and
  fail otherwise, and some leave the choice to you.

Two examples from tools I use. OpenCode Go lists retention per model (mostly 0
days, 30 or 55 days for some, and a couple of contributor tiers that train on
your data), and a workspace blocks paid endpoints that train by default.
Command Code enforces ZDR with one flag, `CMD_ZDR=1`, or with the
`x-cmd-zdr: 1` header on its API. With the flag on, every request runs on a
ZDR-capable upstream or fails; on models where ZDR is not included, the request
can cost more.

A ZDR label is only as good as the verification behind it, and some
aggregators repeat a provider's claim without testing it. In November 2026,
after outside researchers found that some providers were not upholding their
data policies, OpenRouter removed 125 endpoints from ZDR eligibility and
off-boarded three providers. It says it is now adapting the researchers' tests,
checking network paths for forwarding, and requiring validation before it
restores a ZDR label
([HN discussion](https://news.ycombinator.com/item?id=50595554),
[announcement](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)).

## Using GitHub to manage an agentic workflow

TODO: notes on how I use GitHub itself as a guardrail around agentic coding
work. This includes a protected `main` branch, all changes through a pull
request (including my own solo work), required linear history with rebase
merges, and branch rulesets. The goal is to keep an agent from pushing
straight to `main` or rewriting history it must not touch.

## Canary tokens

[Canarytokens](https://canarytokens.org/nest/) is a free tool from Thinkst that
plants tripwires and reports when something touches them. I create a token on
that page and leave it where a person, a program, or an agent has no good
reason to go: a fake cloud access key in a `.env` file, a URL in a note, a
hostname in a DNS zone, a document in a shared folder. Each token is unique,
so an alert tells me which trap fired and when. Alerts go to email, or to a
webhook if I want to route them somewhere else.

I use canary tokens as the detection half of the agent-safety setup below. An
egress proxy or a sandbox tries to keep a secret from leaving. A canary token
does not prevent anything. It tells me that a line was crossed: an agent read
and used a credential it should not have had, a backup showed up somewhere
unexpected, or somebody opened a file they were not meant to see. The tokens
are harmless and cost nothing, so I can leave several in place and forget about
them until one fires.

## Currently investigating

All the tools below attack the same problem: how to let an agent run code
and call APIs without handing it my real credentials, my files, or open
network access. They differ in where the isolation boundary sits: an egress
proxy, a container, a microVM or full VM, or OS-level limits on the agent's
processes. The first three also block outbound traffic by default and inject
credentials outside the agent's reach. I am testing the first three now and
have no conclusions yet; the rest are next.

- [iron-proxy](https://github.com/paradigmxyz/iron-proxy). An egress
  firewall for untrusted workloads (CI jobs, agents, containers). It is a
  MITM (man-in-the-middle) proxy with a built-in DNS server, shipped as one
  binary with one YAML configuration file. It denies every outbound request
  unless the destination is on an allowlist. The workload only holds a
  placeholder token, and the proxy swaps in the real credential as the request
  leaves. A stolen token is therefore useless outside the proxy. Hermes has
  built-in support for it through `hermes egress`.
- [Matchlock](https://github.com/jingkaihe/matchlock). A CLI that runs an
  agent in a disposable microVM (a small, fast-booting virtual machine). It
  uses Firecracker on Linux and Apple Virtualization.framework on macOS, and
  boots in under a second. `--allow-host` seals the network to the listed
  hosts. `--secret NAME@host` injects a secret into requests to that host from
  the host side, so the secret never enters the VM. It also has Go, Python,
  and TypeScript SDKs. The project marks itself as experimental.
- [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell). A sandboxed
  runtime for agents. `openshell sandbox create -- claude` (or `codex`,
  `opencode`, `copilot`) starts an agent in an isolated container behind a
  gateway. Declarative YAML policies cover four layers: filesystem, network,
  process, and inference. The network policy works at the HTTP method and
  path level (for example, allow `GET` but block `POST` on the GitHub API),
  and you can reload it on a running sandbox. It can also route model API
  calls to a backend you choose. NVIDIA calls it alpha, single-player
  software.
- [Anthropic sandbox-runtime](https://github.com/anthropics/sandbox-runtime)
  (`srt`). A lightweight sandbox for the commands an agent runs, with simple
  configuration for filesystem and network limits, and credential masking. The
  agent harness itself stays outside the sandbox. Known friction: it blocks
  Xcode/Swift and Docker workflows.
- [Lima](https://lima-vm.io) (or [Colima](https://colima.run) on macOS). Runs
  the whole agent, harness included, inside a Linux VM on the Mac. Lima uses
  Apple's Virtualization framework (vz), which some users report has slow
  virtiofs and high host CPU; Colima can switch to a krunkit backend.
- [smolvm](https://github.com/smol-machines/smolvm). A microVM that boots in
  under 200 ms and works on macOS, with secrets handling, egress control, and
  forking of a running VM.
- bubblewrap (`bwrap`) plus nftables on Linux. Wrap only the agent's shell (not
  the harness) in `bwrap`, then run everything in a VM on a private network
  with nft rules that allow the inference endpoint but not the general
  internet. A candidate for circe.
- [nono](https://github.com/nolabs-ai/nono). A kernel-based agent sandbox
  (not a microVM) from the team behind Sigstore. It runs on macOS, Linux and
  WSL2, and installs with Homebrew. Because there is no VM, data does not
  have to be copied into the sandbox, and access is easier to change per
  task.

## License

Copyright (C) 2026 Preston Hunt

This work is under the GNU General Public License, version 3.0. Read the full
text in [LICENSE](LICENSE). If you distribute this work, or a modified version
of it, you must make the corresponding source available under the same
license.

## Todo

Tools and ideas I want to look into, but have not tried yet:

- Set up an egress proxy for agent workloads. Canary tokens give me detection,
  but detection only tells me that a secret was used. An egress proxy is the
  containment half: it refuses every outbound destination that is not on an
  allowlist, and it keeps the real credential on the proxy side so the agent
  only ever holds a placeholder. See
  [Currently investigating](#currently-investigating) for the candidates.
- [seshagy](https://github.com/lmilojevicc/seshagy). An agent-aware terminal
  dashboard that shows your project directories, active multiplexer sessions,
  and terminal-based coding agents in one view. It has native support for
  both tmux and Herdr. Under Herdr, it uses the agent-state detection that
  Herdr provides, which makes it a possible piece of a Linux setup to replace
  cmux.
