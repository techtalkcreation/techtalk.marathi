# Standalone videos

This folder holds Marathi videos that are **not** part of the "Linux From Zero To Pro" series, for example "Git explained".

## Rules

- **No episode numbering.** A standalone video has no episode number, no Stage, no "previous/next episode" and no series-intro reference. Each topic is self-contained and understandable on its own.
- **Not part of the series.** The series folders (`linux-from-zero-to-pro/`) and the series Progress Tracker (issue #1) are not changed by this folder.
- **No duration limit.** The length is decided by the topic and the script (for example 8 minutes or 40 minutes). The series targets (about 15 minutes for Long, 73 seconds for Short) do not apply.
- **Long and Short are separate.** A topic can have a Long video, a Short video, or both. Each one has its own script and its own video prompt.
- **Same production rules as the series:** male voice (Achird) for the narration audio, YouTube 1920x1080 and Instagram 1080x1920 thumbnails, no subtitles, no background music in Long videos, the mid-video "Notes" call to action, and the audio-effects-for-video block in every video prompt.
- **DM resource is always a good-looking PDF**, never a plain .txt file. The PDF must not contain any GitHub name, repository name, GitHub link or path, or commit id. Brand handles are fine.

## Topic folder layout

Create a topic folder only when a topic is started. Replace `<topic-slug>` with the topic in lowercase words joined by hyphens, for example `git-explained`.

```
standalone-videos/<topic-slug>/
  scripts/      Long_Form_Script.txt, Short_Script.txt
  prompts/      Long_Form_Video_Prompt.txt, Short_Video_Prompt.txt, Thumbnail_Prompt.txt
  audio/        Long_Form_Audio.mp3, Short_Audio.mp3
  thumbnails/   thumbnail-youtube-<topic-slug>.png, thumbnail-instagram-<topic-slug>.png
  video/        <Topic-Name>_Long_Form_Video.mp4, <Topic-Name>_Short_Video.mp4
  metadata/     youtube-metadata.txt, instagram-metadata.txt, sources.txt, <Topic-Name>_Notes.pdf
```

`<Topic-Name>` is the topic slug with each word capitalised and hyphens kept, for example `Git-Explained`. Example for the topic `git-explained`:

```
standalone-videos/git-explained/video/Git-Explained_Long_Form_Video.mp4
standalone-videos/git-explained/metadata/Git-Explained_Notes.pdf
standalone-videos/git-explained/thumbnails/thumbnail-youtube-git-explained.png
```

The file names have no episode numbers and no dates. A Short and a Long video of the same topic share the same folder.

## Size limit

GitHub refuses single files larger than 100 MB.

- Every video (Long and Short) must stay under 100 MB. The aim is 95 MB or less. For long audio the bitrate is lowered a little to meet this; the picture stays sharp.
- If a video cannot be made under 100 MB, it is not pushed to GitHub. The size is reported and the work stops there. Kartik then decides whether the video goes to Google Drive instead.

## Progress tracker

The "Standalone Videos Progress Tracker" issue (#2) lists every topic folder. Its checklist is filled in from the files on every push to this folder: Script, Audio Long, Audio Short, Thumbnail YouTube, Thumbnail Instagram, Video Long, Video Short, Metadata and DM PDF. The workflow is `.github/workflows/sync-standalone-tracker.yml`.
