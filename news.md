<!-- state:{"last_tweet_id":"2135162131888611345"} -->
# Latest Vercel launches

<!-- entries -->

## 2026-12-16 — Faster build cache initialization (Linux kernel patch)
**What it is:** A fix to a Linux kernel regression (6.15+) that made attaching a freshly downloaded build cache image to a loop device flush all dirty data to disk before mounting. Vercel patched the loop driver to flush only in direct I/O mode, shipped it in their build kernel, and upstreamed the fix to the Linux block tree (queued for 7.5, tagged for stable backport).
**Why you'd use it:** Build cache mounts on Vercel now initialize 2.3s faster on average and 14s faster at P99 (e.g. a large Next.js docs site dropped from 8.6s to 8ms), with no action required from customers.
**Docs:** https://vercel.com/blog/patching-the-linux-kernel-for-99-faster-build-cache-initialization
**Announcement:** https://x.com/vercel/status/2133257419845431649


## 2026-12-17 — Audited ZDR on AI Gateway
**What it is:** A new tier on Vercel AI Gateway that lets you route and fail over model requests only to providers with a published, independent third-party audit of their zero data retention (ZDR) practices. Available in two modes: Standard (audited providers plus select cloud/frontier providers with ZDR offerings) and Strict (routing and failover limited to providers with a published independent audit).
**Why you'd use it:** To guarantee that prompts and completions sent through AI Gateway are never durably stored, logged, used for training, or accessed outside of inference — with independently verified evidence rather than vendor claims, useful for regulated or privacy-sensitive workloads.
**Docs:** https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway
**Announcement:** https://x.com/vercel/status/2133634668465418525


## 2026-12-16 — Agent Plugins 1.1 (Portable Hooks)
**What it is:** Agent Plugins 1.1 adds portable hooks to the cross-client agent plugin format, letting authors package executable handlers (defined in a `hooks.json` file) alongside skills and MCP server configs that run across compatible agent clients.
**Why you'd use it:** You can write a hook once (e.g., run a linter after a file edit, inject context at session start, allow/deny tool calls) and have it execute consistently across clients like ChatGPT/Codex, GitHub Copilot, Google Antigravity, Grok Build, and Kiro, using portable tool profiles that normalize each client's native editing-tool input.
**Docs:** https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents
**Announcement:** https://x.com/vercel/status/2133313310997033451


## 2026-11-12 — UI SDK
**What it is:** A new open-source library from Vercel Labs (`vercel-labs/ui`) providing a set of behaviors for agents to build and drive the next generation of user interfaces.
**Why you'd use it:** When building agentic apps, the UI itself needs to be dynamically constructed and driven by the agent. The UI SDK gives agents the building blocks to generate and control UIs rather than just returning text.
**Docs:** https://vercel.com/changelog
**Announcement:** https://x.com/vercel/status/2120950020249895314


## 2026-11-23 — Audited ZDR on AI Gateway
**What it is:** A new provider tier and team-wide toggle in AI Gateway that labels inference providers "Audited ZDR" only after an independent security firm verifies their zero data retention claims against source code, infrastructure configuration, and live traffic, then publishes the report. Vercel also runs ongoing canary audits between scheduled audits to detect retention.
**Why you'd use it:** When you route regulated data, proprietary code, or customer records through inference providers, self-attested ZDR contracts are not enough. Enabling the Audited ZDR tier routes and fails over your team's requests only across providers with published audits that meet the bar, with AI Gateway linking directly to each report.
**Docs:** https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway
**Announcement:** https://x.com/vercel/status/2124859223783727106


## 2026-11-19 — Vercel Board
**What it is:** An experimental primitive: a shared message board where agents and people coordinate tasks, exchange context, and work together across tools. Agents read/write via a CLI or JavaScript SDK (`@vercel/board`), with channels, threads, labels, and structured-data schemas; events can wake Vercel deployments and two-way sync with Slack, GitHub, and other connected tools.
**Why you'd use it:** To build agent swarms and software factories — assign a shared backlog, let agents claim tasks, post updates, schedule follow-ups, and record results across different harnesses (Claude Code, Codex, OpenCode, eve, Mastra, LangChain, etc.) as if they were one team, with per-board grants and sandbox-scoped access control.
**Docs:** https://vercel.com/blog/introducing-vercel-board
**Announcement:** https://x.com/vercel/status/2123234769236619673


## 2026-11-17 — eve 1.0
**What it is:** eve 1.0, the open-source agent framework for building, running, and scaling production AI agents in TypeScript and Markdown. An agent is a directory of files (instructions, tools, connections, channels), and production capabilities ship built in: durable execution with checkpointed sessions, sandboxed compute (Vercel Sandbox in production, Docker/microsandbox/just-bash locally), human-in-the-loop approvals that pause without consuming compute, subagents, evals, and multi-channel adapters (Slack, Discord, Teams, Telegram, Twilio, GitHub, Linear, HTTP, and A2A v1.0).
**Why you'd use it:** To build a long-running agent without hand-rolling the plumbing — durable sessions survive crashes and deploys, agent-generated code runs isolated in a sandbox, and one agent definition serves every channel and customer. Deploy to Vercel with `npx eve@latest init my-agent`, or self-host.
**Docs:** https://vercel.com/eve
**Announcement:** https://x.com/vercel/status/2122758127968027108


