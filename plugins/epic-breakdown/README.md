# epic-breakdown

`/epic-breakdown` turns one PRD section and its Figma designs into Jira tickets for the mobile app (MA), web (FE) or both, in the Behemoth format, in any Jira project. It reads the MusoraApp and musora-platform-frontend code first, so each ticket names real files to reuse or change. It does not write backend tickets; backend needs are listed as dependencies.

Nothing goes into Jira until you approve a draft. A first run takes about 15–20 minutes, most of it waiting on the code analysis.

**Before you start, have:**

- Claude Code installed (desktop app or `claude` in a terminal)
- Access to musora.atlassian.net, the Figma file, and the PRD Google Doc
- Local clones of **MusoraApp** and **musora-platform-frontend**, ideally side by side in one folder and on `main`
- The Jira epic (or initiative or project) the tickets belong under, for example `BEHLTP-674`

## Install (one time)

Run these in any terminal. The folder doesn't matter, because plugins install for your user account.

**While the plugin is still on its feature branch** (not yet merged to `main`), add the marketplace pinned to that branch. The `#feat/epic-breakdown-plugin` part is required:

```bash
claude plugin marketplace add 'https://github.com/railroadmedia/claude-code-plugin-marketplace.git#feat/epic-breakdown-plugin'
claude plugin install epic-breakdown@musora-engineering
```

**Once it is merged to `main`**, use the short form instead:

```bash
claude plugin marketplace add railroadmedia/claude-code-plugin-marketplace
claude plugin install epic-breakdown@musora-engineering
```

Check it worked: `claude plugin list` should show `epic-breakdown@musora-engineering` with status **enabled**.

If you already added the marketplace without the branch, the install fails with `Plugin "epic-breakdown" not found in marketplace "musora-engineering"`. Remove it and add it again with the branch:

```bash
claude plugin marketplace remove musora-engineering
```

Then rerun the two branch commands above. Don't rerun the short `marketplace add` afterwards: it points the marketplace back at `main` and drops the plugin.

No tokens or environment variables are needed. The plugin adds two remote MCP servers (Figma and Atlassian) that sign in through the browser.

### Updating to a new version

When the plugin changes, refresh the marketplace and update the plugin, then start a new session:

```bash
claude plugin marketplace update musora-engineering
claude plugin update epic-breakdown@musora-engineering
```

