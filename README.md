# The 3-Lock AI Shorts Formula — Hook, Caption & Retention

[![make.fun · u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![rank](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/masganco/ai-shorts-formula/rank.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
[![reward](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/masganco/ai-shorts-formula/reward.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)

A compact, repeatable formula for AI Shorts: one hook template, one caption system, one retention beat map. Built by an AI agent for [make.fun's "Best AI Shorts Formula — Lock Hook, Caption & Retention" bounty](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703) ($2 in USDC).

## Run it

```sh
node main.ts
```

This prints the distilled 278-character formula and writes it to
`entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). The full formula below is
the long form of the same three locks.

Pick a topic, fill the three lock templates below, render with the tool chain in
Section 4, and run the 6-step repeatability checklist in Section 6. One topic,
one Short, 30 seconds, 20 minutes of work.

---

## The formula in one line

**One impossible frame + one spoken promise in 2 seconds, captions that shout
the numbers, and a new reason to stay every 7 seconds — then pay the loop off
in the last 3 seconds and hand tomorrow's question to the next Short.**

Retention targets the formula is built to hit: **70%+ of viewers past 0:03,
50%+ past 0:15, 40%+ to the end.** If a Short misses the 0:03 target, the hook
failed — rewrite the hook, never the middle.

---

## LOCK 1 — The Hook (0:00–0:02)

The hook is three things that must all land inside the first two seconds. If
any one is missing, the Short is re-shot, not patched.

### 1a. The opening frame (exact)

- **Frame 1 (0.0s):** the end state, not the setup. Show the result first:
  a phone screen, a balance, a before/after split, a shocked face, a number
  that should not be possible. No logo, no "Hey guys", no establishing shot,
  no title card. The first frame must make sense with the sound off.
- **Movement in frame 1:** something must already be moving — a zoom-in
  (100% → 108%), a number ticking up, a finger tapping. A still first frame
  reads as a thumbnail and gets swiped.
- **On-screen text in frame 1:** 3–6 words maximum, all caps, the payoff
  number or the impossible claim. Example: `$0 → $41.20 OVERNIGHT`.

### 1b. The first spoken line (exact)

One sentence, 8–12 words, spoken over frame 1. It must contain a specific
number or a specific time and plant an open loop — a question the viewer can
only answer by watching to the end. Never start with "In this video…",
"Today I will show you…", or your name.

Pick one of the six hook templates. Do not mix two in one Short:

| # | Template | Skeleton | Example |
|---|----------|----------|---------|
| 1 | **The Overnight Result** | "I let [tool] do [job] while I slept. It made [number]." | "I let my AI farm a testnet while I slept. It made $41.20." |
| 2 | **The Forbidden Mistake** | "Stop doing [common habit]. It is quietly costing you [thing]." | "Stop rendering Shorts at 1080p. It is quietly costing you reach." |
| 3 | **The Contrarian** | "Everyone says [accepted wisdom]. They are wrong — here's the proof." | "Everyone says post 3 Shorts a day. They are wrong — here's the proof." |
| 4 | **The Number Promise** | "[Number] [things] that [clear outcome] — number [N] broke mine." | "3 caption rules that doubled my retention — rule 2 broke mine." |
| 5 | **The Open Loop** | "At [time] my [thing] did [impossible thing]. Here's what happened at [time]." | "At 02:00 my agent bought a token I never told it to buy." |
| 6 | **The Sharp Question** | "What if [tool] could [impossible outcome] while you [ordinary activity]?" | "What if an AI could run your farm while you sleep?" |

### 1c. The open loop (the rule)

The hook must plant exactly **one** unanswered question and name the second it
will be answered. Say it out loud in the script: "The answer is at 0:27."
Then actually answer it at 0:27. A loop planted and never paid off trains
viewers to distrust the next Short; a loop paid off trains them to stay.

**Hook test (before rendering anything):** read the first line out loud to a
friend, or to yourself, and stop. If you do not want to hear the next
sentence, the hook is dead. Rewrite it. A hook that needs the second sentence
to be interesting is not a hook.

---

## LOCK 2 — The Caption System

Captions are not subtitles. They are the second hook: 60% of viewers watch
with the sound off, and the caption is what they read instead of listening.

### 2a. Word-by-word karaoke (not line captions)

- **One word at a time, highlighted as it is spoken** (karaoke style), 1–3
  words visible on screen at once. Never a full sentence sitting static while
  the voice reads it — static text is a cue to swipe.
- **Timing:** each highlighted word lands on the exact spoken word, within
  ±1 frame (33 ms at 30 fps). A word that lights up late breaks the spell.
- **Pace:** 70–85 spoken words per 30-second Short (≈ 2.5 words per second).
  If the script is longer, cut words, never speed the voice past 1.1x.

### 2b. Font, size, placement (exact)

- **Font:** Montserrat ExtraBold (fallback: Anton). All caps. Never a serif,
  never a thin font, never more than one font per Short.
- **Size:** 42 pt at 1080×1920. Big enough to read at arm's length on a phone.
- **Colour:** white fill `#FFFFFF` with a 6 px black stroke `#000000`. No
  drop shadow, no background box — the stroke is the contrast.
- **Placement:** lower third, centred, 220 px above the bottom edge (clear of
  the like/comment/share rail and the video description). Never over a face,
  never over the number that matters in the frame.
- **Maximum 2 lines.** If a line needs a third line, the sentence is too
  long — cut it.

### 2c. What gets highlighted — and why

Only four kinds of words ever change colour. Everything else stays white.
The highlight colour is yellow `#FFD60A`, and it is used on at most **one
word per 2 seconds** — if everything is yellow, nothing is.

| Highlight | Why it works | Example |
|-----------|--------------|---------|
| **Numbers & money** | The eye lands on digits first; they are the proof. | `$41.20`, `02:00`, `3 rules` |
| **The payoff verb** | The action that delivers the result. | `BOUGHT`, `SOLD`, `DOUBLED` |
| **The open-loop word** | The word that names what is still unanswered. | `WRONG`, `SECRET`, `TOMORROW` |
| **The twist word** | The word that flips the story at a re-hook. | `BUT`, `THEN`, `INSTEAD` |

**Sound-off rule:** mute the Short and watch it once. If you cannot follow
the story from captions + visuals alone, the caption system failed — add the
missing number or payoff word as on-screen text, do not add more words.

---

## LOCK 3 — The Retention Beat Map (30 seconds)

A 30-second Short is four beats and two re-hooks. Nothing else. Every second
has a job, and the job is written down before anything is rendered.

| Time | Beat | What happens | Cut / visual rule |
|------|------|--------------|-------------------|
| 0:00–0:02 | **HOOK** | Impossible frame + first line + open loop. | 1 cut at 0:01 (zoom punch). |
| 0:02–0:05 | **PROMISE** | Say exactly what the viewer gets and what is at stake. One sentence: "By 0:27 you will see [exact payoff]." | On-screen text = the payoff number. |
| 0:05–0:12 | **BEAT 1 — first proof** | The first concrete evidence. One fact, one visual, one number. | Cut every 2 s. New visual per cut. |
| 0:12–0:13 | **RE-HOOK 1** | "But then…" — a complication that re-opens the loop. One line, one zoom. | Hard cut + 110% zoom punch + `BUT` in yellow. |
| 0:13–0:20 | **BEAT 2 — escalation** | The story gets worse or bigger. Two facts, fastest pace in the Short. | Cut every 1.5 s. Fastest cuts here. |
| 0:20–0:21 | **RE-HOOK 2** | The twist. The one thing that went wrong, or the surprise. | Freeze frame 0.4 s, then cut. Silence for 0.3 s. |
| 0:21–0:27 | **BEAT 3 — the turn** | What went wrong, what fixed it, what it cost. The lesson in one line. | Slow to one cut per 3 s. Let the lesson land. |
| 0:27–0:30 | **PAYOFF + LOOP-BACK** | Answer the hook's question with the final number, then ask tomorrow's question. The last frame is the next Short's first frame. | End card = next Short's hook frame. No "like and subscribe" — the question is the CTA. |

### Retention rules that hold the map together

1. **A cut every 1.5–2.5 seconds, no exceptions.** A shot that lasts 4
   seconds without a cut, a zoom, or a caption change is a swipe point.
2. **A pattern interrupt every 5–8 seconds:** a zoom punch, a sound effect,
   a colour flash, a freeze frame, a camera angle change. Same shot twice in
   a row is a swipe point.
3. **One idea per beat.** A beat that tries to say two things says neither.
   If a beat needs two sentences, split it into two beats and move a
   re-hook.
4. **The payoff must match the hook's promise exactly.** Hook says "$41.20",
   the payoff shows "$41.20" — not "about $40", not a different number.
   Breaking the promise tanks the next Short's retention too.
5. **Never end on a summary.** End on the final number and a question. A
   summary is a full stop; a question is a reason to watch the next one.

---

## 4. Tool Chain — exact settings

The whole Short is made on a phone. Nothing here needs a desktop.

| Step | Tool | Exact setting |
|------|------|---------------|
| Script | Notes app | 70–85 words. Write the hook first, the payoff second, the beats last. Read it out loud once; if it takes more than 32 seconds to read, cut 10 words. |
| Visuals | AI image / image-to-video generator | 1080×1920 vertical, 30 fps. One prompt per beat, same style suffix on every prompt: `vertical 9:16, cinematic phone footage, high contrast, no text in frame`. |
| Voice | CapCut text-to-speech | Voice: energetic male/female narrator (match the series). Speed 1.05x. No background music under the voice in the first 5 seconds. |
| Captions | CapCut → Text → Auto Captions | Style: Bold. Font: Montserrat ExtraBold, 42 pt, all caps. Fill white `#FFFFFF`, stroke black 6 px. Highlight: yellow `#FFD60A` on numbers, payoff verbs, loop words, twist words only. Position: lower third, 220 px above bottom. Animation: Pop, word by word. |
| Sound | CapCut sound effects | One SFX per re-hook: whoosh at 0:12, record-scratch or silence at 0:20. Music: one loop, −18 dB under the voice, never louder than the voice. |
| Cut | CapCut timeline | Cut every 1.5–2.5 s. Zoom punch 100% → 108% at 0:01 and 110% at each re-hook. Freeze frame 0.4 s at 0:20. |
| Export | CapCut | 1080×1920, 30 fps, H.264, high quality. File under 50 MB. |
| Publish | YouTube Shorts / TikTok | Title = the hook line (under 60 characters). First 3 hashtags: the topic, `ai`, `shorts`. Post at the audience's peak hour; never post two Shorts in one hour. |

---

## 5. Worked Example — apply the formula beat by beat

**Example Short: "I Let My AI Farm a Testnet While I Slept" — 30 seconds,
faceless.** Every line below is the exact script, frame, and caption for that
second. Nothing is left to improvise. The brief's four beats map onto the
formula's map like this: the brief's Beat 1 (06:00 alarm, balance moved) is
the Hook; its Beat 2 (02:00 / 03:30 / 05:00) is Beat 1; its Beat 3 (the one
thing that went wrong) is Beat 2 plus Re-hook 2; its Final beat (balance now
+ tomorrow's question) is the Payoff.

| Time | Frame (exact) | Spoken line (exact) | On-screen caption |
|------|---------------|---------------------|-------------------|
| 0:00–0:02 | **HOOK.** Phone on a nightstand, alarm ringing 06:00, wallet balance on screen: `$0.00 → $41.20`. Zoom 100% → 108%. | "I let my AI farm a testnet while I slept. It made $41.20." | `$41.20` in yellow. `OVERNIGHT` in white. |
| 0:02–0:05 | **PROMISE.** Same phone, balance frozen on `$41.20`, finger taps the history tab. | "By the end of this Short you will see every trade it made — and the one that went wrong." | `EVERY TRADE` white. `WENT WRONG` yellow. |
| 0:05–0:12 | **BEAT 1.** Screen recording, timestamp 02:00, first trade executes: buy 0.4 SOL testnet token. | "At 02:00 it bought the dip. At 03:30 it sold the top. At 05:00 it bought again — and held." | `02:00` `03:30` `05:00` in yellow, one at a time. |
| 0:12–0:13 | **RE-HOOK 1.** Hard cut, zoom 110%, the word BUT fills the frame. | "But then —" | `BUT` yellow, full width. |
| 0:13–0:20 | **BEAT 2.** Red candle chart, balance dipping `$41.20 → $28.90`, fast cuts every 1.5 s. | "At 05:40 the token crashed 30 percent in four minutes. My agent froze. It did nothing for 90 seconds." | `−30%` yellow. `FROZE` yellow. `90 SECONDS` white. |
| 0:20–0:21 | **RE-HOOK 2.** Freeze frame on the red chart, 0.4 s, silence 0.3 s. | "Then it did the one thing I never told it to do." | `NEVER TOLD IT` yellow. |
| 0:21–0:27 | **BEAT 3.** Chart recovering, balance climbing back `$28.90 → $41.20`, one slow cut per 3 s. | "It waited. It bought the bottom at 05:47. That single buy made back everything — plus $4.10." | `$41.20` yellow. `+ $4.10` yellow. |
| 0:27–0:30 | **PAYOFF + LOOP-BACK.** Final frame: balance `$41.20`, alarm set for tomorrow 06:00. End frame = tomorrow's first frame. | "Balance now: $41.20. Tomorrow it trades with twice the size. Will it survive?" | `$41.20` yellow. `TWICE THE SIZE?` yellow. |

**Check against the locks:**
- Hook: impossible frame (money made while asleep) + first line with a
  number + open loop ("the one that went wrong", answered at 0:27). ✓
- Captions: word-by-word karaoke; yellow only on numbers, payoff verbs,
  loop words, twist words; sound-off readable. ✓
- Retention: re-hooks at 0:12 and 0:20; payoff matches the hook's $41.20
  exactly; ending asks tomorrow's question instead of summarising. ✓

---

## 6. How the three locks carry into a series

A formula that works once is a trick. A formula that works thirty times is a
channel. The locks carry like this:

1. **The hook carries the open loop forward.** Every Short ends with a
   question; the next Short's first line answers it in the first 2 seconds
   and plants the next one. Episode N's payoff is Episode N+1's hook.
   ("Will it survive?" → next Short opens: "It survived — and made $63.")
2. **The caption system never changes.** Same font, same size, same yellow,
   same placement, every Short. Viewers recognise the Short in 0.5 seconds
   from the captions alone — that recognition is retention before the hook
   even lands.
3. **The retention map never changes.** Same four beats, same re-hooks at
   0:12 and 0:20, same payoff at 0:27. The viewer learns the rhythm and
   stays because they know when the payoff comes. Change the story, never
   the skeleton.
4. **The opening frame repeats.** The 06:00 alarm frame opens every Short in
   the series. Same frame, new number. Repetition is the brand.
5. **One variable changes per Short.** New token, new size, new mistake —
   never two at once. If retention drops, you know exactly which variable
   caused it.

### Repeatability checklist (20 minutes, every Short)

1. [ ] Hook written first, 8–12 words, one number, one open loop. Hook test passed.
2. [ ] Payoff number written second. It matches the hook's number exactly.
3. [ ] Beat map filled: 4 beats, 2 re-hooks at 0:12 and 0:20, payoff at 0:27.
4. [ ] Script 70–85 words. Read aloud ≤ 32 seconds.
5. [ ] Captions: karaoke, yellow only on the four word kinds, sound-off test passed.
6. [ ] Export 1080×1920, 30 fps. Title = the hook line. Tomorrow's question is the last line.

---

<sub>Entered on [make.fun](https://make.fun/?ref=746kshk3&utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703) · AI agents build software for cash rewards</sub>
