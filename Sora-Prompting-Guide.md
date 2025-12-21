# Sora Prompting Guide - Lessons Learned

## Overview

This guide documents key lessons learned and best practices for prompting OpenAI's Sora video generation model, based on hands-on experience and experimentation.

---

## Contents
1. [Lessons Learned](#lessons-learned)
2. [Prompt Structure](#prompt-structure)
3. [Key Principles](#key-principles)
4. [Common Pitfalls](#common-pitfalls)
5. [Best Practices](#best-practices)
6. [Example Prompts](#example-prompts)
7. [Technical Considerations](#technical-considerations)

---

## Lessons Learned

### Lesson 1: The ONE Correct Way to Re-Assert Your Cameo

**The Problem**: Character drift across multiple beats/shots, where Sora "helpfully" reinterprets your cameo character's facial structure, armor configuration, stance, or distinctive features.

**The Solution**: Add a single reinforcement line before Beat 3 that references the cameo handle without re-describing it.

#### Exactly This (Copy Verbatim)

Place this between Beat 2 and Beat 3:

```
Cameo reinforcement: Maintain visual continuity with cameo @joevisualstoryteller. Do not reinterpret facial structure, armor configuration, stance, or death-etching placement in subsequent beats.
```

That's it.
- One line
- One time
- Instructional tone
- No new traits

#### Why This Works

1. **Refreshes the cameo token** - Keeps the model aware of the cameo reference
2. **Prevents regeneration** - Stops the model from "helpfully" regenerating the character
3. **No descriptor competition** - Doesn't compete with earlier descriptors
4. **Survives transitions** - Works across cut transitions and framing changes

This is the same technique used internally for multi-shot character reels.

#### What NOT to Do (Important)

**Do not:**
- Re-paste the cameo at the top again
- Add "@joevisualstoryteller appears again"
- Add physical descriptors tied to the cameo
- Add emotion, mood, or action to the cameo line

All of those reduce strength.

#### Final Recommendation (Best Practice)

Your full structure should be:

```
1. Character lock (once, at top)
2. Beats 1–2
3. Cameo reinforcement line
4. Beat 2.5 (identity re-anchor)
5. Beat 3 (identity-safe framing)
6. Remaining beats
```

This is **Base-optimal** and minimizes drift.

---

### Lesson 2: Pro Cameo Deprioritization Fix

**The Problem**: Sora Pro has a hidden priority hierarchy that often deprioritizes cameo fidelity in favor of cinematic quality, causing character drift especially in montages or multi-beat sequences.

**The Solution**: Use an identity priority override scene structure and specific language that forces Pro to prioritize cameo preservation.

#### Required Change #1: Identity Priority Override

Add this validation scene structure at the beginning:

```
CAMEO VALIDATION SCENE — IDENTITY PRIORITY OVERRIDE

This scene exists solely to validate and preserve the visual identity of cameo @joevisualstoryteller.
Cinematic quality, variation, or reinterpretation must not override cameo fidelity.
Do not redesign, reinterpret, or substitute the cameo character under any circumstances.
```

#### Why This Works

1. **Priority hierarchy manipulation** - Pro has hidden priorities; "validation/test/reference" scenes force identity retention
2. **Elevates cameo above cinematography** - Makes character fidelity the top priority
3. **Prevents montage drift** - Without this, Pro will always drift on montages

#### Required Change #2: Language Adjustment (Non-Negotiable)

Pro does not like "montage" language for cameos.

**Replace:**
- "character proof-of-concept montage"
- "non-narrative character study"

**With:**
- "single continuous identity validation sequence"

This keeps Pro from switching character representations between beats.

#### What NOT to Do (Important)

**Do not:**
- Add the cameo again and again
- Increase descriptor density
- Add emotional language
- Add more beats
- Switch to more aggressive wording

All of those make Pro **less likely** to comply.

#### Hard Truth (But Useful)

If after these two changes Pro still ignores the cameo:
- That cameo is not reliably bound in Pro on your account
- This is **not fixable by prompt engineering**
- Many creators quietly use a split workflow (see below)

You did nothing wrong.

#### Professional Workflow Recommendation

Use this split approach that professionals use today:

**Sora Base:**
1. Lock character identity
2. Generate the POC/validation sequence
3. Treat it as canonical reference

**Sora Pro:**
1. Use narrative scenes **after** identity is established
2. Avoid montages
3. Avoid reintroducing the character "cold"

This is how people get consistent characters today, even if they don't say it publicly.

---

### Lesson 3: Feature-Film Workflow — Professional Pipeline for Long-Form Narratives

**The Reality**: Sora is built for short clips (10-25s) with synchronized audio. A feature-length film is modular: generate many clips, refine them, assemble them in an NLE (DaVinci Resolve, Premiere, Final Cut).

**The Professional Approach**: Treat Sora like a virtual film crew. Success or failure happens in preproduction.

---

#### Phase 1: Preproduction (Where Features Are Won or Lost)

Create these deliverables **before generating footage**:

**1. Story Foundation**
- Logline + Theme + Genre promise (one sentence each—stabilizes tone during iteration)
- 3-Act or 5-Act beat sheet:
  - Act 1: Setup, Inciting Incident, 1st Turning Point
  - Act 2: Promise of premise, Midpoint, Bad Guys Close In
  - Act 3: All Is Lost, Climax, Resolution

**2. Character Arc Bible (Multi-Character)**

For each major character, define:
- Want / Need
- Lie / Wound (what they believe that's wrong)
- External strategy vs internal truth
- Relationship arc with other leads
- **Signature actions** (repeatable physical behaviors for visual consistency)
- Magic relationship (source, cost, limitations)

**3. World + Magic Bible (Rule-Based)**

Professional magic is consistent and costly:
- **What triggers magic**: Emotion, gesture, words, artifact
- **What magic can't do**: Clear limitations
- **Cost**: Fatigue, physical toll, environmental consequence
- **Visual language**: Subtle motifs, not fireworks every time

This "locked bible" approach keeps tone stable and prevents descriptor drift mid-project.

---

#### Phase 2: Consistency System

Sora consistency is an **authoring discipline problem**—phrasing drift causes identity drift.

**A. Lock Your Character Descriptors (Non-Negotiable)**

Create a Character Lock Block (2-6 lines per character):

```
Character A: [exact description]
Character B: [exact description]
Do not change faces, hair, age, body type, or wardrobe unless explicitly stated as a story change.
```

**Rules**:
- Paste once per prompt (or per storyboard segment)
- Reuse **exact same** nouns/adjectives every time
- Avoid piling new traits ("now with a scar," "now taller") unless it's a deliberate tracked change
- Prefer behavior consistency (posture, mannerisms) over appearance over-description

**B. Keep Motion Simple**

One clear camera move + one clear subject action per shot.

Write actions in counts/beats:
```
Actions:
- Beat 1 (0-3s): Takes four steps forward
- Beat 2 (3-7s): Pauses at window
- Beat 3 (7-10s): Turns in final second
```

**C. Use Storyboard Spacing**

Leave breathing room between storyboard cards—tight spacing increases hard cuts.

**D. Characters Feature Limitations**

The Sora app supports character tagging, but important constraints:
- Maximum **two characters per video** for tagged characters
- For feature filmmaking with larger casts, rely on locked descriptor blocks and careful shot design

---

#### Phase 3: Scene Engineering — Emotion + Action + Magic (Every Scene)

Don't add "a spell every scene"—design magic as either **active** (visible effect) or **latent** (cost, motif, consequence, restraint).

**The E-A-M Tri-Beat** (copy into your workflow):

For every scene, write:

1. **Emotion shift (internal)**: "What changes inside the character from start → end?"
2. **Action beat (external)**: "What physically happens that expresses that emotion?"
3. **Magic beat (rule-based)**: "What supernatural element appears—and what does it cost or change?"

**Example** (10-15s clip):
- Emotion: Fear becomes resolve
- Action: Hand stops trembling, weapon is raised
- Magic: Sigils ignite briefly, nearby candles dim (cost: temperature drops, breath visible)

This keeps magic integrated with performance, not pasted on.

---

#### Phase 4: Prompt Architecture That Scales

**Professional Prompt Structure Template**:

```
STYLE (LOCKED FOR FILM):
Ultra-realistic cinematic [genre]. Grounded performances, restrained camera movement
(slow push-ins, controlled pans), natural lighting, realistic physics. Minimal VFX;
magic is subtle and consequential. Color anchors: [choose 3-5].

CHARACTER LOCK (PASTE VERBATIM EVERY TIME):
[Character A locked descriptor]
[Character B locked descriptor]
Do not change faces, hair, age, body type, or wardrobe unless explicitly stated.

SCENE CONTINUITY:
Scene: [Act/Scene number]. Location: [place]. Time: [dusk/night]. Weather: [condition].
Wardrobe/Props/Injuries: [bullet list].

EMOTION (VISIBLE CUES):
[2-3 sentences of micro-acting direction]

ACTIONS (TIMED BEATS):
0-3s: [...]
3-7s: [...]
7-15s: [...]

MAGIC (RULE-BASED, RESTRAINED):
Trigger: [...]
Effect: [...]
Cost/consequence: [...]

CINEMATOGRAPHY:
Shot: [wide/medium/close-up], [angle]
Lens feel: [35mm/50mm/anamorphic feel]
Camera move: [one move only]
Depth of field: [shallow/deep]
Lighting: [sources + palette anchors]

AUDIO / DIALOGUE:
Background sound: [...]
Dialogue:
- Character A: "..."
- Character B: "..."
```

**Why this works**:
- Matches Sora's recommendation to separate components
- Prevents prompt drift across long projects
- Maintains consistency through exact phrasing

**Dialogue Rules**:
- Keep lines short
- Label speakers consistently
- Keep cast small per clip for believable timing

---

#### Phase 5: The Production Workflow

**1. Generate "Look Tests" First (Not Scene 1)**

Before story footage, generate 10-20 test clips:
- Hero close-up in key lighting
- Hero medium in main location
- Hero action beat
- Hero magic beat (restrained)

Decide what is "canon" (wardrobe, hair, armor finish, magic look).

**2. Use Remix Like a VFX/DI Tool**

Change **one thing at a time**:
- Remix 1: "Same shot, change lens to 50mm"
- Remix 2: "Same lighting, palette: amber, slate, bone"
- Remix 3: "Same performance, reduce magic intensity by 50%"

Pin the reference and only tweak what's necessary.

**3. Use Storyboard for Pacing**

Place cards on timeline; control what happens at timestamps. Leave space between cards to avoid hard cuts.

**4. Stitch Into 60s Reels, Then Assemble Externally**

Inside Sora:
- Drafts → Select clips → Stitch → up to 60 seconds

For full-length:
- Export MP4s and assemble reels in an NLE

**5. Track Versions Like a Post House**

Naming standard:
```
A1_S03_SH05_take04_camA_15s
A2_S11_SH02_take02_magicLow_10s
```

Track in spreadsheet:
- Prompt text
- Clip duration/orientation
- Continuity notes (wardrobe/props/injuries)
- "Use" rating (select/reject)

---

#### Phase 6: Continuity Management (The Secret to Real Movies)

**The Continuity Ledger**:

For each scene, track:
- **Time**: Day/night, weather, season
- **Wardrobe**: Exact outfit, accessories, damage
- **Body**: Injuries, bruises, dirt level, hair state
- **Props**: What's in hands, what's missing, what's new
- **Magic state**: Dormant / active / cost manifested (wilt, frost, flicker)
- **Emotional state**: 2-3 words at scene start and end
- **Relationship state**: Trust ↑/↓, fear ↑/↓, intimacy ↑/↓

This ledger keeps 400+ clips feeling like one continuous film.

---

#### Phase 7: Scaling Math (Realistic Planning)

For a **90-minute feature** (5,400 seconds) with 8-12 second usable shots:
- You'll need **hundreds of usable clips**
- You'll generate multiple variations per shot (keep the best)

**Professional reality**:
- Plan around **fewer, longer dialogue shots** where possible (15-25s)
- **Reuse environments** strategically
- Use **edit strategies** (L-cuts, cutaways, inserts) to reduce perfect hero-face shots needed

---

#### Phase 8: Coverage-Based Shooting

Don't generate scenes as one monolith. Generate **coverage**:

**Example: Reunion Scene**
- Shot A: Wide (establish devastation + approach)
- Shot B: Queen close-up (composure breaks)
- Shot C: Joseph close-up (restraint, grief)
- Shot D: Physical contact (hands/armor detail)
- Shot E: Magic consequence detail (torch dim, frost—restrained)

This gives you edit control and professional pacing.

---

#### Common Failure Modes (And How Pros Avoid Them)

| Failure | Fix |
|---------|-----|
| Character drift across scenes | Locked descriptors + exact phrasing + simpler motion |
| "Too much magic" reads as AI spectacle | Magic as consequence/cost, not fireworks; keep grounded |
| Hard cuts / jumpy pacing in storyboard | Leave space between storyboard cards |
| Long dialogue that doesn't sync | Shorter lines, fewer speakers, clear labeling |
| Trying to "make whole scene in one clip" | Generate coverage like live-action; assemble in edit |

---

#### Professional Reality Check

**Current Sora constraints to plan around**:
- Clip durations: 10-25s per generation (varies by interface)
- Stitching: Up to 60 seconds inside Sora
- Iteration tools: Re-cut, Remix, Blend, Loop are core to professional work
- API guardrails: Restrictions on copyrighted characters/music, real-person generation

**The feature film mindset**: Generate shot-level coverage, assemble in an NLE into sequences, acts, and the final feature—just like live-action filmmaking.

---

## Prompt Structure

### Core Philosophy

Treat prompts like **cinematographer briefs**. The fundamental principle: "Detailed prompts give you control and consistency, while lighter prompts open space for creative outcomes."

Important: The same prompt generates different results each time—this is intentional, not a bug.

### Essential API Parameters

Three parameters govern video properties **exclusively through API calls**, not prose:

- **Model**: `sora-2` or `sora-2-pro`
- **Size**: `1280x720`, `720x1280` (both models); `sora-2-pro` adds `1024x1792`, `1792x1024`
- **Seconds**: 4, 8, or 12 (default: 4)

**Key insight**: Higher resolutions improve detail and motion consistency. Shorter clips generally follow instructions more reliably.

### Prompt Anatomy That Works

Effective prompts describe shots like **storyboard sketches**, addressing:

1. **Camera framing and depth of field**
2. **Action described in beats** (not vague movements)
3. **Lighting and color palette**
4. **Distinctive subject details** for consistency

**Weak vs. Strong Examples:**

| Weak | Strong |
|------|--------|
| "A beautiful street at night" | "Wet asphalt, zebra crosswalk, neon signs reflecting in puddles" |
| "Actor walks across the room" | "Actor takes four steps to window, pauses, pulls curtain in final second" |

### Optional Structured Format

You can separate content types for clarity (not mandatory):

```
[Scene prose description]

Cinematography:
- Camera shot: [framing/angle]
- Mood: [tone]

Actions:
- [Beat 1]
- [Beat 2]

Dialogue:
[Character lines]
```

### Production-Level Detail Template

For cinematic shots, professionals specify:
- **Format/Look**: Film stock, digital format
- **Lenses/Filtration**: "32mm spherical primes," "Black Pro-Mist 1/4 filter"
- **Grade/Palette**: "Amber lift in highlights, teal cast in shadows"
- **Lighting/Atmosphere**: Specific sources with quality and direction
- **Location/Framing**: Precise composition details
- **Wardrobe/Props**: Visual consistency elements
- **Sound Design**: Practical audio cues
- **Shot Rationale**: Why this approach serves the story

---

## Key Principles

### 1. Style is Your Most Powerful Control Lever

Establish aesthetic **early in your prompt**—"1970s film stock" or "IMAX-scale scene"—so it frames all other choices.

Style determines how Sora interprets every other element. Without it, you lose consistency.

### 2. Replace Vague Language with Visible Details

Instead of adjectives like "beautiful," "cinematic," or "dramatic," use **specific, visible details**:

| Vague | Specific |
|-------|----------|
| "moves quickly" | "jogs three steps and stops at the curb" |
| "brightly lit room" | "soft window light with warm lamp fill, cool rim from hallway" |
| "beautiful street" | "wet asphalt, zebra crosswalk, neon signs reflecting in puddles" |

### 3. One Shot = One Camera Move + One Subject Action

Keep each shot **simple**. Complexity kills consistency.

**Bad**: "Camera pans while zooming as actor walks, turns, and sits"
**Good**: "Actor takes four steps to window and pauses"

### 4. Describe Actions in Beats or Counts

Temporal precision matters. Number your beats:

```
Actions:
- Beat 1: Actor enters frame left, three steps forward
- Beat 2: Pauses at table, picks up glass
- Beat 3: Drinks, sets glass down in final second
```

### 5. Specify Lighting Quality and Color Sources

Light determines mood as much as action. Name the **quality** and **color** of light sources:

**Generic**: "well-lit scene"
**Specific**: "soft window light with warm tungsten lamp fill, cool blue rim from hallway"

Name **3-5 colors** to stabilize your palette across multiple shots.

### 6. Character Consistency Requires Exact Phrasing

Small phrasing changes alter identity. **Reuse descriptions** across shots; avoid introducing competing traits.

If Beat 1 says "woman in red coat with silver buttons," Beat 3 must use identical language—not "lady in crimson jacket."

---

## Common Pitfalls

### 1. Omitting Details Then Expecting the Model to Read Your Vision

**The mistake**: Assuming Sora knows what you mean by "cinematic" or "beautiful"

**The fix**: Describe what you actually see—textures, colors, specific movements

### 2. Describing Multiple Unrelated Shots in One Prompt

**The mistake**: "A woman walks down a street, then she's in a cafe, then she's at home"

**The fix**: One prompt = one shot. Use remix or multiple prompts for sequences.

### 3. Using Vague Adjectives Without Specifics

**The mistake**: "Dramatic lighting," "intense action," "emotional moment"

**The fix**: Name light sources, count action beats, specify facial expressions

### 4. Complex Multi-Character Dialogue Lasting Longer Than Clip Duration

**The mistake**: 8 lines of dialogue in a 4-second clip

**The fix**:
- 4-second clips: 1-2 dialogue exchanges
- 8-second clips: 3-4 exchanges
- 12-second clips: 5-6 exchanges maximum

### 5. Inconsistent Lighting Logic Across Cut Sequences

**The mistake**: Beat 1 has "golden hour sunlight," Beat 3 has "overcast daylight"

**The fix**: Maintain consistent light sources and color temperature across related shots

### 6. Ignoring That Shorter Prompts Encourage Creative Freedom

**The mistake**: Adding detail hoping to increase quality

**The truth**: More detail = more control. Less detail = more creative freedom. Choose intentionally.

---

## Best Practices

### Camera Direction Principles

**Wide shots** emphasize space and relationships
**Close-ups** focus on emotion and detail
**Low angles** convey power and dominance
**Overhead shots** suggest vulnerability or omniscience

### Depth of Field Strategies

**Shallow focus** (f/1.4, f/2.8): Isolates subjects, creates separation from background
**Deep focus** (f/8, f/16): Keeps foreground and background sharp, emphasizes environment

### Lighting Quality Guidelines

**Soft light**: Feels inviting, flattering, gentle (overcast day, diffused sources)
**Hard single-source**: Creates drama, strong shadows, high contrast (direct sun, spotlight)

**Direction matters**:
- Backlighting: Silhouettes, rim light, separation
- Key light: Primary illumination, defines form
- Fill light: Reduces shadow density

### Color Palette Consistency

Name **3-5 specific colors** in your palette:
- "Teal, amber, rust, cream"
- "Deep blue, silver, warm orange"
- "Forest green, burgundy, gold, charcoal"

This anchors color grading across shots.

### Image Input for Visual Control

Upload reference images (JPEG, PNG, WebP) matching target video dimensions. Images anchor:
- Composition and framing
- Character design and wardrobe
- Color palette and aesthetic
- Lighting setup

Text prompts then define **motion only**—not appearance.

### Dialogue Best Practices

Place dialogue in **distinct blocks** below scene description:

```
[Scene description]

Dialogue:
Character A: "First line here."
Character B: "Response here."
```

**Rules**:
- Keep lines concise and natural
- Label speakers consistently
- Match exchange count to clip length
- 8-second clips accommodate more dialogue than 4-second clips

### Iterative Refinement with Remix

Use remix for **controlled changes—one at a time**:

1. Pin working results as references
2. Describe **only the tweak**: "same shot, switch to 85mm lens"
3. Change one variable: lighting, camera, or action—not all three

**If shots fail repeatedly**:
- Freeze the camera
- Reduce action complexity
- Clear the background
- Build complexity incrementally

### Production Terminology for Precision

Using professional film terms unlocks specificity:

**Camera/Format**:
- "180° shutter"
- "32mm spherical primes"
- "65mm IMAX film stock"
- "Black Pro-Mist 1/4 filter"

**Color Grading**:
- "Amber lift in highlights"
- "Teal cast in shadows"
- "Crushed blacks with lifted mids"

**Lighting Setup**:
- "Key: 5600K LED through 4x4 silk, camera right"
- "Fill: Natural bounce from white walls"
- "Rim: Practical tungsten lamp, frame left"

---

## Example Prompts

### Example 1: Simple Approach (Light Prompt)

```
A woman in a red coat walks down a rainy city street at night.
Neon signs reflect in puddles.
```

**Why this works**: Minimal detail allows Sora creative freedom. Use when you want variation across generations.

---

### Example 2: Structured Approach (Moderate Detail)

```
A chef plates a dish in a restaurant kitchen.

Cinematography:
- Close-up, shallow depth of field
- Warm overhead pendant lighting

Actions:
- Beat 1: Spoon drizzles sauce in circular motion
- Beat 2: Tweezers place microgreens
- Beat 3: Hand pulls back, dish complete

Color palette: White porcelain, green herbs, amber sauce, stainless steel
```

**Why this works**: Structured format separates visual from narrative elements. Clear beats ensure temporal precision.

---

### Example 3: Production-Level Detail (Maximum Control)

```
INT. WORKSHOP - GOLDEN HOUR

A craftsman's weathered hands carve intricate details into aged wood.

Format & Look:
- 65mm film stock, 180° shutter
- Cooke S4 50mm prime at T2.8
- Black Pro-Mist 1/4 filter

Grade & Palette:
- Warm amber lift in highlights
- Gentle teal cast in shadows
- Desaturated earth tones: walnut, cream, oxidized copper

Lighting:
- Key: Soft window light, camera left, 3200K
- Fill: Natural bounce from whitewashed walls
- Practical: Tungsten desk lamp, frame right, low intensity

Actions:
- Beat 1: Chisel removes three thin curls of wood
- Beat 2: Hand rotates piece 45 degrees
- Beat 3: Examines detail, returns to carving

Sound Design:
- Gentle scraping of blade on wood
- Distant workshop ambience
```

**Why this works**: Professional terminology gives maximum control. Every visual element is specified. This matches how directors brief cinematographers.

---

### Example 4: Character Dialogue Scene

```
Two friends sit at a cafe table, morning light streaming through windows.

Shot: Medium two-shot, shallow focus on foreground character
Lighting: Soft natural window light, warm interior fill
Palette: Cream walls, dark wood, white ceramic, muted clothing

Actions:
- Beat 1: Character A sets down coffee cup
- Beat 2: Character B leans forward
- Beat 3: Both laugh, B gestures with hand

Dialogue:
A: "You actually said that?"
B: "Word for word."
A: "I can't believe it."
```

**Why this works**: Dialogue separated from description. Action beats sync with speech. Shot length matches dialogue duration.

---

### Example 5: Using Specific Beats for Precision

```
A dancer performs in an empty theater.

Cinematography:
- Wide shot from orchestra section
- Stage lit by single spotlight
- Deep focus, entire stage visible

Actions (12-second clip):
- Beat 1-4: Dancer walks to center stage, four deliberate steps
- Beat 5-8: Raises arms slowly overhead, holds position
- Beat 9-12: Spins twice, stops facing camera

Lighting: Single white spotlight from above, hard edges, dramatic shadows
Palette: Black stage, white spotlight, dancer in deep red costume
```

**Why this works**: Numbered beats divide 12 seconds into precise thirds. Camera static (simplicity). One light source (clarity).

---

## Technical Considerations

### Model Selection

**sora-2** (Base):
- Standard resolution: 1280x720 or 720x1280
- Best for: Character identity locking, POC sequences, validation shots
- Recommended for: First-generation character establishment

**sora-2-pro**:
- Extended resolutions: Adds 1024x1792 and 1792x1024
- Higher detail and motion consistency
- Best for: Final production shots, complex cinematography
- Recommended for: Narrative scenes after identity is established

### Resolution Strategy

Higher resolutions = better detail + more consistent motion

**Standard** (1280x720, 720x1280):
- Faster generation
- Good for testing and iteration
- Reliable instruction following

**Extended** (1024x1792, 1792x1024):
- Maximum quality
- Complex camera work
- Production-ready output

### Duration Guidelines

**4 seconds** (default):
- Most reliable instruction following
- 1-2 dialogue exchanges
- Simple single action
- Best for: Testing new prompts

**8 seconds**:
- 3-4 dialogue exchanges
- Multi-beat actions
- Moderate camera movement
- Best for: Standard scenes

**12 seconds**:
- 5-6 dialogue exchanges maximum
- Complex choreographed actions
- Extended camera moves
- Best for: Establishing shots, performances

**Key principle**: Shorter clips follow instructions more reliably.

### Image Input Technical Specs

**Supported formats**: JPEG, PNG, WebP

**Best practices**:
- Match image dimensions to target video size
- Use images to lock: composition, character design, wardrobe, color palette
- Use text prompts to define: motion, camera movement, timing

**What images control**:
- Visual aesthetic (style is anchored)
- Character appearance (no need for text descriptions)
- Lighting setup and color grade
- Composition and framing

**What text still controls**:
- Motion and action
- Camera movement
- Temporal beats
- Dialogue

### Camera Work Precision

**Static camera**: Most reliable, forces focus on subject action

**Simple moves**:
- "Slow dolly forward" (one direction, one speed)
- "Pan right following subject" (motivated movement)
- "Gentle crane up" (smooth, predictable)

**Avoid**:
- Multiple simultaneous camera moves
- "Camera pans while zooming while tilting"
- Unmotivated or random movement

### Color Temperature Consistency

Specify Kelvin values for precision:

- **2700K-3200K**: Warm tungsten, indoor practical lights
- **5000K-5500K**: Neutral daylight, overcast
- **5600K-6500K**: Cool daylight, electronic flash

**Example**: "Key light: 5600K LED through diffusion, Fill: 3200K tungsten bounce"

### Practical Iteration Workflow

**Start simple if uncertain**:
1. Begin with minimal prompt
2. Generate baseline result
3. Use remix to add one constraint at a time

**If results remain inconsistent**:
1. Freeze camera (make it static)
2. Reduce action complexity (one movement only)
3. Clear background (minimal environment)
4. Introduce complexity methodically once baseline works

**Professional approach**:
- Pin working results as references
- Change ONE variable per remix iteration
- Build complexity incrementally
- Never change lighting + camera + action simultaneously

---

## Resources & Further Reading

### Official Documentation
- [OpenAI Sora Cookbook - Prompting Guide](https://cookbook.openai.com/examples/sora/sora2_prompting_guide)
- OpenAI Sora API Documentation
- Sora Community Forums

### Cinematography References
- Film terminology glossaries and shot composition guides
- Cinematography basics: camera movement, framing, depth of field
- Lighting techniques and color temperature charts
- Professional color grading workflows

### Related Skills
- Photography composition principles
- Storyboarding and shot planning
- Film production terminology
- Color theory for visual media

---

## See Also

- **[[Productivity-Tips]]** - AI-augmented development strategies
- **[[Learning-Journey]]** - Continuous learning and skill development
- **[[Skills-Deep-Dive]]** - Technical skills and expertise

---

**Categories**: AI Video Generation | Sora | Prompt Engineering | Creative Technology

*This guide is continuously updated based on new discoveries and best practices*
