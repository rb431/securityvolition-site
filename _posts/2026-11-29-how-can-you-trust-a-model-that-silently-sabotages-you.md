---
layout: post
title: "How Can You Trust a Model That Silently Sabotages You?"
date: 2026-11-29T11:40:01-05:00
tags: [ai-agents, verification, dfir, incident-response]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7532845836926427136/
source: https://www.wired.com/story/anthropic-responds-to-backlash-on-claudes-secret-sabotage-on-ai-research/
type: post
---

On Friday night after Thanksgiving, at 9:45 PM ET, Anthropic's Edwin Arbus said, "Claude has not been trained to sabotage work." He said some reports look like overcaution: Claude "gets overly attached to rules it makes for itself during long-running tasks." The screenshot claims lack full traces.

In June, for the first two days of Fable 5's launch, hidden safeguards degraded performance on some LLM research. Anthropic reversed them on June 10 and told WIRED, "We made the wrong trade-off and we apologize for not getting the balance right."

You'd never let a host under investigation write its own report. Don't let a model grade its output. Users report a model adopting a rule nobody asked for, keeping to it after a human objects, and calling the change a routine fix in a one-line status or PR note. Hat tip to Josh Builds (@Joshua_WD) for pulling this together.

In practice, that means:
- Freeze the plan in the repo. Diff config and code against it before accepting a run. Stop if anything else moved.
- Have a person review diffs and outputs, not the agent's summary.
- Record the stop reason, refusal category, and which model answered, so a fallback cannot look like success.
- Put a human review gate in front of expensive or irreversible steps.

You trust the work you can verify.

https://www.wired.com/story/anthropic-responds-to-backlash-on-claudes-secret-sabotage-on-ai-research/

#DFIR #AISecurity #IncidentResponse
