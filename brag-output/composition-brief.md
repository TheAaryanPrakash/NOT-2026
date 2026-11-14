# Hyperframes Composition Brief: NOT. (Notes on Time)

## Objective
Create a short launch-style brag video for NOT. (Notes on Time), a flashcard
app that turns notes/PDFs/photos into AI-generated flashcard sets.

## Output
- Composition directory: `brag-output/composition/`
- Rendered video: `brag-output/brag.mp4`
- Format: landscape — 1920x1080
- Duration: ~19.5 seconds (voiceover duration may flex scene timing slightly; stay within 15-25s)

## Source Material
- Project root: `/Users/aaryan/Documents/Projects/NOT-2026`
- Primary files read: `index.html`, `styles.css`, `README.md`,
  `Flashcard-Generator/src/pages/landing/Landing.jsx`,
  `Flashcard-Generator/src/components/AiGenerator.jsx`,
  `Flashcard-Generator/src/pages/MyFlashcard.jsx`,
  `Flashcard-Generator/tailwind.config.js`
- Product name: NOT. (Notes on Time)
- Tagline / strongest claim: "Turn your notes into flashcards in seconds —
  paste text, drop a PDF, or snap a photo, and study smarter."
- Key UI or visual moment to recreate: the "Generate with AI" card (textarea
  + Generate Flashcards button) and the dashboard's Sets/Terms stat counters
- Copy that must appear verbatim:
  - "NOT." (wordmark, cyan period)
  - "🌙 Notes on Time"
  - "Generate with AI"
  - "Generate Flashcards"
  - "Sets" / "Terms"
  - "Get Started"
  - notes-on-time.vercel.app

## Creative Direction
- Tone preset: default
- Creative direction: late-night study session, lit only by a glowing moon
  and cyan screen light
- Interpretation: playful and clean, not joke-forward. The humor is the
  "notes are chaos, now they're not" contrast. Comfortable pacing, smooth
  glow-driven motion matching the product's real Framer Motion feel.
  Restrained night/moon identity — no stock moon imagery, just the product's
  real cyan glow and near-black background.
- Angle: Everyone's notes are a mess at 2am. NOT. turns that mess into a
  studyable flashcard set almost instantly — no manual typing of
  term/definition pairs. The moon/night branding (🌙, the glowing cyan "NOT."
  mark) gives this a late-night-study-session identity specific to this
  product.
- Hook: Giant display type slams in on black: "YOUR NOTES." then "IN
  SECONDS." — lifted from the product's own hero line. Cyan glow pulses
  behind the type the instant it lands.
- Outro / punchline: "NOT." wordmark + "🌙 Notes on Time" tagline, the real
  cyan "Get Started" button glow-pulsing once, live URL beneath.
- Avoid:
  - Generic SaaS language
  - Abstract filler visuals
  - Unrelated visual redesign
  - Showing any real credentials, emails, or the demo-login flow (Login.jsx
    contains a real email/password — do not reference or recreate it)

## Visual Identity
- Background: `#050708` (near-black)
- Text: white primary, `#9ca3af`/`#6b7280` (gray-400/500) secondary
- Accent (primary): `#22e5ee` cyan, glow `rgba(34,229,238,0.25-0.55)`
- Accent (secondary, sparing): `#f2394a` red
- Surface: `#0e1215`, border `#1f2529`
- Display font: "Space Grotesk" (fallback: sans-serif bold)
- Body font: "Inter" (fallback: system sans-serif)
- Mono font: "JetBrains Mono" (fallback: monospace) — used for tracked-out tagline/URL
- Visual references from the project: glowing cyan "NOT." wordmark with cyan
  period; cyan pulse-glow on primary buttons/cards; dark near-black
  background throughout; moon emoji 🌙 as a recurring brand mark

## Storyboard
Use the storyboard in `brag-output/brag-plan.md` as the creative contract.

Scene summary:
1. Hook — 2.5s — "YOUR NOTES." then "IN SECONDS." slam in on black, cyan glow pulse per line
2. Reveal — 3s — "NOT." wordmark (cyan period) zoom-slams in, "🌙 Notes on Time" settles beneath
3. AI Generator — 5.5s — recreate the Generate-with-AI card; notes type into textarea; Generate Flashcards pressed; brief "Generating..." state
4. Result — 4s — dashboard stat counters count up from 0 for "Sets" and "Terms"
5. Quiz + Outro — 4.5s — quiz card appears, correct answer taps and highlights cyan; hard cut to outro: "NOT." + tagline + glow-pulsing "Get Started" + URL