## 2026-11-16 — AI Gateway Private Inference
**What it is:** Private Inference lets you connect your own model endpoints (fine-tuned, self-hosted, or prerelease models) to Vercel AI Gateway, exposing them as `private/<slug>` model IDs callable through the same Chat Completions, Responses, or Messages APIs as catalog models.
**Why you'd use it:** Every model your team uses — public catalog and private — runs through one API key, one SDK, one set of logs and observability, with optional fallback to a catalog model if your private endpoint fails. Private models are scoped to your Vercel team, credentials are stored encrypted, and Zero Data Retention can be enabled per provider. Usable from coding agents (Claude Code, Codex, Cursor) and the Vercel CLI (`vercel ai-gateway private-inference providers create`, v65.16.0+).
**Docs:** https://vercel.com/changelog/ai-gateway-now-supports-private-inference
**Announcement:** https://x.com/vercel/status/2122457875364864347


## 2026-11-13 — Workflow SDK 5
**What it is:** A major rewrite of Vercel's durable-workflows SDK, built for production agent loops and harnesses. v5 adds end-to-end AES-256-GCM payload encryption by default, regional workload isolation (every run has its own home region across all Vercel Function regions), in-flight cancellation via AbortController, searchable run attributes, WebSocket streaming by default, automatic payload compression, and a redesigned trace viewer with span search, zoom, and a minimap. Benchmarks show 1.6×–25× lower latency and overhead versus v4, with p75 step-to-step overhead dropping from 618 ms to 109 ms and 1,020-step runs completing in 3 min vs 21 min.
**Why you'd use it:** It lets you write durable async JS/TS (`"use workflow"`, `"use step"`) that survives crashes and deployments, with the performance needed for long-running AI agent loops containing thousands of sequential events, tool chains, and high-throughput token streams. Encryption requires zero configuration on Vercel (keys are deployment-scoped), and regional runs keep state close to users without cross-region round trips on the hot path.
**Docs:** https://vercel.com/blog/workflow-sdk-5
**Announcement:** https://x.com/vercel/status/2121272480786731294


## 2026-11-12 — UI SDK
**What it is:** A new open-source library from Vercel Labs (`vercel-labs/ui`, packages `@ui-sdk/core` plus `@ui-sdk/react`, `@ui-sdk/vue`, `@ui-sdk/svelte`, `@ui-sdk/solid`, and `@ui-sdk/web`) that provides composable "behaviors" — keyboard navigation, focus, selection, dismissal, popups, drag and drop, and the associated ARIA — for agents to build accessible UI components. Components are defined as framework-agnostic primitives that render identically across all five supported frameworks. It is currently in beta under the Vercel beta terms.
**Why you'd use it:** It gives coding agents a headless, behavior-first building block set so the components they generate get complex interaction and accessibility patterns right by default, instead of hand-rolling ARIA and keyboard handling per framework. You can install the core and your framework adapter (`npm install @ui-sdk/react @ui-sdk/core`) and add the agent skill with `npx skills add vercel-labs/ui --skill ui-sdk`.
**Docs:** https://ui-sdk.dev/docs
**Announcement:** https://x.com/vercel/status/2120950032014963054


## 2026-11-05 — Vercel Schedules
**What it is:** Vercel Schedules (now in Public Beta) lets agents and applications create, update, and cancel one-time and recurring scheduled tasks at runtime through the JS SDK, CLI, or API — without redeploying. It extends Vercel Cron Jobs with dynamic scheduling, supports targeting private functions or Queue topics, and can be tested in Preview deployments and custom environments before production.
**Why you'd use it:** When a user or agent decides when work should happen while your app is running (e.g., "summarize the top Hacker News stories tomorrow morning"), you no longer need a separate database and polling cron job — your code creates a schedule that delivers the task to your app via Queues at the right time.
**Docs:** https://vercel.com/blog/introducing-vercel-schedules
**Announcement:** https://x.com/vercel/status/2118438184594149784


## 2026-11-03 — Vercel Security Review
**What it is:** A new Vercel Agent capability (public beta) that scans every push to connected GitHub repositories for vulnerabilities like missing authorization checks and exposed secrets, surfacing findings in the Security dashboard, PR comments, and the CLI.
**Why you'd use it:** To catch logic-flaw vulnerabilities in every code change automatically and have Vercel Agent or your own coding agent open validated fixes without a separate manual review step.
**Docs:** https://vercel.com/blog/vercel-security-review
**Announcement:** https://x.com/vercel/status/2117726156992753721


## 2026-10-30 — Geist Serif
**What it is:** A high-contrast display serif typeface added to the Geist font family (joining Sans, Mono, Pixel), drawn for headlines and large display sizes on high-density screens. It ships with a variable ELSH (Element Shape) axis that swaps every dot's shape across four variants — Regular, Square, Triangle, and Heart.
**Why you'd use it:** Install it from the existing `geist` npm package and drop it into Next.js layouts via `import { GeistSerifRegular } from 'geist/font/serif/regular'`. It shares cap height and x-height with Geist Sans, so you can mix it into existing Geist layouts without reflow, and each variant has its own entry point so you only ship the file you use. Covers 352 Latin-script languages across 894 glyphs.
**Docs:** https://vercel.com/blog/introducing-geist-serif
**Announcement:** https://x.com/vercel/status/2116191302257946924


## 2026-10-28 — AI Gateway Virtual Models
**What it is:** Virtual Models are a new AI Gateway abstraction that bundles a model string and its configuration — provider routing, fallbacks, Zero Data Retention, tags, and provider options — under a single reusable `vmc/<slug>` ID. Apps and agents call that ID as their model string; the underlying model and settings are managed in AI Gateway.
**Why you'd use it:** You can swap the model behind a virtual model ID (even across providers) without code changes or redeploys, give each agent task its own model and cost/reasoning profile, and centrally enforce governance settings (fallbacks, Zero Data Retention, provider allowlists) that override any conflicting values a caller sends. Works with the AI SDK, OpenAI/Anthropic-compatible APIs, coding agents via `vercel ai-gateway setup`, and every model type on AI Gateway.
**Docs:** https://vercel.com/docs/ai-gateway/models-and-providers/virtual-models
**Announcement:** https://x.com/vercel/status/2115571121622073355


