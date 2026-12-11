# Example: MA ticket in the target format
(Shape and level of detail only. Paths and links are placeholders; real ones come from Steps 2 and 3.)

Title: MA - Pick a song from the My Path card
Type: Story | Dev Work: Mobile App | Parent: <My Path Progress Row Card epic>

Show the song-choice state on the My Path progress row card when the current Song Step has no selected song.

**Design:**

* [My Path Progress Card - Skills (song-choice state)](<Figma link with node-id>)

**Acceptance Criteria:**

- [ ] When the current Step is a Song Step with no selected song, the card shows the song-choice state instead of the song state.
- [ ] The card shows the album artwork of every available song at that Step, fanned, with the header "Pick The Song You'll Learn Next", the title "Choose Your Song" and a count of available songs.
- [ ] The primary action reads "CHOOSE SONG" and opens the song selection drawer.
- [ ] No progress pills are shown in this state.
- [ ] When only one song is available, this state is never shown; the card shows that song as selected.
- [ ] After a song is selected, the user goes to the playback page.

**Technical notes:**

* Reuse: <progress row card component> (`<path>`)
* Modify: `<path>`: add the song-choice variant
* Needs from BE: album artwork field and available songs per Song Step (<key or "no ticket yet">)

**Depends on:** T3 (MA - Song selection drawer)

**PRD:** US-MP-ROW-04

**Out of scope:**

* The song selection drawer itself (T3)

**Open questions:**

* Album artwork backfill for existing Song Tutorials (content dependency)

---

# Example: combining acceptance criteria in a larger ticket
A Skill Step card covering three PRD stories first came out with 28 checkboxes: one per pill state, one per status label, separate lines for the flag, copy keys and testIDs. The same ticket in 7:

**Acceptance Criteria:**

- [ ] For a Skill Step, the subheader reads "Here Are The Skills You're Building" and the card shows one row per skill, in authored order (count from the data, layout correct with 1–2 skills): instructor avatar, status, skill name, progress pills.
- [ ] Each row's status comes from progress against the authored sequence, never row position: the next skill reads "Up Next" (not started) or "In Progress" (started), the ones after it "Then" and "After That"; one skill holding the next two lessons shows both joined with "&".
- [ ] Pills: one per lesson, first to last. Completed = filled, current = brand-coloured outline, not started = white outline; a partly watched current lesson fills from the left in proportion to progress.
- [ ] With two skills, the card shows "Next Lesson: <title>" with length and instructor below it.
- [ ] The primary action reads "START" with no progress in the Step and "CONTINUE" otherwise.
- [ ] Tapping anywhere on the card (rows, avatars, pills, body) opens the playback page for the next unfinished lesson in the Step; rows open nothing of their own. The pin and 3-dot menu keep their behaviour.
- [ ] With the feature flag off, today's card is unchanged.

The flag wiring, copy keys, testIDs and the reusable pill component moved to Technical notes.
