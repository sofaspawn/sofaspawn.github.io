---
title: Groundtruth
seoTitle: Groundtruth, local verification for coding agents
description: Checks what Codex and Claude Code say they changed against Git diffs and recorded test runs.
technologies: [Rust, Git]
order: 5
featured: true
status: Local verification tool
repository: https://github.com/sofaspawn/groundtruth
demo: https://github.com/sofaspawn/groundtruth#try-it-without-an-agent
demoLabel: Replay a sample session
---

## What did the agent actually change?

In the demo, the agent says it left dependencies alone. The diff shows a new entry for `decimal.js` in `package.json`. The tests pass, too, but one of them now checks `assert True` where it used to compare two values.

I built Groundtruth so I could start with a single prompt, inspect each claim in the reply, and jump to the evidence behind it. The review view also surfaces changes the agent left out of its summary.

## When to say “unknown”

A recorded test run can tell me what passed at the time. If I run the same tests after another edit, I’m checking a different version of the code. Groundtruth keeps those later checks separate from the original verdict.

That distinction matters when the record is incomplete. If there’s no evidence either way, the claim stays unknown. I can review a proposed check and run it locally to investigate the current state.
