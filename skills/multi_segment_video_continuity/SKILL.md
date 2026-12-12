# Multi-segment Video Continuity

## Plan the segments

- Read the reference image and the requested total duration before you generate any segment.

- Split the total into equal short segments and list the scene elements that must stay identical in every segment such as camera position, room layout, furniture, objects, colours and lighting.

- Write one continuity instruction that names those elements and forbids new objects, people, text, camera moves and cuts, and reuse the same instruction for every segment.

- Vary only motion inside the scene such as rain intensity, steam or light flicker, and keep the place and composition unchanged.

## Chain each segment from the last frame

- Call `media.generate_video` for the first segment from the reference image and keep its final frame as the starting reference for the next segment.

- Extract the final frame of each finished segment with `/opt/hatch/bin/ffmpeg` and pass that exact frame as the reference image for the next segment.

- Continue the motion from the previous segment in the prompt and state that the first frame of the new segment must match the reference frame exactly.

- Keep the camera completely static across all segments unless the user asked for a move.

- Regenerate a segment when its opening frame or scene layout does not match the reference frame, and do not stitch it into the joined file.

## Verify seams and duration

- Extract a frame just before and just after each seam with `/opt/hatch/bin/ffmpeg` and read both frames to confirm the composition, objects and lighting match.

- Measure each segment and the joined file with `/opt/hatch/bin/ffprobe` and report the measured duration instead of the target duration.

- Reassemble the joined file with a full re-encode when the measured duration does not equal the sum of the segment durations.

- State plainly when a segment is short or a seam does not match, and name the actual result instead of delivering it as complete.

## Make the video loop

- Build the final segment from the final frame of the previous segment and direct it to transition back to the opening condition of the first segment.

- Check a late frame of the final segment against the opening frame and confirm the scene has returned to the initial composition, objects and lighting.

- Keep the transition segment in the joined file and warn the user not to cut it when they post the video.

## Deliver the result

- Deliver the joined video file with its sandbox link and deliver each segment file separately so the user can inspect or reuse a single part.

- Name the measured total duration, the number of segments and the seam checks you performed in one short summary.

- Ask only for a missing input that blocks delivery such as the posting destination or format, and offer a vertical version without cropping key objects out of frame when the user needs one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Generate fewer and longer segments when the tool supports them, because each seam is a chance for the scene to drift.

- Keep a short written list of the fixed scene elements from the first segment and check every new segment against that list before you stitch it.
