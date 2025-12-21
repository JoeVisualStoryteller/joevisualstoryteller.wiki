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

## Prompt Structure

### Essential Elements

A well-structured Sora prompt should include:

1. **Subject/Main Focus**: What is the primary element of the scene
2. **Action/Movement**: What is happening or how things are moving
3. **Environment/Setting**: Where the scene takes place
4. **Style/Aesthetic**: Visual style, cinematography, or artistic direction
5. **Technical Specs**: Camera movement, lighting, shot type (optional)

### Template Format

```
[Subject] [performing action] in/at [environment/setting],
[visual style/aesthetic], [camera movement], [lighting conditions]
```

---

## Key Principles

### 1. Specificity is Crucial

**Less Effective**:
- "A person walking"

**More Effective**:
- "A woman in a red coat walking confidently down a rain-slicked city street at dusk"

### 2. Cinematic Language

Using film industry terminology improves results:
- Camera angles: "low angle shot", "aerial view", "close-up"
- Movement: "dolly zoom", "pan left", "tracking shot"
- Lighting: "golden hour", "rim lighting", "dramatic shadows"

### 3. Temporal Consistency

- Maintain consistent motion and physics throughout
- Avoid conflicting temporal descriptions
- Be clear about sequence if multiple actions occur

---

## Common Pitfalls

### 1. Over-Complication
- **Problem**: Too many elements competing for attention
- **Solution**: Focus on 2-3 main elements maximum

### 2. Vague Descriptions
- **Problem**: Generic terms like "beautiful" or "nice"
- **Solution**: Use specific descriptors: "pastel colors", "art deco architecture"

### 3. Contradictory Instructions
- **Problem**: "Fast-paced slow-motion" or "bright darkness"
- **Solution**: Choose one clear direction per attribute

### 4. Ignoring Physics
- **Problem**: Unrealistic motion or spatial relationships
- **Solution**: Consider real-world physics and movement

---

## Best Practices

### Do's ✓

1. **Start with strong verbs**: "soaring", "cascading", "gliding"
2. **Use reference styles**: "in the style of Wes Anderson", "like a nature documentary"
3. **Specify duration implications**: "slow reveal", "sudden movement"
4. **Include atmospheric details**: "misty morning", "neon-lit night"
5. **Define perspective clearly**: "first-person view", "bird's eye perspective"

### Don'ts ✗

1. **Avoid ambiguity**: Don't leave room for interpretation on key elements
2. **Don't mix too many styles**: Stick to a cohesive aesthetic
3. **Avoid abstract concepts**: Focus on visual, describable elements
4. **Don't neglect scale**: Specify size relationships when important

---

## Example Prompts

### Example 1: Nature Scene
```
A majestic bald eagle soaring over a misty mountain valley at sunrise,
wings outstretched catching golden light, aerial tracking shot following
the bird's graceful flight path, cinematic nature documentary style,
4K quality with shallow depth of field
```

### Example 2: Urban Environment
```
A skateboarder performing a kickflip down a concrete staircase in an
empty urban plaza at dusk, slow-motion capture at 120fps, low angle
shot emphasizing height and technical skill, purple and orange sunset
backlighting, gritty street photography aesthetic
```

### Example 3: Abstract/Artistic
```
Colorful ink drops dispersing in crystal clear water, swirling and
mixing to create abstract patterns, extreme close-up macro shot,
high-speed camera capturing fluid dynamics, studio lighting against
black background, vibrant blues, purples, and golds
```

### Example 4: Character-Focused
```
An elderly craftsman carefully carving intricate details into a
wooden sculpture in a sunlit workshop, dust particles visible in
beams of light streaming through windows, close-up on weathered hands
and focused expression, warm earth tones, documentary photography style
```

---

## Technical Considerations

### Resolution & Quality
- Always specify desired quality: "4K", "HD", "cinematic quality"
- Mention aspect ratio if important: "16:9", "vertical format"

### Duration Awareness
- Sora generates short clips (typically under 1 minute)
- Structure prompts for complete action within time constraint
- Consider what can realistically happen in 10-30 seconds

### Lighting & Color
- Be specific about lighting: "soft diffused light", "harsh overhead lighting"
- Color palettes help: "warm autumn colors", "cool blue tones", "monochromatic"

### Motion & Camera Work
- Static vs. dynamic: Specify if camera moves or stays fixed
- Speed of motion: "gentle drift", "rapid pan", "slow zoom"
- Stability: "handheld camera shake" vs. "smooth gimbal movement"

---

## Advanced Tips

### 1. Layering Details
Build complexity gradually:
- Base layer: Subject + action
- Middle layer: Environment + style
- Top layer: Technical specs + atmosphere

### 2. Reference Combination
Mix reference styles effectively:
- Film directors for overall aesthetic
- Photography styles for framing/composition
- Art movements for color/mood

### 3. Emotional Tone
Include emotional context:
- "Serene and peaceful"
- "Tense and dramatic"
- "Whimsical and playful"

---

## Iteration Strategy

### Refinement Process

1. **Start Broad**: Begin with basic concept
2. **Analyze Output**: Identify what works and what doesn't
3. **Add Specificity**: Layer in details where needed
4. **Remove Conflicts**: Eliminate contradictory elements
5. **Polish**: Fine-tune technical and aesthetic details

### A/B Testing Elements
- Test different camera angles with same scene
- Vary lighting conditions
- Experiment with pacing (slow vs. fast)
- Try different style references

---

## Lessons Learned Summary

### Top 10 Takeaways

1. Specificity beats length - focused prompts outperform verbose ones
2. Cinematic language significantly improves output quality
3. Physical realism matters - respect real-world physics
4. Lighting and atmosphere are as important as subject matter
5. Camera movement should complement the action
6. Style references provide strong guidance
7. Less is more - limit to 2-3 main focus points
8. Temporal consistency is crucial for believable motion
9. Technical specifications enhance professional quality
10. Iteration and refinement are essential

---

## Resources & Further Reading

### Recommended References
- Film terminology glossaries
- Cinematography basics
- Photography composition guides
- Color theory for filmmakers

### Community Resources
- OpenAI Sora documentation
- Video generation communities and forums
- Professional filmmaker insights

---

## See Also

- **[[Productivity-Tips]]** - AI-augmented development strategies
- **[[Learning-Journey]]** - Continuous learning and skill development
- **[[Skills-Deep-Dive]]** - Technical skills and expertise

---

**Categories**: AI Video Generation | Sora | Prompt Engineering | Creative Technology

*This guide is continuously updated based on new discoveries and best practices*
