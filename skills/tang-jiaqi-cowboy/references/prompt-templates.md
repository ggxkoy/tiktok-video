# Prompt Templates

## Text-to-Video: Single Clip

```text
9:16 vertical smartphone video, nighttime Chinese urban riverside promenade, a young man matching the provided reference subject wears a black cowboy hat, black fitted top, black leather jacket, black boots, and earbuds. He puts on the hat and earbuds like an identity ritual, sucks in his cheeks and opens his eyes wide, then a Hitchcock zoom / dolly zoom makes the scene feel like entering a parallel world. Direct phone flash lights his face and jacket while colorful landmark lights stay behind him. He walks with restrained sigma pride, slightly smug but controlled, realistic handheld social-media video texture, 5 seconds.

Negative prompt: desert cowboy, horse, saloon, ranch, sepia western film, studio fashion shoot, over-smoothed skin, extra fingers, distorted face, warped hat brim, unreadable logo, heavy motion blur.
```

## Image-to-Video: Preserve Subject

```text
Use the source image as the exact subject and wardrobe reference. Preserve the face, black cowboy hat, black top, black leather jacket, and overall silhouette. Animate as a vertical 9:16 handheld night street clip: the subject puts on earbuds and adjusts the cowboy hat as a sigma-man identity ritual, sucks in cheeks and opens eyes wide, then the camera performs a Hitchcock zoom into a parallel-world night promenade. Direct phone-flash lighting on the subject, dark city background, neon landmark lights in the distance. Realistic phone-video motion, 4-5 seconds.

Negative prompt: changing identity, changing hat shape, changing outfit color, desert western setting, studio background, exaggerated dance, cartoon style, plastic skin, face distortion.
```

## Shot List Batch

1. Identity ritual: close-up of hands putting on earbuds, then black cowboy hat, direct flash, serious self-initiation mood.
2. Signature face: sudden close-up, cheek-suck and wide eyes, black hat brim dominating the frame.
3. Parallel-world entry: Hitchcock zoom / dolly zoom from face to neon city landmark, reality feels warped.
4. Smug cowboy walk: side follow shot, black hat and leather jacket, restrained but visibly proud gestures.
5. Help moment: a girl needs help; he steps in immediately and solves it without hesitation.
6. Solitary exit: he leaves alone after helping, no reward, no explanation, jacket moving in the night wind.
7. Dance release: after leaving, he performs a short proud dance, expressing suppressed joy, self-discipline, and sigma pride.

## Chinese Short Prompt

```text
竖屏9:16手机夜景视频，唐佳琪牛仔风格，本质是“西格玛男人的自我修养”。参考人物戴黑色宽檐牛仔帽、可选黑框眼镜，穿黑色高领、黑皮衣、黑靴子，先戴上帽子和耳机，像完成身份启动仪式；随后吸脸颊、眼睛睁大，做出标志性表情；镜头用希区柯克变焦，让观众像穿越到平行世界。进入平行世界后，他以城市牛仔姿态克制地嘚瑟，在女生需要帮助时毫不犹豫伸出援手；完成帮助后挥一挥衣袖独自离开，最后因为压不住内心的快乐与骄傲，跳一段短舞表现自律和骄傲。背景是广州塔彩虹灯光与珠江夜景，手机闪光灯直打，真实手持短视频质感。

反向：荒漠西部片、马、酒馆、套索、复古棕黄色调、影棚写真、过度磨皮、脸部变形、帽檐畸形、动作过猛。
```

## Platform-Specific Notes

Adapt the prompts above to each generator. The wardrobe, narrative, and negative
list stay constant; only phrasing, controls, and length change.

- **即梦 / Jimeng (Seedance engine):** Accepts long Chinese prompts well. Lead with
  the subject and wardrobe, then one camera move per generation. Set 9:16, 5s,
  and reuse a seed once a look is good. For likeness, use 图生视频 (image-to-video)
  with a user reference frame rather than text-only.
- **Seedance (ByteDance):** Same engine as Jimeng; keep one dominant motion verb.
  Strong with the Hitchcock/dolly-zoom beat — name it explicitly ("dolly zoom,
  background compresses"). 5-10s segments, stitch in edit.
- **可灵 / Kling:** Use image-to-video with "Motion Brush"/camera-control for the
  follow walk and the zoom. Keep the prompt short; Kling overcooks long prompts.
  Good for the dance beat — describe rhythm, not choreography.
- **Runway (Gen-3/Gen-4):** Write in English, image-to-video, short imperative
  motion ("subject walks toward camera, handheld, slight push-in"). Use the camera
  controls for the zoom instead of describing it in text. 5-10s, upscale after.
- **Midjourney (stills only, for image-to-video source frames):** Generate the
  hat/face/jacket keyframes, then feed them to a video model. Append
  `--ar 9:16 --style raw`. Example:
  `young man, black wide-brim cowboy hat, optional black-framed glasses, black
  turtleneck and black leather jacket, direct on-camera flash, Guangzhou Canton
  Tower rainbow lights behind, wet night promenade, handheld phone-photo look,
  cheek-suck wide-eye expression --ar 9:16 --style raw`.

## Batch Variations

When asked for a batch, change exactly one dimension per item and keep the rest
fixed so the set stays recognizable:

- Location: Canton Tower base / Liede Bridge / Haixinsha promenade / metro exit / skyline overlook.
- Camera move: low-angle boot step-in / side follow / front follow push-in / Hitchcock zoom / orbit.
- Action: hat-and-earbud ritual / signature face / help moment / solitary exit / dance.
- Mood: calm-cold / playful-smug / triumphant after helping.