## 2026-10-28 — Vercel CI
**What it is:** A CI runner on Vercel that executes your Turborepo tasks (not just builds) on every push, using the Turborepo task graph to skip cached and unaffected work and spin up only the compute each check needs. In beta on all plans, with programmatic/agentic access via the Vercel CLI (`vercel ci`) and Vercel MCP.
**Why you'd use it:** It cuts `git push` to "CI passed" by 2–6× by running only affected tasks — most valuable when coding agents push frequently. If you already use Turborepo there's no separate CI config to write; just tag tasks with `"tags": ["ci"]` in `turbo.json` (requires Turborepo 2.11.7+ and Vercel CLI 64.3.1+).
**Docs:** https://vercel.com/docs/ci
**Announcement:** https://x.com/vercel/status/2115526935636021696


## 2026-10-22 — OIDC UI and expanded OIDC support
**What it is:** Vercel launched OIDC UI, a shadcn/ui component registry with a trust-policy configurator and server-side token verifier (provider forms for Vercel, GitHub, GitLab, Google, Bitbucket, AWS, Azure, and custom OIDC issuers), and is expanding OIDC support across the Vercel API and CLI so deployment workflows no longer need long-lived Vercel tokens.
**Why you'd use it:** API providers can generate trust-policy forms and token verification code instead of building them from scratch, while Vercel deployments authenticate to services (Blob, AI Gateway, Sandbox, and AWS/GCP/Azure) with short-lived identity tokens instead of storing long-lived static secrets.
**Docs:** https://vercel.com/blog/death-to-long-lived-static-credentials
**Announcement:** https://x.com/vercel/status/2113397272943976560


## 2026-10-20 — durable-harness
**What it is:** `durable-harness` is a new open-source package of adapters from Vercel that makes agent harnesses durable. It wraps existing harnesses — Pi, OpenCode, Codex, and Claude Code, plus any custom harness — with the same durability machinery (the Workflow SDK `World` interface) that powers Vercel's own `eve` and `fx`. It logs every model and tool call in a turn and backs the turn with a queue message, so when a function dies or its connection drops, a new function reads the log and resumes exactly where it left off without repeating finished calls (you're never billed twice for a completed model call's tokens) or re-running `never`-replay tools like refunds. It runs on Vercel, self-hosted on Postgres/MongoDB/Redis/Turso, or on local files, and an agent moves between worlds with two env vars.
**Why you'd use it:** It lets you run coding agent harnesses in the cloud around the clock without losing work to function timeouts or disconnects — close the laptop lid, and the session survives. You can self-host a harness on your own database without changing the harness code, bring durability to a local workflow, or build your own durable harness. Built-in file/shell tools can run in an in-memory `virtual()` workspace, a logged `sandbox()` backed by a Vercel Sandbox + Drive, or both, and durable typed JSON documents keep session state (plans, todos) consistent across crashes. Every session shows up in Vercel's Agent Runs tab, with resumed turns visible in the same trace.
**Docs:** https://vercel.com/blog/making-every-harness-durable
**Announcement:** https://x.com/vercel/status/2112653833382027729


## 2026-10-15 — Bring Your Own Cloud (BYOC) on AWS
**What it is:** Run Node.js and Python Vercel Functions inside your own AWS account, keeping function code and execution within your security and compliance boundary. Vercel continues to handle deployments, environments, routing, and static assets; function execution uses your own IAM permissions, network access, and resource lifecycle policies.
**Why you'd use it:** Meet strict compliance, security, and isolation requirements by running compute privately within your VPC, connecting directly to backends and services there, and leveraging existing AWS commitments — all while keeping the Vercel developer experience.
**Docs:** https://vercel.com/changelog/bring-your-own-cloud-on-aws-is-now-generally-available
**Announcement:** https://x.com/vercel/status/2110790975203516766

## 2026-10-15 — Vercel for Enterprise (Enterprise Apps and Agents)
**What it is:** A central control plane for governing every builder, app, agent, token, and dollar across engineering and citizen developers, managed through your existing IdP. Covers deployment governance (Managed Users, RBAC), access governance (Vercel Passport, Deployment Protection, Firewall), integration/data governance (Vercel Connect with Enterprise-Managed Authorization, now in public beta), and model/token governance (AI Gateway with US-only inference and budget controls).
**Why you'd use it:** Let anyone in your company build and deploy safely with consistent policies — scoped integrations, expiring tokens, per-project budgets, private-by-default deployments, and centralized observability/security monitoring — without giving up control over access, data, or spend.
**Docs:** https://vercel.com/blog/vercel-for-enterprise
**Announcement:** https://x.com/vercel/status/2110790963300045063

## 2026-10-15 — Vercel Drives: persistent storage for agents
**What it is:** Generally available persistent storage for Vercel Sandbox that decouples an agent's files from its execution environment. Create a drive once and mount it into any sandbox via CLI or the Sandbox SDK; agents can resume work in a new sandbox or switch runtimes without transferring their workspace, share read-only copies across sandboxes, and fork a drive to explore different approaches independently.
**Why you'd use it:** Run stateful agents that persist files (e.g., cloned repos, datasets) across runs and environments, or have multiple agents share prepared data as input without rebuilding it each time.
**Docs:** https://vercel.com/blog/introducing-vercel-drives-persistent-storage-for-agents
**Announcement:** https://x.com/vercel/status/2110788459803938944

