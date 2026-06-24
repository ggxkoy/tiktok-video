---
name: tang-jiaqi-cowboy
description: Produce Tang Jiaqi cowboy-style vertical video material — prompts, shot lists, image-to-video directions, and full timed edits with music and caption hooks. Use when the user asks for 唐佳琪牛仔, 唐佳琪风格视频素材/短视频, black cowboy hat night-street clips, or prompt engineering for Jimeng/即梦, Seedance, Midjourney, Kling/可灵, Runway, or similar video/image generation tools based on this reference style.
---

# Tang Jiaqi Cowboy

## Purpose

Create short-form vertical video prompts that reproduce the recognizable "唐佳琪牛仔" mood from the bundled reference: a sigma-man self-cultivation arc where cowboy styling is only the outer costume, and the real structure is identity ritual, parallel-world transition, restrained heroism, solitary exit, and proud self-disciplined dance release.

Do not invent personal biography or claims about Tang Jiaqi. If exact likeness is requested, ask for or use user-provided reference images/video and describe it as "matching the provided reference subject" rather than fabricating identity details.

## Core Workflow

1. Identify the requested output: single prompt, shot list, image-to-video prompt, storyboard, full timed edit, or batch variations.
2. Load `references/style-guide.md` for the narrative kernel, visual grammar, motion language, wardrobe, environment, and avoid-list.
3. Load `references/prompt-templates.md` when the user needs ready-to-copy prompts, including the platform-specific notes for Jimeng/即梦, Seedance, Kling/可灵, Runway, and Midjourney.
4. Load `references/edit-and-audio.md` when the user wants a finished video: assembly timeline, music/BPM, sound design, on-screen hook text, hashtags, and export settings.
5. If the user provides new reference media, prioritize it over bundled assets and update the prompt to match the new subject, location, wardrobe, or camera behavior.
6. Deliver concise prompts in Chinese by default unless the user asks for English or a specific platform language.

## Style Anchors

Always preserve these anchors unless the user asks for a variation:

- Sigma-man self-cultivation story logic: self-initiated identity ritual, inner pride, controlled emotional release, and solitary coolness.
- Cowboy styling is an external manifestation, not the essence.
- Vertical 9:16 smartphone video, short social clip energy.
- Night exterior in a Chinese urban landmark or riverside promenade.
- Black cowboy hat as the first-read silhouette.
- Dark leather jacket or dark structured outer layer over a black top.
- Harsh phone-flash or small on-camera light on the subject, with darker background.
- Handheld camera, quick reframing, low-angle details, and subject walking or posing with restrained swagger.
- Neon/rainbow city lighting, wet pavement or reflective ground when useful.
- Signature action beats: hat/earbud ritual, cheek-suck and wide-eye expression, Hitchcock zoom or dolly-zoom transition, smug parallel-world cowboy behavior, decisive help for a girl, solitary exit, then dance as suppressed joy and pride.

## Output Rules

- For text-to-video, include subject, wardrobe, location, camera movement, lighting, duration, aspect ratio, and negative prompt.
- For image-to-video, separate "source image interpretation" from "motion instruction" so the model does not redesign the subject.
- For batches, vary one major dimension at a time: location, camera move, action, or mood.
- Keep prompts specific but not overloaded. Prefer one clear camera action per shot.
- Avoid generic Western desert cowboy imagery unless explicitly requested; this style is urban-night cowboy, not ranch/desert cowboy.
- When generating a full sequence, preserve the narrative order: ritual -> signature face -> parallel-world transition -> swagger -> help -> exit -> dance release.
- For a finished video, also deliver the audio direction (BPM/genre, drop placement), a first-second hook line of on-screen text, and platform hashtags — visuals alone are not a TikTok deliverable.

## Quality Checklist

Before returning a finished prompt set or edit, confirm:

- The hat silhouette and flash-lit face read within the first second.
- The Hitchcock/dolly zoom marks the parallel-world transition, not a random cut.
- The signature cheek-suck wide-eye face is present and treated as a deliberate beat.
- The help -> solitary exit -> dance arc is intact and in order.
- A negative prompt blocks desert/Western, sepia grading, studio gloss, and face/hat distortion.
- For full edits: music drop aligns with the zoom and the dance; a hook line and hashtags are included.

## Bundled Assets

- `assets/reference-video.mp4`: original reference clip supplied by the user.
- `assets/reference-frame-01.jpg` to `assets/reference-frame-05.jpg`: extracted reference frames for quick visual inspection.
- `assets/contact-sheet.jpg`: 6x5 grid of frames across the clip for fast overall-style review.