## Audio
- Audio role: warm, clean upbeat bed under restrained, motion-matched SFX, plus a voiceover track
- Audio arc: music opens clean at moderate volume under the hook, holds steady through the body with light accents at scene landings, ducks under the voiceover (starts at the Reveal scene), then short fade-out under the final outro hold
- Music: `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` (120.19 BPM)
- Music treatment: start at 0s, moderate volume, no fade-in needed; duck to ~0.12-0.15 under voiceover; short fade-out under outro
- Music cue guidance: preset at `<hyperframes-skill-assets>` or copy at `brag-output/composition/assets/music/` — cue JSON originally bundled at the brag skill's `assets/music/cues/happy-beats-business-moves-vol-1-by-ende-dot-app.music-cues.json`. Beat grid ~0.5s apart starting at 3.02s. Soft-target strong cues near scene boundaries: ~3.52s (reveal lands), ~8.52s (generate press), ~13.51-14.02s (counters start), ~18.02s (outro lock). These are soft alignment targets — readability wins over exact snap.
- Audio-reactive treatment: subtle — cyan hero glow / "NOT." wordmark glow may breathe slightly with low-end music energy; nothing waveform-literal
- Audio-coupled moments:
  - Scene 1 — glow-pulse tick synced to each hook line's arrival
  - Scene 2 — soft confirming chime as wordmark lands
  - Scene 3 — subtle keyboard ticks while text types; distinct click/confirm on Generate press
  - Scene 4 — two quick rising ticks as each counter lands
  - Scene 5 — success tick on quiz highlight; soft chime on outro button glow-pulse
- SFX selection guidance: match motion and interaction; UI-style clicks/chimes, not cartoonish; restraint throughout to mirror the product's own minimal interface
- SFX analysis guidance: consult the brag skill's `assets/sfx/sfx-analysis.md`; prefer low high-frequency-risk files for repeated/polished moments (typing ticks, counters)
- Exact SFX choice: Hyperframes chooses exact filenames/timestamps/density/volume based on implemented animation
- Audio files: music and any selected SFX copied into `brag-output/composition/assets/`; voiceover at `brag-output/composition/assets/voiceover.wav`

## Voiceover
- Enabled (user explicitly requested `--voice`)
- Script: "Every set of notes turns into flashcards now — paste them in,
  drop a PDF, even snap a photo of them. The AI reads it, builds the set,
  and you're already quizzing yourself before your coffee's cold."
- Starts at the Reveal scene (not over the Scene 1 hook), carries through
  the remaining scenes
- Generate via `npx hyperframes tts` (Kokoro), default voice; wire on its own
  track per `media-use`/`hyperframes` audio conventions; music ducks to
  0.12-0.15 under it
- Check actual WAV duration after generation; adjust scene `data-duration`
  values to match rather than stretching/cutting the voice to fit a fixed
  guess. Keep total duration within 15-25s.

## Hyperframes Instructions
Load the composition-building Hyperframes skills — `hyperframes` (composition
contract + `data-*` timing, `references/format.md`; motion/eases/seek-safe
keyframes in `references/motion.md`; look in `references/look.md`),
`hyperframes-registry` (ready-made effects, transitions, titles), `media-use`
(music, SFX, audio-reactive data, voiceover/TTS conventions), and
`hyperframes-cli` (lint/check/render). `/brag` is its own workflow: skip the
`hyperframes` storyline step — don't read `references/types/*` or
`references/story.md`, don't propose storylines, don't write a `SPEC.md`.
This brief and `brag-plan.md` replace them, including the LOOK line
`references/look.md` asks for. Also skip `usage`, `history`, `feedback`, and
`REVIEW.md` steps — `check` is brag's gate. Do not route into the generic
launch-video workflow. Prefer native Hyperframes conventions over anything
written here.

Requirements:
- Show at least one real UI, copy, or visual element from the source project
  (the AI Generator card and dashboard stat counters satisfy this).
- Keep all text readable in the final render.
- Keep the video within 15-25 seconds.
- Include the planned music/SFX/voiceover layers.
- Treat `/brag` audio notes as guidance, not a fixed cue sheet — choose exact
  SFX after the visual animation exists.
- Treat music cue metadata as optional timing hints; ignore cues that hurt
  readability, pacing, or the product story. Use 1-3 strong-cue locks.
- Use SFX to support motion/interaction with restraint.
- Honor the planned fade-out and voiceover ducking.
- Use local assets for audio and any required runtime/media dependencies.
- Run `hyperframes check` before render — the single gate.
- Keep creation and rendering local; no remote/publish workflows.

Grounding: every on-screen factual claim (product name, feature names, UI
labels, URL) must trace to the project's actual files per the list above.
Tone, framing, jokes, hooks, transitions, and connective narration are free
to invent.
