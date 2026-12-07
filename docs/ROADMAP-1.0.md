# Roadmap to Studium 1.0

_Started 2026-12-07, after the December 3 showcase. Ordered from quickest to longest, by rough estimate of working days (one person). Tick items off as they're done._

Where an item depends on another, it says so. The order is by size, not always the order to do them in.

## Total estimate

_Updated 2026-12-07: payments moved to 1.1 (owner's decision). Collab mode stays in 1.0: people at the showcase liked it._

The 1.0 items add up to **about 52 to 73 working days** (payments and the "To decide" ideas not counted):

| Section | Working days |
|---|---|
| Quick wins | 2 to 3 |
| A few days each | 10 to 15 |
| About a week each | 15 to 20 |
| Several weeks each (phone App Store, collab) | 25 to 35 |

With the schedule below (full-time over winter break and summer, about half-time during the spring semester), 1.0 comes out around **late June 2027**. These leave out surprises; adding 20% is safer.

## Schedule

Full-time over winter break and from mid-May, about 2 to 3 days a week while spring classes are on. Adjust the dates if the semester's are different.

**Phase 1: Wrap up and quick wins (Dec 7 to 23)**

| When | Work |
|---|---|
| Dec 7 to 11 (finals, light) | Close the click bug. Sound credits. First draft of the app description. |
| Dec 14 to 18 | Version number display. Desktop and web fixes. Planner follow-ups (Soon setting, ≡ menu on hover). |
| Dec 21 to 23 | Phone app fixes, including the Studium app icon. |
| Dec 24 to Jan 1 | Off. |

**Phase 2: The 1.0 look (Jan 4 to Feb 14)**

| When | Work |
|---|---|
| Jan 4 to 8 | 🎨 Themes. |
| Jan 11 to 15 | 🔊 Sounds. Start the list of sprites needed. |
| Jan 18 to Feb 14 (classes start) | 🖼️ Graphics and sprites: pet animation frames first, then decor, food and toy art, then icons. |

**Phase 3: Pets and collab (Feb 15 to Apr 18)**

| When | Work |
|---|---|
| Feb 15 to 28 | Pet personalities and hidden favorite foods. |
| Mar 1 to 7 | Collab mode design: invites, who can edit, and how the pet's mood works with two people. Write the spec before any code. |
| Mar 8 to Apr 18 (spring break full-time) | Build collab mode. Release it to testers as a 0.x version and get two people using one project. |

**Phase 4: Launch (Apr 19 to late June)**

| When | Work |
|---|---|
| Apr 19 to May 2 | 🎬 Trailer, using the showcase script with the 1.0 look, plus a short collab moment. 📝 Final pass on the description, with new screenshots. |
| May 3 to 16 (finals, lighter) | Phone app: Google sign-in, TestFlight and Android `.apk`, two-device sync checks. |
| May 17 to Jun 4 (summer, full-time) | Phone app: notifications, project detail, Sign in with Apple, Delete account. Submit to the App Store. |
| Jun 7 to late June | Apple review (often 1 to 2 weeks, longer if rejected), last fixes, then **release 1.0** with the trailer. |

Release a small version (0.14, 0.15, …) at the end of each phase so testers catch problems early. If sprites run long, move the trailer back rather than recording it twice.

## Quick wins (under a day each)

- [ ] **Close the click bug.** After the laptop sleeps and wakes, click and drag a pet. If it works, move "pets and sticky notes stop responding to clicks" to Fixed in `bugs.md` with `2c31743`. _(minutes)_
- [ ] **Sound credits.** Add the source link and licence for `meow`, `bark`, `ribbit` and `coo` in the README's "Pet sounds" section. _(under an hour)_
- [ ] **Show the version number.** Studium doesn't show its version anywhere today, so testers can't tell which build they have. Show it at the bottom of Settings (for example "Studium 0.13.0") and in the tray icon's tooltip, from `app.getVersion()` (the version in `desktop/package.json`). _(about an hour)_
- [ ] **Desktop and web fixes** from `ROADMAP.md` ("Desktop and web", "Food and the window", "Toys"). _(about 1 to 2 days in all)_
  - [ ] Ticking off a pending task says "You estimated 0 min" and shows the unlinked-task message.
  - [ ] Every task-form save records an empty due date in the task's history.
  - [ ] The due-date hint says "requirement's due date" even when Unlinked is chosen.
  - [ ] Pending section: heading level, and keyboard focus after Add details, Save or Delete.
  - [ ] "Save details" closes without a message if the save is refused.
  - [ ] Import order in `web/src/components/RequirementCard.tsx`.
  - [ ] The refund notice says "Clothes" even when only the Puzzle Cube was refunded.
  - [ ] Feeding a weaker meal during a stronger boost wastes the meal with no warning.
  - [ ] The snack-rule test checks a fixed 2.5 h instead of the shortest wait in the food catalog.
  - [ ] A browser habitat without the extension shows no ♥ for a favorite food.
  - [ ] Grabbing the pet before it reaches the ball moves the ball under the pet.
  - [ ] A ball that stops while its pet is in the air, asleep or dragged isn't fetched.
  - [ ] After a rebuild, a toy stays where it was (cosmetic).
- [ ] **Planner follow-ups** from tester feedback. _(about 1 day)_
  - [ ] A setting for how many days count as **Soon** (fixed at 3 now, `SOON_DAYS`).
  - [ ] The ≡ menu opens on hover.

## A few days each

- [ ] **📝 App and download description.** _(about 1 day)_ The text for the Releases page, the README's opening, and later the App Store listing: what Studium is, the main features, screenshots, platforms, and "free". Write a first draft now and do a final pass once the new graphics and themes are in, so the screenshots match.
- [ ] **🔊 Update and create sounds.** _(2 to 3 days)_
  - [ ] Replace the synthesized placeholders (`sneeze`, `sniffle`, `cough`, `sigh`) with copyright-free recordings, and add them to `RECORDED` in `desktop/scripts/makeSounds.js`.
  - [ ] A sound for each kind of pet that doesn't have one yet (the turtle).
  - [ ] New sounds: happy or celebrating, eating, playing with a toy, and maybe soft interface sounds (task ticked off, tokens earned).
  - [ ] List every source and licence in the README.
- [ ] **Phone app fixes** from `ROADMAP.md` ("Phone app"). _(2 to 3 days)_
  - [ ] Sign-in screen flashes on a cold start: keep the splash until the first sign-in check.
  - [ ] "Data changed on another device" and Today's "Added to…" notes never go away.
  - [ ] A ticked-off pending task not on today's plan disappears and can't be unticked.
  - [ ] Accessibility: checkbox check mark and target size, a pet card's screen-reader label, mood chip contrast.
  - [ ] Offline "Also add to today" can undo desktop changes: give today's plan its own record.
  - [ ] The 30-second reconnect timer can't be cleared.
  - [ ] `mobile/metro.config.js` folder check matches `web-foo` and is case-sensitive on Windows.
  - [ ] `phoneStudium.test.ts` repeats helpers from `phoneFixture.ts`.
  - [ ] Replace Expo's placeholder app icon with a Studium icon.
- [ ] **🎬 Gameplay trailer.** _(2 to 3 days)_ A short video (30 to 60 seconds) for the Releases page, the README and social media. Reuse the showcase's content and order: the 30-second pitch, then the planner path and the "Try it yourself" moments from the demo cheat sheet (`docs/demo/cheat-sheet.md` on `feature/demo-stand`): planning a class, the pet's mood changing, ticking off a task and earning tokens, the Shop, and pets roaming the desktop, fetching the Focus Ball and leaving sticky notes. What changes is the look and sound: record it with the 1.0 graphics and sprites, the new sounds, and the new themes, and add a short collab moment (two people ticking off tasks for one pet). **Do this after** those and collab mode are done.
- [ ] **🎨 Themes.** _(3 to 5 days)_ Studium has light and dark today (`web/src/App.tsx`). Add more color themes (for example a pastel one and a high-contrast one), with a picker in Settings and theme previews. Decide whether themes are free or Shop items.

## About a week each

- [ ] **Pet personalities and hidden favorite foods.** _(about 1 week)_ Each pet gets its own likes and dislikes. The favorite becomes a secret: remove the "Loves … food" line and the "♥ Favorite" marks, so people find it by trying foods (`FAVORITE_FLAVOR` in `web/src/planner/foods.ts`).
- [ ] **🖼️ Updated graphics and sprites.** _(1 to 2 weeks)_
  - [ ] New pet art for the five pets (`extension/assets/pets/*.png`), with animation frames: walking, sleeping, eating, playing, happy, upset and sick.
  - [ ] Final decor art to replace the placeholders (`web/public/decor/*.svg`).
  - [ ] Art for the new foods and toys (Focus Ball, Robo Mouse).
  - [ ] App icon, tray icon and installer art to match.
- [ ] **Phone app: Google sign-in and tester builds.** _(about 1 week)_ Google sign-in on the phone, then TestFlight and an Android `.apk` (needs an Expo account). Run the two-device sync checks in `HANDOFF.md`.

## Several weeks each

- [ ] **Phone app: notifications and the App Store.** _(2 to 3 weeks)_ Due-date and pet-care reminders; tapping a project to see its requirements and tasks; Sign in with Apple and an in-app Delete account (the App Store requires both with Google sign-in); then the App Store submission.
- [ ] **Collab mode.** _(3 to 4 weeks)_ Share a project and its pet with a classmate. Decide first: how invites work, who can edit, and how the pet's mood works with two people. Write the design before any code. In 1.0 because people at the showcase liked it.

## After 1.0 (version 1.1)

- [ ] **Payments and paid currency.** _(3 to 4 weeks)_ Real-money purchases tied to the account and restorable on any device, plus the **link bonus** for everyone who linked an account. Needs the Firebase Blaze plan for the server code that confirms payments.

## To decide: in 1.0 or later?

Older ideas from earlier designs. Some may already be partly done; check before starting.

- [ ] Optional deadlines and time estimates
- [ ] Mood based on consistency
- [ ] Pausing a project
- [ ] Progress photos
- [ ] Different pet behavior or Shop items per project type
- [ ] A watch app
