# Intervals.icu MCP server: IcuSync

[![IcuSync for Intervals.icu MCP connector on Glama](https://glama.ai/mcp/connectors/icu.icusync/intervals-icu/badges/score.svg)](https://glama.ai/mcp/connectors/icu.icusync/intervals-icu)

A hosted MCP (Model Context Protocol) server for [Intervals.icu](https://intervals.icu). Connect your training data to **Claude, ChatGPT, Gemini, Grok** or any AI assistant with MCP connectors, with **OAuth sign-in on Intervals.icu's own page**. No install, no API key to paste, no self-hosting.

**MCP URL:** `https://mcp.icusync.icu/mcp`

[Website](https://icusync.icu) · [Sign up](https://icusync.icu/signup) · [All 35 tools](https://icusync.icu/tools) · [Support](https://icusync.icu/support)

IcuSync is an approved app in Intervals.icu's official app directory (Settings, Apps).

> This repository holds documentation only. IcuSync is a hosted service; the server code is not open source.

## What your AI can do

- **Read:** your profile and zones, activities with laps and intervals, fitness, fatigue and form (CTL, ATL, TSB), wellness, power and pace curves, best efforts, comparable efforts, pacing, climbs, training plans, gear and your workout library.
- **Write:** build structured workouts and push them to your Intervals.icu calendar, which syncs them to Garmin, Coros, Wahoo, Suunto, Zwift, Amazfit and HUAWEI Health. Add A, B and C races, weekly targets per sport, training phases (base, build, peak, recovery) and sick, injured or holiday days. Edit workouts, update activities, log wellness, update FTP and thresholds, and save coaching notes.
- **Coaches:** invite a coach, who works with your data in their own AI assistant without an IcuSync account.

## Quick start

1. Have a free [Intervals.icu](https://intervals.icu) account with your device connected.
2. [Sign up for IcuSync](https://icusync.icu/signup) and connect Intervals.icu (OAuth, one click).
3. Add `https://mcp.icusync.icu/mcp` to your AI assistant:
   - **Claude:** Settings, Plugins, add a custom connector, paste the URL, then sign in to IcuSync and click **Authorize**. Works on Claude's free plan.
   - **ChatGPT:** add it under Plugins as a custom MCP server, set Authentication to OAuth, then **Authorize**.
   - **Gemini:** in gemini.google.com, Settings, Connected Apps, add a custom app with the URL, then **Authorize**. Type `@IcuSync` in your prompt.
   - **Grok:** add a custom connector at grok.com/connectors, then **Authorize**.
   - **Claude Code:** `claude mcp add --transport http icusync https://mcp.icusync.icu/mcp`
4. Start a new chat and ask: *"How is my fitness trending, and build me a threshold session for Thursday."*

Guides: [Setting up Intervals.icu for the first time](https://icusync.icu/resources/setting-up-intervals-icu-for-the-first-time) · [Using IcuSync with Grok and ChatGPT](https://icusync.icu/resources/using-icusync-with-grok-and-chatgpt) · [Prompts and charts](https://icusync.icu/resources/prompts)

## Only use Garmin?

Connect Garmin Connect™ directly with official Garmin sign-in, no Intervals.icu account needed: [garmin-connect-mcp](https://github.com/tobstar6/garmin-connect-mcp).

## Good to know

- **Running since March 2026**, with every update dated and explained in the [changelog](https://icusync.icu/changelog).
- **Workout targets checked:** each work step is compared with what you've held for that duration in the last 90 days, and a target that looks too hard is flagged with a suggested range.
- **How changes are approved:** every change goes through its own write tool, so your AI app asks before using it unless you've chosen to always allow it. Completed activities are never deleted.
- **Your data:** with Intervals.icu, IcuSync doesn't store your training data; every request is answered live. [Details](https://icusync.icu/data).
- **Strava-sourced activities** are never sent to your AI: under Strava's terms, Intervals.icu doesn't pass Strava data to apps. Connect your device directly to Intervals.icu.
- **Pricing:** $20 USD per year, everything included. Works with a free Intervals.icu account: no Supporter plan needed, for you or your coach.
- **What IcuSync can't do:** [the full list](https://icusync.icu/tools#good-to-know), such as the submax fatigue test verdict, which only Intervals.icu gives.

## Claude Desktop extension (retired)

This repository used to hold the IcuSync Claude Desktop extension (`.mcpb`). The MCP URL above replaces it and also works on web and mobile. If you still use the extension it keeps working, but we recommend removing it and adding the URL instead. The old files are in the [`desktop-extension-legacy`](../../tree/desktop-extension-legacy) branch.

---

Made by Tobstar Pty Ltd, Melbourne, Australia. IcuSync is not affiliated with Intervals.icu beyond being an approved app in its directory.
