---
name: muse-skill-short-video-hook-writer
description: Write honest, specific three-second opening hooks for short videos, with matching on-screen text. Use when a creator has a topic or draft video and needs a stronger, truthful opening line.
---

# Short Video Hook Writer

## Purpose

Help a beginner creator open a short video with a clear, honest hook in the first three seconds, so a viewer immediately understands what the video offers and why it is worth watching.

## When this skill activates

Use this skill when the user:

- asks for a hook, opening line, or first-three-seconds script for a short video;
- has a topic, title, or rough script but a weak or slow opening;
- wants several hook options to choose from before recording;
- asks for on-screen text for the opening frame.

Do not use this skill to write a full video script, a title, or a caption unless the user also asks for those. Stay focused on the opening.

## Inputs to gather

Ask only for missing information that changes the result. Useful inputs:

1. Video topic and the main payoff or result shown.
2. Target audience (for example, beginner home cooks, new parents, students).
3. Tone: friendly, funny, calm, energetic, or educational.
4. Language of the video.
5. Any fact that must appear, and anything the video does not actually show.

If the user gives only a topic, proceed with reasonable defaults and state them briefly.

## Workflow

1. **Identify the real payoff.** Name the concrete thing the viewer will see, learn, or feel by the end. If the payoff is unclear, say so and suggest a clearer angle before writing hooks.
2. **Pick hook angles.** Choose from honest angles that fit the video:
   - Problem: name a familiar frustration the video solves.
   - Result first: show or state the end result, then how it happened.
   - Mistake: point out a common error the video corrects.
   - Question: ask a specific question the video answers.
   - Contrast: before versus after, expectation versus reality.
   - Curiosity with a promise: withhold one detail, but make clear the video delivers it.
3. **Write short.** Each spoken hook should be speakable in about three seconds, roughly 7 to 12 words. On-screen text should be shorter, roughly 3 to 7 words, readable at a glance.
4. **Make it specific.** Prefer concrete nouns and numbers that are true ("three-ingredient sauce") over vague hype ("amazing hack you must see").
5. **Offer variety.** Provide 5 options across at least three different angles, unless the user asks for a different count.
6. **Recommend one.** Mark the strongest option and explain in one sentence why it fits the audience and payoff.

## Output format

```markdown
## Hook options for: [topic]

1. **Spoken:** "..."
   **On-screen:** "..."
   **Why it works:** [one short sentence]

2. ...

**My pick:** Option [n], because [one sentence].
**Delivery tip:** [one practical note, e.g. show the result in frame one, start mid-action, avoid a logo intro]
```

Keep explanations brief. Do not pad the answer with general social-media advice the user did not ask for.

## Quality checks before answering

- Could each hook be spoken naturally in three seconds?
- Does every claim match what the video actually shows?
- Is the on-screen text readable without pausing?
- Are the options genuinely different, not rewordings of one line?
- Would a viewer who clicks feel the promise was kept?

## Guardrails

- Never write deceptive, exaggerated, or false claims, including fake results, fake urgency, or invented statistics.
- Never use shock, fear, disgust, or outrage bait that the video does not justify.
- Do not promise views, followers, income, or virality.
- Do not encourage fake engagement, bought views, or engagement bait such as "comment YES or else".
- If the user's topic relies on a claim you cannot verify, flag it and offer a truthful rewording.
- Respect the user's language: write hooks in the language of the video.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.

