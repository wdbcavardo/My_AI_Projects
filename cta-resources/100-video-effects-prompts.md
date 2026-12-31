# 100 Video Effects na Kayang Gawin ni Claude (with prompts)

Gamit: i-copy ang prompt, palitan ang nasa [brackets], at i-paste kay Claude (Claude Code o claude.ai).
Tip: sabihin muna kung anong tool ang gamit mo, hal. *"Gumagawa ako ng video gamit ang HTML + GSAP (HyperFrames)"* o *"Remotion"* o *"FFmpeg"*. Si Claude na ang magsusulat ng code.

Lahat ng effect dito ay nasa video, in order (001 → 100).

---

## A. Camera Moves (001–010)

1. **Punch zoom**: "Add a quick punch-in zoom (scale 1 → 1.35 in 0.15s, back-out ease) on my clip at [time], centered on the face."
2. **Slow push-in**: "Add a slow, linear push-in zoom (1 → 1.2) across the whole clip so it feels cinematic."
3. **Pull-out**: "Start my clip zoomed in at 1.7x and pull out to 1x in 0.4s with a power3-out ease."
4. **Whip pan**: "Make a whip-pan transition between clip A and clip B: slide sideways fast with a strong motion blur in the middle."
5. **Dutch tilt**: "Rotate and scale the video to a -12° Dutch angle in 0.3s so the frame feels tense, without showing empty corners."
6. **Camera shake**: "Add a handheld camera shake for 0.5s at [time]: random small x/y offsets and tiny rotation every 2 frames."
7. **360 spin**: "Spin my video card a full 360° with an ease-in-out, then settle."
8. **3D flip**: "Flip the video card in 3D around the Y axis (with perspective) like a card turning over."
9. **Parallax tilt**: "Give my video a 3D parallax tilt: the card rotates on X/Y with perspective while the footage inside drifts the opposite way."
10. **Bounce drop**: "Drop my video card in from above the screen with a bounce-out ease."

## B. Transitions (011–020)

11. **Cross dissolve**: "Cross-dissolve from clip A to clip B over 0.35s."
12. **Hard wipe**: "Wipe from clip A to clip B left-to-right with a glowing white edge line."
13. **Circle iris**: "Reveal clip B through an expanding circle (iris) that starts at the face."
14. **Slide push**: "Push transition: clip A slides out to the left while clip B pushes in from the right."
15. **Flash cut**: "Flash-to-white transition: quick white flash, cut to clip B under the flash, then fade the flash out."
16. **Blinds**: "Reveal my clip with 8 horizontal blinds in my brand blue that collapse one after another."
17. **Diagonal split**: "Reveal clip B with a diagonal wipe that sweeps across the frame."
18. **Zoom-blur cut**: "Zoom-blur transition: zoom into clip A with blur, cut, and land on clip B zooming out of blur."
19. **Clock wipe**: "Clock-wipe transition: reveal clip B with a radial sweep like a clock hand going 0 → 360°."
20. **Shape reveal**: "Reveal clip B through a growing star-shaped mask from the center."

## C. Color Looks (021–030)

21. **Black & white**: "Turn my clip black & white with a bit more contrast, revealed with a before/after wipe."
22. **Sepia**: "Give my clip a warm sepia look with a before/after wipe."
23. **Duotone**: "Make a duotone look: shadows navy blue, highlights yellow (use an SVG feComponentTransfer filter)."
24. **Teal & orange**: "Apply a teal & orange cinematic grade: teal shadows, orange skin tones, a bit more contrast."
25. **Invert**: "Invert the colors of my clip for a quick negative-film moment."
26. **Hue cycle**: "Cycle the hue of my clip through the whole rainbow (hue-rotate 0 → 360°) during this shot."
27. **Pop saturation**: "Boost saturation and contrast so the colors really pop, before/after wipe."
28. **Faded film**: "Give my clip a faded film look: lifted blacks, low contrast, slightly warm and desaturated."
29. **Night vision**: "Make a night-vision look: green monochrome, scanlines and a dark circular vignette."
30. **Thermal**: "Make a thermal-camera look: map the brightness of my clip to a blue → purple → orange → yellow palette."