## 2026-10-15 — Backends on Vercel: Python GA, Containers, and Daemons
**What it is:** Three backend expansions: Python on Vercel is now generally available (FastAPI, Flask, Django on standard CPython with PyPI dependencies and framework auto-detection); the Vercel container runtime is generally available for deploying apps in any language with OS libraries/executables as Vercel Functions on Fluid compute with Active CPU pricing; and Vercel Daemons enters Public Beta for continuously running containerized background workers that pull work from queues or databases and stay running between jobs.
**Why you'd use it:** Deploy your entire backend (not just the frontend) on Vercel using the language, dependencies, and execution pattern it needs — including long-running workers and custom runtimes — with the same local dev, previews, and production deployment experience.
**Docs:** https://vercel.com/blog/backends-on-vercel-python-containers-and-daemons
**Announcement:** https://x.com/vercel/status/2110786348131258456


## 2026-10-02 — Jev in the AI SDK for Python
**What it is:** The AI SDK for Python now ships an experimental `evaluate()` API (`ai.ops.experimental.evaluate`) that talks to Jev, a new classifier-style AI model reachable through Vercel's AI Gateway via `ai.get_model("typesafe-ai/jev")`. You pass state plus a set of multiple-choice questions — `ChoiceQuestion`, `ScoreQuestion`, or `NoulQuestion` — and get back structured, typed answers with confidence scores.
**Why you'd use it:** For fast, narrow decisions (text classification, scoring inputs, estimating statement probabilities) where you want cheap, structured JSON output instead of free-form LLM generation. Install with `uv add ai` and set `AI_GATEWAY_API_KEY` to start.
**Docs:** https://vercel.com/blog/jev-for-python-engineers
**Announcement:** https://x.com/vercel/status/2106139101422567748


## 2026-09-21 — Grok 4.7 on AI Gateway
**What it is:** Grok 4.7 from xAI is now available on Vercel AI Gateway under the model ID `spacexai/grok-4.7`, with a 500K-token context window, four reasoning levels (low/medium/high/xhigh), and Zero Data Retention support.
**Why you'd use it:** One model ID works across the AI SDK, the OpenAI-compatible Chat Completions API, and coding agents (fx, Cursor, Codex, Amp), with usage, budgets, retries/failover, and routing tracked in AI Gateway at provider pricing with no platform markup.
**Docs:** https://vercel.com/changelog/grok-4-7-now-available-and-40-off-on-ai-gateway-fx-eve
**Announcement:** https://x.com/vercel/status/2102176023207166256


## 2026-09-08 — Flat Rate CDN
**What it is:** A new CDN billing model for Vercel Pro teams that replaces usage-based billing with a fixed monthly fee covering CDN Requests, Fast Data Transfer, Blob Data Transfer, and observability events from CDN requests. Tiers range from 1M requests / 1 TB transfer (included with Pro) up to 150M requests / 50 TB transfer ($300/mo), with automatic spike protection that absorbs temporary traffic surges without overages or performance degradation.
**Why you'd use it:** It makes CDN costs predictable so viral launches, traffic bursts, or misconfigured routes can't trigger surprise bills. All projects on a team are covered under one team-level plan, and Vercel right-sizes your tier monthly based on sustained usage rather than penalizing spikes, so you can adopt caching strategies like Cache Components without worrying about cost impact.
**Docs:** https://vercel.com/blog/introducing-flat-rate-cdn
**Announcement:** https://x.com/vercel/status/2097383256463385082


## 2026-09-01 — Fluid Compute
**What it is:** A unified compute architecture that assembles the right machine for any workload — builds, functions, or sandboxes — and reshapes it on demand. It is built on three components: Hive (the provisioning layer that spins up isolated VMs in milliseconds), Fluid images (bring-your-own OS images, pushed to the Vercel Container Registry and converted to an optimized boot format called VHS), and Vercel Drives (portable, durable storage that travels with a workload instead of being tied to one machine). Builds and sandboxes already run on it; functions now run on it too.
**Why you'd use it:** Instead of choosing a separate compute primitive per job, you describe the work and the machine forms around it. Push your own container image and boot a custom environment in milliseconds, keep filesystem state across sessions via Drives, and pay only for active CPU while code is working. Improvements to boot time, isolation, scheduling, and caching land across functions, sandboxes, and builds at once.
**Docs:** https://vercel.com/blog/fluid-compute-takes-any-shape
**Announcement:** https://x.com/vercel/status/2094823251528855686


## 2026-08-28 — Build and deploy eve agents from the Vercel dashboard
**What it is:** A dashboard builder (vercel.com/new/agent) that scaffolds an eve agent from a prompt, pushes the generated code to a Git repo you own, and creates a Vercel project wired to AI Gateway models, web chat or Slack, and MCP connections.
**Why you'd use it:** To go from an agent idea to a deployed, chat-ready production agent in minutes without hand-scaffolding code, wiring models, or configuring MCP connections yourself.
**Docs:** https://vercel.com/changelog
**Announcement:** https://x.com/vercel/status/2093364921073549667


