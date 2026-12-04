# Все запросы к Claude по порядку (дословно из статьи)

Модель в статье: Claude Fable 5.2 (`/supercomputer?model=anthropic/claude-fable-5-2`) + Higgsfield MCP.

---

## Шаг 1. 2D-эксплейнер

### 1.0 Первый запрос (только картинка)
```
Make me a code-based 2D motion explainer with characters. It's for a life insurance company; the company is made up, so come up with a name yourself. Write the script, direct it and animate it yourself; a little humour in the script is welcome. 30 seconds long.
Style: flat illustration built from simple rounded shapes, no outlines, with soft gradients and grainy shadows. The characters are simple and friendly.
Colours: purple, yellow, and green, with orange as an accent; a light background, like paper with a fine grid.
Motion: lively and smooth, no hard cuts — shapes flow from one scene into the next, elements pop in with a slight bounce, and there is time to read the text.
No sound for now: send me the picture-only video first, we'll add sound after my notes. Don't ask questions: if something is missing, decide for yourself.
```

### 1.1 Персонажи в Soul 2.0
```
Same story, but the characters don't work for me. Generate them through the Higgsfield MCP, in Soul 2.0: they should look hand-painted, with real body proportions, all in one style. Show me the options first, so I can pick. Then build the video around the ones I pick, and animate the hands and the head turns frame by frame, everything else smooth. Make the headings look handwritten. Then add a lively voice-over and background music through Higgsfield.
```

---

## Шаг 2. Подкаст → Reel

Вложения: сырая запись подкаста + одно видео-референс стиля.

### 2.0 Первый запрос (всё сразу — неудачно)
```
Turn the footage into a vertical Reel, adding motion graphics to match the words. Add additional camera angles using Seedance 2.5 through the Higgsfield MCP to make the video more dynamic. One of them is a camera turn from one speaker to the other, when the second one starts talking. Improve what's already there: pick the angles and the camera moves yourself. Then add text motion graphics on top, in code. I attached a video from the Higgsfield Instagram as a visual reference. Make the text in that style, with the colors flowing from white to pink like in the reference, and show the key words, not subtitles. Keep my raw recording in the bottom half and put the new version on top. Add sound effects, and finalize it in 4K.
```

### 2.1 Переделка в два этапа
```
The angles got lost. Let's do it differently, in 2 stages.
STAGE 1 · ANGLES ONLY
Generate only the camera angles first, with no motion graphics on top. Add a wide top shot with some room around us, and a wide shot from behind the back of the one in glasses, a little from the side.
Make them 480p drafts, not 4K. Show me the angles, and I'll tell you which ones are okay.
Regenerate the angles I approve in 4K through Seedance 2.5 using a prompt. Show me the new takes before you add the text. No upscaling.
STAGE 2 · TEXT ON TOP
Only after that, add the text motion graphics, in code. It came out like subtitles again. Show the key words, closer to the meaning of what is said. Set the type in Space Grotesk, remove the shadows on the text, and make the motion more dynamic and smoother.
Just the input at the bottom and the output on top, with no extra text.
```

### 2.2 Ответы-одобрения
```
Both angles are okay. Regenerate them in 4K.
```
```
The 4K takes look good. Add the text.
```

---

## Шаг 3. 3D-реклама продукта в коде (игровая мышь)

### 3.0 Первый запрос (30 с)
```
I need a code-based 3D motion piece: a product film for a fictional brand that makes gaming mice. Everything is made in code — no stock footage and no generated video. Come up with the brand name, the model name and the logo yourself: the logo should be sharp and angular, in the spirit of esports brands, with no resemblance to any existing one. Write the script and direct it yourself.
The product: a gaming mouse, matte black, with pink lighting. Pink is the only colour in the film, and it exists only as light. The glow has to feel alive: a soft halo, a pink pool of light on the desk under the mouse, a reflection in the glossy black surface. Nothing should blow out to white. Everything else is strict monochrome on black.
Length 30 seconds, 1920×1080, 60 frames per second. No voiceover. The film ends on a pack shot with the logo.
The camera has to impress; there should be no static scenes. I want depth of field, real motion blur, and hard cuts exactly on the beat.
Graphics over the picture: thin technical lines, small captions in a monospaced font, large light numerals. Captions are anchored to the object and never leave the frame.
Sound: Generate the sound design and the background music through the Higgsfield MCP. The sound design is effects only, no voice. Every sound sits exactly on its own event in the picture; no background beds "for atmosphere". The music is dark, minimal and electronic: a low drone, sparse accents on the cuts, no melody and no drums. Put the edit on its grid. The music must be clearly quieter than the effects. Before generating, show me the cost in credits and wait for my "yes". Conform the generated sound to the picture: sharp sounds must land on their events within one frame.
Check the result yourself: a contact sheet, frames on the cuts and inside short events, sound-to-picture sync, loudness. Send me the finished MP4 and tell me briefly what you could not judge by ear and by eye. Work fast: a working version first, polish afterwards.
```

