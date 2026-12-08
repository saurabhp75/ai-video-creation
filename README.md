# Creating AI Videos

A practical guide to making videos with an AI agent: how to brief it, correct it, animate a logo, edit footage, add sound, time the beats, drive a camera and layer a whole shot - plus a video-components checklist, a HyperFrames walkthrough, a HeyGen workflow and a glossary.

---

## Read first

A one-line ask gets a generic video. A brief - a goal plus a few specifics - gets one you keep, because the agent has what it needs.

**You will make:** A 20 second vertical ad for Orbit, built from a brief you fill in.

**Done means:**
- The ad is 20 seconds long and vertical (1080x1920).
- Your first ask has a length in seconds, a shape and the words you want in quotes.
- The last card says Try Orbit free.
- No placeholder text is left.

**Tip:** Fill the blanks and press Send. Your piece is checked when Framey finishes. Hint, Brief and Notes are above if you get stuck.

---

## Table of Contents

- [Part 1: The 12-Step Workflow](#part-1-the-12-step-workflow)
  - [1. Creating a video](#1-creating-a-video)
  - [2. Review and correct](#2-review-and-correct)
  - [3. Animating the logo](#3-animating-the-logo)
  - [4. Editing your footage](#4-editing-your-footage)
  - [5. Sound](#5-sound)
  - [6. Name the scene, say what it becomes](#6-name-the-scene-say-what-it-becomes)
  - [7. Glossary](#7-glossary)
  - [8. Storyboard the shot](#8-storyboard-the-shot)
  - [9. Timing](#9-timing)
  - [10. Camera and transitions](#10-camera-and-transitions)
  - [11. Motion and finish](#11-motion-and-finish)
  - [12. Layer a whole shot](#12-layer-a-whole-shot)
- [Part 2: Components of a Video](#part-2-components-of-a-video)
- [Part 3: HyperFrames Tutorial](#part-3-hyperframes-tutorial)
- [Part 4: Working with HeyGen](#part-4-working-with-heygen)

---

## Part 1: The 12-Step Workflow

### 1. Creating a video

Use a **brief** instead of a prompt.

A brief has the following elements:

| Element | What it means |
| --- | --- |
| **Goal** | What you want to create - for example, an ad for my app. |
| **Audience** | Who is it for? |
| **Specifics** | Duration, aspect ratio, etc. |
| **Words** | What exact words to use. |

**Example brief:**

> "Make a 20 second vertical 1080x1920 ad for Orbit, a tool that turns one sentence into a launch film, for founders launching a product. Open on the problem, show three features, and end on a title card that says 'Try Orbit free'."

---

### 2. Review and correct

Be precise with your edits, or the agent will change the entire video - or parts you did not intend to change.

- Select or encircle the element you want to change.

**Example edit:**

> "In scene 2, change the headline to 'Meet Orbit Budget'. Keep scenes 1 and 3 as they are."

---

### 3. Animating the logo

- A short brief is enough:
  - how long,
  - what shape,
  - your logo file, and
  - any words in quotes.
- Attach the logo itself - ideally an SVG or a transparent PNG.
- Say one move in plain words, then tune it with numbers: *overshoot to 1.08x, then settle*.
- Say timing in seconds, and fix one thing by pointing at it.

**Example Move:**
  > "Grow in from center, slide up and settle, draw the outline then fill."

**Animation vocabulary:**

| Term | Meaning |
| --- | --- |
| **Ease out** | Starts fast and then slows into a place. |
| **Ease in** | Starts slow and speeds up as it leaves. |
| **Overshoot** | Going slightly past the resting point, then settling. |
| **Linear** | The same speed the whole way. It looks mechanical. |
| **Lock up** | The logo and the text move together. |

**Example prompt:**

> "Make this logo sting 4 seconds. The logo lockup enters with an ease-out over 0.6 seconds with a slight overshoot, holds, then exits with an ease-in. No linear easing anywhere. Keep the logo, the word and the colors."

---

### 4. Editing your footage

Elements of an edit(footage brief): 
  - **goal, where it plays**: "The best 45 seconds, for reels." 
  - **edits**: "Word by word captions, white with yellow highlights."
  - **title**: "Three mistakes new founders make."

**Example edit:**

> "Cut my interview to the best 45 seconds for Reels, vertical. Word by word
> captions, white with yellow hightlights. Open on a title, "Three mistakes
> new founders make." 

Edits should not be vague, but clear and quantified.

Do the review edits in this order:
  1. **Overlays**: (Captions and title) "Start this title 3 seconds and make it smaller."
  2. **Cuts**: "Keep the final sentence, and trim the into instead." (What to keep or trim, pointing and naming time and not the duration). 
  3. **Sound**: "Music covers her voice from 0:04 to 0:12. Make room for the voice there."

**Example edit:**

> "Cut this clip to the best 20 seconds for Reels, 1080x1920. Add word by word captions in white with a yellow highlight, and open with a title card that says 'Three mistakes new founders make'."

---

### 5. Sound

The elements of a sound brief:

| Element | Example |
| --- | --- |
| **Music** | Calm and warm, no vocals. |
| **Voice** | My own voice, no voiceover. |
| **Starts and stops** | Under the title, gone by the last line. |

**Say what you hear:**

> "Music is too loud, wrong mood, starting too early."
> 
> "The music drown out the voice in the intro."
> 
> "The voice sounds far away."
> 
> "The beat drops before the logo lands."
> 
> "Swap the music with something calmer: piano, no vocals."(specify mood and an instrument)

**Example music edit brief:**

>  "Music covers her voice from 0:04 to 0:12. Make room for the voice there and bring it back after."

**Example brief:**

> "Put the music track already in the piece, the one called music, under the voice-over, and have it make room for the voice. Start it at 1 second."

**Summary:**

> 1. Say the sound in your brief: the music's mood, the voice, and where the music starts and stops.
> 2. Describe what you hear and where, not a filter name.
> 3. Ask the music to make room for the voice instead of turning it all down.
> 4. Set a whole track's volume yourself in the timeline bar, then listen twice.

**Words to know:**
1. carve: Ask the music to make room for the voice, instead of only turning it down.
2. exact change: Say what changes and to what: a time, a size, the new words. Not "redo it".
   For eg. "Start the title at 3 seconds and make it smaller."
---

### 6. For editing, name the scene, say what it becomes

- Perform scene-wise editing. So that rest of the video stays unchanged.
- Name the targets - like *scene 3*, *the price card*, *the closing logo* - and then say what each becomes:
- Don't use words like more premium or more energy. Use exact words instead.

- **More premium:** dark navy, one gold accent, slower fades, no bouncing.
- **More energy:** two-second scenes, every title slides in.
- **Warmer:** background is deep orange, keep the text white.
- Fix the ending by: "Last scene: Hold the logo 2 seconds before the fade."

**Example brief:**

> "Scene 2: replace the headline with one line, 'Ships in a day', on dark. Keep scenes 1 and 3 as they are."
> 
> "On scene 2 the headline reads, "rent sorted", in white on dark navy."

**Summary:**

> 1. Swap taste words for things you can see: colors, speeds, moves, seconds.
> 2. Name the exact scene or element, or point at it.
> 3. Say what it turns into; the rest of the video stays put.

**Words to know:**
1. scene name: Naming the exact scene to change, and what it becomes. The others stay as they are.
   For eg. "Scene 3: Replace the stats with one line."
2. concrete look: Things you can see, such as a dark background and one accent, instead of taste words like premium.
   For eg. "Dark, one accent, slower fades."
---

### 7. Glossary

Core timeline terms: **Timeline**, **Frame**, **Fps**, **Resolution**, **Aspect ratio** .

- **Opacity:** How see through, 100 solid, 0 invisible. Fade is opacity moving between them.
- **Crop:** Cut away the edges so part shows.
- **Loop:** Play again from the start, no jump.
- **Beat:** A change on screen that has a time - for example a word appearing or a cut landing. A shot is a list of beats.
- **Shot:** One unbroken piece of picture with no cut inside it. A scene is a place and a moment, made of one or more shots, so "the second scene" and "the second shot" are different asks.
- **Storyboard:** The shot as still frames: one for each key moment, each held at a named time, with nothing moving yet.
- **Scene:** A place and a moment, made of one or more shots.
- **Canvas:** The frame you build on: its length, its size in pixels, its frame rate and its shape. Say the canvas first, so everything after is built to fit it. It has length in seconds, size in pixels, frame rate in fps and shape.
- **Composition:** One whole video project: its canvas, every element on it and when each one appears. In HyperFrames a composition is the piece you are making, and the Check reads it.
- **Pan:** The camera sliding sideways across a scene without getting closer. A push in changes distance; a pan changes where you are looking.
- **Layer:** One message in a build that adds one kind of thing and leaves everything else alone. In an editor a layer can also mean one stacked element; here we say *element* for that.
- **Scrub:** Dragging the playhead along the timeline to a chosen time, to see the frame there. It is how you check a beat: scrub to 1.7 seconds and look.
- **Hard cut:** An instant switch from one scene to the next with no fade or dissolve between them.
- **Dissolve:** A cut that fades: the first scene melts into the next over a few frames. Say dissolve if you want it, and hard cut if you do not.
- **Match cut:** A cut where a move carries across it, so the next scene picks up the motion the last one was making.
- **Zoom cut:** A push in on something, cut at the peak, into a scene that starts zoomed in and pulls back.
- **Push in:** Camera moving closer, so the subject grows in the frame. A slow push in on a headline gives it weight.
- **Pull out:** The opposite of push in.
- **Tween:** The frames between a start and an end value - such as scale from 0 to 1 over 0.4 seconds. Saying a start, an end, a time and an ease describes a tween.
- **Stagger:** Items in a group enter one after another with a tiny fixed gap instead of all at once.
- **Smear:** A one-frame blur along the direction of a very fast move, so the eye reads it as speed.
- **Hold:** Staying still on purpose after something lands, so the viewer can take it in. Half a second after a headline is often what makes it readable.
- **Named times:** Naming the exact seconds something should happen, so the agent can set them.
- **Anchor:** What a beat's time is based on: the music's tempo, the words spoken, how long text takes to read, how long a move takes to follow, or where the story needs weight.
- **Named times:** Naming the exact seconds something should happen, so the agent can set them.

**Be specific with numbers:**

> **Wrong prompt:** A tiny gap between titles.
> **Right prompt:** One frame apart, about four hundredths of a second.

**Example prompt:**

> "Make a 4 second, 1920x1080, 24 fps teaser for Orbit in two scenes: the first says 'One line.' and the second says 'One launch.' Switch from the first scene to the second at 2 seconds with a hard cut. The headline enters with an ease-out over 0.4 seconds, then holds for half a second before the end."
> "A hard cut at 2 seconds, ease out over 0.2 seconds, then holds 0.5 seconds."

**Summary:**
> 1. Use the words the agent knows: canvas, composition, timeline, frame, fps, resolution, shot, beat, bpm, scrub, the four cuts, push in, pan, tween, the ease family, opacity, crop, loop and hold.
> 2. Say the canvas first: its length, its size in pixels, its fps and its shape, like 9:16 for Reels.
> 3. Name the cut: a plain cut may come back softened into a dissolve, so say hard cut.
> 4. Name the ease and how long it takes, and add a hold so a headline can be read.

---

### 8. Storyboard the shot

Build a shot in four layers, in order:

1. Storyboard
2. Timing
3. Camera and transitions
4. Motion and finish

Every shot is built in layers, so the final result is easy to check. One message/brief for each layer.
A storyboard is the shot as still frames - one for each key moment, each held at a named time.

**Components of a storyboard:**
- It names the canvas.
- The background and the type, in pixels.
- Every object at its final size, with a plain name.

Check two named frames - size and position first - before you send the next layer.

**What is a storyboard?**
- It is a shot described in still frames: one frame for each key moment.
- Each frame is held at a named time.
- Nothing is moving yet.

**Example Storyboard:**
> Canvas: 4.5 seconds, 1920x1080, 20 fps
> background: Near-black gradient
> Inter, regular, size in pixels
> Names: One for every object like modal, tile and headline etc
>
> Example of panel size: Panel spans from 7 to 93 percent of the width.

**Example:**

> "Make a 4.5 s, 1920x1080, 24 fps piece for Orbit. Background: a near-black diagonal gradient (#181B1C, #272B2B, #111314) with a soft magenta glow. Inter, regular weight only, sentence case, no bold. Set every font size in px and use only 120, 64 and 44. Give each object the id or class in brackets so later messages can point at it. Build the piece as three groups, back to front, each with its own start time and length: scene 1 [#intro], scene 2 [#camera] and a top layer [#overlay]. Build everything now as stills at its final size, including what only shows up later; later messages will move things, not size them. No animation yet. Write every element in the HTML itself; do not use a script to create elements or text. Use one composition and one timeline, with no sub-compositions. Replace the starter's title and its style."
>
> - Scene 1, 0 to 0.33 s [#intro]: the heading "Your next launch" [#suggest] in white at 120 px, about half the frame width, centered at x 0.50, y 0.53 (just below the middle of the frame). Below it a card [#suggest-card] spanning x 0.11 to 0.89 and y 0.68 to 0.99, fill #222830 with a magenta #D900EF halo: a thumbnail on the left (assets/clips/clip-01.jpg), the title "Orbit found 12 clips" in white at 44 px, two lines of gray body text at 44 px ("Your latest uploads are ready to" and "become a launch video."), and a magenta arc spinner at the right.
> - Scene 2, 0.33 to 4.5 s [#camera], one wrapper that holds the panel, header, drop area, label and tiles below: a dark panel [#modal] (fill #1D2021 to #25292B, corner radius about 45 px, pink-purple rim along the top and left) spanning x 0.07 to 0.93 from y 0.09, its bottom below the frame. Its header "Library" [#header] in gray at 64 px at the top left and a close X at the top right, drawn as two strokes, not text. A dashed drop area [#dropzone] spanning x 0.11 to 0.89 and y 0.28 to 0.86 with "Drop clips here or browse" in gray at 44 px, centered.
> - The settled grid: 12 tiles [.tile] (#3A3B3B, radius 10 px, 13% of the frame width) in rows of 5, 5 and 2, row tops at y 0.31, 0.57 and 0.84, column lefts at x 0.13, 0.28, 0.44, 0.59 and 0.74, each holding one clip (clip-01.jpg to clip-12.jpg in reading order).
> - The label "Adding clips..." [#importing] in gray at 44 px with a small gray arc spinner, to the right of the header.
> - The top layer [#overlay], 0.33 to 4.5 s, holds the end headline, the cursor and the cards. The end headline "Launch from your clips" [#headline] in white at 120 px, about two thirds of the frame width, centered, each word its own element [.hword].
> - The cursor [#cursor], also in [#overlay]: a white arrow with a 3 px black outline and a light shadow, about 4% of the frame width, tip at x 0.80, y 0.25. With it four fanned drag cards [.drag], each a rounded portrait card (radius about 20 px) 11% of the frame width by 25% of the frame height holding a clip (clip-09, clip-08, clip-07, clip-03, back to front), tilted about 5 degrees either way, the fan spanning about x 0.51 to 1.02 and y 0.00 to 0.56. Both are in [#overlay] and sit at this place at 0.33 s.
>
> Show the stills at these times: heading and card at 0.2 s; panel, drop area, cursor and cards at 0.4 s; the label at 1.8 s; the grid at 2.4 s; the headline at 4.3 s."

**Summary:**
> 1. Build a shot in four layers: storyboard, timing, camera and transitions, then motion and finish.
> 2. A storyboard is the shot as still frames, one for each key moment, each held at a named time.
> 3. It names the canvas, the background and the type in pixels, and builds every object at its final size with a plain name.
> 4. Check two named frames, size and position first, before you send the next layer.

---

### 9. Timing

We need to work on timing after Storyboard in done.

Call each change a beat. Examples of a beat:
- A word appears.
- A card leaves.
- A cut lands.

A shot is a list of beats.

Find the anchor for each beat: sound, reading, motion or story.

When sound is anchor. At 120 beats a minute, one beat is 0.5 seconds:
1. 1.0 seconds: A cut lands on the beat.
2. 1.25 seconds: A small pop on the half beat.
3. 2.0 seconds: A big reveal on the fourth beat.

When voice is anchor. The reading speed of 3 words a second plus a hold is ok 
1. 0.0 seconds: A sentence starts.
2. 1.8 seconds: A keyword is spoken, its caption pops.
3. 2.4 seconds: A pause, the cut lands here.

Motion needs time to follow:
1. A carry: About half a second.
2. A pop: About third of a second.
3. Then a hold.

The orbit shot:
1. 0.33s: Cut: The opening card has said its one line.
2. 0.79 - 1.33s: Carry: Half a second to follow the cards.
3. 1.67s: Tiles start one frame apart, like one pour.
4. 2.71 - 3s: Four words, a tap apart.

Best practices:
1. Group small beats under one big beat.
2. No two big beats within a third of a second.
3. A breath before a payoff.
   
- A beat is a change on screen with a time: a word appears, a card leaves, a cut lands. Every beat needs an anchor.
- **Anchor every beat:** to the music's tempo, to the words spoken, to reading time (about three words a second) or to how long a move takes to follow.
- At 120 beats a minute a beat is half a second: land cuts on the beats and small pops on the half beats.
- Group small beats under one big beat, keep big beats a third of a second apart, and leave a breath before the payoff.
- Say each time in seconds, keep this layer to pops and cuts, then scrub to each beat.

**Various types of anchors and how to use them:**

![Anchor reference (Screenshot 2026-10-29 at 4.44.23 PM)](Attachments/341F4148-1661-4B73-A00A-5614CBE1E1DE.png)

![Anchor reference (Screenshot 2026-10-29 at 4.47.25 PM)](Attachments/CC7EDC88-5D5A-4633-9240-634EED4A8327.png)

![Anchor reference (Screenshot 2026-10-29 at 4.48.49 PM)](Attachments/51E253C7-C358-4A94-9306-D7FF85314A06.png)

![Anchor reference (Screenshot 2026-10-29 at 4.49.31 PM)](Attachments/203FA700-03A1-428C-A303-DBEA7FF41CE1.png)

![Anchor reference (Screenshot 2026-10-29 at 4.51.17 PM)](Attachments/1206B646-4C25-4021-AD9B-738201E7D0E5.png)

**Example:**

> "Now the timing. Use the names already in the piece. Simple appear, disappear and moves only: no easing, no zoom, no blur yet. Make each thing appear with a one-frame fade from nothing to full, and disappear the same way, so it reads as a pop. Moves run in a straight line at one steady speed."
>
> - 0.33 s: cut from scene 1 [#intro] to scene 2 [#camera]. The heading and card are gone on that frame and the panel, cursor and cards are there.
> - At the cut the cursor and the fan of four cards are already on screen at the top right. From 0.33 to 0.71 s the fan tightens around the cursor to about x 0.70 to 0.90, y 0.06 to 0.47.
> - 0.79 to 1.33 s: the cursor carries the stack to the center of the drop area.
> - 1.54 to 1.79 s: the four cards disappear one after another.
> - 1.67 s: the label "Adding clips..." appears and the drop area goes. The cursor is gone by 2.0 s.
> - From 1.67 s the 12 tiles appear one per frame in reading order (a frame is 0.042 s), so all 12 are there by 2.13 s.
> - The headline words appear at 2.71 s ("Launch"), 2.83 s ("from"), 2.92 s ("your") and 3.00 s ("clips").
> - Everything else stays exactly where the first message put it. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them."

**Summary:**
> 1. A beat is a change on screen with a time: a word appears, a card leaves, a cut lands.
> 2. Anchor every beat: to the music's tempo, to the words spoken, to reading time (about three words a second) or to how long a move takes to follow.
> 3. At 120 beats a minute a beat is half a second: land cuts on the beats and small pops on the half beats.
> 4. Group small beats under one big beat, keep big beats a third of a second apart, and leave a breath before the payoff.
> 5. Say each time in seconds, keep this layer to pops and cuts, then scrub to each beat.

---

### 10. Camera and transitions

Using one camera gives uniformity in the shots.

- The panel and tiles *ride* the zoom.
- The cursor and headlines stay on top.

![One camera for the whole shot (Screenshot 2026-10-29 at 5.04.34 PM)](Attachments/A83529F7-7421-4531-BF35-D967F876DAC7.png)

![The cursor and headline stay above the camera (Screenshot 2026-10-29 at 5.05.54 PM)](Attachments/115E20A9-CD28-4D43-AF24-DFD79A601226.png)

**Three kinds of cuts for scenes/frames:**
- Hard cut.
- Matched cut.
- Zoom cut.

**Examples:**
> A hard cut at 0.33s, no fade.

Give camera a speed profile:
1. 0.33 to 0.83: Fast zoom out to 1.07x
2. 0.83 to 2.63: Slow, to 0.90x
3. 2.63 to 3.33: Fast again, to 0.65x
4. 3.33 to 4.5: Slow, to 0.60x

![Cut types (Screenshot 2026-10-29 at 5.10.05 PM)](Attachments/987352BF-9C4F-4267-B24E-F6CB14E1139B.png)

![Cut types (Screenshot 2026-10-29 at 5.11.51 PM)](Attachments/B5BC0EA8-2DA8-4FA4-A61D-32CBB0F5E36B.png)

**Give the camera a speed profile.**

![Camera speed profile (Screenshot 2026-10-29 at 5.13.04 PM)](Attachments/8CDFADEE-3A5E-4824-B813-D370F731D132.png)

- The camera layer gives a scene one camera: a single wrapper that zooms, with the cursor and headline above it.
- **Name the cut:** a hard cut is an instant switch, a match cut carries a move across it, a zoom cut pushes in and pulls back.
- Say what the frame shows either side of the cut, not only the number behind it.
- Give the camera a speed profile: fast after a cut, slow while things happen, and never still.

**Example:**

> "Now the camera and the cut. Scene 2 [#camera] is the camera: zoom that wrapper, so the panel, header, drop area, label and tiles ride it together. The cursor, the cards and the headline stay in [#overlay], above both scenes, and do not zoom or blur with the panel."
>
> - [#intro] zooms out from 1.0x to 0.91x over 0 to 0.33 s.
> - The cut at 0.33 s is a match on that move: the camera keeps zooming out across it. [#camera] starts scene 2 already zoomed in at 1.42x, so on the first frame after the cut the header is above the top edge and the drop area is wider than the frame, and you only see its middle. It zooms out fast to 1.07x by 0.83 s, then slowly to 0.90x by 2.63 s. Each camera move runs at one steady speed for now; the ease comes in the next message.
> - From 2.63 s it speeds up again, to about 0.65x by 3.33 s, then slowly to 0.60x at 4.5 s. The camera never holds still.
> - From 2.63 s blur [#camera] to about 11 px, and darken the scene with a separate dark veil [#dim] placed above [#camera] and below [#overlay]. Never change the camera wrapper's own opacity, and never blur the headline.
> - Check it at 0.40 s and 0.70 s: at 0.40 s no header is visible; at 0.70 s the header is just coming down through the top edge. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them."


**Summary:**
> 1. The camera layer gives a scene one camera: a single wrapper that zooms, with the cursor and headline above it.
> 2. Name the cut: a hard cut is an instant switch, a match cut carries a move across it, a zoom cut pushes in and pulls back.
> 3. Say what the frame shows either side of the cut, not only the number behind it.
> 4. Give the camera a speed profile: fast after a cut, slow while things happen, and never still.

---

### 11. Motion and finish

![Motion reference (Screenshot 2026-10-29 at 5.18.16 PM)](Attachments/359AD8A3-7BE7-4B57-8D38-D531C1B159B8.png)

![Motion reference (Screenshot 2026-10-29 at 5.19.22 PM)](Attachments/ECF0047F-37B2-4D89-A337-5D72843740F2.png)

![Motion reference (Screenshot 2026-10-29 at 5.20.18 PM)](Attachments/CB183C5D-D0F4-477D-8634-7BC715709EF4.png)

![Motion reference (Screenshot 2026-10-29 at 5.20.45 PM)](Attachments/BF5BADAB-0E8E-4751-B840-F74A955C23C5.png)

![Motion reference (Screenshot 2026-10-29 at 5.22.24 PM)](Attachments/856E57B8-4AB8-4BA6-B3A3-3587F807CAE8.png)

![Motion reference (Screenshot 2026-10-29 at 5.22.59 PM)](Attachments/DE0AB16A-6FAD-439E-A78B-FF63C4345703.png)

- The last layer is motion and finish: ease, overshoot, stagger, smear and glow, on a shot whose beats are already right.
- Name the ease for each move and say how long it takes. For eg. "Ease out over 0.4s".
- For pop: Say an overshoot as a number, like 1.12x, then settle to 1.0x. For eg. tiles overshoot to 1.12x, then settle to 1x by 0.42s.
- For stagger: Tiles at one frame apart.
- Put a one-frame smear on very fast moves, and keep a stagger to one gap.
- Smear(fast move): One frame, along the line of travel. (Only on fast moves).
- End with a never list, and say every earlier time stays.
  - No hand cursor.
  - No dissolve.
  - No bold type.
  - No blur past 11 pixels.
 
- vague: Redo the timing too. exact: Keep every time from before.

**Example:**

> "Now motion and finish. Keep every time from before and give each move its character."
>
> - Cursor: still until 0.79 s. Its carry to the drop area (0.79 to 1.33 s) starts slowly, is fastest at 1.04 s, then slows to a stop with no overshoot. At the fastest point add a one-frame smear along its line of travel. From 1.71 to 2.0 s it shrinks away in place.
> - Cards: each shrinks to nothing about its own center in three frames, with blur rising to 10 px.
> - Tiles: each scales up from 0 in place, overshoots to 1.12x at 0.25 s after it starts (ease back.out) and settles at 1.0x by 0.42 s, any early blur clearing. Keep them one frame apart.
> - The word "Drop" in the drop area brightens at 0.54 to 0.58 s and a glint runs right through the phrase until 0.79 s.
> - Headline: each word arrives with a one-frame sideways smear, then is sharp. The whole line starts at 1.39x and shrinks through 1.0x at 3.21 s, and keeps shrinking with no hold.
> - Never: a hand cursor, a dissolve, a headline that slides in as one block, bold type, blur past 11 px. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them."

**Summary:**
> 1. The last layer is motion and finish: ease, overshoot, stagger, smear and glow, on a shot whose beats are already right.
> 2. Name the ease for each move and say how long it takes.
> 3. Say an overshoot as a number, like 1.12x, then settle to 1.0x.
> 4. Put a one-frame smear on very fast moves, and keep a stagger to one gap.
> 5. End with a never list, and say every earlier time stays.

---

### 12. Layer a whole shot

To create a single shot:

- Send a shot in four layers, in order: storyboard, timing, camera and transitions, then motion and finish.
- Look at the named frames after every send, before you send the next.
- If a layer misses, repeat only that layer and name the miss.
- Run the Check once, after the motion and finish layer.

**What each send contains:**

| Send | Layer | Contents |
| --- | --- | --- |
| #1 | Storyboard | Canvas and type in pixels; every object, final size, named. |
| #2 | Timing | A time for every beat; pops and cuts only. |
| #3 | Camera and cut | One camera wrapper; a push in; a zoom cut. |
| #4 | Motion and finish | A named ease on every move; numbers for overshoot; a never list. |

#### Worked example: a 4-second Orbit intro

**Storyboard:**

> Make a 4.0 s, 1920x1080, 24 fps intro for Orbit, a tool that turns one line into a launch video. One sans (Inter), all caps. Set every font size in px and use only 56 and 340. Give each object the id or class in brackets so later messages can point at it. Build the piece as two scenes, each with its own start time and length: [#lines] from 0 to 3.04 s, holding the headline, the keepers and the tiny word, and [#camera] from 3.04 to 4.0 s, holding the huge word and its glow. Build everything now as stills at its final size, including what only shows up later; later messages will move things, not size them. No animation yet. Write every element in the HTML itself; do not use a script to create elements or text. Use one composition and one timeline, with no sub-compositions. Replace the starter's title and its style.
>
> - Ground: near-black navy #05060F, and pure black #000000 from 1.5 s on.
> - The headline [#headline]: "ONE LINE BECOMES YOUR LAUNCH WITH" on one centered line at y 0.50, medium weight, 56 px, the whole line about 0.6 of the frame width. One gradient across the whole line, violet #AB60D0 at the left to pale lavender #F1EAF5 at the right. Each word is its own element [.word] and each letter its own element inside it [.letter], 28 letters in all.
> - The five keepers [.keep], shown as a still: the O of ONE, the I of LINE, the B of BECOMES, the R of YOUR and the T of WITH, white, in their places in the row, with every other letter gone.
> - The tiny word [#tiny]: ORBIT in white at 56 px, centered at x 0.50, y 0.50, each letter its own element [.tl].
> - The hero [#hero], used after 3.04 s: the word ORBIT huge and centered at x 0.50, y 0.50, 340 px, regular weight (not bold), slightly negative tracking, filled with a 45 degree gradient from purple #6C5CE7 at the bottom left to pale #F5E6FC at the top right; its ink about 0.52 of the frame width and its cap height about 0.23 of the frame height. Behind it a soft violet glow [#glow]: a blurred #6C5CE7 pool at about 40% opacity, about 0.7 of the frame width, centered.
>
> Show the stills at these times: the headline at 1.3 s; the keepers at 2.4 s; the tiny word at 2.8 s; the hero and glow at 3.5 s.

**Timing:**

> Now the timing. Use the names already in the piece. Simple appear, disappear and swaps only, each on a single frame: make each thing appear with a one-frame fade from nothing to full, and disappear the same way, so it reads as a pop. No easing yet.
>
> - 0 to 0.21 s: an empty navy frame.
> - The words appear: ONE at 0.21 s, LINE at 0.33 s, BECOMES at 0.58 s, YOUR at 0.79 s, LAUNCH at 0.92 s and WITH at 1.13 s. The whole line is on screen from 1.13 s.
> - 1.50 s: the ground switches to pure black.
> - From 1.50 s the 23 letters that are not keepers leave, one per frame, in reading order; the last one is gone at 2.46 s, leaving only the five keepers.
> - 2.50 s: the keepers disappear and the tiny ORBIT [#tiny] appears at the center.
> - 3.04 s: cut to scene [#camera], the hero and the glow. Hide [#tiny] itself at 3.04 s, so the tiny ORBIT is gone. The hero stays to 4.0 s. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them.

**Camera and transitions:**

> Now the camera and the cut. [#camera], the scene with the hero and the glow, is the camera: zoom that wrapper. The tiny word is not on it.
>
> - 2.79 to 3.04 s: the tiny ORBIT swells from 1.0x to about 1.5x, a push in toward the cut.
> - 3.04 s is a zoom cut: a hard cut, no fade, from the swelling tiny word to the hero. [#camera] starts at 1.8x, so on the first frame after the cut the word nearly fills the width of the frame with only a thin margin each side. It pulls back to 1.0x by 3.62 s, then slowly to 0.94x at 4.0 s. It never holds still. The swell and the pull-back each run at one steady speed for now; the ease comes in the next message. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them.

**Motion and finish:**

> Now motion and finish. Keep every time from before.
>
> - Each word wipes in from left to right over 4 frames, so only a sliver shows on its first frame, and a bright violet band (#BD00EF) runs through it and fades over the next 6 frames. WITH arrives dark plum and settles to pale lavender by 1.45 s.
> - The letters leave in hard one-frame steps, with no fade.
> - The keepers slide together to the center with an ease-out over 0.25 s from 2.50 s and meet as the tiny ORBIT, with no overshoot.
> - The swell from 2.79 to 3.04 s eases in (power3.in), so it speeds up toward the cut.
> - The hero's pull-back from 3.04 to 3.62 s is a strong ease-out (power3.out): fast just after the cut, then slowing.
> - The hero has clean edges and no glow on its letters; the glow stays behind it.
> - Never: a typewriter cursor, letters that fade in, a random cloud of letters, a white flash at the cut, a bold hero, a fade between the tiny word and the hero. Write every tween as its own plain call: a plain number for its start time and plain numbers for its values and ease, with no helper functions, loops or arithmetic in tween calls, so the Check can read them.

**Summary:**
> 1. Send a shot in four layers, in order: storyboard, timing, camera and transitions, then motion and finish.
> 2. Look at the named frames after every send, before you send the next.
> 3. If a layer misses, repeat only that layer and name the miss.
> 4. Run the Check once, after the motion and finish layer.

---

## Part 2: Components of a Video

### 1. The Hook (0-3 Seconds)

- **What it is:** The opening line, visual, or on-screen text that grabs attention and stops the scroll.
- **Why it matters:** If viewers do not stay for the first few seconds, the rest of the video does not matter.
- **Examples:** A bold statement (*"Stop doing this one thing"*), a surprising visual, or calling out a specific problem.
- Further reading: [playplay.com/blog/video-hooks](https://playplay.com/blog/video-hooks/)

### 2. Proof (The Body / Value)

- **What it is:** The evidence, demonstration, or explanation that backs up your hook.
- **Why it matters:** It builds trust and keeps people watching instead of feeling lied to or clickbaited.
- **Examples:** Showing a quick before-and-after result, a customer review, a quick product demo, or data that proves your point.

### 3. The Turn (The Pivot / Story Shift)

- **What it is:** The moment where you shift the perspective, introduce the secret, or connect the proof directly to the viewer's life.
- **Why it matters:** It stops the video from dragging and gives the viewer an "aha!" moment that bridges the information to the solution.
- **Examples:** Saying (*"Here is the exact way to fix it"*), shifting from the problem to your product, or revealing the turning point in a story.

### 4. Call to Action (CTA)

- **What it is:** A clear, direct instruction telling the viewer what to do next.
- **Why it matters:** Viewers need to be told what step to take; otherwise, they just swipe away.
- **Examples:** Asking them to comment a specific word, click the link in bio, share the video, or DM you for a guide.

---

## Part 3: HyperFrames Tutorial

### 1. Create video from the prompt

> @hyperframes
> Build an 8 second 1920x1080 hyperframes billboard (dark bg, accent #2EE045). Fetch the hyperframes logo from the web, draw the logomark as a self-drawing green outline that fades to a faint background watermark, glitch reveal the big logo (70% wide) center frame, then pop in a bold white "for beginner" pill on green with "hyperframes.heygen.com" below. Coding/futuristic vibe - scanline sweeps, drifting code-text texture, breathing logo pulse, fade to black at the end. All motion via GSAP.

### 2. Create video from a website

> @hyperframes Create a 25 second video from "url", bold, cinematic, dark theme.

> Using @hyperframes, make a 30-second site tour from the url....

### 3. Create video from scratch

Upload a logo first.

**Scene one** - a ten-second opening title sequence:

> Make scene one - a ten second opening title sequence with this logo animating in, clean and cinematic.

**Scene two** - a grouped bar chart in the Rendezvous brand:

> Make scene two - a grouped bar chart in the Rendezvous brand, new numbers and revenue side by side for each of the last five years, with value labels that count up smoothly as the bars grow in.

**Scene three** - a 2D world map in the Rendezvous brand:

> Make scene three - a 2D world map in the Rendezvous brand. Bring the map onto the background, then reveal our six locations one by one, each with a location marker. Use the DESIGN.md for the styling.

Locations:

```text
San Francisco (HQ), Austin, London, Berlin, Singapore, Sao Paulo.
```

Then, once all six are in, send a follow-up prompt:

> Add a highlight effect on the London marker to call out that we're seeing significant growth there.

**Scene four** - a testimonial carousel in the Rendezvous brand:

> Make scene four - a testimonial carousel in the Rendezvous brand, using the quotes in testimonials.md. Featured cards pull photos from the faces folder. The scrolling wall pulls images from the testimonial images folder. Featured cards slide in one at a time with a photo, quote, and name. Behind them, a wall of the short one-line quotes scrolls by, softly Gaussian-blurred so it stays in the background.

---

## Part 4: Working with HeyGen

- Connect your agent to HeyGen (login, etc.).
- Select an avatar and voice (cloned or default).
- Using `avatar id: xxx`, `voice id: xxx`, and the avatar V engine, create a video in HeyGen using the script below, written out scene by scene.
- This is one of two versions of the same intro - a front-facing angle and a side-angle version of my avatar, using the same script and the same voice id. Title each render so I can tell them apart.

**Scene 1:**

> "Adding motion graphics, captions, transitions, and VFX in your videos is one of the fastest ways to level up your videos. It instantly elevates your raw footage and content to professional status."

**Scene 2:**

> "But re-shooting the same fifteen seconds until it finally feels right isn't exactly how I want to spend my afternoon."
