---
name: chess-3d-shorts
description: "3D chess Shorts with Claude: a real game played by 3D chess pieces with cartoon eyes that hop with squash & stretch, comic gags, move-quality badges, word-by-word captions, rendered on your own graphics card (three.js + Remotion). Use for 3D chess shorts, chess animation, chess trap videos."
---

# 3D Chess Shorts

Reply in the person's language. Plain words, ONE step at a time, wait for "done" or a screenshot. Everything on screen
and in the narration is in English unless the person asks otherwise. Never ask for passwords or API keys.

**Before you start:** the person needs a working three.js + Remotion project that renders on their own graphics card
(project folder such as `C:\3dshorts` or `~/3dshorts`, pinned versions, a test render done). If they don't have it yet,
set it up first (the companion skill `3d-shorts-pc-setup` does exactly that, if it is installed). A cloud sandbox without
a GPU is far too slow for a full render; use it only for still frames.

## 0. Project layout
- One folder per film: `src/videos/<Name>/` with `scene.ts` (board, pieces, moves, camera, gags), `<Name>.tsx`
  (composition, captions, big titles) and `words.json` (word timings of the narration). Register it in `src/Root.tsx`
  (1080x1920, 30 fps, duration = measured length of the voice file).
- Assets of the film: `public/<name>/voice.mp3`, `public/<name>/sfx.wav` (all sound effects + music mixed, section 10).
- Models: `public/assets/tripo/chess/*.glb` + `LICENSE.txt`. Expected names (25): pawn, rook, knight, bishop, queen,
  king, crown, shield, spear, mirror, staff, cannon, golf, mallet, cage, banana, flag, shotgun, glove, table, chair,
  bookshelf, lamp, plant, chess_clock. The free pack that comes with this skill has all 25, already optimised (about
  40k triangles / 1 MB each): if the person has it, copy its `models/` folder there. Without the pack, make the models
  (section 2).
- Every animated value is a pure function of the frame number (no Math.random or clock time without a seed), so every
  render is identical.
