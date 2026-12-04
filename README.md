# Hi, I'm Tyler Clark 👋

**Forward Deployed / Frontier Engineer | I sit with the customer, find where the value is, and build the AI agents, rules and workflows that deliver it | AWS, Python, TypeScript, Claude, MCP | 10 yrs in sales + enterprise SaaS**

**Open to:** Forward Deployed and Frontier Engineer · Agentic Engineer · Solutions Engineer · Software Engineer · Automation and Workflow Engineer

[Frontier engineering](#frontier-engineering-from-the-first-meeting-to-production) · [Projects](#ai-agents-and-workflows) · [Where to look in the code](#for-engineers-where-to-look-in-the-code) · [Roles](#roles-im-built-for) · [How I work](#how-i-work) · [Skills](#skills)

I spent 10 years in sales, 7 of them leading teams, so I know where a business loses hours to manual work. Now I build the AI systems that take that work away: multi-agent systems where specialist agents report to a supervisor, integrations that plug agents into the tools a team already uses (Slack, HubSpot, Gmail, Google, Notion, Postgres), and automations backed by SQL and a real data model, built to save measurable time. A person stays in control of anything that matters.

What I bring that most builders don't: a decade across the table from customers and executives. I scope the real problem before I build, and I can explain the solution to the people who sign off on it.

I ship everything with [Claude Code](https://claude.com/claude-code) as my daily workflow (plus Cursor and Grok), and I own the product, architecture and security decisions myself.

| At a glance | |
|---|---|
| **Shipped** | 6 public AI projects, newest first: AI agents on a small business's CRM built on AWS ([Scope](https://github.com/saltylvn/scope)), a multi-agent system I run in production every day ([Atlas](https://github.com/saltylvn/atlas)), two apps my household uses daily, and 4 live demos you can try without signing up |
| **Engineering volume** | 500+ merged pull requests and 3,500+ automated tests across my projects, with CI on every change. Atlas alone: 270+ merged pull requests and 2,050 tests |
| **AI in production** | Multi-agent orchestration (supervisor and specialists, a critic loop), evals that gate CI, run tracing, held-out test sets, fact guards, prompt-injection defense, model racing and fallbacks |
| **Integrations built** | HubSpot (OAuth 2.0), Slack (bot and signed approvals), Gmail, Google Calendar and Google OAuth, Notion, GitHub, Figma, Gemini, Claude, OpenAI, RDAP, RSS, n8n, signed webhooks, REST APIs, and MCP servers in my daily workflow |
| **Cloud (AWS)** | Lambda, Step Functions, S3, DynamoDB, Cognito, CloudFront and Amazon Bedrock, all as CDK code, with a cost guard in CI and a hard monthly AI budget ([Scope](https://github.com/saltylvn/scope)) |
| **Data and security** | Postgres row-level security tested against a real database, least-privilege database roles, nonce CSP, SSRF-safe fetching, audit logs |

**Try them:** [Scope](https://d2xvb8ftrwrxk8.cloudfront.net) · [Benchmark](https://benchmark-qypb.onrender.com) · [Dialed Kitchen](https://dialed-kitchen.vercel.app) · [DEVELOP](https://wellness-tracker-virid.vercel.app) (each has a one-tap demo, no sign-up)

---

## Frontier engineering, from the first meeting to production

A frontier engineer owns the whole path: understand the business, decide what is worth building, build it into the customer's own tools and cloud, and prove it saves time. That path is where my two careers meet. Ten years of discovery calls, executive meetings and closing taught me to find the value; building agents every day since taught me to deliver it.

| Stage | What I do | Proof in my work |
|---|---|---|
| **1. Listen** | Sit with owners, teams and stakeholders and find where hours or revenue leak, in their words | Scope starts from the three questions a small-business owner asks each morning: are we on pace, who is waiting, who went quiet |
| **2. Scope with numbers** | Agree what success looks like (hours saved, steps removed, cost per run) and write down users, risks and a cost ceiling before any code | Scope's spend is capped at $25 a year and checked in CI; Handoff Triage reports $0.33 per 1,000 messages and 84.3% handled without a person |
| **3. Design for their stack** | Plan plug-in points so the system fits each client's CRM, tools and cloud instead of the other way round | Scope's connector registry with a contract test every CRM must pass, a tool registry for agents, and MCP servers plugged in as clients |
| **4. Rules first, agents on top** | Code decides dates, dollars, routing and permissions; a model writes or picks only inside guard rails, and its output is checked like any untrusted input | Benchmark's fact guard, Atlas's rules check plus AI judge, Scope's code check that fills what the model missed |
| **5. Keep a person in control** | Agents draft; a named person approves anything outward-facing, and every decision is recorded | Approval queues in Scope, Atlas and Benchmark; signed Slack approvals in Handoff Triage |
| **6. Deploy and measure** | Ship into the customer's own cloud as code, with budgets, traces, evals and hours saved that anyone can check | Scope on AWS with CDK, a hard Bedrock budget and an hours-saved tracker; 13 CI-gated eval suites in Atlas |

---

## Roles I'm built for

These are the six target roles I track in Atlas, the same six it uses to sort the tech job market. "Most asked for" is what that role's postings asked for most over the last 30 days (Atlas market data, 3 December 2026), and AWS runs through all of them.

| Role (also called) | Most asked for | What I bring | See it in |
|---|---|---|---|
| **Software Engineer** (Full-stack, Backend, Product, Applied AI, AI and LLM Engineer) | Python, AWS, evals and observability, AI agents, CI/CD, SQL | Python, TypeScript, SQL and Postgres apps in daily use, with CI on every change: Atlas alone has 2,050 tests over 270+ merged pull requests, and Scope is infrastructure as code on AWS with 432 tests | [Atlas](https://github.com/saltylvn/atlas), [Scope](https://github.com/saltylvn/scope), [Dialed Kitchen](https://github.com/saltylvn/dialed-kitchen), [DEVELOP](https://github.com/saltylvn/wellness-tracker) |
| **Forward Deployed Engineer** (Frontier, Agent Deployment, AI Deployment, Customer and Field Engineer) | AI agents, Python, LLM apps, APIs and integrations, evals, AWS, data pipelines | Scoping a customer's real problem, then building the agent into their tools and their cloud: Scope deploys into the client's own AWS account and plugs into their CRM and MCP servers, with cost limits set before the build | [Scope](https://github.com/saltylvn/scope), [Benchmark](https://github.com/saltylvn/benchmark-ai), [Handoff Triage](https://github.com/saltylvn/handoff-triage) |
| **Agentic Engineer** (Agentic AI Engineer, AI Agent Engineer) | AI agents, LLM apps, Python, Claude, evals and observability | Agents that pick their own next tool inside step and cost budgets, and finish only after a rules check and an AI judge: 5 in Atlas, 4 in Scope on Amazon Bedrock. 13 eval suites with 806 labeled cases gate CI, and my own MCP server gives Claude 12 read-only tools | [Atlas](https://github.com/saltylvn/atlas), [Scope](https://github.com/saltylvn/scope), [Benchmark](https://github.com/saltylvn/benchmark-ai) |
| **Solutions Engineer** (AI Solutions, Solutions Architect, Sales and Pre-sales, Implementation, Integration, Customer Success Engineer) | Customer-facing demos, APIs and integrations, solution architecture, AI agents, AWS | 10 years with customers and executives, 7 leading sales teams. I plan a build the way I ran client work (needs, risks and cost first), demo it live, and back it with real integrations: OAuth, webhooks, HubSpot, Slack | [Handoff Triage](https://github.com/saltylvn/handoff-triage), [Scope](https://github.com/saltylvn/scope), [Benchmark](https://github.com/saltylvn/benchmark-ai) |
| **Automation Engineer** (AI Automation, AI Integration, GTM and RevOps Engineer, n8n Developer) | Python, CI/CD, SQL, APIs and integrations, Claude, AI agents | Automations that save measurable time, backed by SQL and a real data model: Atlas saves me about 10 hours a week, its market pipeline turns raw job postings into daily snapshots, and Benchmark ships signed webhooks with n8n templates | [Atlas](https://github.com/saltylvn/atlas), [Benchmark](https://github.com/saltylvn/benchmark-ai), [Handoff Triage](https://github.com/saltylvn/handoff-triage) |
| **Workflow Engineer** (AI Workflow, Workflow Automation, AI Operations Engineer) | APIs and integrations, AI agents, Claude, Python | Rules first, then bots, workflows and agents on top, with a person approving anything risky: CRM follow-up, routing and enrichment with an audit trail | [Scope](https://github.com/saltylvn/scope), [Handoff Triage](https://github.com/saltylvn/handoff-triage), [Atlas](https://github.com/saltylvn/atlas) |

---

## For engineers: where to look in the code

| What you want to judge | Read this |
|---|---|
| An orchestrator that runs specialist agents under one deadline and traces every step | [atlas/lib/agents/chiefOfStaff.ts](https://github.com/saltylvn/atlas/blob/main/lib/agents/chiefOfStaff.ts) |
| RAG: full-text and pgvector rankings fused, a similarity floor, and citations checked against what was retrieved | [atlas/lib/domain/retrieval.ts](https://github.com/saltylvn/atlas/blob/main/lib/domain/retrieval.ts) |
| Eval suites that fail CI when an agent drops below its bar (13 suites, 806 labeled cases) | [atlas/lib/evals](https://github.com/saltylvn/atlas/tree/main/lib/evals) |
| A data pipeline that merges duplicate job postings, tags each one and counts its own data quality on every run | [atlas/lib/domain/techMarket.ts](https://github.com/saltylvn/atlas/blob/main/lib/domain/techMarket.ts) |
| Logs that no database role can rewrite, enforced by triggers | [atlas/supabase/migrations/…_append_only_logs.sql](https://github.com/saltylvn/atlas/blob/main/supabase/migrations/20261118071622_append_only_logs.sql) |
| Agent design: one pure, tested function that runs 11 checks | [benchmark-ai/src/agents/coordinator.ts](https://github.com/saltylvn/benchmark-ai/blob/main/src/agents/coordinator.ts) |
| Supervisor, specialists and a Critic that rejects and retries plans | [benchmark-ai/src/orchestrator/supervisor.ts](https://github.com/saltylvn/benchmark-ai/blob/main/src/orchestrator/supervisor.ts) |
| A guard that stops a model from changing any fact in a draft | [benchmark-ai/src/providers/guard.ts](https://github.com/saltylvn/benchmark-ai/blob/main/src/providers/guard.ts) |
| Property tests on 300 random portfolios (they found two real bugs) | [benchmark-ai/tests/coordinator.properties.test.ts](https://github.com/saltylvn/benchmark-ai/blob/main/tests/coordinator.properties.test.ts) |
| An approval gate: no write reaches the CRM unless a person approved it, and two people can't both decide | [scope/services/agents/scope_agents/actions.py](https://github.com/saltylvn/scope/blob/main/services/agents/scope_agents/actions.py) |
| A monthly AI budget that reserves the worst-case cost with one conditional DynamoDB write before any Bedrock call | [scope/services/agents/scope_agents/budget.py](https://github.com/saltylvn/scope/blob/main/services/agents/scope_agents/budget.py) |
| An MCP client: allowlisted hosts only, write tools turned into proposals, replies quoted as untrusted data | [scope/services/agents/scope_agents/outside_tools.py](https://github.com/saltylvn/scope/blob/main/services/agents/scope_agents/outside_tools.py) |
| A new agent from one YAML file: schedule, tools, autonomy, step limit and model tier | [scope/services/agents/definitions/pipeline_hygiene.yaml](https://github.com/saltylvn/scope/blob/main/services/agents/definitions/pipeline_hygiene.yaml) |
| A CDK app with a CI test that fails on any AWS service not on an approved list | [scope/infra/approved-services.json](https://github.com/saltylvn/scope/blob/main/infra/approved-services.json) · [stack](https://github.com/saltylvn/scope/blob/main/infra/lib/scope-stack.ts) |
| OAuth 2.0 with token refresh and encrypted tokens | [handoff-triage/src/triage/adapters/hubspot.py](https://github.com/saltylvn/handoff-triage/blob/main/src/triage/adapters/hubspot.py) |
| HMAC-signed webhooks and approval clicks | [handoff-triage/src/triage/infra/signature.py](https://github.com/saltylvn/handoff-triage/blob/main/src/triage/infra/signature.py) |
| Idempotency and crash recovery in five layers | [handoff-triage/src/triage/pipeline.py](https://github.com/saltylvn/handoff-triage/blob/main/src/triage/pipeline.py) · [decision 0003](https://github.com/saltylvn/handoff-triage/blob/main/docs/decisions/0003-layered-idempotency.md) |
| Retries, backoff and rate limits | [handoff-triage/src/triage/infra/retry.py](https://github.com/saltylvn/handoff-triage/blob/main/src/triage/infra/retry.py) |
| Multi-tenant Postgres: row-level security, composite foreign keys, hashed invite tokens | [dialed-kitchen/supabase/migrations/…_households.sql](https://github.com/saltylvn/dialed-kitchen/blob/main/supabase/migrations/20261023000000_households.sql) |
| Tests that sign in as different users on real Postgres and try to break isolation | [dialed-kitchen/supabase/tests](https://github.com/saltylvn/dialed-kitchen/tree/main/supabase/tests) |
| SSRF-safe fetching, with the address check inside the DNS lookup | [dialed-kitchen/lib/server/safeFetch.ts](https://github.com/saltylvn/dialed-kitchen/blob/main/lib/server/safeFetch.ts) |
| Structured AI output: JSON schema, Zod validation, injection-aware prompt | [dialed-kitchen/lib/ai/receiptFromImage.ts](https://github.com/saltylvn/dialed-kitchen/blob/main/lib/ai/receiptFromImage.ts) |
| Hedged model racing that took AI replies from 12.5 s to about 2 s | [wellness-tracker/lib/ai/modelChain.ts](https://github.com/saltylvn/wellness-tracker/blob/main/lib/ai/modelChain.ts) |
| Least-privilege database logins for an agent (one function each) | [wellness-tracker/supabase/migrations/…_coach_access.sql](https://github.com/saltylvn/wellness-tracker/blob/main/supabase/migrations/20261116000000_coach_access.sql) |

---

## AI agents and workflows

### [Scope](https://github.com/saltylvn/scope) · [live demo](https://d2xvb8ftrwrxk8.cloudfront.net)

**AI agents on a small business's CRM, built on AWS. A person approves every change.** Scope turns a HubSpot or Pipedrive account into a handful of numbers an owner can trust (pace against the quarter's goal, speed to lead, client health, a weekly review, an AI readiness score), then puts four agents on top that draft the follow-up: pipeline hygiene, lead watch, client watch and a weekly briefing. Every draft waits in Approvals with its reason; nothing reaches the CRM without a person's yes. It is designed to run in the client's own AWS account for under $25 a year.

[![Scope: AI agents on a small business's CRM, built on AWS, with the scope lens over CRM rows showing pipeline pace, speed to lead and client health](https://github.com/saltylvn/scope/raw/main/docs/images/social-preview.png)](https://github.com/saltylvn/scope)

<table>
  <tr>
    <td width="72%"><a href="https://d2xvb8ftrwrxk8.cloudfront.net"><img src="https://github.com/saltylvn/scope/raw/main/docs/images/demo-overview-mac.png" alt="Scope's Overview on a laptop: pipeline pace against the quarter's goal, speed to lead, client health and what needs the owner this week"></a><br><sub><b>The live demo:</b> the Overview an owner opens each morning</sub></td>
    <td width="28%"><a href="https://d2xvb8ftrwrxk8.cloudfront.net"><img src="https://github.com/saltylvn/scope/raw/main/docs/images/demo-overview-iphone.png" alt="Scope's Overview on an iPhone"></a><br><sub><b>On a phone:</b> the same numbers</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><a href="https://github.com/saltylvn/scope#readme"><img src="https://github.com/saltylvn/scope/raw/main/docs/images/how-ai-helps-1-agent-loop.png" alt="One agent's loop: wakes on a schedule, reads the data, applies rules or AI, checks its work, drafts, and a person decides"></a><br><sub><b>The agent loop:</b> rules first, AI checked by code</sub></td>
    <td width="33%"><a href="https://github.com/saltylvn/scope#readme"><img src="https://github.com/saltylvn/scope/raw/main/docs/images/how-ai-helps-2-connects.png" alt="How Scope connects: read-only CRM connectors and allowlisted MCP tools, agents in the business's own AWS account, Amazon Bedrock, approvals and guardrails"></a><br><sub><b>How it connects:</b> in the client's own AWS account</sub></td>
    <td width="33%"><a href="https://github.com/saltylvn/scope#readme"><img src="https://github.com/saltylvn/scope/raw/main/docs/images/how-ai-helps-3-live-feed.png" alt="Live feed: what the agents did today, what waits for approval, time saved and AI cost"></a><br><sub><b>Live feed:</b> what waits, time saved, AI cost</sub></td>
  </tr>
</table>

- **Built on AWS, as code:** a CDK stack with Lambda, Step Functions (sync, transform, metrics, notify each night), EventBridge Scheduler, S3 as the data lake, one DynamoDB table, Cognito sign-in with owner, lead and member roles, and an API reachable only through CloudFront. A CI test fails the build if the stack uses an AWS service that isn't on an approved list.
- **AI on Amazon Bedrock, inside guard rails:** Strands agents defined in one YAML file each, calling only approved models (IAM grants `InvokeModel` on those models alone). Before every call a monthly budget reserves the worst-case cost with one conditional DynamoDB write, and an AWS Budgets action denies model calls at 100%. Code checks every output and fills what the model missed.
- **Plug-in foundations:** a connector registry with a contract test every CRM must pass, a tool registry for agents, and outside MCP servers as clients: only allowlisted hosts, only named tools, write tools turned into proposals, and replies passed to the model as untrusted data.
- **Data:** 15 metrics, each defined once in SQL and checked against a hand calculation. DuckDB runs them on the server, and DuckDB-Wasm runs the same queries in the browser for the public demo.
- **Planned from day one:** users, risks, cost and plug-in points written down before the first line of code; every phase moves through plan, design, build, test, ship and review, with a written review at the end.
- **Quality:** 432 tests (323 Python, 73 web, 36 infrastructure), recorded model replies so no test calls Bedrock, and Playwright end-to-end tests in Safari's engine, Chrome and Firefox.

`AWS CDK` `Lambda` `Step Functions` `S3` `DynamoDB` `Cognito` `CloudFront` `Amazon Bedrock` `Strands Agents` `MCP` `Python` `DuckDB` `DuckDB-Wasm` `React` `TypeScript` `Vite` `Playwright` `GitHub Actions`

### [Atlas 2.0](https://github.com/saltylvn/atlas)

**My personal chief of staff: a production multi-agent AI system that organizes my week, navigates my career and sharpens my builds.** Rules first, with workflows, bots and AI agents on top. Three desks:

- **Daily desk** keeps me organized and saves me time, with insight into optimizing my week ahead: two AI briefs a day, calendar, week plan, people, inbox and news.
- **Career desk** is my career navigation system. It helps me level up and grow the value I deliver to a company, team or client: the tech job market (demand, pay, skills), a Career Map, my fit and gaps, and a daily AI mentor.
- **Build desk** is my optimization assistant for better builds: a system design worksheet, architecture patterns and a build cycle with a checklist per stage.

A Chief of Staff orchestrates the workflows and bots, each with one job and a written list of what it must never do, and a QA agent reviews the whole system once a week. Nothing leaves without me: drafts open in my own Mail or Messages app and I tap Send.

- **A market data pipeline:** a Scout reads public job feeds, APIs and company careers boards. Duplicates are merged and each posting is tagged by role, level, location, pay and skills. Daily snapshots show where the market is going, and every number is arithmetic over stored postings, never a model's guess.

- **5 AI agents** that pick their own next tool in a loop, inside step and call budgets: a **Researcher** (company research with cited sources), a **Tailor** (maps each must-have to proof from my resume), a **Coach** (interview prep with true stories), a **Planner** (three moves for my week, which I approve) and a **Nudger** (application follow-ups). Every tool is read-only, and each agent finishes only after a rules check and a separate AI judge. A night shift runs the Researcher, Tailor and Nudger while I sleep.
- **My own MCP server:** Claude connects over OAuth 2.1 with PKCE and gets 12 read-only tools (apply queue, funnel, market, interview prep, a spoken practice interview, my GitHub projects, search over my resumes and more), so I can work with Atlas from any Claude app, by voice. Every call is audited and rate-limited.

It runs in production for one owner behind two-factor sign-in, so there is no public demo. Clone the repo and `npm run dev` starts a demo with fictional data and no keys. Estimated time saved: about 10 hours a week.

[![Atlas 2.0: organizes my week, navigates my career, sharpens my builds. Three desks, the market data pipeline and 12 read-only MCP tools for Claude](https://github.com/saltylvn/atlas/raw/main/docs/showcase/atlas-2-social-preview.png)](https://github.com/saltylvn/atlas#readme)

<table>
  <tr>
    <td width="50%"><a href="https://github.com/saltylvn/atlas#readme"><img src="assets/atlas-2-project.png" alt="Atlas 2.0: three desks (Daily, Career, Build), the market data pipeline from raw job postings to fit and gaps, the MCP server with its 12 read-only tools, and how it is built"></a><br><sub><b>Atlas 2.0:</b> three desks, the market data pipeline and the MCP server</sub></td>
    <td width="50%"><a href="https://github.com/saltylvn/atlas#readme"><img src="https://github.com/saltylvn/atlas/raw/main/docs/showcase/atlas-2-technical.png" alt="Atlas 2.0 build notes: the rule for what counts as an agent, the 118-line agent loop, the typed state, the number check, the module boundaries, and what broke with each fix"></a><br><sub><b>Build notes:</b> the agent loop, typed state, and what broke</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/saltylvn/atlas#readme"><img src="https://github.com/saltylvn/atlas/raw/main/docs/showcase/atlas-mcp-server.png" alt="The Atlas MCP server: one call end to end from Claude on an iPhone, the one-time OAuth sign-in, where the server sits in Atlas, five decisions with reasons, and the limits on every call"></a><br><sub><b>MCP server:</b> Claude reads Atlas from my iPhone, read-only</sub></td>
    <td width="50%"><a href="https://github.com/saltylvn/atlas#readme"><img src="https://github.com/saltylvn/atlas/raw/main/docs/showcase/atlas-mcp-server-technical.png" alt="The MCP build for engineers: the OAuth flow on the wire with status codes, the gate and its decision table, the tool wrapper, the test that enforces read-only, and the known limits"></a><br><sub><b>MCP build notes:</b> OAuth on the wire, the gate, and the limits</sub></td>
  </tr>
</table>

```mermaid
flowchart LR
  cron["Vercel cron<br/>briefs and hourly sync"] --> cos["Chief of Staff<br/>supervisor"]
  src["Gmail · Google Calendar · Notion<br/>GitHub · Figma · RSS feeds"] --> sp
  cos --> sp["Workflows and bots<br/>one job each"]
  sp --> ag["5 AI agents<br/>tool loop + judge"]
  ag --> q
  claude["Claude (any app)"] -- "MCP, OAuth 2.1" --> mcp["12 read-only tools"]
  mcp -.-> kb
  sp --> q["Approval queue"]
  q --> you(("I approve"))
  you --> out["Mail · Messages · web push"]
  sp -.-> tr[("Run traces<br/>and audit log")]
  tr -.-> qa["QA agent<br/>weekly review"]
  kb[("Postgres full-text<br/>+ pgvector")] --> ask["Ask Atlas<br/>answers with sources"]
```

- **Orchestration:** a supervisor (hierarchical) pattern where specialists never call each other. A laptop Mission Control shows each agent's status, errors and cost, with Run Now, Pause and a live map of the orchestration as agents work. A rules-only QA agent reads the same activity log and reviews the whole system once a week.
- **Evals and observability:** 13 eval suites with 806 labeled cases, covering each agent plus retrieval, and CI fails the build if a suite drops below its bar. Every run leaves a step-by-step trace, and every action lands in an audit trail that database triggers keep append-only for every role.
- **RAG:** Ask Atlas answers questions from my own data with hybrid search (Postgres full-text plus pgvector embeddings, fused) and a similarity floor set from a live eval. The model writes only from the retrieved passages, and its citations are checked against what was retrieved.
- **Integrations and safety:** connectors for Gmail, Google Calendar and iCal, Notion, GitHub, Figma, RSS and news feeds, web push and Siri capture. Outbound requests go through one SSRF-safe fetch layer with an allowlist, and a token never follows a redirect to another origin. Stored tokens are sealed with AES-256-GCM. An outbound kill switch, Zod validation at every boundary, and Google sign-in with MFA. Mapped to NIST CSF 2.0, with a threat model and two written security reviews.
- **Data and quality:** Row-level security on every table, 56 versioned migrations and 2,050 tests. Built over 270+ merged pull requests in a private repo; the public repo is a clean-history copy, refreshed on 1 December 2026, with the AI agents and the MCP server included.

`Next.js 16` `React 19` `TypeScript` `Supabase (Postgres, Auth, RLS)` `pgvector` `Claude (Anthropic SDK)` `Gemini` `Zod` `imapflow` `web-push` `Vercel cron` `Vitest` `GitHub Actions`

### [Benchmark](https://github.com/saltylvn/benchmark-ai) · [live demo](https://benchmark-qypb.onrender.com)

**An AI agent team for construction project managers.** Every weekday at 6:00 a Coordinator agent runs 11 checks across every job, trade and PM (sub insurance, permits, long-lead orders, buyer selections, loan draws, closing dates, workload) and drafts the follow-ups: a Slack nudge, a vendor order, a construction-loan draw request to the lender. A named person approves each one in a phone-first app before anything goes out. Code computes every date and dollar; a language model may only reword, behind a guard that rejects any change to a fact.

[![Benchmark overview: sources, TypeScript agents (Coordinator with 11 checks, supervisor team, critic), a versioned snapshot and fact guard, the Flask service with its approval queue, REST API and security, then a named PM approves before Slack, email drafts and signed webhooks; the app on iPad and iPhone; 157 tests and 300 property-test portfolios](https://github.com/saltylvn/benchmark-ai/raw/main/docs/images/benchmark-linkedin.jpg)](https://github.com/saltylvn/benchmark-ai)

<table>
  <tr>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/benchmark-ai/raw/main/docs/images/screens/today-phone.jpg" alt="Today: 8 things blocked and 16 follow-ups already drafted"><br><sub>Today</sub></td>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/benchmark-ai/raw/main/docs/images/screens/draw-request-phone.jpg" alt="A drafted construction-loan draw request waiting for approval"><br><sub>Loan draw to approve</sub></td>
    <td width="50%" align="center"><img src="https://github.com/saltylvn/benchmark-ai/raw/main/docs/images/screens/ipad-queue.jpg" alt="The approval queue on iPad in two columns"><br><sub>Approval queue on iPad</sub></td>
  </tr>
</table>

- **Architecture:** two layers on purpose. TypeScript agents decide and export one versioned snapshot; a Python Flask service reads it and handles people, sign-in, approvals and integrations. A drift test fails if the UI could show a plan the agents didn't make.
- **Integrations:** Slack bot with an audit log and two locks before any send · Google and Slack OAuth with an email allowlist · bearer-token automation API · HMAC-signed webhooks with retries and a delivery log · n8n templates that verify the signature · GitHub Actions cron for the 8:00 brief · deployed on Render.
- **Quality:** 157 tests in TypeScript and Python, 300 random-portfolio property tests, nonce CSP and CSRF tokens, CodeQL and dependency audits in CI.

`TypeScript` `Node 20` `Python` `Flask` `gunicorn` `Slack API` `Google OAuth` `OpenAI (optional)` `n8n` `HMAC webhooks` `GitHub Actions` `Render` `PWA`

### [Handoff Triage](https://github.com/saltylvn/handoff-triage)

**A human-in-the-loop workflow that triages a company's contact form across four systems.** Gemini reads each message, RDAP enriches it, HubSpot and Slack get updated, and anything unsure or risky waits for a person. On 70 held-out messages it handled **84.3%** without a person at **96.6%** correct, sent **all 4** sensitive messages to a person, and costs about **$0.33 per 1,000 messages**. It has also run live on HubSpot and Slack test accounts, including a real approval click. It is one LLM step inside a deterministic workflow, on purpose: fixed steps are easier to test, audit and trust.

[![Handoff Triage connected to Gemini, RDAP, HubSpot and Slack, with its six workflow steps, results on 70 held-out messages, a pending Slack approval and the tools it is built with](https://github.com/saltylvn/handoff-triage/raw/main/docs/assets/overview.png)](https://github.com/saltylvn/handoff-triage)

<table>
  <tr>
    <td width="50%"><a href="https://github.com/saltylvn/handoff-triage#readme"><img src="https://github.com/saltylvn/handoff-triage/raw/main/docs/assets/integrations-security.png" alt="Integrations: HubSpot OAuth 2.0 in six steps, a signed Slack approval click, a retry budget, and an API log of Gemini, RDAP, HubSpot and Slack calls"></a><br><sub><b>Integrations:</b> HubSpot OAuth, signed Slack approvals, retries and an API log</sub></td>
    <td width="50%"><a href="https://github.com/saltylvn/handoff-triage#readme"><img src="https://github.com/saltylvn/handoff-triage/raw/main/docs/assets/reliability.png" alt="Reliability: six failure scenarios such as duplicate webhooks, crashes and lost replies, each handled, and a retry timeline from 503 to 429 to 200"></a><br><sub><b>Reliability:</b> one record and one message, even when things fail</sub></td>
  </tr>
</table>

- **Reliability:** a durable SQLite queue separates fast webhook replies from slow work · five layers against duplicates · retries with backoff that respect rate limits · a one-command failure demo that injects a rate limit, a lost reply, a replayed webhook and a double-clicked approval.
- **Safety and audit:** HubSpot tokens encrypted at rest · signed webhooks and approval clicks · append-only audit log · LLM output validation and prompt-injection defense · a $250,000 deal is held for approval even at full model confidence.
- **Quality:** 100-example eval with held-out results · 83 tests at 95% coverage · strict mypy · Docker with a start-up test in CI.

`Python 3.13` `FastAPI` `Pydantic` `httpx` `SQLite` `Google Gemini` `HubSpot API` `Slack API` `RDAP` `Docker` `uv` `pytest` `mypy (strict)` `ruff` `GitHub Actions`

---

## Full-stack apps in daily use

### [DEVELOP](https://github.com/saltylvn/wellness-tracker) · [live demo](https://wellness-tracker-virid.vercel.app)

**A wellness tracker for weight, workouts and nutrition, with an AI coach agent running on a Raspberry Pi 5 at home.** Log a meal by photo or description and Gemini estimates calories and macros; plan and log lifting and cardio; track weight against a goal. Every morning the Pi agent writes a coaching note, and twice a week it recommends workouts with links from seven allowlisted fitness publishers.

[![DEVELOP in dark mode: the Weight tab, the Coach window and the Fitness tab on iPhone, with the live demo and repository links, four proof numbers and the tech stack, including the Raspberry Pi agent](https://github.com/saltylvn/wellness-tracker/raw/main/docs/linkedin/DEVELOP-project-cover-4x3.png)](https://github.com/saltylvn/wellness-tracker)

<table>
  <tr>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/wellness-tracker/raw/main/docs/screens/weight.png" alt="Weight tab: start, current and target weight with a progress bar, a weigh-in chart and the projected goal date"><br><sub>Weight</sub></td>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/wellness-tracker/raw/main/docs/screens/fitness.png" alt="Fitness tab on a lifting day: two priority lifts with PRs and the day's exercises with logged sets"><br><sub>Fitness</sub></td>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/wellness-tracker/raw/main/docs/screens/coach.png" alt="The Coach window: today's note with yesterday vs plan, the week so far, today's focus and thumbs up or down"><br><sub>AI coach</sub></td>
    <td width="25%" align="center"><img src="https://github.com/saltylvn/wellness-tracker/raw/main/docs/screens/nutrition.png" alt="Nutrition tab: food streak, week strip, calorie ring and macro goals"><br><sub>Nutrition</sub></td>
  </tr>
</table>

[![DEVELOP architecture: the app (iPhone PWA to Next.js on Vercel with a per-request CSP nonce, Server Components, Server Actions and an AI route, to Supabase Postgres and Auth, and Gemini) and the coach agent (a Raspberry Pi 5 running Python on systemd timers, stats in code, Gemini and a checker, two single-function database logins); CI on both](https://github.com/saltylvn/wellness-tracker/raw/main/docs/linkedin/DEVELOP-architecture.png)](https://github.com/saltylvn/wellness-tracker#how-its-built)

- **The coach agent:** code computes every number and the model only writes the words; a checker rejects any note with a number the code didn't produce, medical advice, links or markup. The model picks articles by number and code inserts the real links, so it never writes a URL. Two database logins that can each call exactly one function, a privacy filter that sends only weekly totals, and a sandboxed systemd service on a hardened Pi (key-only SSH, LAN-only firewall).
- **AI in the app:** photo and text nutrition estimates with JSON-schema output; hedged model racing took replies from **12.5 s to about 2 s**; a 40-a-day per-person limit taken atomically in Postgres.
- **Data and security:** row-level security on all 18 tables, 33 versioned migrations written to deploy safely, invite-only sign-up enforced by a Postgres trigger, Google sign-in with PKCE, strict nonce CSP, protected `main`, Actions pinned to commit SHAs.
- **Quality:** 421 tests, including every database rule on a real Postgres (PGlite), and a performance test that fails if a page needs more than two database round trips. 100+ merged pull requests.

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS v4` `Supabase (Postgres, Auth, RLS)` `Google Gemini` `Python 3.13` `systemd` `Raspberry Pi 5` `Vitest` `PGlite` `pytest` `Vercel` `GitHub Actions` `CodeQL` `Dependabot`

### [Dialed Kitchen](https://github.com/saltylvn/dialed-kitchen) · [live demo](https://dialed-kitchen.vercel.app)

**An iPhone-first grocery price book, meal planner and recipe box that my household uses every day.** It plans the week, builds the grocery list with an estimated cost, and compares prices across six stores by unit price. Scan a receipt and Gemini logs a whole trip's prices at once, after you review them.

[![Dialed Kitchen overview: an iPhone app that compares six stores, reads receipts with AI, and plans the week, with six engineering areas (multi-tenant Postgres, application security, production AI, data correctness, testing, delivery), the request flow and the tech stack](https://github.com/saltylvn/dialed-kitchen/raw/main/docs/images/dialed-kitchen-overview.png)](https://github.com/saltylvn/dialed-kitchen)

[![Four real screens: the Grocery tab with its Price book button and list, the price book comparing stores, one item's latest price at every store with its trend, and the week's meal plan with calories and this week's groceries](https://github.com/saltylvn/dialed-kitchen/raw/main/docs/images/dialed-kitchen-screens.png)](https://github.com/saltylvn/dialed-kitchen)

- **Multi-tenant Postgres:** households with row-level security on all 16 tables, composite foreign keys so rows can't point at another household, column-level grants and 60+ check constraints. Prices and best prices are computed from history, never stored.
- **Security:** invite-only sign-up with a waitlist, admin approval and invite codes stored only as SHA-256 hashes; SSRF-safe recipe import that closes DNS rebinding; nonce CSP; CodeQL and secret scanning.
- **Production AI:** receipts and recipe photos read by Gemini with a JSON schema, every reply validated with Zod, a free-model fallback chain, and photos stripped of GPS data and never stored.
- **Quality:** 422 tests, 159 of them on real Postgres signing in as different users · WCAG AA contrast enforced by a test · 48 architecture decision records · 60 merged pull requests.

`Next.js 16` `React 19` `TypeScript (strict)` `Tailwind CSS v4` `Supabase (Postgres, Auth, RLS)` `Google Gemini` `Zod` `Vitest` `PGlite` `Vercel` `GitHub Actions` `CodeQL` `Dependabot`

---

## Also private (happy to walk through it)

- **Raspberry Pi 5 home server:** Pi-hole ad blocking plus the DEVELOP coach agent above. Swappable LLM interface, six eval scenarios including a prompt-injection attempt (first-try pass rate from 50% to 100% over four rounds), 89 tests, and a systemd sandbox that scores 1.1 on `systemd-analyze security`.

---

## How I work

- **Code decides, models phrase.** Dates, dollars, routing and permissions are deterministic and tested; a model writes or classifies inside guard rails, and its output is validated like any other untrusted input.
- **Agents draft, a person approves.** My agent systems never send on their own: outbound actions wait in an approval queue and land in an audit trail.
- **Measure it.** Evals that gate CI, held-out test sets, property tests, run traces, latency numbers and cost per message, reported with their caveats.
- **Scope with numbers.** Start from a vague business problem, agree what success looks like (hours saved, steps removed, cost per run), then build to that.
- **Rules live where they can't be bypassed.** Row-level security, triggers and single-purpose database roles, tested against a real Postgres.
- **Ship small and documented.** A branch and pull request per change, CI that blocks merging, preview deploys, decision records, and a living spec (`CLAUDE.md`) updated in the same pull request as the code.
- **Plan, design, build, test, ship, review.** Every change moves through the same cycle and leaves an artifact at each stage: a plan, a design note, tests, a pull request template filled in, and a review at the end of each phase. My current build, [Scope](https://github.com/saltylvn/scope), shows the cycle from the planning stage on, with a written review for each of its five phases so far.
- **Foresight is a habit.** Each pull request records the future problem it heads off, the room it leaves for later, the risks it moves, and what comes next.
- **Build a strong foundation, not one size fits all.** I plan plug-in points early so a system fits each client's tools: in Scope, a connector registry, a tool registry for agents, MCP servers plugged in as clients, and a contract test suite every connector must pass. Whatever plugs in, writes still need a person's approval.
- **Design to the budget.** Cost limits are written down before the build and checked in CI, so an expensive resource fails the build instead of showing up on a bill.

---

## Skills

**AI engineering:** AI agents on Amazon Bedrock with Strands · MCP servers and clients · multi-agent orchestration (supervisor, critic, specialists) · human-in-the-loop approvals · RAG (hybrid full-text and pgvector search) · structured output with JSON schema · evals and observability (CI-gated eval suites, run traces) · property-based testing · fact guards and output checkers · prompt-injection defense · model racing and fallbacks · Google Gemini · Claude · OpenAI

**Integrations and APIs:** MCP servers (OAuth 2.1 with PKCE) · HubSpot · Slack (bot, interactivity, webhooks) · Gmail · Google Calendar · Google OAuth (PKCE) · Notion · GitHub · Figma · OAuth 2.0 with token refresh · HMAC-signed webhooks · REST APIs · bearer-token automation APIs · RDAP · RSS · n8n

**Cloud (AWS):** Lambda · Step Functions · EventBridge Scheduler · S3 · DynamoDB · Cognito · CloudFront · Amazon Bedrock · AWS Budgets · IAM least privilege · AWS CDK (TypeScript)

**Back end and data:** Python · FastAPI · Flask · Pydantic · TypeScript · Node · PostgreSQL (row-level security, triggers, `SECURITY DEFINER` functions, migrations) · Supabase · SQLite · pgvector · DuckDB and DuckDB-Wasm · Parquet

**Front end:** Next.js 16 · React 19 (Server Components, Server Actions) · Tailwind CSS · installable PWAs for iPhone, iPad and desktop

**Security:** nonce-based CSP · CSRF protection · SSRF-safe fetching · least-privilege database roles · encrypted tokens · secret scanning · host hardening (systemd sandboxing, SSH, firewall)

**Delivery:** GitHub Actions · CodeQL · Dependabot · Docker · Vercel · Render · Raspberry Pi and systemd · Vitest · pytest · mypy (strict) · ruff · ESLint

**Shipping with AI coding agents:** Claude Code (daily) · Cursor · Grok