### 3.1 Правки по монтажу
```
The start is good. Here is what I want changed.
CAMERA
Replace the scene at 6 seconds with a more interesting camera move: a speed ramp, where the camera tears in, hangs almost still, and tears away. Add 2 more speed ramps in other scenes, so that after second 5 they alternate: a speed ramp, a calm move like in this version, a speed ramp again, a calm move again. These notes are about the camera, to make the film impressive.
SEE-THROUGH MOUSE
Put the shots with the see-through mouse on a black background. So the drawing is a white line, not a black one, and the inside has to be readable.
LENGTH
Start the film at 0:03, so we cut the first scene. Then go up to second 16, and after the scene with the clicks go straight to the pack shot with the logo. It should come out at about 20 seconds.
SOUND
Don't change the background music. Generate a better sound design through Higgsfield, in Seedance 2.5. Before generating, show me the cost in credits and wait for my "yes".
```

### 3.2 Сводный запрос (первый запрос с уже встроенными правками)
```
I need a code-based 3D motion piece: a product film for a fictional brand that makes gaming mice. Everything is made in code — no stock footage and no generated video. Come up with the brand name, the model name and the logo yourself: the logo should be sharp and angular, in the spirit of esports brands, with no resemblance to any existing one. Write the script and direct it yourself.
The product: a gaming mouse, matte black, with pink lighting. Pink is the only colour in the film, and it exists only as light. The glow has to feel alive: a soft halo, a pink pool of light on the desk under the mouse, a reflection in the glossy black surface. Nothing should blow out to white. Everything else is strict monochrome on black.
Length about 20 seconds, 1920×1080, 60 frames per second. No voiceover. The film ends on a pack shot with the logo.
The camera has to impress; there should be no static scenes. I want depth of field, real motion blur, and hard cuts exactly on the beat. Use speed ramps, where the camera tears in, hangs almost still, and tears away. After second 5 they alternate: a speed ramp, a calm move, a speed ramp again, a calm move again.
Put the shots with the see-through mouse on a black background. So the drawing is a white line, not a black one, and the inside has to be readable.
Graphics over the picture: thin technical lines, small captions in a monospaced font, large light numerals. Captions are anchored to the object and never leave the frame.
Sound: Generate the sound design through Higgsfield, in Seedance 2.5, and the background music through the Higgsfield MCP. The sound design is effects only, no voice. Every sound sits exactly on its own event in the picture; no background beds "for atmosphere". The music is dark, minimal and electronic: a low drone, sparse accents on the cuts, no melody and no drums. Put the edit on its grid. The music must be clearly quieter than the effects. Before generating, show me the cost in credits and wait for my "yes". Conform the generated sound to the picture: sharp sounds must land on their events within one frame.
Check the result yourself: a contact sheet, frames on the cuts and inside short events, sound-to-picture sync, loudness. Send me the finished MP4 and tell me briefly what you could not judge by ear and by eye. Work fast: a working version first, polish afterwards.
```

