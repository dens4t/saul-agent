# Affiliate Product Video

## Gather the brief

- Ask for or read from the conversation the product photos, the price claim, the use cases, the target duration and the language for dialogue.

- Use only a price the user gave or a source you checked in this task and say the price in the same form the user used, such as under 150rb.

- Write the dialogue before generating and keep it to one or two short spoken lines that fit the target duration, naming the price first and then the use cases.

## Clean the product photos

- Inspect each uploaded photo with `muse.exec` and Python PIL to get its size before cropping anything.

- Crop out screenshot framing such as black bars, phone status icons, app buttons and page dots when the photo is a screenshot, keeping only the product photo area.

- Save the cleaned crops to a working file and use those files as the video references instead of the raw screenshots.

- Check a cleaned crop by reading it back when the crop bounds were guessed from a screenshot layout.

## Generate the video

- Call `media.generate_video` with the cleaned product photos in the order the user gave them and the user request copied verbatim as the text entry.

- State in the request when given by the user that the opening must be a live model scene and must not show the still cropped photo.

- Generate one clip for a target of about 10 seconds and two clips for a target of 15 to 20 seconds, passing the first result snapshot id as resume_from_snapshot_id for the second clip.

- Stop at the clip limit for the message and deliver what succeeded if a later clip fails, naming the actual duration instead of the target.

## Assemble and verify

- Join two clips and trim to the exact target with `muse.exec` and ffmpeg using the concat demuxer, libx264 video and aac audio.

- Reassemble with the ffmpeg concat filter and a full re-encode when the concat demuxer gives a duration that does not equal the sum of the clips.

- Verify the finished file with ffprobe and report the measured duration from that output.

- Extract the first frame with ffmpeg and read it to confirm the video does not open on the cropped screenshot or on phone framing.

- Check that the product in the result still matches the photos in colour, pattern and shape before delivering and regenerate with the cleaned photos when it does not.

## Add the end text card

- Build the closing card from the cleaned product photo or a good frame of the finished video and crop out any phone status bar from a supplied example frame first.

- Put the headline at the top, such as BATIK ELEGAN PRIA, with a short premium or exclusive line under it.

- Put the call to action at the bottom in a strong banner, such as HARGA TERJANGKAU - PESAN SEKARANG, with LINK DI BIO under it and the stated price when the user gave one.

- Hold the end card for about 3 seconds as a silent segment at the same size, frame rate and audio format as the main video, then join it with the concat filter.

- Extract a frame from the end segment and read it to confirm the text is present, legible and not covered by screenshot framing.

## Deliver the result

- Deliver the finished video file in the reply with its sandbox link and include the full dialogue line in text so the user can reuse it as a caption or voice over script.

- Name the price and the use cases from the brief in one short sentence after the video.

- Offer one concrete next step only when it helps, such as a different duration, a different opening scene or a version without dialogue.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