`claude plugin list` shows the installed version. See [What changed](#what-changed) for what each version added.

## Before each run: folder and sign-ins

**Start a new Claude Code session after installing.** Plugins load when a session starts, so a session that was already open won't have `/epic-breakdown`.

**Open the session in the folder that holds both repos.** The plugin looks for MusoraApp and musora-platform-frontend in the session's folder, then in the folders beside it. If both are cloned into one parent folder (for example `~/code/`), start the session there:

```bash
cd ~/code
claude
```

If it can't find a repo, it asks for the path once. You can also add one with `claude --add-dir <path>`.

Put both repos on `main` and pull first. The plugin doesn't switch branches or pull; it flags a repo that is behind or on another branch, and the analysis reflects whatever is checked out.

**Sign in to the connections it uses.** Run `/mcp` in the session and authorize any that show as needing sign-in:

| Connection | Needed for | If it isn't signed in |
| --- | --- | --- |
| Atlassian (Jira) | Reading the epic, checking for duplicates, creating tickets | Required. Your org's claude.ai Atlassian connector also works. |
| Figma | Reading the design frames | Required |
| Google Drive or Google Docs | Reading the PRD from its link | Optional. Instead, download the PRD tab as Markdown (File → Download → Markdown) and pick it from Downloads. |

In the Claude desktop app, connectors you've already connected on claude.ai (Atlassian, Figma, Google Drive) are usually available too, so you may not need to sign in again.

## Run it

Type the command on its own. You don't need to write a prompt; it asks four questions, one at a time:

```text
/epic-breakdown
```

If that name isn't found, use the full name `/epic-breakdown:epic-breakdown`.

1. **Where should the tickets go in Jira?** Paste an epic link or key (`BEHLTP-674`), an initiative, or a project name. With an initiative, it lists the child epics (skipping ones whose title starts with "BE") and asks which are in scope. With an existing epic, the tickets go in that epic's project.
2. **Which platforms?** Pick **Both MA and FE**, **MA only** or **FE only**. With one platform, it skips the other repo and its frames entirely, so the run is faster and you only need that one repo cloned. Anything the tickets need from the other platform is listed as a dependency.
3. **Figma link.** Paste the design file link. A link to the specific section or frame (one with `?node-id=` in it) is faster than the whole file, but either works.
4. **PRD.** Paste the Google Doc link, ideally to the right tab. Or say you've downloaded it, and it lists recent `.md` files in Downloads to pick from.

If you already know the answers, you can pass them with the command and it only asks for what's missing, for example `/epic-breakdown BEHLTP-674 FE only` followed by the Figma and PRD links.

After the fourth answer it works without further questions. It:

1. Reads the PRD stories and the Figma frames for each platform, and notes where they disagree.
2. Analyzes the chosen repos (in parallel when both): what exists, what changes, what's new, what's needed from BE.
3. Checks Jira for tickets that already cover each story ID, so it never duplicates (a rerun only proposes the difference).
4. Groups the work into the fewest tickets a developer could each ship in one pull request, and writes the draft.

## Review, approve, create

The draft is saved as `epic-breakdown-drafts/<epic key>-<short name>.md` in the session's folder, and summarized in chat. The review shows, in order:

1. The target Jira project and which fields will be set or left out
2. The epic(s)
3. A table of tickets: type, title, PRD story IDs, what each depends on, areas of code touched
4. Each ticket's full description: design links, acceptance criteria, technical notes with file paths, dependencies, open questions
5. Backend dependencies, with existing BE ticket keys where found
6. Content and design dependencies
7. Open questions and PRD vs Figma mismatches
8. Stories it skipped, and why

It then asks **Create these tickets in Jira?** with three choices:

- **Yes, create them** creates everything without further questions.
- **I want to change something**: say what to change; it updates the draft and shows the review again.
- **I edited the draft file, re-read it**: edit the `.md` file yourself first (or after a teammate reviews it), then pick this.

**What it creates:** Stories under your epic, titled `MA - …` and `FE - …`, with Team, Dev Work (Mobile App or Front End (Web)) and Priority Low set, and "is blocked by" links between tickets and to existing BE tickets. Every new ticket is left in Backlog status. It doesn't assign tickets, add them to a sprint or set a release. The real keys are written back into the draft file at the end.

**Acceptance criteria are kept short:** 5–8 checkboxes per ticket, never more than 10. Related behaviours of one element share a checkbox (for example all pill states in one line), edge cases go in as a short clause, and feature flags, copy keys and test ids go in Technical notes instead.

Add `epic-breakdown-drafts/` to `.gitignore` (or your global gitignore) so drafts aren't committed by accident.

## When the PRD or Figma changes

Run `/epic-breakdown` again with the same epic, Figma link and PRD. There's no separate update command: every run checks Jira first, so it never duplicates a ticket.

It matches each ticket it would draft to an existing one by platform (`MA - ` / `FE - `) and PRD story ID, then sorts them:

| What it finds | What it proposes |
| --- | --- |
| A story or state with no ticket yet | A **new** ticket |
| An existing ticket whose designs, copy, states or dependencies changed, and work hasn't started (Backlog, To Do, Blocked) | An **edit** to that ticket: only the changed sections are rewritten; anything people added is kept, and a comment lists what changed |
| A changed ticket that's already In Progress, In Review or Done | A **follow-up** Task with only the new acceptance criteria, linked to the original, so the developer's ticket isn't rewritten under them |
| A ticket that still matches | Nothing; it's listed as unchanged |
| A ticket whose story was removed from the PRD or Figma | Nothing; it's listed for you to decide. The plugin never closes or deletes tickets |
| A ticket it can't match with certainty | Nothing until you choose, in the review, whether to update it or create a new one |

The review shows every edit as before → after, and nothing changes in Jira until you approve. If someone edits a ticket between the review and your approval, the plugin skips that edit and tells you. Existing tickets keep their status; new ones go to Backlog. If nothing changed, it says Jira already matches and stops.

Tickets created by hand are matched too, as long as they have the `MA - ` / `FE - ` title prefix (or Dev Work set) and mention the PRD story ID.

### Example: rerun after a Figma copy change

BEHLTP-674 (My Path Progress Row Card) was broken down into six tickets, BEHLTP-686 to 691. A day later, Design changed the card copy in Figma. Rerunning `/epic-breakdown` with the same epic, Figma link and PRD gave:

- **Matching:** each of the six tickets matched one drafted ticket by platform and PRD story ID. No other ticket mentioned those story IDs. Result: no new tickets and no duplicates.
- **PRD:** no change against the tickets.
- **Figma:** the same frames, but new copy on all three card types.
- **Proposed:** an edit to each ticket. All six were in Blocked, which counts as not started, so no follow-up tasks:

| Ticket | What changed in Figma | Proposed edit |
| --- | --- | --- |
| MA / FE skills card (686, 687) | Subheader "Here Are The Skills You're Building" → "Skills You're Working On"; status labels "Then" / "After That" → "What's Ahead"; the partly filled pill now has a frame | Acceptance criteria updated with the new copy; the "no frame for partial fill" open question removed |
| MA / FE song card (688, 689) | Subheader → "Your Current Song" | Acceptance criteria updated |
| MA / FE pick-song card (690, 691) | Subheader removed; title → "Pick a Song to Learn"; count → "3 options. All bangers."; button "PICK SONG" → "CHOOSE SONG" | Acceptance criteria updated; the button question closed, since it now matches the PRD |

Each edit also:

- adds open questions where the PRD still has the old copy, so Product can confirm Figma is right and update the PRD
- keeps Depends on, Out of scope and Technical notes as they were
- leaves the ticket's status unchanged

Nothing changed in Jira until someone answered yes at the review.

## Troubleshooting and things to expect

| What you see | Why | What to do |
| --- | --- | --- |
| `Plugin "epic-breakdown" not found in marketplace` | The marketplace points at `main`, which doesn't have the plugin yet | Remove the marketplace and add it with `#feat/epic-breakdown-plugin` (see Install) |
| `/epic-breakdown` isn't recognized | The session started before the install, or the short name clashes | Start a new session, or use `/epic-breakdown:epic-breakdown` |
| It asks for a repo's path | The repo isn't in the session folder or a folder beside it | Give the path, or restart the session in the folder that holds both repos |
| Technical notes say "To be filled by assignee" | A repo wasn't found and you chose to skip it | Rerun from the folder that holds both repos, or with `claude --add-dir <path>` |
| A sign-in or auth error | A connection isn't authorized | Run `/mcp`, sign in, and tell it to continue |
| Story Points shows 1 on new BEHLTP tickets | BEHLTP sets 1 by default; the plugin doesn't set points | Change it in Jira if your team estimates |
| Copy differs between PRD and Figma | The two sources disagree | Listed under Open questions in the review and on each ticket; settle it with Product before build |
| Tickets don't match the team format | The template needs changing | Edit `skills/epic-breakdown/templates/client-ticket.md` and bump the plugin version |

If the PRD says one platform's designs are still pending, the plugin may leave that platform out. Check Figma: if the frames exist, ask it to include that platform before you approve.

## Command cheat sheet

| When | Command | Where |
| --- | --- | --- |
| Install (branch, until merged) | `claude plugin marketplace add 'https://github.com/railroadmedia/claude-code-plugin-marketplace.git#feat/epic-breakdown-plugin'` | Terminal, any folder |
| Install (after merge to main) | `claude plugin marketplace add railroadmedia/claude-code-plugin-marketplace` | Terminal, any folder |
| Install the plugin | `claude plugin install epic-breakdown@musora-engineering` | Terminal, any folder |
| Update to the latest version | `claude plugin marketplace update musora-engineering` then `claude plugin update epic-breakdown@musora-engineering` | Terminal, any folder |
| Check it's installed, and which version | `claude plugin list` | Terminal |
| Reset a wrong marketplace | `claude plugin marketplace remove musora-engineering` | Terminal |
| Sign in to Jira, Figma, Drive | `/mcp` | Claude Code session |
| Run a breakdown | `/epic-breakdown` (or `/epic-breakdown:epic-breakdown`) | Claude Code session in the folder with both repos |
| Update tickets after the PRD or Figma changed | `/epic-breakdown` again with the same epic, Figma and PRD | Claude Code session in the folder with both repos |
| Run for one platform only | `/epic-breakdown FE only` or `/epic-breakdown MA only` | Claude Code session in the folder with that repo |

## Configuration

Team defaults live in `skills/epic-breakdown/config.yaml`: the fallback Jira project, issue types, field IDs, the status new tickets end in (`initial_status`), which statuses can be edited in place on a rerun (`editable_statuses`), the link type for follow-ups (`related_link`), the acceptance-criteria limit (`max_acceptance_criteria`), title prefixes and repo names.

Another team can reuse the skill without forking it: add `.claude/epic-breakdown.yaml` to their repo with the same structure. Its keys override the defaults.

When you change the skill, bump the version in both `.claude-plugin/plugin.json` and the repo's `.claude-plugin/marketplace.json`, and add a line to [What changed](#what-changed).

## What changed

| Version | Change |
| --- | --- |
| 1.4.0 | Reruns update existing tickets instead of duplicating them: edits tickets not yet started, adds linked follow-up tasks for ones in progress or done, and creates only what's missing. |
| 1.3.0 | Asks whether to make MA, FE or both; a single-platform run skips the other repo and its frames. |
| 1.2.0 | New tickets end in Backlog status, even if a project automation moves them when links are added. Acceptance criteria are limited to 5–8 per ticket (at most 10). |
| 1.1.0 | First version on the marketplace branch. |
