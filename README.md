# Hi, I'm Ruben

I'm a Sales Support Assistant, and I build AI and MCP projects on the side. They are personal projects in TypeScript and Python, with human approval, audit logs and evals. I test them before I trust them.

I'm looking for remote roles in 2027: AI Automation Engineer, MCP Engineer, Agentic Workflow Engineer or Forward-Deployed AI Engineer.

## Featured projects

All of these are part of my [AI Portfolio 2027](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027).

### [Incident Room: you are on call for the AI agents](https://github.com/rubenjohnmendoza-dev/incident-room)

A playable incident simulator. [Play it here](https://incident-room.rubenmendoza.workers.dev), free and without an account. Built with TypeScript and Cloudflare Workers.

- Eight invented incidents, such as a double charge, a budget that escapes and a prompt injection. You find the cause and choose a response
- An engine computes every outcome. No result is written by hand, and there is no language model in it
- Each incident links to the exact line in one of the projects below: a counterexample, a measurement or a known limit
- 104 automated tests, and a script that puts in 74 faults one at a time. A test catches each one
- It is a simulation, not real incident data, and no player has tested it yet. [Postmortem](https://github.com/rubenjohnmendoza-dev/incident-room/blob/main/docs/postmortem.md)

### [Agent Ops Workbench: see the risk, then approve](https://github.com/rubenjohnmendoza-dev/agent-ops-workbench)

A live web console for an invented freight desk. An agent suggests a fix, and a different person approves it. Built with TypeScript, Cloudflare Workers and a D1 database. It joins Gatekeeper, Chronicle and Exogenous-Safe MCP in one product.

- The approver sees the steps in a checked order, the point of no return and every warning. If no order is safe, nobody can approve it
- 50 of 50 attempts by a scripted agent to get around the approval were blocked. So were 2 of 30 harmless cases
- 97 automated tests, and a script that breaks 69 controls one at a time. A test catches each one
- [Live demo](https://agent-ops-workbench.rubenmendoza.workers.dev), with simulated runs and an access code that you can ask me for. No real person has tested it yet
- [Architecture](https://github.com/rubenjohnmendoza-dev/agent-ops-workbench/blob/main/docs/architecture.md), [threat model](https://github.com/rubenjohnmendoza-dev/agent-ops-workbench/blob/main/docs/threat-model.md) and [postmortem](https://github.com/rubenjohnmendoza-dev/agent-ops-workbench/blob/main/docs/postmortem.md)

### [Client Engagement Package: an approval layer for AI agents](https://github.com/rubenjohnmendoza-dev/fde-engagement)

What I would hand a client when deploying the Workbench. The client, Northwind Freight, is fictional. [Read it as a web page](https://rubenjohnmendoza-dev.github.io/fde-engagement/).

- Discovery brief, solution brief, business case, rollout plan, runbook and evaluation report
- Every measured number links to a public repository at a fixed commit
- The business case is a model, not a customer result: −$139 a month in the conservative scenario, $915 expected and $3,395 at high volume, before the cost of connecting real systems
- It says what isn't built: the Workbench has Gatekeeper's controls inside, and doesn't call Gatekeeper as a service

### [Gatekeeper MCP: AI proposes, a person approves](https://github.com/rubenjohnmendoza-dev/gatekeeper-mcp)

A remote MCP server on Cloudflare Workers, built with TypeScript, OAuth and a D1 database. An assistant can propose a fix, but it can't approve one. All data is invented.

- The approval tool needs a one-time token that only a person can get, on a web page with its own sign-in
- An audit log that shows if anyone edits it or deletes its newest events
- 285 automated tests, and a script that breaks 85 controls one at a time. A test catches each one
- An AI agent tested on it: 90% on 10 held-out tasks, against 40% for keyword rules. All data is invented
- The live demo needs an access code, which you can ask me for. The full flow has passed on the live site, run by a script that plays both users
- [Case study](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/case-studies/02-gatekeeper-mcp.md) and [postmortem](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/case-studies/02-gatekeeper-mcp-postmortem.md), including its limits

### [Chronicle v2: one refund, not two](https://github.com/rubenjohnmendoza-dev/chronicle)

An MCP proxy that stops an AI agent from repeating a side effect when it plans again. Built with TypeScript and SQLite.

- With DeepSeek as the agent on invented tickets: a duplicate refund in 0 of 30 runs, against 8 of 30 without it
- The cost: it held back a refund that was needed in 6 of 30 runs
- A public census of 150 MCP repositories: 2.1% of 680 write tools in a random sample accept an idempotency key
- 69 automated tests, and a script that breaks 67 safeguards one at a time. A test catches each one
- [Case study](https://github.com/rubenjohnmendoza-dev/chronicle/blob/main/case-studies/04-chronicle-intent-bound-effects.md), including what it can't do

### [Exogenous-Safe MCP Orchestration: when undo isn't enough](https://github.com/rubenjohnmendoza-dev/exogenous-mcp)

A checker, repair and mediator for AI agents that work across several MCP servers. Built with TypeScript and TLA+. It is a research prototype with invented data.

- On 30 held-out workflows with injected faults: 28 without harm, against 2 for naive retry and 25 for good guards without the plan repair
- 23 write tools of official MCP servers, measured: none accepts an idempotency key, and a late repeat changed the state for all 23
- The TLC model checker found no error in the design, with 24,102,510 distinct states in the largest run. These are bounded checks, not proofs
- 94 automated tests, and scripts that break the code in 105 places, one at a time. A test catches each one
- [Case study](https://github.com/rubenjohnmendoza-dev/exogenous-mcp/blob/main/case-studies/05-exogenous-safe-mcp.md), including where it still fails

### [Camunda approval demo: a scripted local test](https://github.com/rubenjohnmendoza-dev/camunda-agent-governance-demo)

A small process on Camunda 8 Run, with invented data. An agent proposes a fix, a human approval task controls it and the decision is recorded.

- It is a scripted local demo, not production work. A script plays the agent, and a script also made the approvals

### [Job Post Tracker: a custom MCP server](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/tree/main/projects/mcp-server)

Claude sends it a job post and gets back six fields as structured JSON. Tested on 20 invented posts.

- 80.8% field accuracy, with 13 of 20 posts fully correct
- Estimated 53.4% less time, including checking and fixing
- [Benchmark results, including every error](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/evals/benchmark-results.md)

### [Job Triage Agent: tested on real job posts](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/tree/main/projects/agentic-workflow)

An LLM agent that sorts job posts into shortlist, review and reject, with quotes as evidence. It runs on DeepSeek or Claude behind one interface. Only DeepSeek has been measured.

- On 28 real public posts: 86% decision accuracy, against 61% for fixed rules, with 0 critical errors
- 67% shortlist precision, below my 90% target, with [every wrong decision listed](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/projects/agentic-workflow/results/agent-eval-results.md)
- Code checks every quote, caps retries and spending, and falls back to fixed rules
- About 1.4 seconds (median) per post, and an estimated $0.019 for the full run of 70 posts

The real posts were labelled inside the project with a [written rubric](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/evals/datasets/public-job-posts/README.md), not by an outside panel.

See the Job Post Tracker and the Job Triage Agent run in the [CLI demo](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/demos/cli-demo-output.md).

Time saved for the Job Post Tracker is modeled from text length, not timed with a stopwatch.

### [Case study: setting up Claude skills and MCP servers safely on Windows](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/case-studies/01-secure-claude-skill-setup.md)

How I scanned, reviewed and limited third-party AI tools before using them.

## Writing

- [0 of 23 official MCP write tools accept an idempotency key: a probe, a model checker, and what I got wrong](https://rubenjohnmendoza-dev.github.io/essays/01-probing-mcp-write-tools/)
- [Issue #6065](https://github.com/modelcontextprotocol/servers/issues/6065): a race that I reported in the official MCP Git server. It is open

## How I work

- **Security first:** third-party code is scanned and reviewed before I install it.
- **Evals before claims:** I set targets first, test on new examples and publish the misses.
- **Open about AI:** I build with Claude Code. I direct the work, make the decisions and check the results.

## Stack

- **AI and automation:** Model Context Protocol (MCP), LLM agents, Claude, DeepSeek API, Claude Code, evals
- **Languages:** Python, TypeScript, SQL
- **Infrastructure:** Cloudflare Workers, D1, KV, Durable Objects, edge computing
- **Tools:** uv, pytest, Vitest, Git, GitHub

## Contact

- LinkedIn: [ruben-john-mendoza](https://www.linkedin.com/in/ruben-john-mendoza/)
- GitHub: [rubenjohnmendoza-dev](https://github.com/rubenjohnmendoza-dev)
