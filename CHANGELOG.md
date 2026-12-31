# Changelog

## 2.19.6 — 2026-12-31

- **Ready for the new Anthropic API keys.** StoryReel signs in to Claude the
  way Anthropic now recommends; existing keys keep working. Settings links
  to the new keys page, and a refused or expired key gets a message that
  says what to do.

## 2.19.5 — 2026-10-19

- **The AI agent can edit everything, comics included.** New agent tools
  edit character cards and portraits, groups, scenes, shots, locations,
  styles, preferences and projects (pin, archive, duplicate, delete). A
  full tool set handles graphic novels: plan, edit screens and balloons,
  draw and review panels with automatic layout checks, and export.
- **Agent skills.** Five Claude Code skills teach the agent to run
  StoryReel: operator, editing, short drama, video and graphic novel.
  Install them from Settings → Interface → Agent access, or let the agent
  install them itself.

## 2.19.4 — 2026-10-19

- **Graphic novel.** A new project template that turns a short-drama story
  into a vertical 9:16 comic. Stages 1–4 work as in Short Drama 2. Stage 5
  shows the comic as a vertical feed with the screen's options on the
  right. Each shot becomes a screen of two or three panels, laid out with a
  composition tool of four templates. Balloons use Comic Sans at one size
  and grow with their text, and every panel has a caption line. The AI
  plans layouts and panels, draws the panels with your cast and places, and
  Export comic saves every screen as a 1080×1920 PNG.

## 2.19.3 — 2026-10-19

- **Much faster start-up.** The app no longer reads every image, video and
  audio file of every project when it starts. Projects open with their
  media read on demand, home cards load their posters in the background,
  and memory use drops to the projects you actually open.

## 2.19.2 — 2026-10-16

- **H3 sound rule is enforced.** The H3 prompt writer now follows a binding
  list of allowed and forbidden sounds, whatever the scene describes. The
  app itself writes the sound field from the writer's list: never more
  than three sounds, each from a character or object in the frame, and no
  hissing, rain, wind, engines, buzzing lights or other noise. A
  description that still names a sound is repaired. Tweaks of H3 prompts
  keep the rule. Recreate older prompts to apply it.

## 2.19.1 — 2026-10-16

- **Cleaner sound on MiniMax H3.** H3 video prompts no longer ask for
  hissing, rustling, gurgling, whistling or other noisy ambience (water,
  steam, tyres, sea, wind, sand), which H3 renders as a high-pitched squeal.
  Each video keeps two or three sounds made by characters or objects in the
  frame; speech is unaffected and may be a voiceover. Agent-written H3
  prompts that break the rule are refused.

## 2.19.0 — 2026-10-14

- **Unconventional plot, on request.** Six options on Stage 1, all off by
  default, for a plot that leaves the expected path: sample the space
  (verbalized sampling, with the typicality of each direction shown), the
  subversion pass at Stage 2, writing rules for scenes and shots, story dice
  (words pinned to points of the timeline), a structure die (one of Polti's
  dramatic situations or a narrative form for one act) and a story interview
  (three questions drawn from your brief whose answers become facts of the
  story).
- **All restores in Settings → Backups.** The project restore from the
  project folders moved from the Home page into the Backups tab, next to
  the backup file and the vault: the vault's status is shown there, with
  Back up now and Restore library / styles / settings.
- **Mark what to tweak.** A pencil under the preview frame lets you draw a
  bright marker over the areas to change; Tweak sends the frame with your
  strokes and edits those areas; Erase clears them. The stored frame, the
  video and the final frame never carry the strokes.
- **Compact plot tools.** The randomization and unconventional-plot options
  sit in one row of chips under the brief; the hints carry the explanations.
- **Sharp corners.** Every rounded corner in the interface (buttons, inputs,
  cards, panels, badges, chips) is now a right angle; only true circles stay.
- **One backup.** Settings → Backups is one system: the projects folder
  holds every project, the library, the styles and the settings, written on
  every change; Back up now rewrites it all, Restore… brings any part back.
  The JSON export / import of all projects and the duplicate styles export
  in Settings are gone.
- **Subtitles fill in as they are spoken.** The whole line is there from the
  shot's first frame, barely visible; each word turns white as it is spoken,
  and the word just spoken carries a warm tint, with the layout fixed — in
  the preview and in both renders. Word timing is measured from the shot's
  own speech when subtitles are made from the dialogue. No word lights up
  before it is spoken.

## 2.18.0 — 2026-10-13

- **A crashed window reloads itself.** When the page dies (out of memory on a
  very large project, a GPU fault) the window no longer stays black: the
  reason is written to the app log, the page reloads from the last saved
  state and a dialog says what happened. The page also gets a larger memory
  limit.
- **Lighter saves.** Images, videos and audio clips are stored as their own
  records; a save writes the project text plus only the media that changed
  instead of the whole project, and the app no longer re-writes every
  project folder on disk at start-up. Existing projects move to the new
  layout on their own, one per save.
- **Fix: a head-trimmed lane clip rendered at the start of the film.** A
  shot whose in-point was trimmed had its detached sound mixed in at 0 s
  instead of under the shot (the timeline was right, the render was not).
- **Uploaded videos bring their sound.** Uploading a video for a shot now
  puts its soundtrack on the H3 lane in place of the previous generation's
  clip, so the old take no longer plays over the new picture.
- **The library rebuilds itself.** A project the global library holds no
  entries for gets them back from its own cards (characters, story assets
  and locations with photos), so the asset picker and the libraries show
  every project again after a lost library store.
- **The vault.** The library (characters, locations, assets with their
  photos), the styles and the settings (without the API keys) are kept as
  files under the projects folder and come back from there when the
  browser stores are lost — the same protection the project folders already
  gave the projects.
- **Assets belong to a project.** The asset picker on Stage 5 offers only
  this project's assets; the Assets library shows this project by default,
  can show every project, and copies an asset of another project into this
  one.

## 2.17.0 — 2026-10-12

- **"Short Drama 2" template.** A second short-drama engine, derived from the
  AI Short Drama Production Manual and the articles it cites: six rotating
  cliffhanger types (revelation, reversal, deadline, intrusion, new arrival,
  withheld decision), the hook / friction / turn / spike / button beat sheet,
  the paywall as the last free episode with the twist window around it, 135
  words a minute, one subject per frame with the face in the top third, and
  prompt rules written for MiniMax H3 video and Nano Banana 2.1 images. Pick
  it on the new-project modal; the project's settings show its template; the
  drama check and the agent's `storyreel_drama_rules` follow the project's
  engine (`storyreel_create_project { dramaEngine: "v2" }`).
- **Short drama: the cast looks the part.** Both engines now tell the
  screenwriter to cast attractive, contemporary people with striking modern
  details (tattoos, coloured hair, piercings, signature accessories) and
  never a scar or wound as an identifying mark.
- **Fix: an inline series vanished from Home.** A series written inside one
  project (never split) was hidden by the nested-cards grouping; it shows
  again.
- **Restore projects from their folders.** Home gains a Restore button: the
  app's own per-project folders (project file plus media) are listed and any
  project missing from the app can be brought back with its id, parts and
  media.

## 2.16.0 — 2026-10-12

- **Render by episode (assembly).** Render now sits at the right end of the
  control row; a series picks what to export — the whole film, one episode,
  or every episode to its own file. The timecode shows minutes once the film
  passes two minutes.
- **Series projects of any size.** A series can be split into production
  projects of any number of episodes, from one to all, at Stage 3.
- **Agent: engines and parts.** The agent's status names the image and video
  models in use (including Krea and the H3 step count); the project view
  shows parts; a new tool splits a project into parts.
- **Extended shots.** Stage 4 asks whether to cut a scene into normal
  shots or extended shots: complex shots of 2–3 camera changes (up to 15 s)
  rendered as one MiniMax H3 take in multiframe-reference mode with the
  characters, assets and location as references.
- **Voice with the video.** On MiniMax H3 the lines are always in the video
  prompt and spoken by the model; the separate voice step and the TTS /
  native toggle are gone (LTX keeps its talking-video voice).
- **Render pop-up.** The render options (whole film, episode, all episodes)
  open in a pop-up from the Render button.
- **No second split.** A project that is itself a part (an episode project
  or a scene part) is not split again at Stage 3.
- **Layout camera.** The planner's cameras keep a minimum distance per
  shot size with a lens that holds the framing, and never shoot through a
  set piece.
- **H3 prompt rules for the agent.** A tool returns the H3 prompt brief;
  hand-written video prompts are checked for the dialogue format.
- **Console text service fix.** Requests that attach reference photos (the
  shot breakdown, the final frame) no longer reach the Claude Code console
  as garbage; the console gets the text and a note about the photos. The
  JSON reader also copes with prose and code fences around an answer.
- **Prompt colour-coding (Stage 5).** The passages of an image or video
  prompt that repeat the 3D layout's description are marked blue, those
  that repeat a character card green; a legend sits in the prompt head.
- **Short drama: silent scene openings.** Every scene now opens with a shot
  without dialogue that sets the place and the atmosphere; the genre check
  flags a scene whose first shot speaks.
- **Nested projects.** A project split into episode projects or parts is
  one card on the main screen; click it for a pop-up with the projects
  inside as compact rows, each with open, duplicate, archive, delete and
  export.
- **Fix.** Stage 2 asset images were generated at 32 × 32 pixels; they are
  full size now, and uploaded asset photos keep up to 1024 px.
- **Subtitles.** A subtitle layer under the video track in the assembly:
  blocks from every shot's dialogue (compact text at the bottom), free text
  anywhere on the frame, double-click to edit font, size, colours and
  placement; shown in the preview and burned into the render.
- **Transitions from the action.** The automatic transition now follows
  what happens in the two shots — abrupt cuts for action, soft ones for
  quiet beats, a fade for a jump in time; the agent sets them per boundary.
- **Audio is never cut.** A shot grows to hold its voice or its generated
  sound instead of losing the last words; the agent makes the voice before
  the video and is warned when a video no longer covers its slot.
- **Spatial layout.** The shot type decides the shot size (no more
  accidental close-ups from a telephoto lens); the camera keeps its side
  of the action, so the window and the counter stay on the same side of the
  screen from shot to shot; new warnings when the line is crossed; the
  agent can make a location reference from a frame or from the text.
- **Action logs.** App-level actions go to an app log file; what was done
  to a project is kept inside the project.
- **macOS.** The timeline's scrollbar no longer disappears.
- **Story assets.** Stage 2 has an Assets tab: cards for the objects the
  characters handle across shots, each with a unique English name, a
  description in the story's world and a reference image (uploaded or
  generated from the description). The storyline proposes them, "Find
  assets" lists them from the script, scripts use the names verbatim, and
  every shot that names an asset is attached to it automatically. The agent
  can manage them and checks rendered objects and places against the cards.
- **New project.** Short drama is the first template, with an episode
  length choice (60 / 90 / 120 s) beside the episode count; 10 episodes and
  90 s by default.
