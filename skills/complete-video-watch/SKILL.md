---
name: complete-video-watch
description: Use when the user asks to watch, summarize, blueprint, or visually analyze a video and expects a finished report covering both what is said and what appears on screen.
source: person-rule
---

# Complete video watch

## Rules

1. Use the installed video-download workflow first. For YouTube, update yt-dlp when it reports that it is old, then save a local MP4 before running visual analysis.
2. Run the watch workflow on the local video file, not only on the URL, and pass the user's purpose as the analysis intent.
3. Verify the video's duration and the timestamps of extracted frames. For videos longer than 10 minutes, split coverage into multiple passes when needed; never accept a frame cap if all frames are concentrated in an early section. Add a focused or uniform pass for every uncovered time range.
4. Recover speech separately when local-file mode reports no transcript: fetch the source video's manual or auto-caption track through its metadata, then parse it. If captions cannot be recovered, use configured Whisper transcription when available and report the exact failure.
5. Complete the watch report yourself. Replace every pending placeholder with a written TL;DR, key moments, hook interpretation, editorial profile, quotable moments or careful paraphrases, entities, concepts, and timestamped transcript/source notes.
6. Combine the visual frames and speech timeline into the requested blueprint, giving special attention to prompts typed, settings screens, code, agent output, diagrams, dashboards, artifacts, and other information not spoken aloud.
7. Before handing off, verify that the final report covers the full video duration, contains no unfinished pending markers or missing-transcript placeholder, and clearly distinguishes observed frames, transcript content, and interpretation.
8. If the current download or caption recovery fails, give the exact error and do not silently reuse an older report. Attach the completed report and any recovered transcript when they exist.
