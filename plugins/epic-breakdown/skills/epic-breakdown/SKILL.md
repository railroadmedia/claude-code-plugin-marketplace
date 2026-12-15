---
name: epic-breakdown
description: Break a PRD section and its Figma designs into Jira epics with MA (mobile app) and FE (web) tickets in the Behemoth format, in any Jira project, after analyzing the MusoraApp and musora-platform-frontend codebases. Run with no arguments for a guided flow that asks for the Jira project, initiative or epics, whether to make MA, FE or both, the Figma link and the PRD. Use when asked to create tickets, stories or tasks for an epic, break down a PRD or feature, plan Jira work from Figma, or update existing tickets after the PRD or Figma changed. Backend tickets are out of scope.
---

# Epic breakdown (MA + FE)

Turns a PRD section and its Figma designs into Jira tickets in the team's format.

Files in this skill's folder:
- `config.yaml`: fallback Jira project, issue types, field IDs, platforms and conventions.
- `templates/epic.md` and `templates/client-ticket.md`: ticket bodies.
- `reference/example-ticket.md`: a filled example showing the expected level of detail.

## Hard rules
- Never create, edit, link or transition anything in Jira until the user answers yes to the review in Step 6.
- No BE tickets. Backend needs go in the review as dependencies.
- Write acceptance criteria per platform from that platform's own frames. Never copy MA criteria into FE or the reverse.
- Never invent file paths, Figma links, ticket keys or UI copy. Quote copy exactly as it appears in the PRD or Figma.
- Never create a ticket for a platform and PRD story that an existing ticket already covers (see Step 4). Never delete, close, reassign or move existing tickets.

## Step 0: Load config and find the repos
1. Read `config.yaml` from this skill's folder.
2. If the current project has `.claude/epic-breakdown.yaml`, read it and let its values override the plugin config key by key. This lets another team reuse the skill with its own Jira project and fields.
3. Locate the repo of each platform chosen in Q2 of the Guided intake; do this right after Q2 is answered, and never look for a platform that wasn't chosen. Match on the repo name in `platforms.<P>.repo` using `git remote get-url origin`, or the folder name if there is no remote. Do not assume fixed paths. Look in this order:
   - the working directory and any additional directories (`--add-dir`)
   - the sibling folders of the working directory (the repos are often cloned side by side)
4. If a chosen platform's repo is still not found, ask once for its local path. If they don't have it, offer to write that platform's Technical notes as "To be filled by assignee".
5. If a repo is found, check it is on its main branch and up to date with `git status` and `git log -1`. If it is behind its remote or on another branch, say so in the review; don't pull or switch branches.
6. Check that the Figma and Atlassian MCP tools respond. If a call fails with an auth error, ask the user to run `/mcp` and sign in, then continue.

## Guided intake
The person running this may not know what to type, so never expect a written prompt. When the skill starts with no arguments, walk them through four questions, one at a time, in plain words. If they passed arguments, use what they gave and ask only for what is missing. Use the AskUserQuestion tool whenever there are choices to pick from; ask in plain text only for free-form input such as a link.

**Q1. Where should the tickets go in Jira?**
Ask: "Which Jira project, initiative or epic(s) is this for? You can paste a link, a key (like BEHLTP-667) or just type the name."
- Accept a project name or key, an initiative name, key or link, or one or more epic names, keys or links.
- Resolve names yourself: projects with `getVisibleJiraProjects`; initiatives and epics with JQL such as `summary ~ "<name>" AND issuetype in (Initiative, Epic) ORDER BY updated DESC`. If more than one matches, let them pick.
- If they gave an initiative, list its child epics, leaving out any whose title starts with "BE" (backend epics). Ask which are in scope (default: all). AskUserQuestion allows at most 4 options, so with more than 4 epics show a numbered list instead and accept "all" or the numbers, for example "1, 3".
- If they gave only a project, ask whether the tickets go under an existing epic (let them pick one) or under new epics drafted from the PRD.
- Then resolve the target project (next section) without asking again.

**Q2. Which platforms?**
Use AskUserQuestion: "Which tickets should I make?" with the options "Both MA and FE", "MA only (mobile app)" and "FE only (web)".
- Skip the question if they already said, for example `/epic-breakdown FE only` or "only app tickets".
- The answer is the run's **chosen platforms**. Everything after this works only on them: repo lookup (Step 0), Figma frames (Step 2), code analysis (Step 3), duplicate check (Step 4), tickets (Step 5) and creation (Step 7).

**Q3. Figma.** Ask: "Paste the Figma link for these designs."

