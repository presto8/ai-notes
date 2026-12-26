# How my setup stacks up against "Getting started with open models"

The gist [Getting started with open models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0)
is a tour of harnesses, open-weight models, local inference, and the privacy
and security trade-offs around them. This note compares its advice with what
is documented in this repository. It is a snapshot, not a verdict on the gist
or a plan to adopt everything in it.

## Summary

| Topic | Gist advice | Where I am | Verdict |
| --- | --- | --- | --- |
| Harness and model are separate choices | Pick a harness and a model independently; most are interchangeable | Run Claude Code, Codex, OpenCode, and Hermes in cmux; default mostly to Claude, with open models through OpenRouter | Aligned |
| CLI/TUI over desktop apps | Start with a terminal harness such as OpenCode; alternatives include Pi, Maki, and agent-aware terminals | Prefer CLI/TUI, use cmux, and keep Herdr notes for Linux | Aligned; Pi and Maki are not documented |
| OpenCode as the starter harness | Start with OpenCode if you come from Claude Code | OpenCode is in daily use, but the README section is still a TODO | Installed but under-documented |
| General-purpose chat and browser agent | Use Goose as a separate general agent, not a coding harness | Use gptel in Emacs for one-off questions; no Goose or browser-driving agent is documented | Different tool for the same job; browser/Drive automation is a gap |
| Hosted open models through OpenRouter | One OpenRouter key, $10-$20, US providers only, optional ZDR filter | OpenRouter is the path for DeepSeek 4.1 and GLM 5.3; docs cover Auto Router, rankings, fallback routing, and the ~5% deposit fee | Aligned; US-only routing is not documented |
| ZDR and provider trust | Treat ZDR as a useful label, not a guarantee; the middleman matters | docs/zdr.md checks retention, training, and the whole path, and covers the November 2026 OpenRouter ZDR incident | Ahead of the gist on verification detail |
| Frontier open models | Try Kimi K3 as the open-weight Opus, Kimi K3.1 Pro as Fable, plus GLM 5.3, DeepSeek V4 Pro, MiMo, MiniMax, Inkling | Models I use are Claude Sonnet 5 as the default, Opus for planning, Fable rarely, DeepSeek 4.1 and GLM 5.3 through OpenRouter, and Groq/Compound | Uses open models for comparison, but not Kimi or the newer alternatives; Claude remains the default |
| Daily-driver "Flash" models | Use `deepseek/deepseek-v4.1-flash` and `z.ai/glm-5.3-flash` for everyday work; they reward cache hits | DeepSeek 4.1 and GLM 5.3 are used, but the Flash variants and cache economics are not documented | Gap worth testing |
| API pricing versus subscriptions | Paying per token makes you a better tokenomist and avoids vendor lock-in; subscriptions trade cost for limits and lock-in | Pay API pricing through OpenRouter and Foundry; docs/opencode.md explains OpenCode Go and why I do not subscribe | Aligned and already documented |
| Benchmarks | Ignore most benchmarks; judge by results | Use OpenRouter popularity rankings and direct comparison; no benchmark-based decisions are documented | Aligned in practice |
| Local models | Run smaller models locally for everyday coding and text tasks; use LM Studio on a Mac, with MLX or GGUF quants; serious GPUs can use VLLM or llama.cpp | Ava exists for AI work including local models, but no local runtime, hardware spec, model list, or local server setup is documented | Largest gap |
| HuggingFace and `hf` | Get a HuggingFace account and learn the `hf` CLI; it is where local weights come from | Not mentioned in the notes | Gap, follows from the local-model gap |
| Remote and distributed use | Serve an OpenAI-compatible endpoint from the GPU machine, use ACP, or drive a harness remotely | Use cmux over SSH and remote tmux; copy files to Ava for local work | Different approach; exposing a local OpenAI-compatible server would fit the gist's model |
| Tool use, MCP, skills, AGENTS.md | Harnesses all support MCP, tools, AGENTS.md, and skills, so switching does not lose scaffolding | Heavy use of skills.sh and portable skills; MCP is not documented | Skills aligned; MCP is a gap |
| Vision and other modalities | Many models handle images; local speech, image, and video models have their own runtimes | Notes are text and coding only; no speech, image, or video model workflow is documented | Gap, lower priority than local LLMs |
| Autocomplete and FIM models | Copilot-style completion is FIM work; Zeta2 from Zed is the standout hosted option | Neovim with github/copilot.vim for ghost text | Different editor and hosted tool; aligned on keeping completion separate from agentic work |
| Rented GPUs | Runpod and Vast.ai are practical for privacy, batch jobs, or experiments | Not documented | Gap, but only relevant if local capacity is not enough |
| Agent security and tool permissions | Weights are inert; agents are the risk. Check a harness's default tool permissions before use; Goose and OpenCode are liberal by default | Canary tokens and sandbox/egress research (iron-proxy, Matchlock, OpenShell, srt, Lima, smolvm, bwrap, nono) | Ahead on containment plans; harness permission defaults are not audited in the notes |
| Privacy and retention | Inference APIs log, add guardrails, and may make multiple model calls; ZDR is a leap of faith; sensitive work should not touch a public API | docs/zdr.md and the canary-token setup already treat retention as per-model and path-wide | Aligned and more concrete |