## D. Glitch & Retro (031–040)

31. **RGB split**: "Add a jittering RGB split (chromatic aberration): separate the red and blue channels and shake them sideways."
32. **VHS tracking**: "Make a VHS look: a noise band rolling down, scanlines, slight skew jitter, and 'PLAY ▶' plus a timecode in a VCR font."
33. **Scanlines**: "Overlay CRT scanlines with a slow bright band moving down and a light flicker."
34. **CRT TV**: "Put my clip on an old CRT screen with rounded corners, scanlines, vignette, and a TV turn-on animation."
35. **Film grain**: "Add animated film grain (SVG feTurbulence, new seed every few frames) plus a soft vignette."
36. **Light leak**: "Add warm orange/pink light leaks drifting across the frame with screen blending."
37. **Glitch blocks**: "Glitch effect: slice the frame into horizontal strips that jump sideways, with cyan/magenta blocks flashing."
38. **TV static**: "Start the shot with full TV static noise, then snap to my clip with a small vertical roll."
39. **Old film flicker**: "Old film look: sepia, brightness flicker, vertical scratches, dust specks and a little frame jitter."
40. **Pixel mosaic**: "Start my clip as big pixel blocks (mosaic) and sharpen it in 3 steps to full resolution."

## E. Frames & Layouts (041–050)

41. **Polaroid**: "Drop my clip in as a Polaroid photo with a handwritten caption '[text]', landing on a wooden table."
42. **Split screen**: "Top/bottom split screen of two moments of my clip, sliding in from opposite sides."
43. **Grid of 4**: "Show a 2×2 grid of my clip with 4 different color grades, popping in one by one."
44. **Picture-in-picture**: "Picture-in-picture: my clip in a small rounded box sliding in at the top right over the main footage."
45. **Film strip**: "Show my clip as frames on a scrolling film strip with sprocket holes."
46. **Comic panel**: "Turn the shot into a comic panel: halftone dots, thick black border, a 'POW!' burst and a 'MEANWHILE…' caption box."
47. **Circle frame**: "Put my clip in a circular frame with a white border and a rotating dashed ring around it."
48. **Phone mock-up**: "Place my clip inside a tilted phone mock-up with a Reels-style UI (likes, comments, @handle)."
49. **Browser window**: "Show my clip inside a browser window with traffic-light buttons and a URL bar that says '[url]'."
50. **Retro TV**: "Play my clip inside a wooden retro TV set with knobs and an antenna."

## F. Text Effects (051–060)

51. **Typewriter**: "Type '[text]' letter by letter like a typewriter, with a blinking cursor."
52. **Kinetic words**: "Kinetic typography: pop the words '[WORD 1] / [WORD 2] / [WORD 3]' in one at a time, big and centered, scaling down into place."
53. **Glass type**: "Big 'glass' text: semi-transparent fill, white outline and glow, fading in from blur."
54. **Neon sign**: "Neon sign text '[text]' in pink glow that flickers on, over my darkened clip."
55. **Outline text**: "Rows of huge outlined text '[word]' scrolling in opposite directions behind/over my clip."
56. **Text behind subject**: "Put big text '[word]' behind me (use a cutout of the person on top) so I stand in front of the title."
57. **Word highlight**: "Caption '[sentence]' with a yellow marker highlight sweeping across the key words."
58. **Scramble decode**: "Decode text effect: random characters scramble and resolve into '[text]' left to right."
59. **Number roll**: "Count a big number up from 0 to [number] with an ease-out."
60. **Lower third**: "Add a lower third: name bar '[name]' in brand blue and a white subtitle bar '[title]', sliding in from the left."

## G. Graphics & Overlays (061–070)

61. **Progress bar**: "Add a progress bar that fills from 0 to 100% with a percent counter and the label '[text]'."
62. **Subscribe button**: "Animated Subscribe button: a cursor moves in and clicks, the button turns to 'Subscribed ✓' with a bell."
63. **Heart burst**: "Burst of floating hearts rising from the bottom-right corner like a live-stream like."
64. **Confetti**: "Confetti falling over my clip in my brand colors, with random spin."
65. **Emoji rain**: "Rain of emojis (🔥😂✨🎉) falling over my clip."
66. **Arrow callout**: "Hand-drawn arrow that draws itself toward my face, with a handwritten label '[text]'."
67. **Circle highlight**: "Draw a hand-drawn red circle around my face like a marker annotation."
68. **Sparkles**: "Twinkling 4-point sparkles popping in around the subject."
69. **Speech bubble**: "Pop a speech bubble next to my head that says '[text]'."
70. **Sticker slap**: "Slam a 'WOW!' sticker onto the screen with a quick screen shake."