### 3.3 Бонус: умные очки как настоящая 3D-модель
Вложение: одна картинка продукта. Заменить текст в квадратных скобках.
```
Make a “Code Base Product Motion” product film for [product: OKO ONE smart shield glasses].
All animation must be made with code (Three.js, frame-by-frame render in a headless browser, encoded to mp4). No AI video generation.
MODEL REFERENCE
I’m attaching an image of the product: [image].
1. Use Higgsfield to generate the other views of the same object: front, side, top, back, three-quarter back.
2. Build the 3D model in code as one continuous smooth surface (a loft along a spline), with no flat facets or hard corners.
3. Show me a sheet with 8 views and a comparison “reference on top / model below” from the same angles. Do not render the film until I approve the model.
Body: matte black #1C1C1C. Lens: neutral black mirror, no colour tint.
LOOK
- Backdrop: monochrome grey-to-white gradient. In some scenes the backdrop goes to black.
- Lighting: studio softboxes that read as reflections; the light changes from scene to scene. No bloom, no glow halos.
- No reflective surface under the product, only a soft shadow.
- Compositing: depth haze, shallow depth of field, filmic S-curve, light sharpening, grain, moderate vignette.
EDIT — 20 seconds, 16:9, 1080p, 30 fps
1. Assembly (about 2.5 s): the film opens on the product taken apart; the parts land in place one after another, each with a label.
2. Low angle from below on the lens and the nose cut-out.
3. Tumble from the back to a front three-quarter view.
4. X-ray: a scan passes across the body and reveals the internals.
5. The side camera taken apart along its axis: cover glass, bezel, lens elements, barrel, sensor, board.
6. Dark scene: a band of light travels down the side and the engraved logo flares as it passes.
7. Dark scene: the whole inner face of the lens is an LED panel; it lights up white through a fine mosaic, with the interface on top.
8. Dark scene: two pairs of glasses fly past, one over the other.
9. Cloner: a twisted column, a grid with a wave of flips, a ring that winds back into a single product.
10. Final front-on shot, then the title “[name]” set in Redaction Bold on black.
MOTION
- Cuts are speed ramps: motion accelerates into the cut and the next shot carries it on.
- Rotations follow “accelerate – slow down – accelerate”.
- Everything moves in one direction; no reversals and no bounce. Parts settle with a smooth deceleration.
EFFECTS
- Blob tracking (boxes with ids and coordinates, joined by a line) on the tumble, the fly-past and the cloner.
- Colour inversion in short bursts of 2–4 frames, only on hits: the last part landing, the start of the tumble, the camera bursting apart, the first LED tile, the cut into the cloner grid, the final shot.
SOUND
Use Higgsfield to generate an original 20-second instrumental track (dark minimal electronic, about 120 BPM, hits on the cuts) and SFX: a whoosh on each cut, an impact on each inversion, digital noise on the mosaic, mechanical sounds on the assembly and the take-apart. Mix them with the video on the cut timings.
DELIVERABLE
An mp4 with sound and a contact sheet of key frames from every scene. After rendering, tell me what you checked and what you did not.
```

---

## Шаг 4. Лонч-видео из бренд-кита

Вложения/ссылки: сайт https://higgsfield.ai и Instagram https://www.instagram.com/higgsfield.ai

### 4.1 Пять дизайн-кадров (SVG), без анимации
```
I need a 20-second launch film for Higgsfield, 16:9, made in code. But we start with the design, as if we made it in Figma first.
STUDY THE BRAND
Open the site and the Instagram and study the identity: the colors, the fonts, how the text moves, what the people in the videos look like. Stick to this design and motion. Put together something of our own out of it, and keep the style 100%.
ROUGH SCRIPT
The first launch of the Higgsfield.ai site, and we show that you can generate video and images. Super handy tools.
WHAT I NEED NOW
5 pictures in SVG, one for each main scene: the title, images, image to video, text to video, and tools. Embed the photos and a still from each video. Keep the video clips separately for the animation. Fonts you can use: Inter, Space Grotesk. Put the five SVGs in a zip and give it to me.
GENERATIONS
Generate the photos in Soul and the videos in Seedance 2.5 through the Higgsfield MCP, and pick the best ones yourself. Study the characters on the Instagram: I need generations in roughly that style, more cinematic. Make the people Korean, and keep one heroine through the whole film. For text to video, show a giant white cat walking downtown.
No animation yet. First I approve the pictures.
```

### 4.2 Кадры → фильм
```
Imagine Higgsfield is only launching today. Now build the 20-second launch film from these 5 pictures, 16:9, in 4K. Do it in code. The main thing is to make it look awesome!
DESIGN
The 5 pictures are the design: the title, images, image to video, text to video, and tools. Stick to it.
SCRIPT
Open on a search bar: we are looking for the site. Then the title. Then push the camera into the site and show what you can make there: images, one character in any scene, image to video, text to video, and super handy tools. Then "Made on Higgsfield", a wall of different videos, and an end card: "Now live" with the Higgsfield logo.
GENERATIONS
Use the photos from the SVGs and the video clips from the first step. If you only have the SVGs, use their stills as references to generate the missing clips. For any new assets, use Soul for photos and Seedance 2.5 for video through the Higgsfield MCP.
MOTION
Nothing should stand still for longer than 1.5 seconds. Add camera movement so it feels 3D. Come up with the transitions between the scenes yourself.
SOUND
Generate the music through Higgsfield.
Surprise me!
```

### 4.3 Правка одной строкой
```
Not "Higgsfield is live". Make it "Higgsfield is here". No footage inside the letters, just a plain colour.
```
