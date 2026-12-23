---
name: game-roster-investment-advice
description: Advise which game characters to raise, pull for or team up by identifying every character in the user's roster and checking a current tier list and team guide before ranking anyone.
---

# Game Roster Investment Advice

## Start from the roster the user actually has

- Read the roster export, screenshot or account summary the user supplied before naming anyone to raise. Pull out the owned high rarity characters, their level and promotion state, their duplicate or potential count, and which roles are already built.

- Ask for a roster export or screenshot when none is available and the advice depends on ownership. Do not reconstruct ownership from memory or from an older snapshot without saying that is what you are doing.

- Cross any claim about which characters the user owns against that roster data in the same turn. A character remembered from an earlier conversation may be unowned, already built or built under a different costume or form.

- Name every character visible in a roster screenshot, with rarity and level where shown, before building any team from it. Check each name against the game's character list when rarity or element is part of the identification, since an icon read from memory can put a high rarity character in the wrong rarity group.

- Stop and identify an unnamed high rarity character before ranking, team building or pull advice. Enlarge or crop the screenshot, match the icon against a character list, or ask the user who that character is. An unidentified top rarity character may already be the core the user was asking about pulling, and a team built around the others then has to be withdrawn.

- Treat a name followed by a question mark in your own reading as unidentified, not as a roster fact. Leave that character out of the team and the raise order until the identity is settled, and say which slot is still unread.

## Check the tier list before ranking

- Search for a current strength ranking or tier list for that game first, and check the date, version and game mode it covers before applying it. Do this before giving a raise order, a pull recommendation or a team swap, even when the first answer feels obvious, since a ranking from an older version or a different mode can place a character far from where current play puts them.

- Follow the source order the user names. When the user asks for Bilibili tier list videos or another named community source, search that source for the ranking itself rather than substituting single character reviews, and only use single character reviews afterwards to fill gaps the ranking leaves.

- Say plainly when a ranking cannot be read, for example when it shows avatars without names, names only the newest characters, or sits behind a page you cannot open. Do not assign tiers you could not read, and look for a named or text version or a second ranking instead of filling the gap from impression.

- Keep the earlier impression out of the answer when the sources do not settle a character. State that the tier is unverified and what would settle it, rather than repeating the first guess with a caveat attached.

## Verify role and mechanic before describing a character

- Confirm each candidate's class, branch, role and core mechanic from a game wiki, official skill text or the ranking's own commentary before describing what they do. Names and artwork mislead, and a support read as a damage dealer produces a wrong raise order and a wrong team.

- Verify branch and mechanic definitions the same way before explaining them, and check the owned list for that branch against the roster data. A confidently wrong definition usually arrives together with a wrong owned list.

- Check synergy before recommending a team swap for a newly pulled character. A character whose damage or buffs build on a status effect, a specific teammate or long fights may not perform in the user's current main team or in short stages, however strong they are in the right team.

- Check a current version guide for that character before the first team you propose, covering the complete team, the transition team from characters the user owns, weapon type and talent priority. Matching elements is not a mechanism, and a plausible reaction story invented around owned characters can send resources into teammates the guide says to skip.

- Answer a request to put two named characters in one team from the same guide check. When the pair does not actually work together, say so plainly, give the best team that contains both only as a compromise, and name the stronger split. Do not invent a shared mechanic to make the requested pair look optimal.

- Name who not to invest in yet, with the reason, whenever the complete team needs unowned teammates. The transition team and the stop list are what protect a new account's resources, and they belong in the first answer rather than in a correction after the user has followed the first team.

- Check the banner end date and what happens after it, such as a rerun or a shop exchange, before urging the user to chase duplicates. A long banner or a later exchange route removes the urgency, and waiting for tested reviews is often the right call.

## Turn the ranking into an order for this account

- Rank candidates by their verified tier together with the gap they fill in the already built roster. A top tier character in a role the user has already built may come after a slightly lower tier character who covers a missing role.

- Weigh duplicate or potential count, promotion and skill costs, and how much investment the character already has. Half built is not by itself a reason to finish a character the ranking places low.

- Present the result in three groups covering who to raise now, who to raise when resources allow and who to stop on. Give the order inside each group and the one line reason tied to tier, role gap or cost.

- Name the ranking source with its date or version, and mark every character whose tier or mechanic you could not verify. The user should be able to see which parts are sourced and which are not.

- Correct earlier advice explicitly when the ranking overturns it, naming the character and the change, before giving the new order. A silent reorder leaves the user unsure which instruction to follow, and they may already have spent resources on the first one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Bilibili](https://www.bilibili.com/) for Chinese community tier list videos and tested character reviews when the user asks for that source. Carry the game name, the words for tier list in the user's language, the current version and the candidate names into `browser.browse`.

## Alternatives for better results

- Offer a dated recheck when a new character has no tested reviews yet and the banner stays open long enough to wait. Set the check before the banner closes so the duplicate decision is made on evidence rather than on the last day.

- Compare two rankings from different makers when one ranking is unreadable or covers only one mode. Agreement between them supports an order, and disagreement is worth reporting rather than averaging away.
