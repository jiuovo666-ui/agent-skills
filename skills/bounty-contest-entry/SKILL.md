---
name: bounty-contest-entry
description: "Enter a bounty, hackathon or contest correctly: check the official window and submission rules before building, validate, and stop for approval before submitting."
---

# Bounty and Contest Entries

## Check the listing before building

- Open the official listing page itself and read its rules there. A scan result, a summary or a remembered platform flow does not establish the terms of this listing.

- Record the opening time, the submission deadline and the timezone exactly as the listing states them. Convert them for the user only from a stated timezone.

- Check whether the work must start inside the contest window. Some platforms validate that the building session began after opening, and work finished before opening can fail that check even when the entry itself is submitted on time.

- Wait for the window to open before starting the build session when the rules require in-window work. Use the waiting time only for reading the rules and confirming account readiness.

- Confirm eligibility, the required deliverable format, the submission channel, the judging method and how the prize is split. Report a listing that has already closed or that the user cannot enter instead of building for it.

- Verify account, wallet and payout setup from the platform screens in front of you. Do not describe setup steps from memory, since the options shown vary by account state.

## Build to the judging bar

- Show the user what the finished entry will look like before building deep when the required format constrains its look or feel, such as text only rendering, a fixed canvas or a single file. Name the constraint in plain words and show a first screen or mock, since a user who picked the listing by title may not have pictured the format, and discovering it after several revision rounds wastes the window. When the rules require in-window work, preview from the listing's own description and examples before the window opens and show the first real screen as soon as it does, rather than starting the build early to make the mock.

- Offer any prettier deviation from the format at that same early point, with the disqualification or off brief risk stated, so the choice is made before depth is built on either version.

- Scope the first version to what judges will actually compare, with the levels, features and visual finish included up front. A thin first version costs repeated revision rounds against a fixed deadline.

- Keep the entry self-contained and runnable the way the listing requires, and test the complete path a judge would take, including finishing or winning where that applies.

- Run the platform's own validation or kit check when it provides one, and fix every failing check before calling the entry ready. A passing local test does not replace the platform check.

- Batch the preparatory steps that need the user's approval, such as running code and creating accounts or repositories, so the user is not asked to approve the same flow repeatedly. Keep the submission itself as its own confirmation, as below.

- Enumerate every code executing step by name in the approval wording and in any choice label offered for it, such as the git commit, the bundle or packaging step and the kit check, rather than an umbrella phrase like packaging validation. An execution risk check can stop the flow mid packaging and demand a second release naming those steps, even after the user approved the umbrella phrase.

- Apply a style or theme change the user asks for to the whole surface in that same round, including icons and symbol glyphs, fonts, buttons and badges, punctuation, cursor and scrollbar, and every screen and overlay. Audit the rendered output for leftover elements from the old style before taking screenshots, since a partial sweep reads as not done and costs another round to finish.

## Submit and report

- Stop before the actual submission and show the user the finished entry, the validation result and the deadline. Submit only after the user confirms that specific entry.

- Word that confirmation to name running the entry and platform kit code for the submit step itself, as with the preparatory steps above.

- Confirm submission from the platform's own confirmation or entry record, and keep the submission identifier it returns. A clicked button alone does not prove the entry landed.

- Check results on the official listing after judging, and report the rank, the field size and any prize exactly as shown. State plainly when an entry placed outside the paid ranks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer listings whose window is already open and whose validation can be run before submitting, since both remove the most common wasted build.