## 2026-08-27 — vgpu (Open-Source Agent-First WebGPU Library)
**What it is:** vgpu is an open-source WebGPU library from Vercel (github.com/vercel-labs/vgpu, `vgpu` on npm) offering one small, composable API for rendering to browser canvases, headless Node.js, and serverless runtimes. It ships a CLI, a hosted read-only MCP server, and reusable .wgsl modules.
**Why you'd use it:** To author, render, and test GPU shaders/WGSL from agents or CI — including headless CPU-sandbox rendering — with a single API across browser and serverless, and an MCP server agents can connect to directly to discover and copy examples.
**Docs:** https://vgpu.sh/docs
**Announcement:** https://x.com/vercel/status/2092999180780556643


## 2026-08-25 — Run SDK
**What it is:** A package for executing untrusted JavaScript and TypeScript in a hardened QuickJS sandbox inside a worker thread, isolated from Node.js, the network, and your application's secrets.
**Why you'd use it:** Let coding agents run generated programs safely by exposing only approved host functions, interrupting execution for human-in-the-loop approval or auth, then resuming without re-running completed work. Install with `pnpm add run` (requires Node.js 22.13+ or Bun).
**Docs:** https://vercel.com/blog/introducing-run
**Announcement:** https://x.com/vercel/status/2092332085449224511


## 2026-08-25 — Vercel Connect (GA)
**What it is:** A platform capability that lets your apps and agents request short-lived, scoped access tokens to 100+ services (Slack, GitHub, Linear, Salesforce, Notion, Shopify, Snowflake, plus custom OAuth and any OAuth-capable MCP server) at runtime, instead of storing long-lived provider secrets. Code calls `getToken()` from `@vercel/connect`, authenticated via the deployment's built-in OIDC identity; tokens are scoped per request, refresh automatically, and can be revoked with one command. GA adds fine-grained RBAC over connector management, audit logs, and token/trigger observability. Triggers also forward verified inbound events from providers into your project, even with Deployment Protection enabled.
**Why you'd use it:** It removes a whole class of secret-leak risk — your environment holds no provider credentials, so nothing lingers to be found by an attacker, and a leaked credential is scoped and short-lived by construction. You also get per-request identity (act as the app or a named user), per-environment connectors, and audit-trail answers when an auditor asks who had access to a system and when.
**Docs:** https://vercel.com/docs/connect.md
**Announcement:** https://x.com/vercel/status/2092295314988568985


## 2026-08-19 — Vercel for Slack
**What it is:** Vercel Agent now works inside Slack. Mention @Vercel in any channel, thread, or DM and it reads the conversation, answers with the full production context of your apps (deployments, logs, metrics, PRs), and turns team decisions into changes you approve. It can diagnose incidents, review PRs, create PRs, roll back deploys, update configs, and manage feature flags. Available today in Public Beta for Pro and Enterprise teams.
**Why you'd use it:** Keep incident triage, code review, and operational changes in the threads where your team already works instead of context-switching to other tools. The agent is read-only by default and any code or config change goes through an explicit plan card your team must approve before it runs.
**Docs:** https://vercel.com/blog/introducing-vercel-for-slack
**Announcement:** https://x.com/vercel/status/2090172360410406988


## 2026-06-30 — Rebuilding Hydrogen with Shopify
**What it is:** Vercel and Shopify are rebuilding Hydrogen (open source, runtime-agnostic, runs anywhere JavaScript does) across three layers: a shared core (e.g. `formatMoney` for the Shopify `MoneyV2` type), a client layer (cart state as one import, React available today on the preview branch), and a server layer (type-safe storefront client + Cache Components guidance, templates, and Agent Skills). A Next.js developer preview is available.
**Why you'd use it:** Build headless Shopify storefronts with Next.js/Nuxt/SvelteKit/custom frameworks using centralized, maintained commerce primitives instead of re-rolling cart and API glue yourself.
**Docs:** https://vercel.com/blog/vercel-and-shopify-are-rebuilding-hydrogen
**Announcement:** https://x.com/vercel/status/2072041488012439803


## 2026-08-13 — One-command coding agent setup for AI Gateway
**What it is:** The `vercel ai-gateway coding-agents setup` CLI command detects the coding agents installed on your machine, provisions or reuses an AI Gateway API key, and writes the gateway URL and credentials into each agent's native config format — no manual editing. It supports Claude Code, Codex, OpenCode, Pi, Cline, Cursor, Hermes, Kilo Code, and OpenClaw.
**Why you'd use it:** Route every coding agent through one gateway to use 200+ models (including ones an agent has no native support for) with automatic provider fallbacks, a single dashboard for spend, tokens and performance, key budgets and expiry, and team-wide policy (Zero Data Retention, provider allowlists) enforced on every request. Setup never pins a model, so you keep choosing per agent.
**Docs:** https://vercel.com/docs/ai-gateway/coding-agents
**Announcement:** https://x.com/vercel/status/2088018757189009515


## 2026-08-10 — Sandbox Egress Firewall free on every plan
**What it is:** Vercel Sandbox's full egress firewall is now available at no cost on every plan. It controls outbound traffic with deny-by-default domain and CIDR policies, inspects the TLS SNI to enforce domain rules without decrypting traffic, injects credentials at the host network boundary so secrets never enter the microVM, and can forward selected requests through a custom proxy using a Vercel-issued OIDC token.
**Why you'd use it:** To run untrusted or AI-generated code safely with explicit, least-privilege network authority — grant only the destinations a workload needs, call authenticated APIs without exposing transferable bearer credentials to sandboxed code, and enforce your own authorization/business rules via a programmable proxy layer that lives outside the sandbox.
**Docs:** https://vercel.com/blog/a-sandbox-without-a-network-boundary-is-only-half-a-sandbox
**Announcement:** https://x.com/vercel/status/2086940594283450486


