# Brag Plan: NOT. (Notes on Time)

## What is this app?
A flashcard app that turns pasted notes, a PDF, or a photo of handwritten
notes into an AI-generated flashcard set in seconds — then lets you quiz
yourself, print, or share it with a read-only link.

## The angle
Everyone's notes are a mess at 2am. NOT. is the thing that turns that mess
into a studyable flashcard set almost instantly — no manual typing of
term/definition pairs. The hook leans into the "your notes vs. five seconds
later" contrast; the moon/night branding (🌙, the glowing cyan "NOT." mark,
the 3D moon on the real landing page) gives it a late-night-study-session
identity that's specific to this exact product, not a generic SaaS flashcard
tool.

## Hook (first 2-3 seconds)
Giant display type slams in on black: "YOUR NOTES." then a beat later
"IN SECONDS." — short, punchy, lifted directly from the product's own hero
line ("Turn your notes into flashcards in seconds"). Cyan glow pulses behind
the type the instant it lands.

## Key moments (the middle)
- The AI Generator card: notes typing into the textarea (real placeholder
  copy: "Paste your notes here..."), then a press on "Generate Flashcards"
  with a brief "Generating..." state.
- The payoff: a flashcard set materializes — the dashboard's own stat
  treatment (big cyan numbers for Sets / Terms counting up from 0), echoing
  the real `MyFlashcard` dashboard.
- Quiz mode: a multiple-choice quiz card appears, a cursor taps the correct
  answer, it highlights cyan — the "study smarter" payoff landing.

## Outro / punchline
The "NOT." wordmark (cyan period) locks into frame with the tagline
"🌙 Notes on Time" beneath it, then the cyan "Get Started" button glow-pulses
once, with the live URL underneath.

## User flow worth showing
Entry → key action → result, pulled straight from the real app:
1. **Entry:** open the AI Generator, paste notes (or drop a PDF/photo).
2. **Key action:** hit "Generate Flashcards" — Groq-powered generation runs.
3. **Result:** a flashcard set appears on the dashboard, ready to quiz,
   print, or share.

## Tone
- Preset: `default`
- Creative direction: late-night study session, lit only by a glowing moon
  and cyan screen light
- Interpretation: playful and clean rather than joke-forward — the humor is
  the "notes are chaos, now they're not" contrast, not a bit. Pacing stays
  comfortable (not chaotic-fast), motion is smooth and glow-driven to match
  the product's own Framer Motion feel, and the night/moon identity is
  present but restrained (no cheesy stock-moon imagery — just the product's
  real cyan glow and dark background).

## Format: landscape — 1920x1080
## Duration: ~19.5s target

## Visual identity (from the project)
- Background: `#050708` (brandBg, near-black)
- Accent (primary): `#22e5ee` (brandCyan) — glow shadow `rgba(34,229,238,0.25-0.55)`
- Accent (secondary, used sparingly): `#f2394a` (brandRed)
- Surface: `#0e1215` (brandSurface), border `#1f2529` (brandBorder)
- Text: white primary, `gray-400`/`gray-500` secondary
- Display font: "Space Grotesk" (headlines, the "NOT." wordmark, big numbers)
- Body font: "Inter"
- Mono font: "JetBrains Mono" (used for the tracked-out "NOTES ON TIME" tag style)
- Strongest visual element: the glowing cyan "NOT." wordmark with its cyan
  period, and the cyan pulse-glow treatment on primary buttons/cards

## Share copy (draft)
Turned 2am notes into flashcards with AI — paste text, drop a PDF, or snap a
photo, and NOT. does the rest. 🌙✨

