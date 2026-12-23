---
name: iterative-prototype-rounds
description: Carry out another build round on an existing prototype, game or tracker by actually starting the build, bundling a full round of additions, and testing every new success path before delivering.
---

# Iterative Prototype Rounds

## Start the round for real

- Start the build in the same turn the user asks for another round. Call the artifact edit, spawn the builder, or begin the code change before replying, and say the round has started only after that call has actually been made.

- Never promise a delivery time or say the user will not need to chase the work unless a build is genuinely running. A round that exists only as a reply will sit undone until the user or a later check notices it.

- Read the current version and its saved state before editing, including what the last round added and what was left untested. Build on that version instead of rebuilding from memory of an earlier one.

- Keep existing user data working across the round. Migrate or default new fields on old saves, such as new tags on old items, so returning users keep their progress and see the new systems apply to what they already have.

## Bundle a full round

- Treat a bare request for another round as a request for a substantial bundle, not one small addition. Add several connected systems or a full layer of depth at once, since a thin round only earns another request for the same thing.

- Pick additions that change how the prototype plays or reads, such as a new progression system, a daily challenge, a collection layer or a visual overhaul, over cosmetic renames of what is already there.

- Apply a requested style or theme change to the whole surface in that round, including icons, fonts, buttons, badges and overlays. Audit the rendered result for leftovers from the old style before delivering.

- Update any companion material the round makes stale, such as a recording script, a listing draft or a help page, in the same round rather than leaving the old version describing the previous build.

## Test the success paths

- Exercise every new path to its successful end before delivering, not only its button, price label or error case. Buying, claiming, winning, unlocking and redeeming are the paths most likely to break and the ones the user will try first.

- Seed the test state with enough currency, levels, items or reduced opponent strength to reach those endings. A test that stops because the sandbox could not afford the purchase or survive the fight has not tested the purchase or the reward.

- Seed counters one step below their threshold and then take the final action through the real interface, so counter based claims are collected and not only shown to accumulate. Force rare or random appearances through a test seed or flag and capture them, rather than waiting on chance and reporting the appearance unseen.

- Check the layout at a phone width as well as the default width, since prototypes delivered for recording or sharing are often opened and captured on a phone.

- Name any path that still could not be driven to its end in the delivery message, with what was checked instead. Do not present the round as fully tested when a success path was only inspected.

## Deliver the round

- Deliver the playable or openable result itself in the delivery message, with the link or attachment present, rather than announcing that it is ready elsewhere.

- Report what changed and what was actually tested in a few lines. Skip the build process narration, and keep untested paths visible as above.

- Close with the real next choices as tappable options when a decision is the user's, such as publishing this version, another round, or leaving it for now. Accept a decision to stop or shelve the prototype without reoffering the round.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the candidate additions for the next round as one bundled choice when the direction is genuinely open, so the user picks a direction once instead of approving additions one at a time.

- Keep a short list of systems already added and ideas not yet used with the prototype, so later rounds deepen the build instead of repeating an earlier layer under a new name.