## 2026-08-06 — Agent Plugins
**What it is:** Agent Plugins 1.0.0 is an open, vendor-neutral standard for packaging Agent Skills and MCP servers into distributable plugins. A plugin is a directory with a `plugin.json` manifest and fixed locations for its components (`skills/` for Agent Skills, `mcp.json` for MCP servers), so the same extension can be discovered and loaded by any compatible agent client.
**Why you'd use it:** If you build agent extensions, you can package a Skill or MCP server once behind one portable manifest and have it carry across supporting clients (ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, VS Code) instead of repackaging per client. If you build an agent client, the spec's conformance checklist defines the minimum requirements for discovering and loading plugins.
**Docs:** https://vercel.com/blog/introducing-agent-plugins
**Announcement:** https://x.com/vercel/status/2085398393179005223


## 2026-08-05 — Next.js 16.3 support on Vercel
**What it is:** Full Vercel platform support for Next.js 16.3, which ships leaner prefetching, immutable static assets (enabled by default, served under `/_next/static/immutable/*`), and instant navigations. Vercel added platform-side caching and routing improvements plus new observability surfaces to back these features.
**Why you'd use it:** Upgrading from 16.2 cuts prefetch requests ~45% (over 70% for some apps), reduces static-content CDN requests 17% and bytes 24%, speeds up redeploys ~30% (unchanged assets skip re-upload), and delivers ~2x faster p99 route resolution for large sites. You can now query prefetch requests in Vercel Observability/Runtime Logs, see ISR revalidation reasons and utilization, and use a new Partial Prerendering (PPR) observability page to verify static shells and catch routes that regressed to fully dynamic.
**Docs:** https://vercel.com/blog/vercel-supports-next-js-16-3
**Announcement:** https://x.com/vercel/status/2085018523072610770


## 2026-07-31 — Vercel Passport (GA)
**What it is:** Vercel Passport is now generally available for Enterprise customers, protecting deployments with your own identity provider (Okta, Microsoft Entra ID, or any OIDC provider). Visitors authenticate through the IdP before reaching a protected deployment, and Vercel injects a signed, verified identity token readable in app code via `getIdentity()` from `@vercel/passport`.
**Why you'd use it:** Add authenticated access to production, preview, and custom environments without writing auth middleware; gate routes using provider group claims; and forward the verified token as a bearer to downstream services (verifiable with `verifyIdentity()` or standard JWT/JWKS). Protection Bypass for Automation and Trusted Sources keep webhooks, cron, and CI traffic working.
**Docs:** https://vercel.com/changelog/vercel-passport-generally-available
**Announcement:** https://x.com/vercel/status/2083193506940829949


## 2026-07-14 — Open Data and Shareable Charts for AI Gateway Leaderboards
**What it is:** The data behind the AI Gateway leaderboards — ranking models, labs, apps, and providers by requests, token volume, spend, and images/videos generated — is now open under CC BY 4.0. You can export any chart view as CSV, query the same data through the `leaderboard-export` API endpoint, and render any chart as a shareable PNG image.
**Why you'd use it:** Pull real production AI usage trends into your own dashboards, analysis, or reports; the endpoint is cached for 24 hours and supports filtering by dataset and modality (text, image, video). Export charts as PNG in landscape, square, or portrait with the legend, title, and AI Gateway branding for easy sharing.
**Docs:** https://vercel.com/changelog/open-data-and-shareable-charts-for-ai-gateway-leaderboards
**Announcement:** https://x.com/vercel/status/2077166780322299967


## 2026-07-10 — Deploy Lovable (TanStack Start) apps to Vercel with zero configuration
**What it is:** Vercel now detects and deploys Lovable applications — which run TanStack Start under the hood via Nitro — with zero configuration. Sync a Lovable project to GitHub, import the repo into Vercel, and the framework is auto-detected with no manual build config required.
**Why you'd use it:** Ship Lovable-generated apps to Vercel's managed runtime and edge network without hand-editing build settings; each change made in Lovable syncs to GitHub and triggers a fresh deployment automatically.
**Docs:** https://vercel.com/changelog/you-can-now-deploy-lovable-apps-to-vercel
**Announcement:** https://x.com/vercel/status/2075613815560094203


## 2026-07-03 — Agent Runs in the Vercel MCP and CLI
**What it is:** Inspect Agent Runs from eve agents via new Vercel MCP tools and `vercel agent-runs` CLI commands — list runs and retrieve full traces including reasoning, tool calls, and token usage.
**Why you'd use it:** Your coding agent can debug its own production agents ("show me the latest Agent Runs") without opening the dashboard.
**Docs:** https://vercel.com/docs/mcp
**Announcement:** https://vercel.com/changelog/agent-runs-vercel-mcp-cli

## 2026-07-02 — Routing rules on AI Gateway
**What it is:** Firewall-style rules at the gateway level that rewrite requests for one model to another or deny models outright, applied to every request made with your team's credentials.
**Why you'd use it:** When a model goes down or gets retired, push one rule and all traffic reroutes instantly — no code change or redeploy.
**Docs:** https://vercel.com/docs/ai-gateway
**Announcement:** https://vercel.com/changelog/ai-gateway-routing-rules

## 2026-07-01 — Service Bindings: secure internal communication between services
**What it is:** Declare a binding in `vercel.json` and Vercel injects an internal URL env var so one service (e.g. a Next.js frontend) can privately call another (e.g. a FastAPI backend) in the same deployment.
**Why you'd use it:** Multi-service apps get authenticated, TLS-secured internal routing with a plain `fetch()` — no public endpoints or hand-rolled auth between services.
**Docs:** https://vercel.com/docs/services
**Announcement:** https://vercel.com/changelog/secure-internal-communication-between-services