- **Short-drama engine.** Every series is now written by a built-in
  short-drama mechanism: the conflict in the first 3–5 seconds, a turn
  every ~30 seconds, each episode cut on a labelled hook (identity /
  emotion / realisation, rotating), the first win by episode 5, the paid
  checkpoint after the first quarter, short caption-ready lines, no
  voice-over, the vertical frame — at every stage from plot directions to
  shots and prompts. Plot randomization works inside the format.
- **Short-drama sub-genres.** A new style-library section — comedy, dark
  comedy, action, romance, mystery, sci-fi, fantasy, brainrot, surrealism —
  colours a series' tone and plot types without touching the mechanics.
- **Genre check.** "Genre check" at Stage 3 and 4 scores a series against
  the conventions (hooks, openings, turns, dialogue, locations) and fixes
  em dashes; the agent gets the rules, the check and a scene rewrite tool.
- **Claude Code as the text service.** Scripts and prompts can be written
  by the Claude Code CLI installed on this computer, through your
  subscription, instead of an API key. An `ANTHROPIC_API_KEY` in the
  environment no longer overrides the login ("Invalid API key").
- **Split into parts (Stage 3).** Cut the scene outline anywhere — between
  any scenes, or every N scenes — and create one project per part. Each part
  gets its scenes with everything already made for them (shots, prompts,
  frames, videos, layouts), the storyline, cast and styles; the original
  project stays whole.

## 2.15.0 — 2026-10-07

- **Nano Banana 2.1 by default.** New installs, and installs still on the
  old default, generate frames with `gemini-nano-banana-2.1` (up to 14
  references, consistency for 4 characters). Nano Banana Pro remains
  selectable in Settings; the Stage 5 Model tile names the model in use.
- **Compact image and video tabs (Stage 5).** One column: the media, one
  wide Create button that turns into the progress bar while rendering (Stop
  at its end), a grid of parameter tiles — mode, camera, dynamics, quality,
  seed, model; references and model for images — that step to the next
  value on click, and the prompt in its own box with its workflow and length
  in the header. The shot's assets and locations (and, for H3, the
  reference and keyframe rows) sit as matching boxes above the prompt box.
- **Seed per shot.** Each locally rendered video keeps its noise seed, and
  the video tab has a New seed / Same seed switch: "Same seed" replays the
  last seed so only your prompt, step count or frames change the result.
- **H3 in 8 or 4 steps.** The Stage 5 model picker lists MiniMax H3 at 20,
  8 and 4 sampling steps; 8 and 4 load the distilled LoRA found in
  ComfyUI/models/loras (MiniMax Acc 8-step or the turbo files) for every H3
  workflow — about 2.5× faster at 8 steps. The same choice is in Settings
  and replaces the MULTI-only Lightning switch.

## 2.14.0 — 2026-10-06

- **Krea (cloud API) for images and videos.** A Krea API token in Settings
  gives access to many models through one service: Nano Banana Pro / 2,
  ChatGPT Image 2, Seedream 5 Pro and Runway Gen-4 Image for frames; Kling
  3.0 / 2.6, Veo 3.1, MiniMax H3 / H3 Max, Seedance 2.0 / 2.5, LTX-2.5 Pro,
  Wan 3.0, Gemini Omni Flash 1.1 and Runway Gen-4.5 for shot videos. Prompts
  are written in the chosen model's own format, clip lengths snap to what the
  model allows, Stop cancels the job on Krea's side, and models with their
  own sound mix get it on a separate lane like local H3.

## 2.13.0 — 2026-10-05

- **Spatial layout (Stage 4 and Stage 5).** A 3D window per scene: a
  checkerboard floor in one-metre squares, a coloured block figure for each
  character, simple labelled set boxes, and a camera with five real lenses.
  The 3D scene is on the left and the camera view on the right. "Build
  layout" lets the text model place everyone and the camera for every shot;
  you then drag figures, change pose and direction, and move the camera. A
  shot continues the previous shot's layout until you change it.
- **Prompts follow the layout.** For a scene that has a layout, image and
  video prompts are written from a measured description of each shot: who is
  where in the frame, how far from the camera, which way they face and look,
  the shot size and camera height. The window also warns when two characters
  swap sides of the frame between shots or a named character is out of frame.
- **Layout covers the whole scene's cast.** The 3D layout now holds every
  character who appears in any shot of the scene, and each one is marked as
  in or out of each shot ("In this shot"). Characters who arrive later are
  absent until then; you can also add or remove characters by hand. Fixes
  scenes where characters who enter after the first shot were missing.
- **The 3D layout is optional.** It is off by default; turn it on per project
  in Project settings ("Use the 3D layout in this project"). Each shot card at
  Stage 5 then has its own layout button.
- **Names enforced (Stages 3 and 4).** Character names in scene outlines,
  series plans and shot breakdowns are now corrected after the model answers:
  any Russian or Ukrainian form of a name is put back exactly as on the
  Stage 2 card.
- **Names exactly as on the cards (Stage 4).** Shot descriptions, dialogue
  and notes now use each character's English name exactly as written on the
  Stage 2 card — never translated or inflected, in any script language.
- **Rebuild one shot (3D layout).** "Rebuild shot" in the layout window lets
  the text model place the characters and camera again for the open shot
  only, keeping it continuous with the shots before and after it.
- **Agent: layout and shot tools.** An AI agent can now turn the 3D layout
  on, read it, have it built for a scene or one shot, move characters and the
  camera, set who is present, and duplicate a shot.
- **Duplicate a shot (Stage 4).** A copy icon next to the delete icon adds a
  copy of the shot right after it.
- **Stage 5 prompt header.** "Recreate prompt" is now a text button and Copy
  is an icon.
- **Cleaner Stage 4 and timeline.** The environment thumbnails are gone from
  the Stage 4 scene header, the duration label reads "Duration", and timeline
  clips no longer show a mute badge.
- **Much more detailed MiniMax H3 prompts.** Prompts now spell out the camera
  for the whole shot and, for every moving element, what moves, how fast, how
  many times and where it ends. Shots longer than 4 seconds with more than
  one beat are written with shot changes inside the one video.
- **Agent access.** An AI agent on your computer (for example Claude Code) can
  now operate StoryReel: run the stages, create frames, videos and voices,
  check each result and fix or flag problems. Turn it on in Settings →
  Interface → Agent access (desktop app, off by default) and run the shown
  command once to connect Claude Code. See docs/agent-api.md.
- **Checks the agent gets.** For every shot the app hands the agent the
  character, location and asset references, the previous shot's last frame,
  the shot's frames and a contact sheet of its video, plus measurements:
  video shorter than its slot, sound cut off at the end, voice longer than
  the shot.
- **Four attempts, then a flag.** Every generation the agent starts is
  counted per shot or stage; the fifth is refused and the item is flagged.
  Flags appear as a red flag button in the project header and a red dot on
  the shot's clip; resolving a flag lets the agent try again.

## 2.12.0 — 2026-10-03

- **Script export (Stage 4 and Project settings).** Once every scene has its
  shot breakdown, "Export script" saves the script to disk in one or both of
  two formats: the story text (the synopsis, then the whole story as plain
  narrative with no shot types, timings, camera or sound notes) and the
  marked-up script as JSON with everything from Stage 4.
- **Series: your own episode count and length.** Stage 2 of a short drama
  now has "Number of episodes" (1–200) and "Episode length" (30–600 seconds)
  with the total running time; the storyline, the series plan and the scene
  outlines are written for those numbers. The Short Drama Series rules no
  longer state a fixed episode length.
- **Stage 4: the "Storyboard preview & timeline" section is hidden.**
- **Style library without brand or personal names.** Ten image styles and
  three video presets named camera and film brands, studios, directors or a
  film title; those are replaced with descriptive wording (for example
  "Pixar 3D Magic" is now "Polished 3D Family Animation"). Styles you edited
  and your own styles are not touched.
- **Pinned versions (Stage 1).** A star on every idea card pins that story
  direction to a saved list that stays when new ideas are created; "Pin this
  plot" saves the approved plot as it reads now. The list is compact — titles only; click a
  title to unfold the full description. Any pinned version can be developed
  again later or removed from the list.
- **Keep a series in one project.** The series plan now ends with one
  "Production" section offering two ways: split into projects, or the new
  "Keep in this project": all episodes stay in the current
  project, Stage 3 gains a "Series plan / Scene outline" switch, the outline
  for the whole series is written a few episodes at a time, and you continue
  to Stage 4 in the same project. Best for short series.
- **Auto queue per scene (Stage 5).** The auto queue no longer waits for the
  whole project: it is available as soon as one scene has a video prompt and
  a first frame for every shot, and creates the videos of all such scenes.
  It makes videos only, and only for shots that have none.
- **Delete a video (Stage 5).** A trash button on the Video tab removes the
  shot's video (after a confirmation); the prompt and frames stay.
- **Progress on the Create video button (Stage 5).** While a video is being
  created the button turns into a progress bar with a percentage and the
  elapsed time. The percentage is an estimate learned from earlier runs on
  your machine; the elapsed time is exact. The progress button and its
  stop button share the width of the idle button, so the row does not move.
- **Fix: the video progress bar stays visible while you work on other shots.**
  Creating a prompt or an image on another shot used to hide the progress of
  a running video (the job itself kept running). Only one video is created at
  a time, so Create video on other shots is disabled meanwhile.
- **MiniMax H3: H3 speaks the lines, in English.** H3 video prompts now
  describe each dialogue or monologue (who speaks to whom, delivery, pauses,
  reactions) and include the spoken lines, translated into English when the
  script is in another language. "H3 native" is the default voice source for
  dialogue shots; shots that already have a voice clip, or that you set to
  TTS, keep H3 silent as before. Recreate a video prompt to apply it.
- **Camera and Dynamics selectors (Stage 5, Video tab).** "Camera" has six
  positions — Static, Handheld, Dolly, Crane, Drone, Shaky — and "Dynamics" has
  three — Calm, Active, Intense — for how much everyone in the frame moves.
  Both start from the scene description (shown outlined); pick a value and
  recreate the video prompt, or click the picked value again to go back. They apply to H3, LTX and Kling prompts.
- **Richer MiniMax H3 prompts.** H3 prompts now describe the main character's
  movement beat by beat, give secondary characters and extras their own
  activity, and must contain any spoken line in H3's dialogue format.
- **Stop a video generation (Stage 5).** A stop button next to the Create
  video button interrupts the running job on ComfyUI and halts any queue.
  With Kling it only stops waiting — a task Kling accepted still runs and is
  billed there.
- **Auto queue: "Abort creation".** While the auto queue runs, its button
  reads "Abort creation" with the progress count beside it. Aborting now
  interrupts the video being created instead of waiting for it to finish.
- **Video timeout raised to 60 minutes** (was 15 for ComfyUI, 25 for Kling).
- **Change companions.** Technical descriptions of every change are kept per
  version in docs/changes/.

## 2.11.0 — 2026-10-01

- **Fix: "The model returned an unexpected format" on text generation.** The
  current Claude models think before answering and that thinking counts
  against the output limit, which was sized for the answer alone — so the
  answer was cut off or never started. Requests now leave room for the
  thinking, run at medium effort, and repeat once with a larger limit when an
  answer is still cut off. The error now says what happened (cut off,
  declined, empty, or unreadable) instead of one catch-all message.
