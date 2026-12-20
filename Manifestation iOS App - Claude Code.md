# Manifestation iOS App — Claude Code

Full record of the design and planning chat for the app (working name **Lumen**, chosen store name **Moonwrit**).
Exported 20 December 2026.

---

## 1. Where it started

Your original request (from the first chat):

> "Create me a manifestation app, just like how we are using xcode with the character app but completely fresh and new… something that is helpful to the user to trust the universe and manifest everything… if a goal is set and a way to manifest and put that into a reality. Like a brainwashing technique to help everything come to you. When something is written down and bringing it to a reality comes true, this is pure manifestation… I have an idea about the app, but not completely clear, this is why I am setting this out as a stepping stone."

### The existing codebase (repo `hulmeheights/Manifestation`, branch `main`)
SwiftUI, iOS 17+, iPhone + iPad, no backend, no accounts, no analytics. Open `Lumen.xcodeproj`.

```
Lumen/
  Core/       Models.swift · ManifestStore.swift (@Observable store + atomic JSON)
              Library.swift (ALL user copy) · Haptics.swift · Whispers.swift
              (local notifications) · Sample.swift (preview data, DEBUG)
  Design/     Theme.swift · Components.swift · CosmicBackground.swift
  Features/   Onboarding · Today · Intentions · Ritual · Evidence · Scripting ·
              Settings · RootView
  Previews.swift
```
Uses Xcode file-system synchronised groups — new Swift files just need to exist in the folder.

### What the app IS (keep)
1. **Write it down** — one line, present tense, as if it already happened ("I have", not "I will have").
2. **Say it until it's boring** — the 3-6-9 method: 3 reps morning, 6 midday, 9 night. You **type** the full line every rep. Words light up as typed correctly; haptic per rep; seal at the end.
3. **Write down what shows up** — the Evidence log. Signs, coincidences, nudges, small wins. The pile you read on days you don't believe.

Supporting mechanics: charge from reps (Seeded → Anchored 33 → Magnetised 99 → Inevitable 369), never taken away; alignment meter only goes up; Scripting = journalling from a future date in past tense; notifications carry the user's OWN line back.

### What you wanted
A complete visual rebuild. Keep Core/, the 3-6-9 typing mechanic, and the tone of Library.swift (dry, a bit British, no incense).

---

## 2. Design rounds (and your verdicts)