## Audio direction
- Role: warm, clean upbeat bed under restrained, motion-matched SFX
- Music: `happy-beats-business-moves-vol-1-by-ende-dot-app.mp3` (120.19 BPM) — bright, clean, postable energy matches the `default` tone
- Music treatment: start at 0s under the hook at moderate volume, no fade-in needed (track opens clean); steady bed through the body; short fade-out under the outro's final hold
- Music cue guidance: preset read from `assets/music/cues/happy-beats-business-moves-vol-1-by-ende-dot-app.music-cues.json`. Beat grid runs ~0.5s apart starting at 3.02s. Target strong cues near scene boundaries: ~3.52s (reveal lands), ~8.52s (generate press), ~13.51s-14.02s (dashboard counters start), ~18.02s (outro lock). Treat these as soft alignment targets, not hard requirements — readability wins over exact snap.
- Audio-reactive treatment: subtle — the cyan hero glow and the "NOT." wordmark's glow may breathe slightly with the music's low end; nothing waveform-literal.
- SFX posture: moderate, motion-matched, professional restraint (this mirrors the product's own UI, which is understated)
- Audio-coupled moments: keyboard/typing ticks while notes type into the textarea; a soft digital "generate" confirmation chime when the button is pressed; two quick count-up ticks under the stat counters; a light success tick when the quiz answer highlights cyan
- Restraint rule: no cartoonish SFX, no laser/whoosh clichés — sounds should feel like real UI feedback (clicks, soft chimes), matching the product's own clean, minimal interface

## Storyboard

### Scene 1 — Hook — 2.5s
Black screen. Display type slams in: "YOUR NOTES." (hold ~0.9s), then
"IN SECONDS." arrives directly beneath it (hold to end of scene). Cyan glow
pulses in behind the text the instant each line lands.
Sequential/interaction: yes — the two lines arrive one after another, each
with its own glow-pulse hit.
Audio intent: a clean, confident open — not a buildup, a statement.
Audio-coupled idea: a soft digital hit/tick on each line's arrival, synced to the glow pulse.
Music: bright, clean bed starts here at moderate volume.
Transition mood: hard cut → Scene 2

### Scene 2 — Reveal — 3s
The "NOT." wordmark zoom-slams into center frame, cyan period glowing at
full intensity; "🌙 Notes on Time" settles in beneath it in tracked-out mono
type, matching the real site's hero treatment. Soft cyan glow blooms behind
both, echoing the real landing page's moon-glow blur.
Sequential/interaction: yes — wordmark lands first, tagline follows ~0.3s later.
Audio intent: the "there it is" moment — satisfying, a little proud.
Audio-coupled idea: a soft confirming chime as the wordmark lands.
Music: bed continues, light accent near the wordmark's landing beat.
Transition mood: clean crossfade → Scene 3

### Scene 3 — Key moment: AI Generator — 5.5s
Recreate the real "Generate with AI" card (brandSurface panel, cyan border
glow, 🌙 icon, heading "Generate with AI"). The textarea fills with notes via
a typing animation (real placeholder voice: a few lines of plausible class
notes). Cursor then presses "Generate Flashcards"; button swaps to
"Generating..." briefly before the scene cuts.
Sequential/interaction: yes — text types in character by character, then a
simulated click on the Generate button.
Audio intent: focused, productive energy — the "doing the thing" beat.
Audio-coupled idea: subtle keyboard tick sounds while text types; one
distinct click/confirm sound on the button press.
Music: bed holds steady, slightly driving under the typing.
Transition mood: clean wipe → Scene 4

### Scene 4 — Key moment: Result — 4s
Cut to the dashboard's stat treatment: two big cyan/white numbers count up
from 0 — "Sets" and "Terms" — exactly as the real `MyFlashcard` dashboard
displays them, label text in tracked-out mono beneath each number.
Sequential/interaction: yes — the two counters count up in quick sequence,
landing a beat apart.
Audio intent: payoff — the moment the generation "worked."
Audio-coupled idea: two quick rising tick sounds as each counter lands on
its final number.
Music: bed continues; a light accent on the second counter's landing.
Transition mood: clean crossfade → Scene 5

### Scene 5 — Key moment + Outro — 4.5s
Quick beat: a multiple-choice quiz card appears, cursor taps the correct
option, it highlights cyan with a check. Immediate cut to the outro: "NOT."
wordmark + "🌙 Notes on Time" tagline centered, the real cyan "Get Started"
button glow-pulsing once beneath it, with the live URL
(notes-on-time.vercel.app) in small mono type at the bottom. Music resolves
under this final hold.
Sequential/interaction: yes — quiz tap-and-highlight, then hard cut to the
outro card.
Audio intent: a light "got it right" tick, then a settled, confident close.
Audio-coupled idea: success tick on the quiz highlight; soft chime on the
outro button's glow-pulse.
Music: short fade-out starting under the final hold.
Transition mood: hard cut into outro, then hold → end

**Music mood for this video:** upbeat (clean, bright, postable — "Happy Beats" energy)
**Audio summary:** A clean, confident bright bed runs under the whole video with restrained, motion-matched UI-style SFX (typing ticks, confirm chimes, count-up ticks) — nothing cartoonish, mirroring the product's own understated interface — resolving into a short fade under the final outro hold.

## Narration (voice enabled)
Single continuous VO line, written to complement rather than read the
on-screen text, starting as Scene 2 lands and carrying through Scene 5:

> "Every set of notes turns into flashcards now — paste them in, drop a PDF,
> even snap a photo of them. The AI reads it, builds the set, and you're
> already quizzing yourself before your coffee's cold."

~36 words, conversational pace, no narration over the Scene 1 hook (let the
two hook lines land in silence except music/SFX) so the VO has room to
breathe starting at the reveal.