- **Short drama template (new project).** A fourth project type next to the
  three lengths: a vertical series of 3–100 episodes, 1.5–2 minutes each.
  You set the number of episodes; the frame defaults to 9:16. Stage 1 pitches
  series directions and Stage 2 writes the storyline for exactly that many
  episodes.
- **Short Drama Series rules in the style library.** A new script style holds
  the full instructions for developing a concept into such a series (premise
  and tropes, the underdog and the cast, the humiliation–reversal engine, the
  shape of the run, the episode, dialogue, vertical staging, production
  limits). New series projects select it; edit it on the Styles page to
  change how series are written.
- **Series plan (Stage 3 of a series).** The story is broken into main
  sections, each ending on an intermediate finale, then every section into
  episodes, each a mini-story ending on a cliffhanger the next one picks up.
  Sections, episodes and cliffhangers are editable; one section can be
  rewritten on its own; a stopped or failed run continues with "Create
  missing episodes".
- **Split into projects.** The finished plan is split into parts of 5–10
  episodes (you pick the size; parts end on a section finale where lengths
  allow) and a separate project is created for each. A part project gets the
  storyline, the cast with photos and its episodes, opens at Stage 3 and
  writes a scene outline of 1–3 scenes per episode.
- **"Create prompt" on the generation button (Stage 5).** When a shot has no
  image, video or voice prompt yet, the Create image / Create video / Create
  sound button turns into "Create prompt" and writes that one prompt; once
  the prompt exists the button goes back to creating the media.
- **Wording: Create / Recreate.** Every button, hint and confirmation that
  said Generate / Regenerate now says Create / Recreate (EN, RU, UA).
- **Preview transport redesigned.** The video preview has one Play/Pause button
  (the icon follows the state) instead of separate Play and Pause, and the
  half-speed control is a readable "0.5×" toggle — on for half speed, off
  for normal. The shot pop-up uses the same controls.
- **Split A/V removed.** The button is gone from the assembly toolbar. Audio
  lanes already split in existing projects stay as they are.
- **Add audio layer** has an audio icon (a waveform with a plus) instead of a
  bare plus.
- **Locations sit on the assets line.** On the shot card the location tiles
  share one row with the asset tiles instead of a row of their own.

## 2.10.2 — 2026-10-01

- **Anthropic models updated.** The text-model list is now Claude Sonnet 5.5
  (default), Opus 5.5, Fable 5.1 and Haiku 4.5. A saved choice of a retired
  model moves over on its own: Sonnet 5 to Sonnet 5.5, Opus 4.8 to Opus 5.5.

## 2.10.0 — 2026-10-01

- **Content policy (Settings → Interface).** Upload a Markdown file of rules
  and restrictions, pick the active one from the list of uploaded policies
  (or "No policy"), delete the ones no longer needed. A file uploaded under
  an existing name replaces the earlier text.
- **The policy applies to every generation at every stage.** Text generation
  carries the policy in its instructions; image, storyboard, cover, video
  (MiniMax H3, LTX, Kling), voice, music and sound-effect prompts are checked
  by the text model before anything is sent — including prompts edited by
  hand.
- **A conflicting request is not started.** A message in the center of the
  screen explains the refusal and quotes the rule it conflicts with. When the
  check itself cannot run (no text API key, no network), generation is
  blocked as well and the message says why. A refusal also stops the scene
  queue and the automatic queue — the remaining items are not started.
- **Any number of locations per scene.** A scene is no longer limited to one
  set of environment photos: it holds a list of named locations, each with up
  to 6 photos. New locations come from uploaded photos or from the library
  (scene panel and shot card). On a shot card the scene's locations are tiles,
  like the assets — click one to switch it on or off for that shot; a shot
  uses the scene's first location until told otherwise. Frame prompts name
  each location with its reference images. Existing projects keep their
  photos as the scene's first location.
- **Fix: library cards follow the project.** Editing a character in a project
  (name, description, removing or adding photos, Extract, undo) now updates
  its card in the character library — before, the card changed only when a
  photo was added. The same applied to locations (renames and removed photos
  never reached the library; a library location also lost photos 4–6 on
  restart) and is fixed the same way. A card's type and, for locations, its
  description set in the library are no longer overwritten. Assets were not
  affected: shots use the library asset itself, not a copy.

## 2.9.0 — 2026-10-01

- **Actor groups (Stage 2).** Several characters can be joined into a group
  that acts as one entity — a band, a crew, a family. A group has a name, a
  description of how it looks together, and members picked from the cast
  (click a character to add or remove it; "+ New member" creates a
  character straight into the group). Each member keeps their own photo.
- **A group named in a shot stands for all its members.** When a shot's
  action, dialogue or notes name the group ("The Dusty Trailers walk on
  stage"), every member's photo is attached as a face reference, and the
  image prompt says which image is which member and that they appear
  together. Naming one member alone attaches only that member. Inflected
  forms and the name without its leading "The" are recognised.
- With a group in the shot the face-reference cap rises from 4 to 6 (Gemini;
  local Flux.2 Klein still takes two images in total).
- The script, shot-breakdown and prompt writers get the groups in their cast
  list, so they treat a group as one unit made of those specific people.
  Groups are included in the script export; deleting a character removes it
  from its groups; regenerating the storyline keeps the groups but empties
  their member lists (the cast is new).
- **Character-profile rules, in the app.** A "?" next to Characters in Stage
  2 opens a panel with the rules profiles follow: what each field is for,
  the first photo versus the others, how names are matched in shots, how
  profiles reach the prompts, groups, and the limits. The profile's fields
  and photos carry their own hover hints (the first photo is marked as the
  face reference, the others as extras).
- **Hover hints everywhere.** Every button, header, selector and indicator
  across the app now explains itself on mouse-over — about 230 elements
  that had none: generic actions (Cancel, Save, Close, Edit, Delete…),
  every stage's generate / batch / continue buttons, the stage bar, the
  shot workbench (tabs, model and voice selectors, resolution, takes, trim
  nudges), the timeline (track heads, clip lengths, timecode, music / SFX /
  render), all Settings selectors, the pop-ups' titles, upload/import
  buttons, project-card progress, tags and counters. In EN / RU / UA.
- **Fixed: text fields that would not take typing.** After any confirmation
  or warning box ("replace the prompts?", "switch the model?", a missing-key
  notice…) the window could come back without keyboard focus on the page:
  no caret in any field, no typing, until the window was switched away and
  back. Those boxes are now shown by the app's main process, which hands
  focus back to the page, and the page also takes the keyboard whenever the
  window is activated.

## 2.8.0 — 2026-09-30

- **Trim shots from both sides.** Every timeline clip now has a trim handle
  on its left edge as well: dragging it cuts (or restores) the beginning of
  the shot — the in-point moves inside the source clip while the end stays.
  The right edge trims the end as before. The shot's own detached audio
  (H3 mix, split A/V) follows the in-point, so sound and picture stay
  together.
- **Shot pop-up (double-click a clip).** One shot in isolation: a small
  preview, its own transport (to in-point, play, half speed, pause), and a
  trim bar over the shot's source clip with an in- and an out-handle, ±0.1 s
  nudges and a live length readout. Dragging a handle scrubs the preview to
  that frame; the hatched area marks where the clip's last frame would
  hold. A shot without a video only has a length; a multi-shot take is shown
  read-only.
- **Kling video generation (cloud API).** Settings → API keys has a Kling
  API key field; Settings → Video offers "Kling" as the video model with a
  model choice (Kling 3.0, 3.0 Turbo, 2.6, 2.5 Turbo). Shots render from the
  first frame, or first + last frame when a final frame exists and the model
  supports it, at the model's nearest allowed length (3–15 s on 3.0, 5 / 10 s
  on 2.x), 720p or 1080p. Uses Kling's current API (one static key); calls
  go through the app's main process because the API cannot be reached from a
  browser. Clips are rendered silent — voice and sound stay in the app.
- **Kling prompts follow Kling's own structure.** With Kling selected, video
  prompts are written to the developers' image-to-video formula — Subject +
  Movement, Background + Movement, one camera instruction in Kling's
  vocabulary — and their rules: motion only (the frame carries the scene),
  simple sentences, an action that fits the clip length, time-coded beats
  for longer clips, no counts or complex physics, negatives as plain
  sentences, a first → last frame bridge when a final frame exists, and
  "single continuous shot, no cuts".
- **Model picker in the prompt header.** The image and the video prompt of a
  shot each have a dropdown for the generation model (Nano Banana / Flux.2
  Klein; MiniMax H3 / LTX-2 / Kling). Picking one asks for confirmation —
  the model is an app-wide setting — and then offers to rewrite this shot's
  prompt in the chosen model's format. Image prompts are now written for
  the selected image model too.
- **Composition follows the intensity curve.** Shot breakdowns (Stage 4) and
  frame prompts (Stage 5) must not use the same or a near-identical
  composition more than twice in a row — the count carries across scene
  boundaries — and every shot type states framing and camera angle. Variety
  scales with the scene's kinetic energy: calm blocks may hold longer static
  compositions; high-energy blocks change composition every shot with
  top-down and ground-level views; extreme peaks add Dutch angles. Video
  prompts get the matching rule for camera moves.

## 2.7.3 — 2026-09-29

- **Location photos are back on the shot card.** Since 2.5 the scene's
  location photos (upload / pick from the library) were only shown when a
  scene label was selected; the shot card showed Assets alone. The card now
  shows Location next to Assets with the same tiles; the scene panel keeps
  its copy.
- **Voice generation follows the shot's current length.** A saved voice
  prompt (SRT timings for OmniVoice, pacing for Gemini TTS) is written for
  the shot length at drafting time; regenerating after the shot was retimed
  reused it, so the speech ignored the new timing. The prompt now remembers
  the length it was timed for and is redrafted when the shot's duration
  changed.
- **The final frame is visible again.** The compact card hides pictures and
  the preview showed only the first frame, so a generated final frame had
  no place to appear. The card now shows a final-frame thumb next to its
  tools; clicking it puts the final frame into the preview (click again to
  enlarge), and picking any first-frame version switches the preview back.
- **The final frame keeps the shot's assets.** Final-frame generation only
  attached the first frame and any missing character, so a specific prop
  (a particular car, for instance) came back as a generic look-alike. The
  shot's asset photos are now attached as well, with the instruction to keep
  each one exactly as shown; with local Flux.2 Klein (two references) a
  missing character takes the slot before an asset.
- **Gemini TTS is the only voice engine.** The local OmniVoice / Chatterbox
  path (ComfyUI TTS workflow, voice library, design tags, language selector
  and the voice-service setting) is removed. The audio tab shows the Gemini
  TTS prompt, the voice selector and the director's cast; voice prompts
  drafted for OmniVoice are redrafted on the next generation.
- **The "Audio prompt (external audio model)" frame is gone.** It was a
  per-shot sound-design brief for tools outside the app that nothing in the
  app consumed. The audio tab now holds only the Gemini TTS prompt and its
  voice controls; scene prompt generation no longer produces audio prompts
  (existing ones stay in the project data, unused).