| Round | Artifact | What it was | Your verdict |
|---|---|---|---|
| 1 | [Three Faces of Lumen](https://claude.ai/artifact/2tj46kzFfVrLcF9m6a3htn) | iPad mockups: Ledger, Instrument, Daylight | Misread — it's an **iPhone app**, iPad is just your test device |
| 2 | [Lumen Direction Studies](https://claude.ai/artifact/9kE7uBYcUqccFzth6f2cXb) | 5 iPhone directions: Daybook, Instrument, Daylight, Overprint, The Stack | "Okay, not blown away" — later said these were the better ones |
| 3 | [Lumen Live Prototypes](https://claude.ai/artifact/2N7xG3aPcsxyugVBM2iM8Z) | Playable: Aurora, Vault, Trance, Bloom | "Disgusting", regressed massively |
| 4 | [Ten Ways to Build Lumen](https://claude.ai/artifact/6fQa4KTeJqGAYYhjBGQRCv) | Ephemeris, Neon, Marble, Duotone, Deck, Signal, Atelier, Mirror, Almanac, Stained | Liked **09 Almanac** (moon), **04 Overprint**, **05 The Stack** |
| 5 | [The Lunar Spine](https://claude.ai/artifact/RbSo4f297RttMoicQsaWus) | Moon runs the app; 6 surfaces: Lunarium, Eclipse, Riso Moon, Tide, Codex, Phases | Liked **06 Phases** (highlighted words), **01 Lunarium**, Eclipse's glowing moon + dotted stars only; Riso crammed |
| 6 | [Lunarium](https://claude.ai/artifact/1dggb8KrVyspSpABTaCi1p) | Lunarium × Phases, highlighter wash | Regressed again |
| 7 | [Moonlight](https://claude.ai/artifact/3CFnUuZBb6AVvvs7JPXHWC) | Phases type + Eclipse moon + stars; day & night faces | "Semi okay" — **later chosen** |
| 8 | [Doors and Ten Surfaces](https://claude.ai/artifact/Hr38dx6pMjuMkL2cT1WzZs) | Nocturne, Chalk, Bone, Ink & Moon, Sable, Tape, Field, Glass, Blueprint, Dawn + Doors feature | "All black and white" |
| 9 | [Ten in Colour](https://claude.ai/artifact/FfPXBt7RW5QnpXRDMjkkVq) | Spectrum, Riso Four, Jewel, Solstice, Bauhaus, Ceramic, Aurora Bands, Citrus, Oracle, Chroma | **04 Solstice** stood out |
| 10 | [Solstice and Moonlight](https://claude.ai/artifact/2BZzpR7BwVhocmvhHMCye7) | Full app, 16 screens each | **FINAL: Moonlight** |
| — | [Name, Price, Picture](https://claude.ai/artifact/GT78FjDGgbB8JfkbtnHX3g) | Decisions doc: name, price, visualisation, AI rules | Reference |

---

## 3. Final decisions

### Design: Moonlight
- Tight modern sans type (Manrope proposed — TTF bundle, awaiting yes/no).
- Highlighter-wash words as you type (from Phases).
- The **moon is the only thing that emits light**. Dotted starfield. No gradients, no glows, no coloured primary buttons — primary is solid ink.
- One accent, used only for evidence.
- **Light and dark faces, toggleable in app**: Auto (follows your 3-6-9 window hours — dark for the night nine) / Day / Night / Match device.
- Screens: Welcome · Write your line · Today · Writing a rep · Sealed · The cycle · Full moon · This quarter's door · Door → evidence · Your lines · Why it's waiting · A line in detail · Evidence · Log something · Scripting · Settings · Paywall.

### The lunar cycle (the spine)
Moon phase is computed on-device (Meeus algorithm, accurate to ~2 minutes) — **no API, works offline**.
- New moon — write/rewrite the line.
- Waxing crescent — start the reps.
- Waxing gibbous — hold the line.
- Full moon — ceremony: read back everything that arrived this cycle.
- Waning gibbous — script it forward.
- Waning crescent — "let it go" = **stop checking, not give up**.

**Corrected model (your question):** the full moon is NOT a deadline. Intentions persist across as many cycles as it takes. A cycle is a chapter, not a countdown. Reps accumulate forever. Mark *Received* any day of any cycle.

**Chapters:** one lunation each, opens at a new moon, closes at the next (~29.5 days). Automatic — no button, can't be started or ended early. Nothing resets except the per-chapter count. Chapter number = new moons since you started (bug where it was computed two ways was fixed).

### Unlimited manifestations, one in the light
Write as many as you want. Exactly one is the **focus** and gets all reps; others are "held" (visible, honestly at zero). Swap at a new moon, or mid-cycle with confirmation. When one arrives, the next steps up. Store already enforces this via `isFocus` / `clearFocusFlags(except:)`.

### Explainers
Seven cards shown the first time each situation happens: why present tense, why typing, why 3-6-9, why the moon, why one at a time, why log evidence, why it goes quiet. Plus "How this works" in Settings.

### Doors (side quests) — your idea
Small, specific, slightly uncomfortable real-world actions, one per moon quarter (4 per cycle), generated from the user's line. Three temperatures: Light / Real / Uncomfortable. Completing one writes itself into Evidence.
- **AI is used here only** (opt-in, offline fallback set, generated at new moon and cached; ~50 calls/user/year).
- Rules: **never** sacrifice, budgeting-as-deprivation, blame, anything unsafe, financial, medical, or needing someone else's consent. **Always** one action, inside a week, expanding surface area, framed as who you're becoming. E.g. money goal → name your price / send the application, not "cancel Netflix". Relationship goal → start a conversation with someone new.
- AI never writes the user's affirmation.

### Visualisation ("See it" / The Picture)
- Fixed sensory prompts, **tap Next to advance** — no countdown timer.
- Small **clock counting up** showing time spent (toggleable).
- Optional: record your **own voice** saying the line, played at the end — skippable.
- No AI voice API. Optional pre-recorded narration or `AVSpeechSynthesizer` fallback later.
- Ends with "What did you see?" → saved to Scripting.
- Past sessions reachable from the See screen **before** starting ("Past sessions (n)" button → Proof → Sessions).

Four pillars: **Write it · Say it · See it · Prove it.**

### Widgets
- Home Screen: small & medium, configurable — theme (Match device / Night / Day), lead with line / moon / reps, show moon on/off.
- Lock Screen: circular, rectangular, inline — permanent (those aren't Live Activities, nothing expires).
- Moon recomputed per entry date so it stays correct without opening the app.
- Xcode setup needed: File → New → Target → Widget Extension `MoonwritWidget` (untick Live Activity, tick Configuration Intent), replace placeholder with `LumenWidget/MoonwritWidgets.swift`; add App Groups to both targets (placeholder `group.com.hulmeheights.lumen` in `SharedStore.appGroup`); tick widget target membership for `MoonPhase.swift`, `SharedSnapshot.swift`, `Moonlight.swift`.

### Notifications
Local, carrying the user's own line back. No generic filler.

---

## 4. Name & App Store

- **Lumen dropped** (taken by big brands, nobody searches it).
- Checked and rejected: Lunara (direct competitor), Lunation (copy, filed under Weather), Lumina (affirmations app), Lunarwrite (exists).
- **Chosen: Moonwrit** — moon + writ (writing / something formally set down). Clear on the App Store.
  - Name: `Moonwrit: 369 Manifestation` (27/30)
  - Subtitle: `Affirmation journal & moon` (26/30)
  - Keywords: `law,attraction,scripting,gratitude,abundance,visualization,vision,board,ritual,mindset,intention`
  - Category: Health & Fitness or Lifestyle.
- Logo guidance: a crescent/gibbous moon, no face, stars or sparkles. Cream `#FFF6E0` on near-black `#07080C`. **You have your own logo** — send 1024×1024 PNG.

---

## 5. Pricing & business

- **£1 paid trial (3–7 days) from day one**, then **~£10.99–£11.99/month** (you suggested £11.29/£11.49 — use a standard Apple tier) or **£44.99/year**. Show annual first.
- Free to download ("Get · In-App Purchases") — same as Calm/Headspace.
- No freemium-then-paywall (avoids angry reviews).
- Let users write their line and do 3 reps before the paywall.
- Paywall must state in full: "£1 for 7 days, then £44.99 a year. Cancel any time." Never call it a "free trial". Day-5 reminder.
- Join Apple's **Small Business Program** (15% cut).
- Worth it only if Doors, visualisation, voice, widgets and year export ship.
- Apple Search Ads: possible; rough UK guesses £0.30–£1.50/tap, £2–£6/install, £15–£50 per subscriber. Start £10–20/day on long-tail ("369 method", "manifestation journal", "scripting app") after getting ratings. Fix product page/screenshots first. TikTok/Reels also strong for this category.
- Rating prompt after first sealed nine.
- You said: it's primarily your own app — if it doesn't convert, fine.

---

## 6. Testing on your device

1. `git pull` on your Mac, open `Lumen.xcodeproj`.
2. Target → Signing & Capabilities → Automatically manage signing → your Apple ID team.
3. On iPad/iPhone: Settings → Privacy & Security → Developer Mode → On, restart.
4. Select device in Xcode, ⌘R.
5. First run: Settings → General → VPN & Device Management → trust your certificate.

- Free signing expires after **7 days**, max 3 sideloaded apps. No legit way around it (AltStore/SideStore automate re-signing but are unofficial and fiddly).
- **£79/yr Apple Developer account** = year-long signing, TestFlight, publishing.
- TestFlight: up to 100 internal testers, 10,000 external via public link (strangers OK); builds last 90 days; first external build needs Beta App Review; testers can't leave App Store reviews.

---

## 7. Code status

Built in the previous chat on branch **`claude/affectionate-hopper-jh60w7`** (not on this session's branch — pull that branch to get it):
- `MoonPhase.swift` — lunar maths, phase, illumination, cycle day, next new/full moon, six stages.
- `Moonlight.swift` — design system: `MoonDisc`, seeded `Starfield`, `TypedLine` highlighter, `Appearance`; Profile gained `appearance`, `playOwnVoice`, `showVisualisationClock`.
- `SharedSnapshot.swift` + `LumenWidget/MoonwritWidgets.swift` — widgets.
- Chapter explanation + single chapter computation; See → Past sessions button.
- A zip `Moonwrit.zip` was also delivered in that chat.

This session's branch (`claude/epic-brahmagupta-mzmn97`) only has the original `main` code.

### Still outstanding from you
1. Logo (1024×1024 PNG).
2. Yes/no on bundling Manrope font.
3. Final monthly price figure.

### Next build steps
Today and Ritual screens in Moonlight → Cycle screen → notifications → Doors → visualisation → paywall → year export.
