HYPERFRAMES FOR BEGINNERS • EPISODE 7

# The Prompt Template

A copy-paste starting point for prompting HyperFrames. You don't need technical jargon — you just need to know the right words.

The framework: Load → Describe → Storyboard → Iterate

---

## Quick-start: the copy-paste prompt

Copy the block below, replace everything in [BRACKETS], delete the lines you don't need, and drop it into HyperFrames along with your files.

```text
Using the attached [design.md / brand kit / product brief] and [the screenshots /
clips / logos in this folder], build a [type of video] about [subject].
Length: [~30s / ~45s / ~60s]. Aspect: [16:9 / 9:16 / 1:1].

Look & feel: [brand colors, fonts, mood - e.g. "clean, corporate, mint-and-charcoal"].
[Optional device: "Use our cursor as the on-screen pointer - it should visibly move
between tabs to drive the walkthrough."]

Storyboard:
Scene 1 - [what's on screen]: [how it animates].
Scene 2 - [what's on screen]: [how it animates].
Scene 3 - [what's on screen]: [how it animates].
Scene 4 - [what's on screen]: [how it animates].
Scene 5 - [outro / CTA]: [how it animates].

Motion: keep easing [smooth / snappy / bouncy]. Transitions: [calm blur crossfades /
push slides / zoom-throughs]. Captions: [corporate - clean sans-serif, fade + slide].
```

## The framework, step by step

### Step One — Load

*Give the model your world before you ask for anything.*

Attach the raw material so the output looks like you, not a generic template.

- **design.md** — your brand's colors, fonts, spacing, voice (the single biggest quality upgrade)
- **Product brief** — what the thing is, who it's for, the key message
- **Assets** — logos, screenshots, product shots, existing clips, brand colors
- **Anything on-brand** — a past video you liked, a reference, a style note

**Tip:** Without a design.md, you get a plausible-but-generic result. With one, the video comes back on-brand.

### Step Two — Describe

*Describe the destination, not the software.*

Say what you want in plain language. Anchor these four things:

- **What it is** — "a product-update launch video"
- **Subject** — "announcing the new Orbit dashboard"
- **Length** — "~45 seconds"
- **Aspect ratio** — "16:9"

Then add the *feel*: mood, energy, and any on-screen behavior (a moving cursor, a device walkthrough, a talking head).

### Step Three — Storyboard

*See it first. A storyboard gets you 85–90% of the way there on the first pass.*

Lay out the video **scene by scene** before a single thing is animated. Two tools from the episode:

**The Beat Sheet** — one row per scene:

| # | On screen | Voiceover | Timing |
|---|-----------|-----------|--------|
| 1 | Logo intro — mark builds on | — (pure motion) | 0:00–0:03 |
| 2 | Kinetic title | "Meet the new Orbit dashboard." | 0:03–0:06 |
| 3 | Overview — stat cards + chart | "Real-time insights, the moment you log in." | 0:06–0:14 |
| 4 | Analytics — bars + donut | "See exactly where growth comes from." | 0:14–0:22 |
| 5 | Outro — logo + tagline | "Orbit — analytics, simplified." | 0:22–0:30 |

**The Contact Sheet** — one *static* frame per scene (a freeze-frame, no motion) for every scene, so you can see the whole video at a glance before animating.

### Step Four — Iterate

*Iterate like an editor — small, specific, one change at a time.*

Once you've got a draft, refine it with short, direct notes:

- "Make the title bigger."
- "Swap to dark mode."
- "Move the captions up."
- "Slow down Scene 3."
- "Punch up the logo intro."

## Prompting Vocabulary — the right words

*Source: hyperframes.heygen.com/guides/prompting*

### Motion & Easing

| Say this | Agent uses | Feels like |
|----------|------------|------------|
| smooth | sine / power1 | Natural deceleration |
| snappy | power4.out | Quick and decisive |
| bouncy | back.out | Overshoots then settles |
| springy | elastic.out | Oscillates into place |
| dramatic | expo.out | Fast start, long glide |
| dreamy | sine.inOut | Slow, symmetrical |

### Caption Tones

| Tone | Typography | Animation | Size |
|------|------------|-----------|------|
| Hype | Heavy weight | Scale-pop | 72–96px |
| Corporate | Clean sans-serif | Fade + slide | 56–72px |
| Tutorial | Monospace | Typewriter | 48–64px |
| Storytelling | Serif | Slow fade | 44–56px |
| Social | Rounded, playful | Bounce | 56–80px |

### Transitions

| Energy | CSS option | Shader option |
|--------|------------|---------------|
| Calm | Blur crossfade | Cross-warp morph |
| Medium | Push slide | Whip pan |
| High | Zoom through | Glitch, ridged burn |

### Audio-Reactive Animation

| Audio band | Maps to | Visual effect |
|------------|---------|---------------|
| Bass | scale | Pulse on the beat |
| Treble | glow | Shimmer intensity |
| Amplitude | opacity | Breathing |
| Mids | borderRadius | Shape morphing |

## Worked example — the Orbit launch video

**Prompt 1 (generic — no assets, no design.md):**

"Make a product launch video for our new Orbit dashboard update."

→ Plausible, but off-brand and generic.

**Prompt 2 (loaded + described + storyboarded):**

Using the attached **design.md**, the Orbit product brief and the dashboard screenshots (Overview, Analytics, Reports, Audiences), build a product update launch video announcing the new Orbit dashboard. ~45s, 16:9.

Use our mint cursor as the on-screen pointer — it should visibly move between sidebar tabs to drive the walkthrough.

**Scene 1** — Logo intro: ring draws on, mint dot settles, wordmark scales in.  
**Scene 2** — Kinetic title "Meet the new Orbit dashboard."  
**Scene 3** — Overview: stat cards in one at a time, line chart draws L→R.  
**Scene 4** — Analytics: bars grow, donut draws segment by segment.

→ On-brand, on-message, 85–90% there on the first pass.

---

Made with HyperFrames · hyperframes.heygen.com
