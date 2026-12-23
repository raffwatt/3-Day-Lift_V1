# 3-Day Lift — Feature Dataset

A complete tracker of every feature request for **`index.html`**. Every update to `index.html` must be cross-checked against all **Active** items below.

## Active / Approved Features (24)

| ID | Feature | Implementation Details | Status |
| :--- | :--- | :--- | :--- |
| F01 | **Finalized Day 1, 2, 3 layouts** | `WORKOUT_DATA` defines Sessions A, B, and C with exact blocks, exercises, targets, RIR, and rest durations | Active |
| F02 | **Weekly Fractional Set Audit tab** | `AUDIT_DATA` rendered in the **Audit** tab (Primary = 1.0, Secondary = 0.5, 2-Set Myo Block = 1.5 effective sets) | Active |
| F03 | **Mirrored top-left rest timer pill** | `#header-rest-pill` stays visible in the sticky header when the iOS keyboard covers the bottom rest bar | Active |
| F04 | **`audioSession.type = 'ambient'` + reliable, louder chime** | Session type is `'ambient'` on boot so chimes never pause background music. Each chime briefly switches to `'transient'` (plays over other audio and may duck it) and returns to `'ambient'` ~0.35s after it ends; `DUCK_OTHER_AUDIO = false` turns that off. Chimes use one shared `AudioContext` (`getAudioCtx()`) unlocked on the first tap (`unlockAudio()`); `ensureAudioRunning()` resumes it before every chime and rebuilds it once if iOS leaves it stuck `suspended`/`interrupted`. Triangle-wave beep at `CHIME_VOLUME = 0.5` (was 0.08) preceded by a near-silent 0.18s lead-in so AirPods wake before the first beep. **Test beep** button at the top of the Audit tab | Active |
| F05 | **No-zoom `16px` (`text-base`) inputs** | All numeric/text inputs use `text-base` to prevent Safari auto-zoom on focus | Active |
| F06 | **Visual screen flash cue** | `#rest-flash-overlay` pulses sky blue when rest ends and emerald on final set completion (for silent mode) | Active |
| F07 | **iOS Home Screen (PWA) meta tags** | `apple-mobile-web-app-capable`, `black-translucent` status bar, app title, theme color, safe-area inset | Active |
| F08 | **Set buttons show rest durations; `Done` only on final set** | Regular sets show `${ex.rest}s`; only the final exercise's last set displays `Done` | Active |
| F09 | **Final `Done` flow (bell + Yes/No + Summary + PBs)** | Plays 3 chimes, triggers emerald flash, opens `#finish-modal`, logs session, and opens `#summary-modal` with Weight & Volume PBs | Active |
| F10 | **Auto scroll-to-top on tab switch** | `window.scrollTo({ top: 0, behavior: 'instant' })` runs inside `switchTab()` | Active |
| F11 | **Clean `stopRestTimer()`** | Clears interval and hides both bottom rest bar and header pill so the timer never freezes at `00:01` | Active |
| F12 | **Substitute exercise (`Sub` button)** | `#sub-modal` lets users override or reset any exercise name, persisted in `state.subs` | Active |
| F13 | **Form notes** | Per-exercise optional note input persisted in `state.notes` | Active |
| F14 | **`Last:` history & pre-fill on finish** | Finishing a workout saves to `state.history` / `state.prev`, clears `done` checkmarks, and keeps last `kg` & `reps` pre-filled | Active |
| F15 | **Clickable exercise history & PB modal** | Tapping any exercise name or `Last:` tag opens `#history-modal` showing PB weight/reps and last 3 sessions | Active |
| F16 | **JSON Backup & Restore (Audit tab)** | Download JSON, Import JSON, Copy JSON, and Restore Pasted merging `logs`, `prev`, `history`, `notes`, `subs`, `oneRm`, `setCounts`, and `subOptions` (suggestion lists are unioned, never overwritten) | Active |
| F17 | **Plain Text Export (Audit tab)** | Copy Plain Text and Download `.txt` report of all sets, notes, substitutes, and `Last:` history | Active |
| F18 | **Screen Wake Lock (`Wake` + auto re-request)** | Manual **Wake** toggle + auto-request on session start + re-request on `visibilitychange` when returning to app | Active |
| F19 | **HTML escaping (`escapeHtml`)** | Sanitizes substitute names, notes, inputs, and history strings injected into `innerHTML` | Active |
| F20 | **Myo-rep set labels (`Act` / `Myo`)** | Myo-rep exercises display `Act` and `Myo` instead of `Set 1` / `Set 2` | Active |
| F21 | **1RM starting-weight & reps guide (BW + 6 Compounds, KG-only equipment rounding)** | `state.oneRm` stores Bodyweight + 6 core compound 1RMs (Bench, Lat Pulldown, Cable Row, Squat, RDL, Shoulder Press) in Audit tab and estimates italic amber starting guides via ratios + Epley formula, subtracting bodyweight for Pull-Ups, Chin-Ups, and Push-Ups (Dips removed from the routine, see change log; Weighted Leg Raises and Band Lateral Raises carry no guide), and snapping weights to realistic kg-only equipment increments (DB: 1 kg ≤10 kg / 2 kg even >10 kg; BB & Cable/Machine: 2.5 kg; Leg Press: 5 kg; BW: 2.5 kg). Bodyweight movements show no guide until Bodyweight is entered, so a total load is never shown as added weight | Active |
| F22 | **`+ Set` / `−` buttons on every exercise** | Split button row under each exercise's sets: `+ Set` adds one extra set (max 10), `−` removes the last **extra** set only (greyed out at the routine count, routine sets can never be removed). Extra rows are tinted sky blue with a left accent. Removing an empty extra set is silent; removing one with kg/reps/✓ shows a 5-second `Set removed · Undo` toast that restores the exact data (ignored if the set count changed since). Saved per exercise in `state.setCounts` (device-only, persists across sessions, included in JSON backup/restore). `getSetCount(ex)` drives rendering, and the final `Done` button follows the last set. Swipe-to-remove and auto-reset of extras on finish were declined | Active |
| F23 | **Auto-start session timer on first data entry** | The count-up timer starts itself on the first kg/reps entry, set tick or form note (`autoStartSessionTimer()`), and also requests Wake Lock like the Start button. It never restarts a timer that was paused manually or already has elapsed time; after Reset the next entry starts it again. Manual Start/Pause/Reset still work | Active |
| F24 | **Substitute suggestions (previous subs)** | The Sub modal lists subs you've used before as one-tap chips: tapping one applies it instantly. Saved per exercise in `state.subOptions` (max 12, newest first); a second group shows subs used on other exercises. Typed names are tidied (extra spaces trimmed) and matched case-insensitively against everything saved, so "seated CABLE row" reuses the existing "Seated Cable Row" instead of creating a duplicate. Each inactive chip has a ✕ to delete a mistyped suggestion; the active one can't be removed. Resetting a sub keeps it in the list. An existing sub is added to the list the first time the modal opens. The keyboard only auto-opens when there are no suggestions. Chips are built with `textContent` (no `innerHTML`) | Active |

