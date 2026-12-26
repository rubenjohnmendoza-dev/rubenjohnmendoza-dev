# Hi, I'm Ruben

I'm a systems and infrastructure engineer moving into AI automation. My background covers edge computing, Cloudflare Workers, TypeScript, Python and SQL. I now build MCP servers and LLM agents, and I test them before I trust them.

I'm looking for remote roles in 2027: AI Automation Engineer, MCP Engineer, Agentic Workflow Engineer or Forward-Deployed AI Engineer.

## Featured projects

Both projects are in my [AI Portfolio 2027](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027), with 160 automated tests between them.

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

See both projects run in the [CLI demo](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/demos/cli-demo-output.md).

Time saved for the Job Post Tracker is modeled from text length, not timed with a stopwatch.

### [Case study: setting up Claude skills and MCP servers safely on Windows](https://github.com/rubenjohnmendoza-dev/AI-Portfolio-2027/blob/main/case-studies/01-secure-claude-skill-setup.md)

How I scanned, reviewed and limited third-party AI tools before using them.

## How I work

- **Security first:** third-party code is scanned and reviewed before I install it.
- **Evals before claims:** I set targets first, test on new examples and publish the misses.
- **Open about AI:** I build with Claude Code. I direct the work, make the decisions and check the results.

## Stack

- **AI and automation:** Model Context Protocol (MCP), LLM agents, Claude, DeepSeek API, Claude Code, evals
- **Languages:** Python, TypeScript, SQL
- **Infrastructure:** Cloudflare Workers, edge computing
- **Tools:** uv, pytest, Git, GitHub

## Contact

- LinkedIn: [ruben-john-mendoza](https://www.linkedin.com/in/ruben-john-mendoza/)
- GitHub: [rubenjohnmendoza-dev](https://github.com/rubenjohnmendoza-dev)