## 2.7.2 — 2026-09-29

- **Character references are picked per shot, up to four people.** A first
  frame used to get the first photo of the first three characters in the
  cast list, whoever was in the shot. Now the references are the characters
  the shot actually names in its action, dialogue or notes — in order of
  first mention, inflected forms included ("Анна" finds "Анны", "Tom" finds
  "Tom's") — and only those, so a face that is not in the shot is never
  suggested to the image model. A shot that names nobody falls back to the
  cast list order. The cap is four (was three); the final frame follows it.
- The image prompt now says which reference is who ("image 1 is Anna, image
  2 is Tom"), and asks to keep the faces distinct.
- The Characters switch shows how many references the shot will use; its
  tooltip lists their names.
- Local image generation (Flux.2 Klein) still takes two reference images in
  total — that is the model's limit.

## 2.7.1 — 2026-09-24

- **Sync to video** in the audio track menu (⋯ on a track head). One click
  moves the track's shot-linked clips — H3 mixes and split A/V clips — back
  under their shots after shots were dragged, reordered or retimed, and
  re-applies the shot's trim and length. Music, effects and uploaded clips
  have no shot to follow and stay where they are; the button is disabled
  on such tracks, and a toast reports how many clips moved.

## 2.7.0 — 2026-09-22

- **Audio clips sit exactly under their video.** Audio-lane clips (the H3
  mix detached after a video generation, voice, music, effects) were placed
  proportionally while the video clips carry gaps and minimum widths, so a
  clip appeared shifted backwards from its picture — more so further right.
  They now use the same measured clip geometry as the playhead, and dragging
  a clip maps the pointer through it too.
- **Auto queue.** A button under the timeline generates every missing first
  frame and every missing video, one after another, scene by scene, with a
  running count and a Cancel. It is enabled only when every shot already
  has both prompts (the tooltip says how many still lack one) and there is
  something to generate; existing images and videos are never regenerated.
  One confirmation for the whole project, then the workbench follows the
  queue through the scenes. While it runs, the same button becomes
  "Stop a/b" and halts the queue (the job already on the GPU finishes
  first).
- **"Palette from previous scene" lives on Shot 1.** The switch moved from
  the scene panel into the first shot's Apply row, in place of the plain
  "Palette" switch (which has nothing to inherit there — Shot 1 is the
  scene's palette source). Shots 2+ keep the "Palette" switch and follow
  the scene's own first frame once it exists.

## 2.6.1 — 2026-09-22

- **Palette from the previous scene.** A scene option in the Stage 5 scene
  panel (next to the style chips). When it is on, the scene's first frame —
  and every frame after it — is graded to the palette extracted from the
  previous scene's first frame, so the cut between scenes keeps one
  continuous look. Off for the first scene, and unavailable until the
  previous scene has a generated frame (the tooltip says which scene). The
  per-shot "Palette" switch then reads "Prev. palette" and shows those
  swatches; the prompt sent to the image model names the previous scene as
  the source.

## 2.6.0 — 2026-09-22

- **Timeline playhead is exact.** The red playhead, the range markers and
  scrubbing now map time through the measured clip positions instead of a
  proportional formula, so the gaps between clips and scenes no longer push
  the playhead off the shot — the drift grew with every shot and was worst
  at the end of long stories.
- **Scrub by dragging the playhead.** Drag the red bar (or its cap) to move
  through the film; playback stops and the preview follows the playhead,
  seeking a clip's video frame by frame. The playhead is always shown, so
  it can be grabbed at zero.
- **Drag-and-drop reordering, anywhere.** A shot can be dropped between any
  two clips — in its own scene or in another scene — and a scene label can
  be dropped before or after any scene; an accent bar shows the exact slot
  while dragging. Multi-shot takes move as one block.
- **Preview transport.** With the Video tab open, a minimal panel at the
  bottom centre of the preview plays the shot's clip: to start, play, half
  speed, pause — independent of timeline playback.
- **Image+ styles.** An image style can be marked "image+" (strict). The
  prompt builders then treat it as a binding style sheet: image prompts must
  reuse many of its exact terms, every "Avoid" item is a hard prohibition,
  and image generation / the cover follow the same rule. Marked styles show
  an image+ tag in the library, the selectors and the style chip.
- **Editable shot action.** The action text from Shot Breakdown is editable
  right in the shot's workbench card.
- **Compact video parameters.** Resolution and workflow sit on one line
  under the Generate button.
- A single generated first frame now appears in the version strip as the
  sole (selected) option.
- **Preview transport carries the file tools.** Open large preview and
  Download video moved from the shot card into the preview's transport,
  next to the playback buttons; the card's video tab keeps only Generate,
  Upload and — on the same row — the resolution and workflow switches.

**Audit (terminology, hardcoded values, styles, layout, controls).**
See `docs/ui-audit-backlog.md` for what was found and left for later.

- Terminology: every leftover "Stage 6" / "Final Assembly" / "Generation
  Prompts" string, tooltip, README line and code comment now describes the
  five-stage flow (the merged stage is Stage 5 · Generation & Assembly; the
  shot tools are "the shot workbench"). Orphaned keys (`stages.6`,
  `s5.continue`, `card.stage` "{n}/6") removed.
- Hardcoded values: a new `src/lib/config.js` is the single source for the
  default folders (now derived from the OS Documents folder via Electron —
  no more path baked in from one developer's machine), the ComfyUI URL
  (default is ComfyUI's own port 8188; the dev proxy follows it or
  `COMFY_URL`), the Claude/Gemini model ids, the stage count, the 2–10 s /
  0.5 s shot-duration rule and the six-version cap. Fifteen copies of the
  duration limits, ten copies of the folder/URL/model literals and ten
  copies of the stage count now read from it; the stage bar's column count
  follows it too.
- Drifts fixed: the script rules said "no shot longer than 15 s" while every
  timeline clamps to 10; three transition durations were 0.5 s for a
  12-frame overlap (0.48 s); the take ceiling was 360 frames while the
  largest valid count is 345; Ukrainian export dates used the en-US
  locale; Smart Edit's model and the SmartEdit result colour were literals;
  pop-up menus could open below the window edge.
- Styles: hard-coded colours that ignored the light/medium themes
  (preview blank, storyboard preview, clip numbers, lane eye, version
  thumb border, crimson hover) now use tokens; `color-scheme` follows the
  theme so native audio/video/number/range controls stop drawing light
  chrome on dark; the image+ tag renders as a real tag.
- Controls: one scale — radius 3 everywhere; 32 px default (`.btn.small`
  was 28), 38 px for the prominent action rows, 24 px for inline micro
  controls; header, refs, groom, preview-transport and overlay chips resized
  to it; icon sizes by role (14 in text/overlay, 16 icon-only, 18 nav);
  icon-to-text spacing via the button gap alone; one disabled treatment for
  every control (segments, tiles, upload labels and form fields had none);
  text controls centre like icon buttons; prompt headers and tweak rows
  align on the centre line.
- Positioning: the audio row follows the image/video order (Generate,
  Upload, extras, Download); Stage 4's transport puts Play first like Stage
  5; the music, sound-FX, smart-cut and transitions pop-ups use the standard
  modal footer (Close, then the primary action, right-aligned) and h2 titles.
- Keyboard: timeline clips and scene labels are focusable and respond to
  Enter/Space; every upload control is reachable by Tab (the file input is
  visually hidden, not `hidden`) and shows the focus ring; version delete
  badges are focusable and revealed on focus.
- Layout: the preview/workbench height follows the window
  (`clamp(360px, 62vh, 560px)`; stacked layout caps the bench at 50 vh);
  the settings panel scrolls on short windows; long style names, scene
  titles, cast lists, modal headings and style texts wrap or clip with a
  tooltip; the timeline footer, style actions and voice grid wrap instead
  of overflowing; scene labels show the scene name in their tooltip.

## 2.5.0 — 2026-09-21

**Five stages.** Generation Prompts and Final Assembly are now one workspace,
"Generation & Assembly" (Stage 5). Projects that were on the old stage 6
open there; project cards count out of 5.

- **Split workspace above the timeline.** The left half is the preview
  (the selected shot's video, or its first frame); the right half is the
  shot workbench — everything that used to be a Stage 5 shot card, in a
  compact single-column layout: Image / Video / Audio tabs, every action row,
  the version strip, takes, references, keyframes and the voice source. The
  prompt editor sits under the result and folds away with one click, so a
  shot's tools fit the panel without scrolling once it is folded.
- **Timeline selection drives the workbench.** Clicking a clip selects that
  shot, moves the playhead to its start (so Play continues from there) and
  loads its tools on the right. Clicking a scene label selects the scene:
  the right panel then shows the scene's tools — generate / regenerate
  prompts for the scene, prompts for all scenes, the engine rewrite, scene
  media, the asset library, the dynamics plan, location photos and the
  style chips. The selected scene label is underlined in the accent colour.
- The timeline is divided into scenes as before (labels, drag to reorder);
  Render, music, sound effects, smart cut, split A/V and transitions stay
  under the timeline.
- Location photos now live with the scene tools rather than being repeated
  on every shot card.
- Fixed: uploading the same first-frame file twice created two identical
  versions, and the newer thumb could never be made current. An upload
  that matches an existing version now selects it; duplicates already in a
  project collapse into one.

## 2.2.0 — 2026-09-21

Backup release before the Stage 5 / Stage 6 merge planned for 2.5.

- **MiniMax H3 multi-frame mode (MULTI).** A third H3 workflow next to
  image-to-video and reference mode: one generation pinned to several stills
  at exact seconds. The shot's first frame is Picture 1; every keyframe you add
  is anchored on the output timeline and also handed to the text encoder as
  Picture 2, 3… An audio take can be anchored the same way. Choosing MULTI on a
  multi-shot take seeds the members' first frames at the take's cut times.
  A new keyframe editor lists the anchors with their times; Stage 6 draws them
  on the clip. Optional Lightning LoRA (4 steps) for MULTI only, off by
  default. The prompt writer gained a six-section keyframe template with
  exact-timestamp rules learned from MiniMax's reference workflow.
- **LTX-2.5 for image-to-video.** The i2v workflow now runs the LTX-2.5
  distilled transformer (half-resolution pass, latent upscale, full-size
  refinement, native audio) at 24 fps. First/last-frame and sound-to-video keep
  their LTX-2.3 workflows.
- Settings fit one screen with no scrollbars: video engine, H3 options and
  voice moved to a new **Video & voice** tab, and both model tabs use two
  columns.
- Main screen: an **Export project** button on every card; the Archive menu
  icon now matches the cards' archive icon at the same size.

## 2.1.0 — 2026-08-11

- Stage 6: **sound effect generation**. The new Sound FX button opens a pop-up
  where you describe one concrete sound and set its length (1–120 s); Stable
  Audio 3 Medium renders it locally and the clip lands on a shared "Sound FX"
  track at the playhead — scrub to the moment first, then generate.
- Stage 5: video prompts no longer ask the video model for music. H3 now
  scores nothing of its own — no soundtrack, no stingers, no humming ambience
  — leaving only character speech and sound effects, so the generated audio
  stops competing with the music you add in the edit.

## 2.0.0 — 2026-08-11

MiniMax H3 becomes the video engine. H3 renders picture and 32 kHz stereo
audio — dialogue, effects and score — in a single pass, can cut between
several shots inside one generation, and can be conditioned on reference
media instead of a single frame. This release rebuilds the video module
around those abilities. LTX-2.3 stays fully available and unchanged.

This release also carries everything from 1.20.0, which was never published.

- **H3 is the default engine** for new installs. Existing installs keep the
  engine they had and get a one-time notice pointing at Settings › Model
  selection — nothing switches under you.
- **Prompts are written for the chosen model.** Every video prompt remembers
  which engine it was written for; a prompt written for the other engine is
  flagged on its frame ("LTX → H3") and can be rewritten with one click, or
  per scene from the header. Batch generation now uses the selected engine's
  format too — previously it always produced LTX prompts.
- **Voice stays yours.** TTS (OmniVoice / Gemini) remains the default for
  dialogue on both engines. On H3 a shot can opt in to the model's own voice,
  which replaces the TTS panel with a speaker block (identity, timbre,
  delivery) that feeds the prompt. Shots left on TTS now tell H3 to act the
  line silently, so the generated video no longer speaks over your take.
- **H3 mix lane.** The native soundtrack of an H3 render is detached onto its
  own "H3 mix" lane in Stage 6, so it can be kept, muted or ducked under an
  ACE-Step score instead of being baked in.
- **Reference mode (ref2va).** A shot can be rendered from curated reference
  media instead of a first frame: character photos, location photos, shot
  frames, an earlier shot's video, a voice take — up to 9 images, 3 videos
  and 3 audio clips. A picker curates them within the documented budget, and
  Settings offers a stronger identity lock when a face drifts.
- **Multi-shot takes.** Combine 2–3 consecutive shots of a scene into one H3
  generation and the model renders the cuts itself, with continuity across
  them. Grouping is always your decision; the timeline shows the take as one
  clip with its internal cuts marked.
- **Reference-quality storyboards.** Stage 4 gains a Reference mode beside the
  quick sketches: frames rendered through the real image pipeline with the
  project's style and characters, good enough to hand H3 as storyboard
  references. Sketches remain for fast iteration.
- **Honest durations.** H3 only renders 17n+5 frame counts at 24 fps and
  rounds up, so a 4.0 s shot really is 4.46 s. Stage 5 states the snapped
  length next to the duration stepper and the timeline trims against the real
  file length, taking the overshoot off the tail so generated dialogue and the
  aligned first frame survive.
- **Preflight.** Before the first H3 render StoryReel checks that the node
  pack and model files are present and names exactly what is missing, instead
  of leaving ComfyUI's opaque "node type not found".
- Stage 6: the music pop-up has an editable **Length** field (10–300 s,
  defaulting to the film's length) with a one-click reset.
- Dashboard: the sort order now survives opening a project — "Last edited"
  used to silently reset to "Newest first".

## 1.20.0 — 2026-08-01

- Dashboard: pin a project with the star in a card's top-left corner and it
  leads the list in every sort order. Pinning is a view preference, so it
  never counts as editing the film.
- Dashboard: new "Last edited" sort order, alongside newest, oldest, A–Z and
  by stage.

- Stage 5 audio: bring your own take. An upload button next to Download loads
  any audio file for a shot, and a record button captures your voice straight
  from the system microphone — both become the shot's audio and drive the
  talking-video generation just like a generated voice.
- Stage 5 video: pick the generation workflow per shot — Auto, image-to-video,
  first/last-frame-to-video or sound-to-video. Auto keeps the previous
  behaviour (the richest workflow the shot's material allows); options whose
  material is missing stay disabled, and the row always states which workflow
  the next render will use.
- Stage 5 audio timing: set silence before and/or after the take, then press
  "Update audio" to build a new file from the silence plus the voice. The raw
  take is kept separately, so changing the padding never stacks silence on
  silence, and the shot's duration grows to fit the padded audio (so the
  talking-video render keeps the whole take).

## 1.19.2 — 2026-07-31

- Stage 5: the image version strip shows EVERY version as a thumbnail in a
  fixed creation order — the very first image at the start, new versions
  appended to the right. Selecting a version only moves the accent-ring
  highlight (clicking the selected thumb zooms it); nothing is reordered.
- Stage 6: the transition indicator is a small triangular tab in each shot's
  top-right corner; clicking it opens the transition picker.
- Stage 6: active-segment playback — two triangular markers on the ruler
  select the working window (whole film by default). Play runs only that
  window, and Render exports only it: boundary shots are trimmed on the fly,
  transitions and the audio timeline are re-mapped into the window.
- Transitions table: the description column is now the widest and nothing
  scrolls horizontally. Also unclamped the smart-cut, music and dynamics
  pop-ups, which the redesign had accidentally limited to 520px.
- Neutral (ink-toned) styling for the upload/generate squares — asset upload,
  character photo, scene environment photo, portrait generation — and the
  refine-text button; red now stays reserved for accents and primary actions.
- Performance: switching stages and screens no longer decodes every image up
  front — offscreen cards skip rendering entirely, images decode
  asynchronously, Stage 6 audio clips stop preloading their full data on
  mount, and the on-disk project mirror runs only when the app is idle.

## 1.19.1 — 2026-07-30

- Full-size image pop-up: clicking any reference thumbnail — character
  portraits, scene environment photos, asset images, library photos — opens
  it in the full-screen viewer (Escape, ✕ or backdrop click closes).
- Settings › Interface: UI font selector with seven schemes — Cascadia Code
  (default), Cascadia Mono, Consolas, Archivo + mono headings, Archivo,
  Lucida Console and Bahnschrift. Archivo ships with the app; the mix scheme
  keeps headings in mono while text goes sans.
- Width alignment: the stage strip, Stage 6 preview and timeline all sit on
  the same content column as the other stages; project pages share the
  dashboard's width, so nothing jumps between screens.
- Project header: arrow-only back button aligned with the title, genres on
  the same line, title sizes to its text.
- Dashboard cards: left hairline, larger action icons; primary generate
  buttons show a highlight fill instead of a shadow; Stage 6 controls sit on
  one even 32px row; the Dynamics Plan icon lives in each stage's action row.
- The two-star mark replaces the magic wand everywhere; Stage 3's script
  style link matches Stage 5's chips.

## 1.19.0 — 2026-07-30

- Full UI redesign: the "quiet editorial" system by Claude Design. Flat
  ink-on-paper surfaces, monospace typography, hairline grid lines, a single
  red accent, text-and-icon buttons instead of boxed ones, and restrained,
  fast motion throughout. Every feature and control from 1.18.2 is preserved.
- Three color themes rebuilt for the new language: Ink (dark), Newsprint
  (medium) and Paper (light), with text, hairline and accent colors tuned per
  theme.
- Dashboard: hairline project grid with full-bleed cover cells — covers render
  grayscale at rest and regain full color on hover; per-card progress shown as
  six accent segments with a tabular counter; whole card opens the project.
- Navigation moved from the left rail to a horizontal header bar with the ink
  logo tile, app name and version, and nav icons; search lives in the page
  title row.
- Project pipeline: the stage strip and scene tabs are flat hairline cells
  with "0N" numerals, red completion checks and an inverted active cell.
- Stage 5 editor, Stage 6 timeline, all modals and toasts retoned to the
  editorial palette.

## 1.18.2 — 2026-07-28

- New app logo and icon: the StoryReel bracket-and-camera mark now appears in
  the sidebar, on empty pages, in the browser tab and as the Windows and macOS
  application icon.
- Style assistant: describe the look you want in plain language and the
  assistant writes a complete style for the chosen category — script, image or
  video — following the rules of the engine that consumes it. Refine it with
  follow-up notes until it fits, then save it to the library. Available on the
  Styles page and in a project's style manager.
- Style library page: script, image and video styles now have their own page on
  the sidebar, under Locations, with search, add, edit, duplicate and delete.
- Project cards are colour-coded by progress: green at stage 1, blue deepening
  through stages 2–5, violet once the final cut is being assembled.
- Renaming a project no longer scatters folders: each project keeps ONE folder,
  which is renamed with the project. Settings › Backups gains the projects
  folder with Browse and Open buttons, plus "Find duplicate folders" to clear
  the copies left by the old behaviour.

## 1.18.1 — 2026-07-26

- Stage 5: upload a ready-made final frame for a shot — a new corner-brackets
  upload button next to "Create final frame" in the image controls. The
  uploaded frame replaces a generated one if present, and video generation
  automatically switches to the first/last-frame workflow.
- Per-shot prompt regeneration: a regenerate icon in each prompt frame's
  header (image, video and audio tabs) redoes just that one prompt with full
  scene context; nothing else changes.
- Video prompt engine rewritten to the official LTX-2/2.3 prompting rules:
  main action first, chronological literal motion, one camera behavior,
  ambient audio last; no character descriptions or names (the starting frame
  carries identity), no timestamps/framerates/second-counts. All 15 video
  motion presets updated to match (your edited or custom styles are kept).

## 1.18.0 — 2026-07-21

- Smart cut (Stage 6): describe the edit in plain words — "more dynamic",
  "slow down scene 2", "punchier cuts in the finale" — and Claude re-cuts
  the timeline: shot durations and the transitions between shots change to
  match the requested pacing, for the whole film or only the scenes you
  name. The total runtime may change freely. Shots with generated voice
  keep their length (their speech is timed to the shot), and shots whose
  new duration needs more footage than was generated are listed with the
  seconds required, so you can regenerate them at Stage 5.
- Auto-split A/V (Stage 6): one click detaches the audio track of every
  generated or uploaded video on the timeline into clips on a dedicated
  "Shot audio" lane — aligned to each shot's slot and trim, editable like
  any audio clip — and mutes the videos' own sound, exactly like unlinking
  audio in a traditional editor. Already-split shots are skipped.
- Transitions table (Stage 6): a reference of every transition between
  shots — what it does, how it renders, its audio bridge — with checkboxes
  to trim the list. Untick a transition and the automatic picker and the
  cut menu stop offering it (a disabled automatic pick falls back to a
  plain match-action cut; explicit choices on the timeline are kept).
- Video generation now pads each silent shot by +3 seconds instead of +2,
  leaving more spare footage for trims, transitions and re-cuts.

## 1.17.0 — 2026-07-19

Voice and dialogue

- Voice generation for shots (Stage 5): a "Generate sound" button in the
  audio tab (shown only for shots whose description contains character
  lines) speaks the dialogue. It runs on the local ComfyUI OmniVoice TTS
  workflow by default, or on the Gemini TTS cloud models — selectable in
  Settings → Model selection → Voice generation.
- A voice-director step drafts the input from the scene context (with the
  Action Dynamics block as the emotional fallback) and budgets the
  performance to the shot's duration. On OmniVoice it writes SRT blocks
  whose timestamps the engine hits natively, so each line lands on its
  beat; on Gemini TTS it writes a directed prompt (audio profile, scene,
  director's notes) with inline expression tags. The drafted text stays
  editable and re-usable.
- Character voices: OmniVoice casts from the real voice library (the
  reference-transcript voices in voices_examples) and clones them, so a
  character keeps the same voice across the whole film; multi-speaker
  shots switch voices per line. Gemini TTS casts from its 30 prebuilt
  voices, with up to two speakers per shot. Both can be overridden by
  hand in the audio tab, alongside voice-design tags (gender, age, pitch,
  whisper, accent) and a voice language selector.
- A shot's dialogue is now always carried into its audio prompt verbatim,
  even if the model omits it.
- Audio gets an inline player, download, regenerate and a local-outputs
  copy, and travels with project folders, ZIP exports and backups.

Video generation

- Dialogue shots render as talking video: with a generated voice, the
  shot goes through the LTX-2 sound+image-to-video workflow, which reads
  emotion, lip sync and pacing from the audio and first frame. These
  shots render at the exact shot duration so speech never gets trimmed,
  and their prompts stay deliberately brief. Silent shots keep the
  existing image-to-video / first-and-final-frame paths.
- SD/HD/FHD video resolution selector, carried through to the final
  render.

Stage 5

- Each shot is one compact frame: a header (shot number, duration
  stepper, image and video style chips, action) above three tabs —
  Image, Video, Audio — each holding the prompt and its tools on the
  left and playback with generation controls on the right. The audio tab
  appears only for shots with dialogue; a dot marks tabs whose media
  exists, and errors surface above the tabs.
- "Tweak" under the image and video prompts: type a plain-language
  adjustment and Claude rewrites the technical prompt in place.
- "Regenerate prompts for this scene" now also regenerates audio prompts.
- Generating scene media asks for confirmation first, stating how many
  images and videos it will produce.
- Generated videos open in a large pop-up, matching the image preview.
- Image prompts now require the scene to fill the frame edge to edge —
  no black bars or empty margins.
- Up to 6 environment references with multi-file upload; environment
  references moved fully to Stage 5.

Stage 6

- Audio is a full multi-layer timeline: layers with enable/disable,
  volume and rename; clips uploaded in bulk (placed at the playhead),
  dragged, trimmed from either edge and given fade-in/out. Everything
  plays live in the preview and mixes identically into the render.
  Existing music/voice uploads migrate automatically.
- Individual shots can be muted, in both the preview and the render.
- The timeline gained compact track heads (V1, A1, A2 …) with per-track
  options in a menu, and the video and audio strips now start at exactly
  the same point.
- Fixed shots that appeared frozen during preview, and a final shot that
  rendered as the previous shot's last frame: clips shorter than their
  slot now hold their own last frame in both preview and render.

Project, settings and navigation

- Project saving rework: every project mirrors continuously into its own
  folder (project.md with all data except media, plus images, videos and
  audio as standard files); export bundles a project into a single ZIP
  with a destination prompt, and import accepts those ZIPs.
- Smart Edit: a Stop button interrupts the request mid-flight and an
  elapsed timer shows progress.
- Styles: export/import all three style types in one file.
- Color scheme moved to the top bar as a three-state cycling button;
  Settings reorganized into Backups / API setup / Model selection /
  Interface tabs that auto-size to the tallest tab. The reminder about
  changes affecting later stages can now be switched off.
- Scene navigation on Stages 4 and 5 redesigned as wrapping rectangular
  buttons matching the stage bar; the Action Dynamics plan moved into a
  pop-up behind a chart button, and stage descriptions became tooltips
  on the stage header.
- Stage 4 storyboard preview: action-only caption at 20px beside the
  frame, Pause and Stop controls, and a "no text in frames" restriction
  in the storyboard prompt.
- Theme-aware violet scrollbars everywhere; copy buttons now work in the
  packaged app.

## 1.15.0 — 2026-07-16

- New image service option: shot images and editing at Stage 5 can run on
  the local ComfyUI Flux.2 Klein 9B workflow instead of Gemini (Settings →
  Generation services). It accepts up to two reference images (characters
  take priority, then location, then assets); with a single reference the
  second image input is bypassed automatically, and editing (Refine, final
  frame, location reference) uses the current frame as a reference.
- Stage 5 shot editor redesigned into split panels on one shared grid:
  prompt management (title, duration stepper, shot-type chip, action, the
  prompt in a deep well, an "Apply" block of pill toggle switches) on the
  left; the generated media with its controls on the right — flush halves
  separated by a 2px divider, icon-only secondary buttons matching the
  primary button height, and image versions hovering over the preview with
  an ✕ on each variant to remove it from the stack.
- Stage 4: while the storyboard animatic plays, a live caption beside the
  preview shows the scene title, shot number/type/location, the action and
  the dialogue line, following the playhead from shot to shot.
- The update notification pop-up is larger and far more visible.

- Stage 5 redesigned into two halves: the left half holds the prompts and
  everything that manages them; the right half holds the generated images
  and videos with every generation control — assets in the shot, upload
  image, create final frame, the quick image edit field and the environment
  references. The reference options (characters, location, assets, scene
  palette) are grouped into one compact "Apply" toggle block sitting left of
  the image, and "Turn into location reference" moved from an overlay icon
  into the image control row. The video controls follow the same compact
  design.
- Clicking any generated frame opens it in a large pop-up viewer.
- Per-shot timing at Stage 5: each shot card now carries a −/+ duration
  stepper (2–10s, half-second steps) that also updates the Stage 4 and
  Stage 6 timelines.
- Audio prompts: a new per-shot audio prompt (character phrases verbatim
  with precise in-shot timing, voice directions, ambience) for an external
  audio-generation model, generated per scene with one click and editable
  like the other prompts.
- Stage 6 audio timeline: music and voice-over lanes under the video track;
  upload a ready-made music track for the whole film and/or finished
  character voice-overs — both are mixed into the FFmpeg render (music as a
  bed, voice-over at full level, trimmed/padded to the film's exact length).
  A "Voice-over script" window shows every character phrase with exact
  film-absolute timing.
- Video prompts no longer state the clip's total duration or explain the
  editing mechanics (the "Generate exactly N seconds…" preamble) — the
  video model now only sees the motion itself. The +2s padding still
  applies internally.
- Automatic head/tail trimming reduced from 20 to 15 frames (0.6s at 25 fps)
  everywhere trims are calculated.
- Fixed the selected color scheme not applying to the timeline zoom
  dropdown, the transition picker menu and links — they were hardcoded to
  dark colors and unreadable in the light/medium themes.

## 1.14.1 — 2026-07-15

- Stage 6: the FFmpeg render can now be cancelled mid-run — the Cancel
  button kills the encoder process and cleans up without treating it as an
  error.
- Stage 1 now enforces production constraints on every pitched idea: no
  single-continuous-take ("oner") sequences, no split-screen or
  picture-in-picture layouts, no shot longer than 15 seconds (ideally ≤10),
  and every shot is exactly one frame captured by one camera.
- Stage 5: upload your own finished image or video for any shot (the video's
  duration is probed and recorded so montage math stays correct).
- Stage 5: a Delete button on the final frame reverts a shot to the
  first-frame-only (i2v) workflow.
- Stage 5: "Generate scene media" button batch-generates every missing image
  and then every missing video in the scene, with progress and a Cancel.
- Stage 5: scene location references can now be added per scene — upload a
  photo or pick one from the library.
- Stage 2: a wand button on each character card generates a reference
  portrait straight from the character's description (1:1, chest-up, evenly
  lit) and files it into the character's photos and the library.
- Stage 5: scene color palette — the dominant colors of the scene's first
  generated frame are extracted and injected into subsequent frame prompts
  so the whole scene grades consistently; a per-shot toggle disables it.
- Fixed: edits made to a video prompt were ignored on re-generation (the
  generator read a stale copy of the project); it now reads the live state
  at call time.

## 1.14.0 — 2026-07-14

- The Stage-6 render engine switched from realtime canvas capture to a
  built-in FFmpeg engine (bundled binary, runs in the Electron main process):
  frame-exact assembly instead of realtime playback recording, H.264 .mp4
  output with AAC audio, live progress, and the file saved straight into the
  outputs folder. Trims, transition timing and the "never stretch frames"
  rule carry over exactly; the realtime engine remains as a fallback for
  browser use.
- Seven new editing techniques joined the transition palette — Dissolve, Dip
  to black, Dip to white, Wipe, Slide, Circle open and Whip pan — and the cut
  badge now opens a proper picker menu (with Auto-by-dynamics and all
  techniques) instead of click-cycling.
- Fixed sequence playback freezing on the first frame in the Stage-6 preview:
  clip switches now wait for media metadata before seeking, fall back to
  muted playback when unmuted play is blocked or stalls, add a watchdog that
  kicks a stuck clip, and pre-warm the next clip's decoder.

## 1.13.0 — 2026-07-14

- Action Dynamics Plan: Stage 3 now writes the film's pacing schedule
  alongside the scene outline — rhythm blocks with kinetic energy, dialogue
  volume, shot density and a camera-momentum contract, derived from the
  synopsis and script style. A collapsible dual-line Dynamics Visualizer
  (kinetic energy + audio rhythm over time) appears on Stages 3–6, with a
  live playhead cursor on Stage 6.
- Plan-constrained generation: Stage 4 shot lengths are mathematically bound
  to each block's shot density (low 5–10s … hyper-kinetic 2–3s) and the
  breakdown prompt carries the block's motion/dialogue/camera contract.
  Stage 5 video prompts embed each shot's generation payload and must cite
  its dynamics; every video generation request adds the +2 seconds padding
  (the raw duration is stored per shot).
- Smart montage (Stage 6): raw clips are auto-trimmed 20 frames head and
  tail (0.8s at 25 fps) to mask AI ramp-up and tail degradation — hatched
  marks show the trimmed regions, and per-shot head/tail trims are manually
  adjustable in the footer. Transitions are chosen by the dynamics rules
  engine (low→high smash cut + J-cut, high→high match-action cut, matching
  low→low directional crossfade + L-cut, high→low rest cut) with a clickable
  badge on every cut to override. The preview honors trims; the renderer
  implements real crossfades and J-cut/L-cut audio bridges using the trimmed
  footage as transition material, so timeline timing never shifts.

## 1.12.4 — 2026-07-13

- The square upload / from-library photo buttons are hard-clamped to 64×64
  (min/max + aspect-ratio + fixed flex basis) on every page — Stage 2
  character cards, Stage 4 environment references, Stage 5 shot assets and
  the assets manager — so no layout or display-scaling context can stretch
  them.
- Stage 5 header: the Image/Video style chips moved to the top right (level
  with the stage title), and the "Assets library" button moved down into the
  action row, right-aligned on the same line as "Prompts for all scenes".

## 1.12.3 — 2026-07-12

- Stage 2: the Script / Image / Video style selectors sit in one horizontal
  row beside the cover, with their labels on the same line as the "Project
  cover" label, taller rounded selects, and a hint underneath.
- Stage 6: the timeline Scale control moved into the timeline footer and is
  styled like the shot-length nudge control next to it — compact mono
  "Scale − [40 px/s] +" instead of the old multi-line toolbar.

## 1.12.2 — 2026-07-12

- The image-prompt writer now carries motion across frames too: a FRAME
  CONTINUITY (STATE TRACKING) block in its system instructions mirrors the
  video writer's continuity rules — each shot's first frame freezes the
  momentum carried from the previous shot's end (Inertia Law, match on
  action, motion-freeze vocabulary like "frozen mid-stride"), never resetting
  characters to a neutral pose between shots; the scene's first shot derives
  its entry state from its own action. The FIRST FRAME TIMING example was
  harmonized so "second zero" and carried momentum don't contradict.

## 1.12.1 — 2026-07-12

- Video Motion system instruction gains CRITICAL RULE 3 (Continuity & State
  Tracking): each shot carries over the previous shot's momentum, velocity and
  posture (the Inertia Law, "match on action" openings, no reset to a neutral
  pose between cuts). Actor Kinetics now anchors shot openings with continuous
  gerunds ("Continuing their brisk walk…"), and the example output demonstrates
  a continuous action. Since all shots of a scene are written in one call, each
  shot chains to the one above it; the scene's first shot derives its entry
  momentum from its own action.

## 1.12.0 — 2026-07-12

- Assets library: upload and reuse your own images — logos, props, wardrobe,
  UI screenshots — across projects. An "Assets library" button at the top of
  Stage 5 opens a manager to create named assets (with a description) and edit
  or delete them.
- Per-shot assets: each Stage 5 shot has an "Assets in this shot" row (like the
  character-photo row) to attach assets from the library or upload a new one.
  Attached assets are sent to image generation alongside the character and
  location references, described by name so the model places them accurately;
  a "Use assets" toggle turns them off per shot.
- Stage 2: removed the "cover is generated automatically" note, and the Script
  / Image / Video style labels now sit directly above their selectors.

## 1.11.2 — 2026-07-12

- Stage 6 timeline now scales for long stories: a Scale selector (Fit + fixed
  px/second presets), − / + zoom buttons, and horizontal scroll. Stories with
  more than 12 shots auto-zoom so no clip is too small to grab; the playhead
  stays in view while playing, and edge-trim stays precise at any zoom. Short
  stories keep the fit-to-width view.

## 1.11.1 — 2026-07-12

- Fixed Gemini text generation failing with "quota exceeded / limit: 0" on
  free-tier keys: the engine used a Pro model that the free tier doesn't
  cover. It now detects a plan-unavailable model, skips it, and falls back to
  a Flash model (which has free-tier quota) automatically — and gives a clear
  message if no model on the key has quota.
- Fixed endless microphone permission requests in the macOS/desktop app: the
  Electron session now grants media permission once (with a proper macOS
  microphone usage description), instead of re-prompting on every recording.

## 1.11.0 — 2026-07-12

- "Refine text" button below every voice-input mic (plot, approved plot,
  synopsis, new project, smart edit): Gemini cleans the dictated text —
  removes filler words, false starts and speech accidentally captured from
  other people nearby, and fixes grammar and structure, keeping the language
  and meaning.
- Stage 2 character cards: "+ Upload photo" and "From library" are now square
  64px icon buttons matching the photo frames.
- Text generation service switcher: plots, scripts and prompts can run on
  Google Gemini instead of Claude (Settings → Generation services). The best
  text model is discovered automatically from your key; all key checks and
  error messages follow the selected service.

## 1.10.2 — 2026-07-12

- Styles are now visible throughout the pipeline: Stage 2 gets script/image/
  video style selectors right next to the cover image (two-way linked with
  the project settings), Stages 3 and 4 show a clickable "Script style" chip,
  and Stage 5 shows "Image style" and "Video style" chips — clicking any chip
  opens the project settings. Changing a style this way never triggers the
  stale-stages warning, matching the settings modal.
- Project cards on the main page now show all 6 stages in the progress ring
  (was still counting to 5).
- Stage stepper text is 20% smaller, giving the six-stage bar more room.

## 1.10.1 — 2026-07-12

- Fixed "ComfyUI HTTP 403" during video/storyboard generation in the desktop
  app: all ComfyUI traffic now runs through the Electron main process, which
  carries no browser Origin header — the reason ComfyUI's same-origin guard
  rejected renderer requests. Browser dev keeps using the /comfy proxy, and a
  403 now comes with an actionable hint.

## 1.10.0 — 2026-07-12

- Local video generation via ComfyUI (MCP ComfyUI setup): every Stage-5 shot
  with a first frame and a video prompt gets a "Generate video" button. With
  only a first frame it runs the LTX-2 image-to-video workflow (ltx_i2v);
  when a final frame exists it runs the first+last-frame workflow (ltx_flf2v).
  The result plays inline in a video player with the same regenerate/download
  corner icons as images, and a copy is saved into the local outputs folder
  (default D:\Claude work\ComfyUI\Output) in the desktop app.
- Settings now have a "Generation services" section: choose the Stage-4
  storyboard engine (Gemini lite or MCP ComfyUI Krea-2 Turbo) and the video
  engine (MCP ComfyUI — the only option for now), plus the ComfyUI server URL
  and the local outputs folder.
- Stage-4 storyboards can render through the local Krea-2 Turbo workflow
  (krea2_turbo_t2i); full-resolution copies land in the outputs folder.
- New Stage 6 — Final Assembly: the film assembles automatically from the
  planned shot timings. The preview player sits above an NLE timeline in the
  Stage-4 design; each shot's clip shows its video (preferred), else its
  first-frame image, else a placeholder. Scenes and shots reorder by drag &
  drop, durations trim with the clip-edge drag or ±0.5s nudges (extra time
  beyond a clip's video stays black — frames are never stretched), and
  "Render & save video" records the assembly (with audio) into a .webm file
  on your drive plus a copy in the outputs folder.
- The Electron app bridges the local ComfyUI server (Origin handling) and
  saves generated results to the outputs folder; the Vite dev server proxies
  /comfy for browser development.

## 1.9.4 — 2026-07-11

- Stage 5: a shot's first frame can now become a location reference — a map-pin
  icon on the image asks Gemini to remove all characters (reconstructing the
  environment behind them) and extend the frame boundaries in every direction
  at the same aspect ratio to reveal more of the space. The result is saved to
  the scene's location reference photos (max 3, newest kept) and the global
  location library, ready to feed image generation via the existing toggle.
- Stage 5 declutter: Download and Regenerate for the first and final frames
  are now small white icons on round semi-transparent black chips in the
  top-right corner of the image they belong to; the text buttons are gone
  (the "Generate image" / "Create Final Frame" buttons remain only until
  their image exists).
- The Copy label above prompt fields sits a few pixels higher, no longer
  touching the text area's edge.

## 1.9.3 — 2026-07-11

- Stage 4 timeline: shot durations can now be shortened, not just extended.
  The edge-trim drag captures the pointer so a leftward drag is no longer
  hijacked by the clip's reorder drag-and-drop, and the footer gains −0.5s /
  +0.5s nudge buttons for the selected clip (disabled at the 2s / 10s limits).
- FLF (first→last frame) generation on Stage 5: every shot with a generated
  first frame gets a "Create Final Frame" button. Claude examines the first
  frame plus the shot's plot description and writes an edit prompt for the
  final frame (the action's end state) that keeps the location, lighting,
  camera angle and framing exactly as in the first frame. If characters that
  belong in the final frame are missing from the first one, their reference
  photos are attached to the generation automatically so their appearance is
  preserved. The final frame renders at the same size to the right of the
  first frame, with its own download button, and survives export/import.

## 1.9.2 — 2026-07-11

- Stage 5 image prompts now describe the shot's INITIAL state (second zero,
  before the planned action starts to unfold) instead of drifting toward the
  action's midpoint: the generation instruction gets an explicit FIRST FRAME
  TIMING rule with a worked example, and uses the previous shot's end state
  as a cue for the opening state.

## 1.9.1 — 2026-07-11

- Stage 4 timeline clips are now editable: drag a clip's right edge to trim or
  extend its duration (snaps to 0.5s, clamped to the 2–10s shot rule) — the
  matching Shot Breakdown card's duration and all timecodes update live, just
  as drag-reordering already syncs shot order both ways.
- Shot duration inputs on the breakdown cards accept half-second steps.

## 1.9.0 — 2026-07-11

- Project cover generation now uses gemini-3.1-flash-lite-image (same automatic
  fallback discovery as the storyboard frames), keeping the image at the
  model's native resolution.
- Video style library updated with 15 motion presets (TV Commercial, Short
  Comedy Skit, 3D Pixar Animation, Dramatic Film, Sitcom, 90s Soap Opera, MTV
  Retro, Documentary Footage, Action Camera, FPV Drone, Classic Anime,
  Claymation, 2D Animated Film, Silent Film Era, Surveillance/CCTV). The three
  original factory video styles are retired unless you edited them; custom
  styles are untouched.
- Stage 5 video prompts are now generated by a dedicated Video Motion Prompt
  system instruction: it describes only how the starting frame changes over
  time (camera trajectory, actor kinetics, chronological timing and pauses,
  speech delivery and audio) and never restates static visuals. The selected
  video style is injected into the instruction; with no style selected, a
  neutral naturalistic default applies.
- Stage 5 now runs two focused generation calls per scene (image prompts, then
  video prompts) instead of one combined call, for both single-scene and
  process-all runs.

## 1.8.1 — 2026-07-11

- Storyboard preview frames now use gemini-3.1-flash-lite-image (with automatic
  fallback discovery if that id isn't available on the key).
- "Describe appearance from photos" now updates only the character's facial
  features, hairstyle and apparent age — personality, habits and every other
  non-appearance trait in the description is preserved verbatim.
- Smart edit icon is now a pencil + star.
- Stages selector: number and label keep identical size, weight and position in
  every state; added micro-animations (breathing glow on the selected stage,
  number pop on selection, draw-in checkmarks) with reduced-motion support.
- Stage 1 idea cards now lay out in a 2×2 grid.

## 1.8.0 — 2026-07-11

- Settings moved to a gear icon in the upper-right corner of every screen
  (replacing the avatar); the rail's bottom settings icon is gone.
- Stage navigation replaced with a gapless segmented stepper with light-spill
  states (design 2a), reskinned for all three themes.
- All project-page blocks now share the same width as the header and stepper.
- Project header actions (Smart edit, Export, Project settings, Settings) are
  icon-only, same-height buttons; the language selector there is the compact
  pill from the main page.
- One global language everywhere: it switches the interface and the script
  generation language instantly from any screen (image/video prompts stay
  English); the per-project language override is gone. Existing text is never
  rewritten by a language change.
- Animatic preview rebuilt as a video-editor-style timeline (design 3a): black
  surface, per-second time ruler, square clips proportional to duration,
  violet selection, red playhead, live timecode; click a clip to select/seek.
- "Copy" above prompt fields is now a plain clickable text link.

## 1.7.1 — 2026-07-11

- Stage 1 idea cards now note which random modifiers shaped that generation —
  e.g. "🎲 Oblique Strategy: The Spatial Limit · Genre Mashup: Neon Noir" —
  whenever at least one randomizer was active.

## 1.7.0 — 2026-07-11

- **Character library**: create, edit, delete and sort characters (by date,
  project, or type — male/female/child/animal/robot/other), reachable from a new
  rail icon on the main screen. Characters that get reference photos in Stage 2
  are added to the library automatically, and the Stage 2 photo button now
  offers "Upload photo" or "From library".
- **Location library**: the same for locations (interior/exterior/urban/nature/
  fantasy/other), with its rail icon directly below the characters icon. Stage 4
  scene environments sync to it and can be picked from it.
- **Stage 5 — image versions & refine**: regenerating no longer overwrites the
  shot image; up to 5 previous versions are kept as clickable thumbnails, and a
  new refine field ("make it darker, move camera lower…") sends the current
  image back to Nano Banana as an edit reference.
- **Stage 4 — low-res storyboard + timeline**: a cheap flash-image model renders
  rough ~320px frames per shot; an NLE-style timeline shows clips sized by their
  real 2–10s durations, supports drag-and-drop reordering, and plays the frames
  in sequence at real speed to judge pacing before spending on full renders.
- **8 new script styles** imported from text_styles.pdf (Ad Spot, Comedy Skit,
  Animated Film, Indie Drama, Thriller, Anime Action, Mockumentary, Visual Poem)
  and **20 new image styles** from visual styles.pdf (1970s Panavision, Cyberpunk
  Neon, IMAX Epic, Pixar 3D, Spider-Verse, Claymation and more) — added to the
  style library for both new and existing users.

## 1.6.1 — 2026-07-11

- Randomization Method 2 replaced: "Cliché Breaker" (which tuned the temperature
  parameter, now deprecated for Sonnet) is now **Auteur Persona** — it filters the
  idea through a random, highly opinionated auteur director's philosophy from a new
  library of 15. No temperature tuning is used anywhere.
- Stage 1 now uses a strong default plot-generation persona when no persona-setting
  randomization is active, so ideas stay bold and non-formulaic by default.

## 1.6.0 — 2026-07-11

- **Plot Randomization Engine** on Stage 1: pick up to two methods to steer idea
  generation. Selecting a third drops the oldest.
  - *Oblique Strategy* — injects a random creative constraint (from a library of
    30) as the plot's main structural friction.
  - *Cliché Breaker* — raises the model temperature to 0.95 and pushes for bold,
    non-formulaic ideas.
  - *Genre Mashup* — blends your idea with a random micro-tone (from a library of
    50, e.g. Neon Noir, Cozy Murder Mystery).
  - *Structural Variance* — forces each of the four pitches into a different
    narrative framework.
- Stage 1 now generates at temperature 0.7 by default.

## 1.5.1 — 2026-07-11

- Custom styles are now durable across updates: the style library is stored in a
  versioned format so future changes migrate it forward instead of dropping it;
  built-in styles are only seeded once and never overwrite your custom styles.
- The style library is included in **Settings → Backup** (export/import), so you
  can carry your styles to another machine or restore them after a reinstall.
  Importing merges styles by id, so existing custom styles are never lost.
- Unreadable style data is backed up for recovery instead of being discarded, and
  the app requests persistent storage so the browser/OS won't evict your data.

## 1.5.0 — 2026-07-11

- **Aspect ratio** for image & video, chosen when creating a project from an icon
  row (16:9, 4:3, 1:1, 3:4, 9:16) and changeable anytime in Project settings.
- Stage 5 prompts now state the chosen aspect ratio in every image and video
  prompt and compose for that frame; generated images are rendered at that ratio.

## 1.4.0 — 2026-07-10

- **Style library** replaces the per-project system prompt and prompt templates.
  Styles are reusable, organized in three independent categories, and managed in
  a library you can add to, edit and delete from:
  - **Script styles** govern the script text (stages 1–4) — e.g. a literary or
    documentary voice, or a genre.
  - **Image styles** govern image prompts, the project cover, and in-app image
    generation (stage 5 + cover).
  - **Video styles** govern the video prompts (stage 5).
- Each project selects one style per category (or none) in Project settings.
- The **Smart-edit agent no longer uses styles or custom instructions** — it runs
  on the standard Claude Sonnet 5 model.
- Existing per-project prompts are converted into library styles automatically on
  first launch, so nothing is lost.

## 1.3.0 — 2026-07-10

- Projects moved from localStorage to **IndexedDB** (hundreds of MB instead of
  ~5 MB — room for many fully illustrated projects). Existing data migrates
  automatically on first launch.
- Saves are **debounced and diffed**: only changed projects are written, at most
  twice a second, with a flush when the window closes — typing no longer
  re-serializes the whole library on every keystroke.
- **Batch generation is concurrent** (3 scenes at a time) and individual scene
  failures no longer stop the rest of the batch.
- Transient API errors (rate limits / overloaded / gateway) are **retried
  automatically** with backoff, for both Claude and Gemini calls.
- **API keys are encrypted at rest** in the desktop app via the OS keychain
  (Electron safeStorage); plain browsers keep the old behavior.
- **Undo / redo** for structural changes (deletes, reorders, regenerations,
  smart edits): Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z (text fields keep native undo).
- Scenes and shots are reordered by **drag and drop** (grip handle) instead of
  up/down buttons.
- **Update notification**: the app checks GitHub Releases on start and offers a
  download when a newer version exists; tag builds now publish releases
  automatically. (Silent auto-install would require code-signed builds.)

## 1.2.0 — 2026-07-08

- Smart-edit agent: describe one specific change (rename a character, move the
  story to night, swap a location…) and it is applied consistently across every
  stage — plot, synopsis, characters, scenes, shots and prompts — without
  regenerating anything.
- After editing an earlier stage, a pop-up suggests regenerating the later
  stages that may now be out of date.
- Three interface themes: Dark, Medium and Light (Settings → Theme).
- Stage navigation replaced with a single timeline of large segments; the
  current stage is highlighted with the violet gradient.
- New projects choose a script length: 10–30 seconds, 1–4 minutes or 5–10
  minutes. All generation targets that duration; shots stay 2–10 seconds.
- Voice-to-text input (microphone buttons on the plot, synopsis and smart-edit
  fields), transcribed via Gemini in the input language. The transcription
  model is auto-discovered from the models available to your API key (newest
  flash model preferred), so it keeps working as Google retires model versions.

## 1.1.4 — 2026-07-08

- Settings: "Fetch available models" button lists the image-capable models your
  Gemini key can use and lets you pick one, instead of typing the id.
- Generated cover and shot images are now rendered at ~2 megapixels.
- Text areas grow to fit their content — no more inner scrollbars on long prompts.
- Lighter-purple highlight for the active scene chips in Stages 4 and 5.
- Language / model dropdowns now use a dark purple menu (readable text).
- Primary (purple gradient) buttons now darken with a purple outline on hover
  instead of turning grey.
- Removed the duplicate back-arrow next to "Projects" in the project header.
- The app version is shown next to the app name again (name in bright purple).

## 1.1.3 — 2026-07-07

- Fixed a crash (black screen) when importing a project exported from an older
  version: projects are now normalized to the current schema on import and on
  load, so any older export opens correctly. No data is dropped.
- Standardized the export/import format (embedded project JSON tagged with a
  schema version); older files remain importable.
- Added an error boundary so an unexpected view error shows a recoverable
  message instead of blanking the whole app.

## 1.1.2 — 2026-07-07

- Google Gemini image generation (Nano Banana 2 / `gemini-3-pro-image-preview`,
  configurable in Settings alongside a new Gemini API key field).
- Stage 2: a project cover image is generated automatically from the synopsis —
  Claude picks the key visual, writes an English prompt, and Gemini renders it.
  The cover becomes the project card poster. Manual regenerate button included.
- Stage 5: each shot has a "Generate image" button that renders the image prompt
  with Gemini. Two checkboxes (both on by default) attach character reference
  photos and location reference photos so appearances and settings stay
  consistent; the attached references are described in the request. Generated
  images can be downloaded.
- Generated images are downscaled/compressed before being stored locally.

## 1.1.1 — 2026-07-07

- macOS build is now a **universal** binary (x64 + arm64): a single `.dmg` runs
  on both Intel Macs (e.g. 2018 models) and Apple Silicon. Requires macOS 11+.

## 1.1.0 — 2026-07-07

- Full visual redesign: dark-violet glassmorphic theme across the whole app.
- New Projects/home screen: persistent left icon rail, top bar with brand,
  centered search and language pill, and poster cards with a per-project stage
  progress ring, date badge, genre tags and an icon action row.
- Project cards use the first character/scene reference photo as the poster,
  falling back to a tinted placeholder.
- New sort options: Newest, Oldest, A–Z, and By stage.
- Archive screen restyled to match, sharing the rail navigation.
- Restyled project editor, stages, modals and inputs to the violet theme;
  replaced emoji controls with Lucide-style line icons.
- Added Plus Jakarta Sans (with system-ui fallback).

## 1.0.3 — 2026-07-06

- Per-project settings menu (🎛 in the project header) with:
  - editable project title;
  - a custom "System prompt" — extra instructions added to every generation in
    that project (tone, style rules, things to avoid), on top of the built-in rules;
  - optional image/video prompt templates — when set, Stage 5 fits each generated
    prompt to the template; left blank, prompts stay free-form as before.
- These settings travel with the project through .md export/import.

## 1.0.2 — 2026-07-06

- Ukrainian (UA) interface language, alongside English and Russian.
- Per-project script language override: each project can generate its content in
  EN, RU or UK independently of the app language (selector in the project header).
- "⚡ Break down all scenes" button on Stage 4 — batch-processes every scene with
  one click (skips scenes that already have breakdowns; offers full regeneration
  when everything is done).
- "⚡ Prompts for all scenes" button on Stage 5 — same one-click batch processing
  for image/video prompts.
- Duplicate button (⧉) on project cards for making variants of a project.
- Character cards accept up to 3 reference photos; a "Describe appearance from
  photos" button uses Claude vision to write the character description from them.
- Scenes accept up to 3 environment reference photos (Stage 4); they are sent to
  Claude during shot breakdown and prompt generation so locations, lighting and
  mood match the references.
- Export/import projects as .md: the exported script now embeds the full project
  data, and a new "Import project" button on the main page restores a complete
  project (including photos) from such a file.

## 1.0.1 — 2026-07-06

- Interface language selector (English / Russian): EN/RU dropdown on the main page
  and a setting in ⚙ Settings.
- Full UI translation, including localized dates and Markdown export headings.
- All script generation stages (ideas, storyline, outline, shot breakdown) now
  produce content in the selected language, regardless of input language.
- Image prompts (Nano Banana) and video prompts remain English-only by design.

## 1.0.0 — 2026-07-06

- Initial release: five-stage writing pipeline (Plot & Ideas → Storyline →
  Scene Outline → Shot Breakdown → Generation Prompts).
- Main page with project cards (title, genre tags, Open / Archive / Delete),
  keyword search, sort by creation date, and a separate Archive page.
- Per-user Anthropic API key and model selection in Settings; local storage
  with JSON backup export/import.
- Full script export as Markdown.
- Windows installer + portable exe; GitHub Actions workflow for Windows and
  macOS builds; StoryReel.bat launcher for running from source.
