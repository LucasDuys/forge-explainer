# LinkedIn Post Draft

---

I've been working with AI coding tools daily at my internship, and honestly -- most of them fall apart on real codebases.

The pattern I kept hitting:

- Agent loops that burn through your entire token budget repeating the same failed approach 5 times
- Tools that lose context halfway through a feature and start hallucinating file paths
- "Autonomous" agents that need you to babysit every 30 seconds
- Zero understanding of legacy code -- just blindly writes modern patterns into a 2019 codebase and breaks everything

I was working on a legacy database system where none of the existing AI tooling could hold enough context to understand why things were structured the way they were. Every tool would either loop endlessly or just give up.

So I built Forge.

It's a Claude Code plugin that does spec-driven autonomous development. The core idea: specifications are the source of truth, not vibes.

Three commands: brainstorm, plan, execute.

- /forge brainstorm walks you through requirements and generates numbered specs with testable acceptance criteria
- /forge plan decomposes those specs into a dependency-ordered task DAG
- /forge execute runs an autonomous loop -- implement, test, review, commit -- task by task, with a stop hook state machine driving the whole thing

What makes it different from "just another wrapper":

1. It researches before it codes. A dedicated forge-researcher agent checks official docs, not Stack Overflow posts from 2019, before writing a single line. Tiered source hierarchy with confidence ratings.

2. It reviews its own code with a separate agent that has zero context of what was "intended" -- it just reads the files and checks against the spec. If it fails, it gets specific file:line feedback, not "try again."

3. Circuit breakers. 3 test failures triggers debug mode. 3 debug failures pauses for human input. No more burning 200k tokens on the same broken approach.

4. Context resets. At 60% context window usage, it saves a structured handoff document and picks up exactly where it left off in a fresh session. No context degradation.

5. Backpropagation. When a bug surfaces, it traces backward through the dependency chain to find which spec requirement missed it, updates the spec, and generates a regression test. The system actually learns from its mistakes.

It's open source, runs as a Claude Code plugin, and works on Windows/Mac/Linux with zero npm dependencies.

If you're building with AI coding tools and hitting the same walls I was -- context loss, infinite loops, no quality gates -- take a look.

[image: Forge pipeline visual]

#ai #coding #developer #autonomousagents #claudecode #buildinpublic

---

## Notes

- Swap [image] for a screenshot of linkedin-visual.html
- Consider shortening if engagement drops off -- LinkedIn algo favors posts under 1300 chars for full visibility
- The "legacy database" angle is strong -- it's specific enough to be credible without naming cape.io's internals