## Where my setup is ahead

- **ZDR verification.** The gist makes the case that a ZDR label is only as
  good as the verification behind it. docs/zdr.md already checks retention
  window, training use, and the whole path, and it records the November 2026
  OpenRouter incident where 125 endpoints lost ZDR eligibility. This is the
  same skepticism with more operational detail.
- **Containment research.** The gist's security section warns that the harness
  is the risk, not the weights. My notes list concrete isolation candidates
  and separate detection (canary tokens) from containment (egress proxy and
  sandboxes). That is ahead of the gist's general warning.
- **Skills as portable scaffolding.** The gist says skills and AGENTS.md travel
  across harnesses. This repository already runs multiple harnesses and uses
  `npx skills` to install the same skills into each agent's directory.
- **Terminal workflow.** The gist leans toward terminal harnesses and mentions
  agent-aware terminals. cmux, Herdr notes, and the CLI/TUI rationale are a
  more developed version of the same preference.
- **Token economics.** The gist argues for API pricing and against vendor
  lock-in. My notes already pay per token, document OpenRouter's deposit fee,
  and explain why OpenCode Go is not used.

## Where the gist has advice my setup does not cover yet

### Local models are the biggest missing piece

The gist spends a lot of space on local inference: LM Studio, MLX on Macs,
GGUF, Qwen and Inkling quants, VLLM and llama.cpp on GPUs, and keeping up with
new releases. My notes say Ava runs local models, but they do not record which
runtime, hardware, quantisation, or models are used, or how a local endpoint is
exposed to the laptop. Without that, the notes cannot show whether local
models are actually covering the "SQL CTE", `tc`, and "squash these commits"
class of daily tasks the gist describes.

A useful first step would be a local-model note for Ava: hardware, runtime,
model list, startup command, and whether an OpenAI-compatible server is
reachable from the other machines.

### OpenRouter settings and Flash models

- **US-based routing.** The gist sets OpenRouter to US-based providers by
  default. My OpenRouter notes do not mention provider geography, although
  docs/zdr.md does care about upstream routing.
- **Flash variants.** The gist recommends `deepseek/deepseek-v4.1-flash` and
  `z.ai/glm-5.3-flash` as daily drivers because they are close to frontier
  quality for much less money and reward cache hits. I use DeepSeek 4.1 and
  GLM 5.3, but not the Flash variants. A cost and cache comparison against
  Sonnet 5 for routine work would be a direct test.
- **Frontier open models.** Kimi K3 and K3.1 Pro are the gist's open-weight
  answer to Opus and Fable. They appear in my OpenCode Go notes as models in
  that plan, but not in my Models I use section. MiMo, MiniMax M3, Inkling,
  and Ergo are also absent. The gist's own point is that the landscape moves
  quickly, so these are worth trying rather than adopting wholesale.

### General-purpose chat and browser agent

The gist recommends Goose for questions and browser/Drive tasks because
coding harnesses are system-prompted for code. I already separate chat from
agentic work by using gptel in Emacs, which matches the principle. What is
missing is a browser-driving or desktop-agent tool for tasks that are not
code. If that need comes up, Goose is the gist's candidate to evaluate.

### MCP and other modalities

- **MCP.** Skills are well covered, but the notes do not mention MCP servers
  or a policy for when to use them. The gist treats MCP as standard harness
  scaffolding, so the gap is in what I have written down, not necessarily in
  what the harnesses support.
- **Speech, image, and video models.** The gist lists Kokoro, Whisper, YOLO,
  Winnow, ComfyUI, Flux, Qwen Image, WAN, and others. My notes do not cover any
  of these workflows yet.

### Autocomplete trade-off

The gist is skeptical of old FIM models and points to Zeta2 from Zed as the
current standout, preferably hosted. I use GitHub Copilot in Neovim. That is
consistent with my preference for Neovim and keyboard-only work, so switching
editors for Zeta2 would be a larger trade-off than the gist implies. It is
still a reminder that my completion setup is a hosted subscription and a
different layer from the API-paid agent work.

### Harness security defaults

The gist warns that Goose and OpenCode have permissive default tool-call
settings. I use OpenCode daily and have sandbox candidates queued, but the
notes do not audit the default permissions of each harness I use. A short
permission checklist for OpenCode, Hermes, Claude Code, and Codex would close
that gap before adopting more agents.

## Bottom line

My setup already matches the gist on the main architectural choices: separate
harness from model, prefer terminal tools, use OpenRouter for hosted open
models, pay per token instead of buying lock-in, and treat ZDR as something to
verify. It is ahead on concrete ZDR checks, skills packaging, sandbox research,
and terminal workflow details.

The largest differences are all on the "try it and write it down" side:
local models on Ava, Flash variants and provider-geography settings on
OpenRouter, Kimi and other open-weight frontier models, a general-purpose
agent for non-code tasks, and a documented policy for MCP and harness tool
permissions. The gist is useful less as a list of things to switch to and more
as a checklist of areas my notes have not covered yet.