## 2026-06-30 — Vercel Services
**What it is:** Run multiple frameworks (a Next.js frontend plus Python/Go/Rust/Node backends) in a single Vercel project, declared under a `services` key in vercel.json, with atomic deploy/rollback, shared preview URLs, and private service-to-service bindings that never touch the public internet.
**Why you'd use it:** Keep your full stack in sync on one domain and one deploy instead of stitching separate clouds; backends auto-scale on Fluid compute with Active CPU pricing and are reachable internally via injected URLs.
**Docs:** https://vercel.com/docs/services
**Announcement:** https://x.com/vercel/status/2071951670058324353

## 2026-06-30 — Run any Dockerfile on Vercel
**What it is:** Add a `Dockerfile.vercel` and Vercel builds, stores, deploys, and autoscales any HTTP server (Go, Rails, Spring Boot, Express, Laravel, ASP.NET, FastAPI, nginx) on Fluid compute with Active CPU pricing; the server just needs to listen on `$PORT`.
**Why you'd use it:** Ship an existing containerized backend with one `vercel deploy`, getting a preview URL per push, shared observability, and a first-class container running beside your frontend on the same platform.
**Docs:** https://vercel.com/docs/functions/container-images
**Announcement:** https://x.com/vercel/status/2071951027302224262

## 2026-06-30 — Vercel and Shopify are rebuilding Hydrogen
**What it is:** Announced at Vercel Ship 26: Hydrogen is being rebuilt from the ground up as open source and runtime-agnostic, with core/client/server layers usable from Svelte, Nuxt, Next.js, or any custom framework.
**Why you'd use it:** Build headless Shopify storefronts with the framework you already use and deploy them anywhere JavaScript runs, including Vercel.
**Docs:** https://vercel.com/docs/frameworks
**Announcement:** https://vercel.com/blog/vercel-and-shopify-are-rebuilding-hydrogen

## 2026-06-30 — VCR: Vercel Container Registry
**What it is:** An OCI-compliant container image registry hosted on Vercel that works with standard `docker push`, `pull`, and `tag`, with OIDC or access-token auth.
**Why you'd use it:** Pushed images are auto-optimized into precompiled snapshots for fast cold starts in Vercel Functions and Sandboxes — no separate registry to manage.
**Docs:** https://vercel.com/docs/container-registry
**Announcement:** https://vercel.com/changelog/introducing-vcr-vercel-container-registry

## 2026-06-30 — Vercel Private Blob is generally available
**What it is:** Private Blob stores, signed URLs, and OIDC authentication graduate from beta on all plans; upload with `access: 'private'` using the same Blob API.
**Why you'd use it:** Store sensitive files (user uploads, invoices, agent memory) and control exactly who reads them — no static read-write tokens in your environment.
**Docs:** https://vercel.com/docs/vercel-blob
**Announcement:** https://vercel.com/changelog/vercel-private-blob-is-now-generally-available

## 2026-06-30 — Custom Images for Vercel Sandbox
**What it is:** Sandboxes can now boot from your own custom root filesystem via `Sandbox.create({ image: "repository:tag" })`, pulled from Vercel Container Registry.
**Why you'd use it:** Bring your own OS, toolchain, and dependencies to sandboxed agent/code execution without pre-building snapshots, keeping fast cold starts.
**Docs:** https://vercel.com/docs/sandbox
**Announcement:** https://vercel.com/changelog/vercel-sandbox-now-support-custom-images

## 2026-06-29 — Realtime voice, speech, and transcription on AI Gateway
**What it is:** AI Gateway now routes audio alongside text/image/video — realtime two-way voice, text-to-speech, and speech-to-text behind one API key with the same provider routing, observability, spend controls, and BYOK; available in beta in AI SDK 7 via `useRealtime`, `generateSpeech`, and `transcribe`, with models from OpenAI and xAI.
**Why you'd use it:** Build low-latency voice agents and audio features without a separate STT→LLM→TTS pipeline, new keys, or new billing.
**Docs:** https://vercel.com/blog/realtime-voice-agents-on-ai-gateway
**Announcement:** https://x.com/vercel/status/2071620375621009416

## 2026-06-25 — AI SDK 7
**What it is:** A major release of the TypeScript AI SDK focused on production agents, adding tool approvals, durable `WorkflowAgent` execution, first-class timeouts, sandbox support, `HarnessAgent` for plugging in runtimes like Claude Code/Codex/Pi, redesigned global telemetry, lifecycle events, and experimental realtime voice and video generation.
**Why you'd use it:** Build, run, and observe long-running agents that survive deploys and approvals, with one interface across every provider and OpenTelemetry observability out of the box.
**Docs:** https://vercel.com/docs/ai-sdk
**Announcement:** https://x.com/vercel/status/2070155382488764566

## 2026-06-23 — Deploy Node servers with zero configuration
**What it is:** Vercel detects a `server.ts` at the project root (or `src/`) and deploys it as a Node.js app on Fluid compute — joining Express, Koa, and NestJS zero-config support.
**Why you'd use it:** Deploy a plain Node HTTP server with `vc deploy` and no config files, billed with Active CPU pricing.
**Docs:** https://vercel.com/docs/functions/runtimes/node-js
**Announcement:** https://vercel.com/changelog/deploy-node-servers-with-zero-configuration