---

## Not Possible (iOS WebKit Limitations)

* **Background audio/timer alarm when app is closed or phone is locked** — iOS Safari suspends JS timers and audio when backgrounded.
* **True silent-mode-bypassing alarm sound** — Web Audio respects the iPhone hardware mute switch; mitigated with the visual screen flash (`F06`).
* **Direct file downloads inside sandboxed iframe viewers** — Mitigated via Copy JSON / Restore Pasted (`F16`) and hosting via GitHub Pages.

---

## Routine Change Log

* **2026-12-21 — Day 3 C2: Dips → Weighted Leg Raises (Captain's Chair).** New exercise id `d3_c2_lr` (kept separate from the old `d3_c2` so Dips PBs, `Last:` history and pre-filled kg/reps don't carry over to leg raises). Same 1×10–15 + 1 Myo (1.5), 15s rest, still the `isFinal` exercise. `AUDIT_DATA`: Chest 11.75 → 11.0, Triceps 9.0 → 7.5 (Good), Abs 3.0 → 4.5. Old `d3_c2` Dips data stays in saved state/backups but is no longer shown or exported.

* **2026-12-22 — Four routine tweaks.** (1) Day 1 A2: Pull-Ups → **Neutral Grip Pull-Ups** (same id `d1_a2`, so history, PBs and the BW-aware 1RM guide carry over). (2) Day 2 A3: Push-Ups → **Half-Rep Push-Ups (to failure)** (same id `d2_a3`; half-range reps will inflate rep and volume numbers versus earlier full push-ups, so early PBs may be easy to beat). (3) Day 2 B2 Bent-Over Rear Delt Fly: no longer a Myo-rep set, now straight **2 × 12–15**, 0–1 RIR, 30s rest (matches its superset partner), so it shows `Set 1`/`Set 2` instead of `Act`/`Myo`. (4) Day 3 B1: Dumbbell Lateral Raise → **Band Lateral Raise** (same id `d3_b1`, 3 × 12–15 unchanged, zone now 'Pec Deck + Bands', no 1RM kg guide since band tension isn't a plate/DB load; the kg box can hold a band label or estimate). `AUDIT_DATA`: Rear Delts 3.0 → 3.5 (primary 1.5 → 2.0), Side Delts 5.75 → 6.0 (secondary 0.75 → 1.0). Day 1 B2 Dumbbell Lateral Raise is unchanged.

* **2026-12-23 — Shorter Day 2 (42 min incl. warm-up, target 35).** (1) Day 2 A2 Calf Raise on Leg Press: **2 × 10–15** (was 3 × 8–12). (2) Day 2 A3: **Push-Ups (to failure), full range, 2 × AMRAP** (was Half-Rep Push-Ups, 3 sets). Same id `d2_a3`, so any half-rep logs/PBs still sit in its history; treat early push-up PBs with care. `AUDIT_DATA`: Chest 11.0 → 10.0 (Met), Triceps 7.5 → 7.0 (secondary 4.5 → 4.0), Calves 3.0 → 2.0 (Maint., now below 3 sets/week).

---

## Obsolete

* **Per-exercise 1RM setup form (all 21 lifts)** — Replaced by the streamlined **Bodyweight + 6 compounds** formula in `F21`.
* **15s–45s rest buttons labelled `Set 1` / `Set 2` on Myo-rep blocks** — Replaced by `Act` / `Myo` labels (`F20`).
