---
name: iphone-shortcuts-generator
description: Create Apple iPhone Shortcuts automations from natural-language requests, including fully-specified action sequences, variables, conditions, and setup instructions. Use when a user asks to build, debug, optimize, or templatize iOS/iPadOS automations in the Shortcuts app, especially for personal productivity, notifications, data capture, API calls, or app-to-app workflows.
---

# iPhone Shortcuts Generator

## Overview
Translate a user goal into an implementation-ready Apple Shortcuts design with minimal follow-up. Produce a complete action-by-action plan, required permissions, and test steps so the user can build and run the shortcut immediately.

## Workflow

### 1) Capture automation intent
Extract and confirm:
- Trigger type: manual, Home Screen icon, share sheet, Siri phrase, personal automation, or focus/location/time trigger.
- Inputs: text, clipboard, files, photos, URL, calendar item, health data, or no input.
- Output format: notification, saved note/file, calendar/reminder item, API request, or app launch.
- Guardrails: privacy requirements, failure handling, and acceptable latency.

If details are missing, make the safest assumptions and mark them in an `Assumptions` section.

### 2) Choose a build pattern
Use one of these patterns:
- **Linear flow** for simple one-pass automations.
- **Menu-driven flow** for multiple user-selectable outcomes.
- **Validation flow** when input must be checked before actions run.
- **Loop-and-transform flow** for list processing and repeated API/file operations.

### 3) Generate the shortcut spec
Always output these sections in order:
1. `Shortcut Name`
2. `Purpose`
3. `Assumptions`
4. `Required Apple permissions`
5. `Variables`
6. `Action Sequence` (numbered, one Shortcuts action per line)
7. `Error Handling`
8. `How to Build in Shortcuts` (tap-by-tap guidance)
9. `Test Cases` (happy path + at least 2 failure/edge cases)
10. `Optional Enhancements`

For `Action Sequence`, use this format:
`<step>. <Action Name> — <configuration> — <output variable>`

### 4) Make it autonomous
When the user asks for autonomous behavior, include:
- A trigger that needs no manual editing during normal operation.
- Data validation and fallback defaults.
- A retry branch for network-dependent actions.
- Logging step (note, file, or reminder) for failures.
- Idempotency strategy (dedupe key, "already processed" check, or timestamp guard).

### 5) Support iteration and debugging
When a shortcut fails, return:
- A likely-failure table: `symptom | likely cause | fix action`.
- A minimal reproducible subset of actions to isolate the issue.
- A revised action sequence with changed steps clearly labeled `UPDATED`.

## Output quality bar
- Prefer native Shortcuts actions before scripting workarounds.
- Keep action names aligned with Shortcuts UI language.
- Minimize user prompts for recurring automations.
- Explicitly identify where user-specific tokens/IDs are needed.
- Never claim direct `.shortcut` binary export; provide a complete build spec and, if asked, a serialized intermediate representation the user can map manually.

## References
- For reusable action patterns, read `references/action-patterns.md`.
