---
title: QNX Timing Lab
seoTitle: QNX Timing Lab, latency profiling for QNX 8.0 and Linux
description: Measures wake-up jitter, IPC latency, and priority inversion, then replays recorded runs to check for regressions.
technologies: [C, Python, Linux, QNX]
order: 15
featured: true
status: Verified on Linux
repository: https://github.com/sofaspawn/qnx-timing-lab
demo: https://github.com/sofaspawn/qnx-timing-lab/tree/main/evidence/linux
demoLabel: Explore the Linux recordings
---

## How late did the timer wake up?

If a thread sleeps through three timer deadlines, measuring from the most recent deadline hides most of the delay. My C agent measures lateness from the oldest outstanding deadline and counts the additional expirations as misses. The next deadline stays on the original schedule.

## Replaying a run

The Python host saves the measurements so I can change a latency threshold and check the same run again. I can also compare the 99.9th percentile with a baseline collected under matching conditions.

In one 30-second Linux run, the agent recorded 29,997 wake-ups. The 99.9th percentile was about 492 microseconds and the worst delay was 1.32 milliseconds. The Linux guest ran under KVM with uncontrolled host load, so I use that recording to demonstrate replay and regression checks.

The Linux recordings and offline dashboard are available in the repository. The QNX 8.0 cross-build and target run still need verification.
