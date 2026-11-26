# OpenCode

[OpenCode](https://opencode.ai) is an open source (MIT) coding agent with a
terminal UI, desktop app, and web client. These notes cover the agent and its
optional Go subscription.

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
