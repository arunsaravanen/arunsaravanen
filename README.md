<p align="center">
  <a href="https://arunsaravanen.dev"><img src="assets/banner.png" alt="Building governed AI agents. arunsaravanen.dev" width="100%" /></a>
</p>

# Hi, I'm Arun

I build AI agents for enterprise work, and I care most about the part after the demo: who approves an action,
what data the agent can reach, how you know the answer is right, and what happens when it isn't.

Principal Product Success Manager at ServiceNow and ServiceNow Certified Technical Architect. 10+ years taking
enterprise systems from design to production for 30+ Fortune 500 customers.

## Agents I've built

### [Governed service desk agents](https://github.com/arunsaravanen/servicenow-ai-agents)

Two agents handle account lockouts and access requests for a fictional life sciences company. One is a Claude
agent in Python, the other runs in ServiceNow AI Agent Studio.

- **The problem:** give an agent real autonomy without losing control of it.
- **The design:** the risk level decides who acts. The agent unlocks an account alone after an identity check,
  a manager approves standard access, and people decide on validated systems. No agent can grant access.
- **The proof:** identity and approval rules live in code instead of the prompt, every action is audited, and
  code grades the evals. [Read the case study](https://github.com/arunsaravanen/servicenow-ai-agents/blob/main/docs/case-study.md).

### [Practice Memory](https://github.com/arunsaravanen/practice-memory)

Delivery lessons stored in ServiceNow, one per record, that Claude answers from through a custom MCP server.

- **The problem:** teams solve the same problem twice because the first fix stayed in someone's head.
- **The design:** answers cite their notes and name a person to ask. Claude can only save drafts, and a
  person publishes them.
- **The proof:** 45 test questions, 20 of them traps with no answer in the notes. My first score was measuring
  the wrong step, and [the write-up shows how I found out](https://github.com/arunsaravanen/practice-memory/blob/main/docs/results.md).

### [ServiceNow docs MCP server](https://github.com/arunsaravanen/sn-docs-mcp)

A local MCP server that lets Claude answer ServiceNow product questions from the public docs.

- **The problem:** a product answer is hard to use without its source and its release.
- **The design:** search by release, a link for each claim, my own tested notes kept apart from the docs, and
  "Not in the docs" when nothing covers the question.

**Also running, in a private repo:** Clew, a personal agent that picks my one next step across projects. Plain
code makes the default pick, the model words the answer, and the model has no tools.

## How I build

1. Decide what plain code can handle before giving the model a tool.
2. Enforce limits in code and permissions. A prompt is guidance, not a control.
3. Keep a person on any step that is hard to undo.
4. Test the refusals as hard as the answers.
5. Write down what failed and what the numbers can't tell you.

I work with Claude Code: I set the architecture, the rules and the tests, and it writes much of the code.

## In the field

- An AI HR assistant used daily by 10,000+ employees (as of October 2026).
- Six AI-enabled implementations in production (as of October 2026).
- Recovered three escalated programs.

**Tools:** Python, Claude API, Claude Agent SDK, MCP, evals, TypeScript, ServiceNow (Fluent, AI Agent Studio,
HR, IT, Workplace and Legal)

## Get in touch

Putting an agent into a real enterprise workflow and want to compare notes?
[arunsaravanen.dev](https://arunsaravanen.dev) · [LinkedIn](https://www.linkedin.com/in/arunsaravanen/) ·
[Email](mailto:arunsaravanen@gmail.com)

<sub>I work at ServiceNow, views my own. The projects above are personal, not ServiceNow products.</sub>