- Reference speed (author's machine): 44 s of video = about 18 min on an RTX 4070 Laptop with 8 anti-aliasing passes.
  Expect roughly 1.5 h of one-time workshop for the first film, then about 30 min of work per film plus the render.

## 1. The format
Vertical short 9:16 (25–60 s): a real chess game played by 3D pieces with eyes. They hop across the board, capture each
other in funny ways, and move-quality badges pop up above them. A narrator tells the game in the 2nd person ("If he goes
for the Dutch, you immediately…"). Captions one word at a time.
What makes it feel alive: the pieces stay RIGID (nothing bends); life comes from arc jumps with squash & stretch, colour
and glow, eyes, props (golf club, mallet) and badges. Analyse reference channels for pacing, but never copy their look
(their board colours, the player's hands, their stickers).

## 2. Assets
**Images (ChatGPT or another image model):** one master prompt with the list of all items. Rules for every image:
matte, flat even light with no shadows or highlights, ONE object, plain white background, ivory colour, no face, the
whole object in frame. White pieces only (black ones are recoloured in code); the king without a crown (the crown is a
separate model). Light and gloss are added by the 3D scene – shine baked into the image ends up baked into the texture.
**Image to 3D (Tripo or similar):** every image separately (a whole set in one image becomes one glued mesh). No rig and
no animation – the pieces never bend. Licensing: on Tripo's free plan the models are public and non-commercial; for
monetized videos use a paid plan. Check the current terms yourself.
**Optimise every model (mandatory):** raw image-to-3D models are about 2 million triangles / 60 MB. With
`@gltf-transform/cli` 4.1.1:
`gltf-transform optimize in.glb out.glb --compress false --texture-compress webp --texture-size 1024 --simplify-ratio 0.02 --simplify-error 0.0005`
→ about 40k triangles / 1 MB with no visible difference.
**Sound (ElevenLabs or free libraries):** ElevenLabs sound effects and music may be used inside your videos on a paid
plan, but you may not give away or sell the audio files themselves (check their current terms). Free alternative:
Pixabay sound effects. In ElevenLabs sound prompts avoid the word "cartoon" (it gives odd results). Generate several
versions of each effect and let the scene pick one with a seeded random choice, so films don't all sound the same.

## 3. Board and room
Board in code: square centre `x = file - 3.5`, `z = 3.5 - (rank - 1)` (a1 nearest the camera, White on the +z side).
Wooden squares from canvas textures (random offset and rotation of the grain per square), frame with gold letters a–h and
numbers 1–8.
**Lacquered wood look:** squares and frame MeshPhysicalMaterial roughness .42, clearcoat 1, clearcoatRoughness .035,
envMapIntensity 2.2, specularIntensity .6, bumpMap = the wood texture (bumpScale .9). Optional mirror reflections of the
pieces in the board (Reflector) – about 2× longer render.
Room: table, walls (bottle green with stripes) and floor from code; furniture models in the background (bookshelf,
lamp with a PointLight, plant, chair darkened so it doesn't steal attention, chess clock next to the board).
Light: warm SpotLight with PCFSoft shadows, cool rim light, RoomEnvironment. Post: MSAA 4, Bokeh (focus on the camera
target), Bloom, vignette + grain.

## 4. The game: from the start or a fragment
Two modes:
- **From the start:** a famous trap or a short game from the initial position. First game that works well: Légal's
  Trap 1.e4 e5 2.Nf3 d6 3.Bc4 Bg4 4.Nc3 g6 5.Nxe5 Bxd1 6.Bxf7+ Ke7 7.Nd5#.
- **Fragment:** the person gives a PGN file (chess.com / lichess). `python-chess` replays the WHOLE game from move 1 to
  the start of the chosen fragment → exact position (FEN): captured pieces, king after castling, promotions, castling
  rights, en passant. The scene starts from that position (pieces already on their squares) and animates only the last
  8–10 moves (e.g. sacrifice → opponent's mistake → mate).
  - Pick the fragment: a sacrifice combination, a big swing in evaluation, a mate. If Stockfish is available, use its
    evaluations for the badges (!!, ?, ??, #) and to find the best moment. The person can also name a move number.
  - Code: create pieces from the FEN instead of the start-position loop; promotion = queen model (or rook/bishop/
    knight); castling = two moves (king hops, rook jumps over); en passant = the pawn taken from the side square.
    Pieces captured before the fragment are never created.
  - First shot of a fragment: wide on the whole board for 1–2 s; the narrator sets the scene in one sentence
    ("Twenty moves in, it looks equal… but White has a trap ready.").
- Always: `python-chess` checks every move and every check/mate (`pip install chess`). The script NEVER claims anything
  the program doesn't confirm.
- Move timing comes from the narration words (`WT('word')` helper in scene.ts = start time of that word); a move starts
  0.1–0.35 s before its word.

## 5. Writing the script (4 rules)
1. The first sentence is a paradox ("give away your queen… and still win in seven moves").
2. Talk to the viewer in the 2nd person ("you open e4, he answers e5"), not "White plays".
3. Name emotions (relaxed, greedy, can't believe his luck) – at those moments the pieces make faces.
4. Short sentences, the mate, a one-sentence punchline ("Three little pieces. No queen needed."). 35–60 s.
Voice: ElevenLabs or the person's own recording. Then word timestamps: a local Whisper model (for example through
`@huggingface/transformers` with `return_timestamps: 'word'`), then correct the words against the script. Measure the
real length of the voice file (ffprobe) – that is the film's clock, not the length the script was planned for.

## 6. Pieces and motion (scene.ts)
- Heights (square = 1): pawn .86, rook .95, knight 1.04, bishop 1.18, queen 1.34, king 1.28. Scale every model in code.
- Materials: white = MeshPhysical ivory #efe2c4 + the model's normal map + clearcoat; black = #16161b, clearcoat 1.
- **Jump = squash & stretch** (hierarchy root → lean → squash): crouch 0.12 s (sy .84, xz 1.08), arc flight
  (sy 1.16, xz .93, lean towards the direction of flight), landing with a small wobble. Jump height: pawn .45,
  knight 1.05 (+ a 360° spin on an important jump), bishop/queen .7, king .45. Breathing ±1.2% when idle.
- Pieces turn towards the camera (+22% towards the action); the knight 75% towards the camera from its own direction.
- **Check which way the knight model faces.** The knight in the pack faces −x; rotate it in code (`rotateY(PI/2)`) so
  the muzzle faces +z – otherwise the eyes end up in the mane. Check your own knight model the same way.
- **Knight's ears:** a shader (onBeforeCompile) bends vertices above 80% of the height around the x axis.
- **Eyes:** white spheres + pupil with a highlight + upper eyelid (half-sphere in the piece's colour; open −2.1 rad,
  closed +1.5) + lower lid + eyebrow (capsule). Knights: eyes on the sides of the head (x = the mesh's width, rotated
  ±0.75 rad). Faces: relaxed (lids .55), shocked (eyes ×1.35, brows up), pleased (lids .45, brows down), angry.
- **Props:** crown (gold, separate model, falls and rolls at mate, bounces at check), the queen's hand mirror (shatters
  when she is captured), the bishop's staff (orb glows when he moves), the knight's shield and spear (sway).
- Squares: yellow = from/to, turquoise = good moves, red = threat / check / mate, gold = winning pieces.
- **A threatened piece trembles with fear** while the threat lasts (attacked and undefended, or attacked by a weaker
  piece):
  - Detect with `python-chess` after every move (`board.attackers(...)`, `board.is_attacked_by(...)`) → table
    `FEAR = [piece, start, end, strength]` in scene.ts. End = the piece escapes, gets defended, the threat disappears or
    it is captured.
  - Motion: fast shake in place (x/z ±0.02–0.03, rotation ±2–3°, about 15 Hz, noise rather than a clean sine), slight
    crouch (sy .95); a king in check shakes harder (±0.05).
  - Face: shocked, pupils look at the attacker, faster blinking; optionally a drop of sweat.
  - Fade in and out over 0.15 s; never shake during the piece's own jump.
  - At most 1–2 trembling pieces at once – only those that matter for the story (the narrator mentions them or they are
    about to be captured), otherwise the board "flickers".

## 7. Gags (tested)
- **Golf club when the queen is captured:** the bishop quickly hops next to the queen (corner of the square, 0.45 s),
  the club appears, backswing 0.3 s, fast swing 0.15 s, the queen flies off in an arc with a spin, her mirror falls and
  shatters, only then the bishop lands on the square (0.3 s). Camera from above (elevation 64°) so the king and queen
  don't hide the bishop.
- **Mallet at check:** pops up, backswing 0.35 s, hit 0.12 s, the mallet head EXACTLY above the king (the king squashes,
  the crown bounces, stars), rebound and fly-off. A mallet that "just appears" doesn't read – show the swing.
- **Cage at mate** drops on the king; hold the close-up about 2 s after the cage lands; the # badge NEXT TO the cage
  (in front of it, it hides the king); **CHECKMATE!** as a big title in the composition.
- Badges !! / ?? / # on a pin, in your own style (not a copy of any chess site's icons).
- Kicking a pawn off the board, squashing a pawn on capture, a thick red pin line (.12). A captured piece never vanishes
  in place – it flies out of frame.
- **Toy shotgun with a boxing glove** (models `shotgun` + `glove`; the spring is code: a helix TubeGeometry stretched by
  scale): the attacker pulls out the cartoon double-barrel, reloads ("chk-chk"), the threatened piece shakes twice as
  hard with huge eyes → "BOING": the glove shoots out of the barrel on the spring (0.12 s), hits, the piece flies off in
  an arc with a spin and stars, out of frame → the spring wobbles and pulls back, the glove returns into the barrel, a
  puff of smoke from the barrel. No gunpowder, recoil or muzzle flash like a real gun. Never in the first seconds of
  the film and never on the thumbnail (platform rules on weapons).
- Unused props ready for later: cannon on a rook, banana peel (slip on a ?? move), white flag (resignation).

## 8. Camera
Shots `SHOTS = [start, target, target height, distance, elevation, azimuth]`; a transition takes 0.9 s and ends 0.3 s
after the shot starts. Rule: the whole move (start and target square) is in frame. **The 9:16 frame is narrow**
(about 22° horizontally at fov 38): at distance 11 you see only about 4 squares across. So:
- **Diagonal attack / pin line** (e.g. g4–f3–d1): put the camera ALONG the line (azimuth −44° for direction d1→g4),
  attacker at the top of the frame, target at the bottom, distance 8.8–9.4, elevation about 50°.
- **Long flight of a piece** (c8→g4): a separate top shot (elevation 62°, distance 12) for the flight, then turn along
  the line.
- Close-ups (check, mate) 4.6–6.6 at 28–36°; hold mate about 2 s before pulling out. Hook: close-up on the queen with her
  mirror, then pull out.

## 9. Captions
One word at a time (Poppins 800, 112 px, outline), near the top of the frame (top 430 px), key words (queen, mistake,
check…) in yellow; at mate the caption disappears in favour of CHECKMATE!.

## 10. Sound
A small script (Python or Node) computes every effect's time the same way scene.ts does, places the effects with ffmpeg
`adelay` + `amix normalize=0`, adds music about −25 dB under the voice, ducked at mate, and a limiter at the end →
`sfx.wav`. ffmpeg must be installed (Windows: `winget install Gyan.FFmpeg`).

## 11. Order of work for one short
1. Game (from the start or PGN + fragment) → check with python-chess → English script (section 5) → the person approves
   → voice → word timestamps → measure the voice length.
2. New film folder, moves / SHOTS / gags (fragment: start from the FEN) → render still frames of every move and gag
   first (`npx remotion still …` at chosen frames, low quality is fine) → look at them and fix → show the person.
3. Full render on the person's graphics card (the command from their setup, e.g.
   `npx remotion render src/index.ts <Name> out/<Name>.mp4 --gl=angle --codec=h264 --crf=17 --concurrency=1 --timeout=900000`)
   → extract a few frames from the MP4 and check them → the person watches the film before posting.
4. Every mistake the person points out ("second 12, the knight's eyes are in its mane") becomes a new rule in this skill,
   so the next film doesn't repeat it.