**Q4. PRD.** Ask: "Paste the PRD's Google Doc link, or tell me if you've downloaded it."
- For a Google Doc link with no Drive connector signed in, ask them to run `/mcp` and sign in to Google Drive, or to download the tab as Markdown.
- If they say it's downloaded, list the `.md` files in `~/Downloads` changed in the last 14 days and let them pick one. Accept a pasted path or pasted text too.

**After the four answers:**
- Match each in-scope Jira epic to its PRD H1 section by title. Ask only when a match isn't obvious.
- Of the chosen platforms, drop one only when its repo isn't found (Step 0) or the PRD says its designs are pending (Step 2), and say so in the review.
- When only one platform is chosen, list anything its tickets need from the other platform's work under dependencies in the review (not ticketed), the same way as BE needs.
- From here on, don't ask further questions until the review, except for sign-in problems or a choice only the user can make.

## Resolve the Jira project
Tickets can go into any project on `jira.site` (for example BEHLTP, BEHSTP, Bug Reports, Tech-Activation). `jira.project` in config is only the fallback.
1. Pick the target project, in this order:
   - the project the user names for this run
   - the project of the existing epic the tickets go under (read the epic and use its `project.key`; don't guess from the key prefix alone)
   - the project of the parent epic or initiative
   - otherwise ask, offering `jira.project` as the default
2. Read the target project's issue types and the create-screen fields for each type you will create (`getJiraProjectIssueTypesMetadata`, `getJiraIssueTypeMetaWithFields` with all fields). Then:
   - Match issue types by name (`jira.issue_types`), not by id; ids differ between projects. If the project has no Story or Task type (for example a bug-only project), ask which type to use.
   - For each field in `jira.fields`, check the field id is on that create screen. If it isn't, leave the field out and list it in the review.
   - Match select options (Dev Work, priority) by their value text and take the option id from that project's metadata. Option ids can differ between projects.
   - Note fields with a default value (for example Story Points defaulting to 1) and say so in the review.
3. Use the resolved project for every search and create in Steps 4 and 7. Never mix projects in one run unless the user asks.

## Step 1: Read the PRD
- For a Google Doc link, use a Google Drive / Docs connector if one is available. If none is, ask the user for File → Download → Markdown of that tab, or pasted text.
- PRD epics are H1 sections. User stories are H2 headings with IDs matching `prd.story_id_pattern`. Each acceptance criterion is a bold label followed by a paragraph or bullets.
- For each story, record:
  - ID, title and every AC label with its text
  - Figma links written as "per [Frame](url)"
  - exact quoted copy (titles, button labels, tooltips, toasts)
  - platform cues ("on app", "on web", "app parity is expected")
  - NOTE, //TODO and "Confirm with ..." lines
  - product decisions ("Product: ...", "Decision was made ...")
- Classify each story as one of:
  - **client**: becomes tickets for the chosen platforms
  - **BE-only**: Sanity, schema, migration, appendices, data storage; listed as a BE dependency
  - **content dependency**: artwork, copy or authoring by Education, Design or Publishing; listed, not ticketed
- Note document-level status lines such as "App designs only. Web to follow." They decide which platforms can be ticketed.

## Step 2: Read Figma
- Call `get_metadata` on the given node to list its sections and frames.
- For every frame of a chosen platform that a client story links to, call `get_screenshot` and `get_design_context`. Call `get_code_connect_map` where components are mapped.
- Work out each frame's platform from its name or page ("App", "Web", "(App)", "(Web)") or its width.
- For each client story, build a per-platform list of: frames (name plus node-id link), states shown, copy shown and components used.
- Record mismatches:
  - copy in the PRD differs from copy in Figma
  - a state in the PRD has no frame
  - a frame contradicts an AC
  - a frame has no matching story
- If a platform has no frames for a story, do not write that platform's AC from the other platform's frames. Flag it as "Web designs pending" or "App designs pending".

## Step 3: Analyze the codebases
Analyze only the chosen platforms, and skip one of them only if Step 0 could not find its repo.

Delegate each platform to its own subagent so, with both chosen, the two analyses run in parallel and file contents stay out of the main context. Give each one the client stories, that platform's frames and its repo path, and ask it to return, per story:
- the screens or routes, components, state or stores, API client calls (MCS), feature flags, analytics events and tests in the affected area, found by searching PRD terms and current UI copy
- each AC classified as **EXISTS** (reuse), **MODIFY** (with file paths) or **NEW**
- reusable pieces (drawers, toasts, menus, progress components) and risky shared components with many consumers
- anything the client needs from BE that doesn't exist yet (endpoint, field, flag)

Every cited path must be a file the subagent opened. Read the repo's own `CLAUDE.md` first for architecture and conventions.

## Step 4: Check Jira for existing tickets
There is no separate update mode: every run checks Jira first, so rerunning after the PRD or Figma changed updates what exists and creates only what is missing. Jira is the source of truth, not an earlier draft file (a teammate may have run it, or edited tickets since).

**Collect existing tickets.**
- Children of each in-scope epic: `parent = <EPIC> ORDER BY key`.
- Tickets that carry a story ID anywhere: `project = <target project> AND text ~ "<US-ID>"` for each client story. If the parent epic is in a different project, search that project too.
- Keep only tickets of the chosen platforms, by title prefix (`platforms.<P>.title_prefix`) or Dev Work. On a rerun for the other platform, a ticket of one platform never covers the other.
- For each, read its summary, description, status, `updated` time and issue links.
- For each BE dependency, look for an existing BE ticket to link.

**Match after drafting.** Draft Step 5 as if from scratch, then match every drafted ticket to the existing ones of the same platform:
1. Same platform and at least one shared PRD story ID (the ticket's **PRD:** line, or the ID in its text) → a match.
2. If a drafted ticket matches several existing ones, or several drafted tickets match one existing ticket, prefer the pair that also shares Figma frame node-ids or the same surface in the title. If it is still unclear, don't create anything for it: list it under "Needs your decision" in the review.
3. A drafted ticket with no match is **new**.
4. An existing ticket that nothing drafted matches (its stories or frames were removed, or the scope moved) is **no longer in the source**. Never close or delete it; list it in the review.

**Compare each match** section by section: Design links, Acceptance Criteria, PRD IDs, Depends on, Open questions and the title. Ignore wording-only differences. A matched ticket is:
- **unchanged** when nothing meaningful differs: leave it alone.
- **changed** otherwise. Note exactly what is added, changed or removed (copy changes quoted old → new, new or removed states, new or removed frames, new dependencies).

**How a change is applied depends on the existing ticket's status:**
- Status in `jira.editable_statuses` (work not started) → **edit** the ticket in place.
- Any other status (in progress, in review, done) → don't rewrite it under the developer. Draft a **follow-up** Task, `<title_prefix>Update <surface>: <what changed>`, holding only the changed acceptance criteria, linked to the original with `jira.related_link`. The original gets a comment pointing to the follow-up.
## Step 5: Draft
**Epics.** One Jira epic per PRD epic in scope, unless the user gave existing epics. Use `templates/epic.md`.

**Tickets.**
- Group by what one developer would build in one pull request, not by PRD story. Aim for the fewest tickets that still respect the split rules below. Several PRD stories usually become one ticket.
- Put these in the same ticket, per platform:
  - every state and variant of one screen, card or drawer (for example the skill, song and empty states of one card)
  - the interactions on that surface (tap targets, button labels, navigation)
  - the plumbing it needs to ship: feature flag, data wiring, copy keys, testIDs, analytics
  - a new shared component, built inside the ticket of its first consumer. Later consumers in other tickets or epics depend on that ticket. Give a shared component its own ticket only when it is large enough to be worth reviewing alone, or when two tickets in this run would otherwise both need it first.
- Split a group only when one of these is true, and name the reason in the ticket's scope line:
  - it would take more than `conventions.max_ticket_days`
  - it touches a different screen or surface
  - part of it is blocked by a different dependency (another epic's ticket, or a BE item that lands separately), so it can't merge with the rest
- Before presenting the review, check every pair of tickets on the same surface. Merge them unless a split reason above applies.
- Titles: `<title_prefix><what the user can do>`, verb first. Keep MA and FE titles the same unless the surface differs (for example "player More menu" on MA and "Notes panel overflow" on FE).
- Story for work defined in the PRD, Task for additions or follow-ups that aren't in the PRD.
- The body follows `templates/client-ticket.md`.
- **Keep acceptance criteria few.** A ticket has at most `conventions.max_acceptance_criteria` checkboxes; aim for 5–8. Each checkbox is something QA can verify on its own, so:
  - Combine the related behaviours of one element into one checkbox. One checkbox for a component's states (for example "Pills: completed = filled, current = brand outline, not started = white outline, partly watched = filled from the left"), not one per state.
  - Combine the copy of one state into one checkbox (subheader, title and button label together), quoting each exactly.
  - Put an edge case (hidden, disabled, empty, null, dismiss, abandon) in the checkbox of the behaviour it belongs to, as a short clause, not a checkbox of its own. Include only the ones the PRD defines.
  - State that counts and orders come from the data in the checkbox that shows them (for example "one row per skill, in authored order, count from the data").
  - Leave out what is not user-visible behaviour: feature flags, copy keys, testIDs, analytics, file paths, reuse of components. They go in Technical notes.
  - Leave out anything the design link already shows (sizes, spacing, colours) unless the PRD makes it a rule.
  - No sub-headings in the AC list. If a ticket still needs more than `conventions.max_acceptance_criteria`, split it or move detail to Technical notes.
- Each AC checkbox quotes copy exactly and treats counts and orders as data, never hardcoded.
- Unresolved //TODO and "Confirm with" items go under Open questions, not AC.
- Resolved product decisions become AC.
- "BE NOTE" or "BE Callout" items go under "Needs from BE".
- Order tickets by dependency.

**Edits to existing tickets.** For an edit, rewrite only the sections that changed (Design, Acceptance Criteria, PRD, Depends on, Open questions). Keep everything else exactly as it is in Jira, including text people added and sections the template doesn't have. Keep an AC checkbox that didn't change exactly as it is, ticked state included. The acceptance-criteria limit still applies to the result.

**Write the draft to a file.** Save the whole breakdown to `epic-breakdown-drafts/<parent-epic-key>-<short-slug>.md` in the working directory (if that file exists from an earlier run, add `-update-<YYYY-MM-DD>` to the name), in the structure of Step 6. Each ticket gets a stable local id (`T1`, `T2`, ...) used in "Depends on" until real keys exist. Tell the user the path: they can edit the file directly or share it for review. Remind them once that the folder should not be committed.

## Step 6: Review gate
Present, in this order:
1. Target project and how it was chosen, the chosen platforms, plus any configured field that will be left out or that has a project default. Say that every ticket will end in `jira.initial_status`.
2. Epic(s): title, parent and description.
3. **New tickets:** a table: # | Type | Title | PRD IDs | Depends on | Areas touched
4. The full description of every new ticket. If there are more than 12, show the first epic in full and point to the draft file for the rest.
5. **Changes to existing tickets:** a table: Key | Status | What changes | How (edit, or follow-up task because work has started). Under it, for each one, the changed sections as before → after. Then a one-line list of unchanged tickets, and the tickets no longer in the source (left as they are; the user decides what to do with them).
6. **Needs your decision:** ambiguous matches from Step 4, each with the options (update <KEY>, or create new). Leave this out when there are none.
7. BE dependencies (not ticketed), with existing BE keys where found.
8. Content and design dependencies.
9. Open questions and PRD vs Figma mismatches.
10. Stories skipped, with the reason for each (BE-only, already exists, designs pending, platform not chosen).

If the run found nothing new and nothing changed, say that Jira already matches the PRD and Figma, and stop.

End with one AskUserQuestion call, so no one has to know what to type: "Create these tickets in Jira?" (or "Create and update these tickets in Jira?" when there are changes to existing ones) with the options "Yes, create them", "I want to change something" and "I edited the draft file, re-read it".

On a change request, update the draft file and present the review again. Before creating, re-read the draft file in case the user edited it by hand. Proceed only on "Yes, create them" or an explicit yes. After that, do everything in Step 7 without asking anything else.

## Step 7: Create and update
Work from the approved draft file, not from memory. In this order:
- Use `jira.site` from config and the project resolved in "Resolve the Jira project", as recorded in the approved draft.
- **Create** epics first. Then new tickets and follow-up tasks in dependency order, with `parent` set to the epic, and only the fields and option ids confirmed for that project. Set Dev Work per platform. Set story points only as config says. Don't set App Target Release or any other release field.
- **Edit** existing tickets. Right before editing one, read it again. If its `updated` time is later than when the review read it, someone changed it meanwhile: don't edit it, and list it in the final report. Otherwise edit only the approved sections, then add a comment: "Updated from PRD/Figma on <date> by epic-breakdown: <the changes, in short>".
- **Link.** After all keys exist, add the dependency links of type `jira.dependency_link` that don't exist yet, and link each follow-up task to its original with `jira.related_link`, commenting on the original with the follow-up's key. If the Atlassian tools don't expose issue links directly, look for a discovery or generic REST tool before giving up, and list the links to add by hand if none works.
- **Fix statuses.** Project automations can move a ticket when a link is added (for example to "Blocked" for an "is blocked by" link). After linking, read the status of every ticket this run created or linked:
  - every newly created ticket and epic ends in `jira.initial_status` (Backlog)
  - an existing ticket ends in the status it had before the run
  Transition any that differ, by target status name. If no such transition exists, leave it and list it in the final report.
- On an error, retry once with corrected input. If it fails again, stop and report what was created or changed.
- Don't assign or add tickets to a sprint unless asked. Make no transitions other than the ones above.
- Write the real keys back into the draft file next to each local id.
- Finish with a table of every created or edited key: what was done (created, edited, follow-up), its status and its links. List skipped edits separately.
