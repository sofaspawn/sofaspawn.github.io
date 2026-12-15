---
title: zmux
seoTitle: zmux, a Rust and GPUI terminal emulator
description: A native terminal emulator in Rust and GPUI that keeps tabs, split layouts, and running shell sessions together as you switch workspaces.
technologies: [Rust, GPUI]
order: 25
status: Collaborative prototype
repository: https://github.com/thinkter/zmux
---

## Why a terminal workspace?

I worked on zmux to explore how a keyboard-driven terminal could keep the context of several tasks in one place. Switching from a build to another task should leave the build running and bring the same panes back when I return.

## How it works

The app wraps Zed’s GPUI terminal and terminal-view crates. Each workspace owns its tab and split layout. When it goes inactive, zmux detaches the layout and retains the live terminal entities in memory. When it becomes active again, zmux reattaches them without restarting their pseudo-terminals (PTYs). A command-line notification entry point can also deliver messages to the app and flag unread workspaces.

Keeping session state in memory makes workspace switches cheap and keeps child processes alive. It also means these sessions only persist for the lifetime of the app. Reusing Zed’s terminal stack gives the project native terminal rendering and clipboard behaviour, with a larger dependency tree and platform-specific work around fonts, PTYs, and builds.

## My contributions

I worked on workspace ordering and identifiers, the settings entry point, and monospace font discovery. The [merged font discovery change](https://github.com/thinkter/zmux/pull/1) and [settings change](https://github.com/thinkter/zmux/pull/2) show my contributions in context. The project has build configurations for multiple platforms, and the repository documents the native testing each platform still needs.
