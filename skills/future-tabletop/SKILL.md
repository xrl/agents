---
name: future-tabletop
description: "Before he reads a plan that changes how work ships, recovers or holds credentials: pretend it landed and walk through what breaks."
---

# Future tabletop

A plan looks complete to whoever wrote it. Give the file to one fresh `Plan` agent on Sonnet (his choice for these) with this brief:

```
Read-only. The plan at <PATH> has fully landed. You're a skeptical <operator / user / security reviewer>.
Read the real code and config: <repos, paths, how to read origin/main>. Cite path:line. Where the plan is silent, say so.
Walk each of these as a timeline from T+0: who or what acts, how long it takes, where it stalls.
1. It works, end to end.
2. The failures this plan says it handles: <list>
3. Failures in the tools, config and credentials it leans on.
Then: how long until everything is right again and the records agree; anything where every way back
depends on the broken thing, or that can't be undone; the five worst gaps, each with its smallest fix.
Under 900 words. Stop at 15 minutes and report what you have.
```

Check the findings that would change the design against the code yourself, then fix the plan. What you accept as a risk goes to him in one flat sentence. Run it again only if the design changes.

If the plan holds a credential, also ask what the worst message it could read would make it do.
