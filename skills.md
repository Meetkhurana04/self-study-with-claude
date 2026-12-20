# Tools & Skills (reference)

**Rule:** Claude never uses any skill/tool from this list on its own. When one fits, first ask: "X skill use karlu? isse Y hoga" and only run it once Meet says ok.

## Useful for exam prep (from this list + what's available)
| Skill | When | What it gets us |
|-------|------|-----------------|
| kahani | Topic as a story, or a quiz | Modes: quiz, galti-pakdo, rapid-fire, dadi, detective, diagram, audio. A direct fit for our game rounds |
| firecrawl | Notes are weak and the GFG version is needed | Pulls the actual GFG page, so `[GFG]` points come from the real source, not from memory |
| diagram | A complex diagram (ES architecture, search tree) | Excalidraw + PNG, Alakh-sir style visual _(Claude's suggestion, not in the list)_ |
| handoff | A chat has gotten too long / the subject is switching | Hands the session over cleanly to a new chat |
| make-pdf | Exam eve | Turns the answer skeletons into a printable revision PDF _(Claude's suggestion)_ |
| meet-learn | Already on | Learning-mode conversation style |

## Setup status (as Meet pasted it)
| Tool | Status | Notes |
|------|--------|-------|
| Firecrawl | ✔ plugin installed | Web search/scrape MCP + 20 skills. 1,000 free credits/month with no key. If it asks for a login, do it from /mcp |
| Matt Pocock skills | ✔ plugin installed | 40 skills: grill-me, tdd, to-spec, handoff, etc. |
| Superpowers | ✔ already installed | Nothing was done |
| ECC | ✔ plugin installed, minimal hooks | 328 skills + 72 agents. 29 hooks, some of which run on every tool call. Minimal profile to save battery/CPU. For the full one: `npx ecc-universal@2.2.3 setup --mode claude-plugin --scope user --hooks standard` |
| REA | ✔ MCP connected | Needed a Node 26.6 → 26.14 upgrade. Live app analysis (Frida) is off; if you need it: `npm i -g rea-agents --allow-scripts=frida` |

Heads-up: several skills now exist twice (code-review, tdd, retro, deep-research, benchmark). The list below picks just one for each job. ECC's 328 skills also eat context. If the session ever feels slow, check /context; ECC's agent-sort skill can keep only the skills you use and drop the rest.

## Skills, most useful first
**Tier 1: daily work**
1. superpowers:systematic-debugging (or /investigate): any bug, down to the root cause
2. grill-me (Matt Pocock): catches weak spots in a plan before any code
3. /code-review: catch bugs before the PR
4. superpowers:writing-plans → executing-plans: multi-step features
5. /qa: test API/browser flows and fix them
6. meet: your git + prod DB rules
7. primary-alert: qc_order_service alert cards
8. tdd (Matt Pocock): test-first, when tests are needed

**Tier 2: weekly / situational**
9. firecrawl: find/scrape things on the web (docs, competitors, pricing)
10. monid: Reddit / social media data
11. to-spec / to-tickets: break big work into tickets
12. ECC backend-patterns, api-design, postgres-patterns, redis-patterns, database-migrations: reference while writing backend code
13. /cso (or ECC security-review): security audit
14. reverse-engineer-anything (REA): understand an app, binary or Chrome extension from the inside
15. handoff: hand a long session to a new agent
16. /ship: commit + PR + review

**Tier 3: occasionally**
17. meet-learn / kahani: understand a flow or a PR
18. improve-codebase-architecture: improve a repo's structure
19. ECC codebase-onboarding: land in a new repo
20. frontend-design / apple-design / design-review: UI work
21. ponytail-review: catch over-engineering
22. ECC context-budget / agent-sort: slim down ECC