## H. Cutout Magic (071–080)
*(Kailangan ng cutout ng tao, hal. gamit ang rembg. Sabihin kay Claude: "Gumawa ng transparent cutout ng tao sa clip ko gamit ang rembg.")*

71. **Green screen swap**: "Replace my background with a green screen, then wipe it to a purple-pink gradient background."
72. **Frame break**: "Frame-break effect: the video card shrinks while I (cutout) grow and pop out over the top edge of the frame."
73. **Glow outline**: "Put a glowing blue outline around me (cutout) on a dark background."
74. **Paper cut**: "Paper-cut look: me as a cutout with a white sticker border on a textured paper background."
75. **Doodle boil**: "Black & white cutout of me with hand-drawn white doodles (crown, heart, star, arrow) that 'boil' (wiggle) around me."
76. **Cover story**: "Magazine cover: big red title '[name]' behind me, issue number, barcode and a tag line."
77. **Clone trio**: "Make 3 clones of me (cutout): one in the middle, two smaller ones sliding out to the sides with different tints."
78. **Drop shadow**: "Pop-art hard drop shadow in brand blue behind my cutout that slides out."
79. **Sticker outline**: "Turn me into a sticker (thick white border) slapped onto a yellow polka-dot background."
80. **Color pop**: "Color pop: the background goes black & white while I stay in full color."

## I. Data & UI (081–090)

81. **Chart grow**: "A views card with a line chart that draws itself while the number counts up to 1.1M."
82. **Bar race**: "Horizontal bar chart (Reels, TikTok, Shorts, FB) with the bars growing in one by one."
83. **Checklist**: "A 3-step checklist overlay with check marks popping in one after another."
84. **Notification pop**: "A phone-style notification dropping in from the top: '[App] · Your video is ready ✅'."
85. **Chat bubbles**: "Chat bubbles popping in: '[message 1]' then a reply '[message 2]' in brand blue."
86. **Search typing**: "A search bar where '[query]' gets typed out letter by letter."
87. **Map pin drop**: "A stylized map with a red pin dropping on '[place]', a pulse ring, and my clip in a circle."
88. **Countdown timer**: "A 3-2-1 countdown with a circular ring that drains around the number."
89. **Pie chart**: "Donut chart that fills to [number]% while the percent counts up in the middle."
90. **Loading spinner**: "My clip starts blurred with a loading spinner and 'Rendering…', then snaps to sharp."

## J. Shapes & Motion (091–100)

91. **Morphing blob**: "Put my clip inside an organic blob shape whose border-radius keeps morphing."
92. **Orbit icons**: "App icons orbiting around my video card on a 3D-looking ellipse (going behind and in front)."
93. **Ripple rings**: "Ripple rings expanding outward from my face."
94. **Liquid wave**: "A blue liquid with a moving wave edge rising over the bottom half of my clip."
95. **Particle burst**: "A burst of colorful particles exploding outward from the center."
96. **Spotlight**: "Dark overlay with a spotlight circle that travels across the frame and lands on my face."
97. **Kaleidoscope**: "Kaleidoscope: 4 mirrored copies of my clip in quadrants, slowly rotating."
98. **Mirror flip**: "Mirror effect: the left half of my clip flips over to make a symmetrical mirrored image."
99. **Vertigo tunnel**: "Vertigo/dolly-zoom feel: a perspective tunnel background zooms in while I (cutout) stay the same size."
100. **Grand finale**: "Fill the screen with a 10×10 grid of numbered tiles (1–100) popping in, then reveal my clip in a circle with '100 ✓'."

---

Gawa ng **Creative Mastery**. I-follow para sa iba pang useful na AI tools. 🎬
