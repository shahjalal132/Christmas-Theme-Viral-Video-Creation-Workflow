# VideoExpress UI map (4.0)

Controls and quirks used by the Christmas Mini Drama workflow. Seen live on a pre-release VideoExpress 4.0 server on 2026-12-22 unless marked "not verified". Labels can differ slightly on production; read the page and use the visible label.

## Top bar
- **New**, **Open**, **Save** (its arrow holds **Save Project As**), **Export Video**, **My Videos**. At narrow widths New and Open may sit in the ≡ menu at the top right.
- **New** shows a toast "New project created." and leaves the canvas on **Landscape 16:9**: click **Vertical 9:16** afterwards.
- The first **Save** of a new project opens **Save project** with a **Project name:** field; the toast says "Project is successfully saved." and the browser tab shows the name.
- **Export Video**: File name (the project name), Quality **High**, Resolution **FullHD**, Format **mp4** (already the defaults), **Create**, **Close**. A "Please wait…" toast follows; the export is listed in **My Videos** after about 1–3 minutes.
- **My Videos** is a dialog with Play, Download and Delete per row; it warns that files are kept for 50 days.
- A grey toast "The generation of your AI Video has been successfully completed." with **Show me** can cover the top-right corner for about 10 seconds. Never click **Show me** mid-task.

## Media Library
- **My Media** folders include **Images**, **My AI Images**, **My AI Characters**, **My AI Videos**, **Default**. Sort **Newest**.
- **Upload file** → **+ Add files** → **Media name** → **Upload files**. Accepts .jpg, .jpeg, .png, .gif up to 15 MB.
- **My AI Videos** cards: while rendering, a progress ring and the start of your prompt; when finished, the title becomes the app's rewritten prompt ("Starting from the opening frame…"). Each card shows duration and 1080x1920 in its tooltip; a 5 s request shows 00:00:06, a 4 s request 00:00:05.
- Right-click a card: Play, Download, **Add to Timeline**, **Details**, Redesign, Fix Video, Voice Changer, Save Audio, Save Last Frame, Organize, Delete, Create work copy, Share. Use only Add to Timeline and Details.
- **Details** shows the image prompt, the rewritten video prompt, the style and, at the bottom, **ID: <Video ID>**.

## Create with AI → Stylize Character
- **select** link → **Select Image** picker → folder (single click) → tile → **Choose**. The **Style** dropdown appears after the image loads: Realistic, 3D Pixar, Anime, Comic Book, Line Art, Watercolor.
- **Create Image** → **Original** / **New** tabs → **Save Image** (goes to My AI Images). The card has no X; use **Close**.

## Create with AI → Create Video From Prompt
- Ratio buttons **Landscape 16:9** / **Vertical 9:16** at the top. Settings can reset when the dialog reopens.
- **Image Prompt** and **Video and Audio Prompt** boxes. Leave the **Multi-Shot** toggle and **Use from Library** alone.
- **Image Type**: Human, 2D, 3D, Photorealistic (Cinematic), Other. Defaults on open: Human, Creative mode off, image enhancer ON, public gallery ON, Advanced Mode off.
- **Use Creative mode** greys out the Image Type dropdown: set the type first.
- **Automatically enhance my image prompt** re-ticks itself every time the Image Prompt is typed into.
- **Use Consistent Character** with **Reference Photo** / **Reference Photo 2** slots (trash icon on a thumbnail empties it; "+ More" adds slots). **Use Character** opens **Select Character** (saved characters by title, Newest first): picking one ticks Use Consistent Character and fills the next empty slot; it never replaces slot 1. Removing slot 1 does not move slot 2 up; slot 1 is required.
- A one-time Consistent Character **Disclaimer** (I Agree) may appear: not seen on the test accounts; the user accepts it.
- **Advanced Mode** reveals **Automatically enhance my video prompt** (unticked), **Video Only (No Sound)**, **Manual Video Length, sec** (slider 3–10, starts at 5; click the knob, then Arrow Left/Right).
- **Create Image** returns **one** picture (30–60 s); results stack in a slider and the newest is the centred, active one. Hover icons: zoom, **Save Image**, **Save character** (person icon → Title dialog → My AI Characters; the icon then disappears), **Save place**, delete.
- **Create Video**: the dialog then shows "Video: <id>" at the bottom and a toast says the video will be in My AI Videos. Ten clips submitted about 1.5 minutes apart were all accepted; a clip took about 3 minutes.
- A **Warning** after clicking a ratio means a start picture of the other shape is selected.

## Timeline
- Toolbar: Undo, Redo, Zoom out, Zoom in, add track, copy, paste, **Cut** (splits at the playhead), save frame.
- Each track row: **Auto Align Clips** (first icon), lock, mute, show, trash (deletes the WHOLE track).
- **Add to Timeline** appends the clip to the end of track 1, in the order added.
- Clip edges are drag handles. After three Zoom in clicks the scale was 80 px per second; always measure (width ÷ real length).
- Right-click a clip for **Delete**; the Delete key does nothing.