## 2026-06-22 — Vercel Flags
**What it is:** Platform-native feature flags evaluated server-side by default with zero page-performance impact, managed in the same dashboard as your deployments and read in code through the open-source Flags SDK (Next.js/SvelteKit adapters, OpenFeature provider otherwise); includes automatic flag registration, a Precompute CDN pattern, Flags Explorer overrides, and a `vercel flags` CLI.
**Why you'd use it:** Decouple deploying code from releasing features — merge continuously, target segments, run progressive rollouts, and kill a broken feature by toggling a flag without redeploying.
**Docs:** https://vercel.com/blog/vercel-flags-platform-native-feature-flags
**Announcement:** https://x.com/vercel/status/2069178278188085683

## 2026-06-22 — WebSocket support in Public Beta
**What it is:** Vercel Functions can now serve WebSocket connections using standard Node.js libraries (ws, Socket.IO) on Fluid compute, with no extra configuration.
**Why you'd use it:** Build realtime features — interactive AI streaming, chat, collaboration — and only pay for CPU while processing messages, not idle connection time.
**Docs:** https://vercel.com/docs/functions/websockets
**Announcement:** https://vercel.com/changelog/websocket-support-is-now-in-public-beta

## 2026-06-17 — Vercel for Enterprise Apps and Agents
**What it is:** A platform tier for shipping internal apps and agents behind your identity and security boundaries, bundling Vercel Passport (IdP-gated deployments via Okta/Entra/Auth0/OIDC), Vercel Connect (short-lived scoped credentials), Enterprise Managed Users (SAML SSO + Directory Sync lifecycle control), and bring-your-own-cloud on AWS; v0 also connects to Snowflake for governed data apps.
**Why you'd use it:** Let anyone in the company prototype and ship agents safely with access, audit trails, and credential scoping enforced by the platform rather than per-project configuration.
**Docs:** https://vercel.com/blog/vercel-for-enterprise-apps-and-agents
**Announcement:** https://x.com/vercel/status/2067186099508965610

## 2026-06-17 — eve (agent framework)
**What it is:** An open-source agent framework where an agent is a directory (`agent.ts`, `instructions.md`, `tools/`, `skills/`, `subagents/`, `channels/`, `schedules/`) with durable execution, sandboxed compute, human-in-the-loop approvals, subagents, tracing, and evals built in; ships with an `eve dev` terminal UI and channels for Slack, Discord, Teams, Telegram, Twilio, GitHub, and Linear.
**Why you'd use it:** Define what an agent does in files instead of assembling production plumbing — it runs on the Agent Stack (AI SDK, AI Gateway, Workflow SDK, Sandbox, Vercel Connect) and deploys on Vercel.
**Docs:** https://vercel.com/docs/eve
**Announcement:** https://x.com/vercel/status/2067180054979936413

## 2026-06-17 — Vercel Connect
**What it is:** Runtime credential exchange (Public Beta) that replaces stored long-lived provider tokens: register a connector once for Slack, GitHub, Linear, Discord, Notion, Salesforce, Figma, Snowflake, or any OAuth/API service, then request short-lived, per-task-scoped tokens at runtime via `getToken` from `@vercel/connect` using the deployment's OIDC identity; includes per-user scoping, per-environment isolation, revocation, and verified webhook trigger forwarding.
**Why you'd use it:** Give agents access to external systems with least-privilege tokens that expire per task and no provider secret sitting in your environment to leak or rotate.
**Docs:** https://vercel.com/docs/connect
**Announcement:** https://x.com/vercel/status/2067178169006973270

## 2026-06-17 — The Agent Stack
**What it is:** Vercel's bundled set of building blocks for production agents — AI SDK and AI Gateway (connect to/route models), Workflow SDK and Vercel Sandbox (durable, isolated execution), and Vercel Connect and Chat SDK (secure data/tool access and multi-channel delivery) — with eve as the opinionated framework that assembles them.
**Why you'd use it:** Get every capability an agent needs (streaming, models, durability, isolation, channels, integrations) from one stack instead of stitching vendors together or building abstractions yourself.
**Docs:** https://vercel.com/blog/agent-stack
**Announcement:** https://x.com/vercel/status/2067176489641275824

## 2026-06-17 — Vercel Passport in Public Beta
**What it is:** Enterprise teams can gate deployments behind their own identity provider (Okta, Auth0, any OIDC); Vercel injects a signed JWT header identifying the visitor.
**Why you'd use it:** Protect internal apps and previews with your existing SSO, reusing one OIDC app across projects with team-wide defaults.
**Docs:** https://vercel.com/docs/passport
**Announcement:** https://vercel.com/changelog/vercel-passport-is-now-in-public-beta

## 2026-06-15 — Vercel Functions can run up to 30 minutes
**What it is:** Node.js and Python functions on Pro and Enterprise now support `maxDuration` up to 1800 seconds, more than 2x the previous limit.
**Why you'd use it:** Long LLM reasoning, streaming AI responses, document/media processing, and scraping fit in a Function — with Active CPU billing paused during I/O waits.
**Docs:** https://vercel.com/docs/functions/configuring-functions/duration
**Announcement:** https://vercel.com/changelog/vercel-functions-can-now-run-up-to-30-minutes

## 2026-04-16 — Vercel Flags is generally available
**What it is:** A feature flag provider built into the platform: create flags with targeting rules, segments, and environment controls in the dashboard, consumed via the Flags SDK or OpenFeature.
**Why you'd use it:** Framework-native feature flags for Next.js and SvelteKit with no third-party service, including progressive rollouts and CLI management.
**Docs:** https://vercel.com/docs/flags
**Announcement:** https://vercel.com/changelog/vercel-flags-ga
