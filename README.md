# Atlas

**Your resident AI transformation agent.**

Atlas interviews the people inside an organisation, learns how work really runs, and recommends where AI would genuinely pay for itself, with the evidence to prove it.

*This page describes the product. The source code is private.*

---

## The problem

Organisations are told to adopt AI, but rarely know where it would help. Consultants are expensive and slow, and off-the-shelf tools are sold without any knowledge of the organisation's own workflows. The result is wasted spend, or no adoption at all.

## What Atlas does

| Stage | What happens |
|---|---|
| **Map** | Atlas interviews every member of staff in a dynamic conversation, in their own language, and can observe consented work sessions in the browser. |
| **Find** | It turns what it hears and sees into a picture of how work actually flows, then identifies where AI would save time or money. |
| **Recommend** | Each recommendation is traced to its evidence, costed against real staff time, and scored against the organisation's own objectives. |
| **Deliver** | When the organisation wants a recommendation built, Atlas prepares the specification and sends it to a delivery team, without exposing anything personal. |

## Built so far

- Adaptive staff interviews in **eleven languages**, including Shona, Ndebele, Swahili, Zulu, Portuguese and French
- **Observed work sessions**: consented, time-limited screen sharing, analysed to describe workflows, never to judge people
- **Findings**: workflows, systems in use, and unofficial AI use across the organisation
- **Recommendations**, each with its evidence, cost and before-and-after workflow diagram
- **Ask Atlas**: questions answered from the organisation's own findings
- **Build requests** and a delivery back office with strict separation between partners

## Trust by design

- Each organisation's data is isolated at the database level, and tested on every change.
- Interview transcripts and recordings are readable only by people the organisation explicitly chooses. Every read is logged.
- Nothing is deleted unless the organisation sets its own retention period.
- Atlas analyses workflows, not individuals. It never scores a person's performance.

## How it is built

TypeScript and Next.js, Postgres, and large language models behind a provider layer so models can change per client. Twenty-three milestones shipped, each with written acceptance criteria, and 90 automated test files. Built by Emmanuel Machaya with Claude Code.

## Status

First deployments with African enterprises begin in Q1 2027.

---

A product of [The Good AI Company](https://thegoodaicompany.com). Contact: [Emmanuel Machaya on LinkedIn](https://www.linkedin.com/in/emmanuelmachaya/)
