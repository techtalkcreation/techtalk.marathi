# Standalone videos

Brand architecture v3.0 (2027-01-02): a Short is one master file for Instagram Reels, Facebook Reels and YouTube Shorts. Spoken text never names a platform. The YouTube channel is TechTalk Creation @techtalkcreation. v3.0 takes precedence over older text in this folder.

This folder holds Marathi videos that are **not** part of the "Linux From Zero To Pro" series, for example "Git explained".

## Rules

- **No episode numbering.** A standalone video has no episode number, no Stage, no "previous/next episode" and no series-intro reference. Each topic is self-contained and understandable on its own.
- **Not part of the series.** The series folders (`linux-from-zero-to-pro/`) and the series Progress Tracker (issue #1) are not changed by this folder.
- **No duration limit.** The length is decided by the topic and the script (for example 8 minutes or 40 minutes). The series targets (about 15 minutes for Long, 73 seconds for Short) do not apply.
- **Long and Short are separate.** A topic can have a Long video, a Short video, or both. Each one has its own script and its own video prompt.
- **Same production rules as the series:** male voice (Achird) for the narration audio, YouTube 1920x1080 and Instagram 1080x1920 thumbnails (and a Facebook 1080x1920 cover for new Shorts, v3.0), no subtitles, no background music in Long videos, the mid-video "Notes" call to action, and the audio-effects-for-video block in every video prompt.
- **DM resource is always a good-looking PDF, kept on Google Drive.** ChatGPT pushes the notes as `<Topic-Name>_Notes.txt`. Claude makes the PDF with the same base name, uploads it to Google Drive only (public link, checked), then pushes a small link file `<Topic-Name>_Notes_PDF_LINK.txt` to this metadata/ folder, and deletes the txt only after both checks pass (master section 15.1 and 21.8). The PDF is never pushed to GitHub. Hyv does not make DM PDFs. The PDF must not contain any GitHub name, repository name, GitHub link or path, or commit id. Brand handles are fine.
- **Animation and design quality applies to ALL videos (series, standalone, desi), not only standalone** (master section 7A and 21.12). No simple animations or plain designs; every Long and Short prompt carries the block.
- **Teaching style:** the videos explain like a good teacher, with annotation-chip animations, step-by-step demos and recaps (master section 21.11). Short keywords only on screen; no subtitles.

## Topic folder layout

Create a topic folder only when a topic is started. Replace `<topic-slug>` with the topic in lowercase words joined by hyphens, for example `git-explained`.

```
standalone-videos/<topic-slug>/
  scripts/      Long_Form_Script.txt, Short_Script.txt
  prompts/      Long_Form_Video_Prompt.txt, Short_Video_Prompt.txt, Thumbnail_Prompt.txt
  audio/        Long_Form_Audio.mp3, Short_Audio.mp3
  thumbnails/   thumbnail-youtube-<topic-slug>.png, thumbnail-instagram-<topic-slug>.png, thumbnail-facebook-<topic-slug>.png (new Shorts, v3.0)
  video/        <Topic-Name>_Long_Form_Video.mp4, <Topic-Name>_Short_Video.mp4
                (or the pointer file VIDEO_ON_DRIVE_long.txt / VIDEO_ON_DRIVE_short.txt when the video is kept on Google Drive)
  metadata/     youtube-metadata.txt (with a YouTube Shorts block for new Shorts), instagram-metadata.txt, facebook-metadata.txt (new Shorts), sources.txt, <Topic-Name>_Notes.txt (then <Topic-Name>_Notes_PDF_LINK.txt pushed by Claude; the PDF itself is on Google Drive only)
```

`<Topic-Name>` is the topic slug with each word capitalised and hyphens kept, for example `Git-Explained`. Example for the topic `git-explained`:

```
standalone-videos/git-explained/video/Git-Explained_Long_Form_Video.mp4
standalone-videos/git-explained/metadata/Git-Explained_Notes_PDF_LINK.txt
standalone-videos/git-explained/thumbnails/thumbnail-youtube-git-explained.png
```

The file names have no episode numbers and no dates. A Short and a Long video of the same topic share the same folder.

## Size limit

GitHub refuses single files larger than 100 MB.

- Every video (Long and Short) must stay under 100 MB. The aim is 95 MB or less. For long audio the bitrate is lowered a little to meet this; the picture stays sharp.
- If a video still cannot be made under 100 MB after the bitrate is lowered, it is not pushed to GitHub. This is Kartik's rule (2026-12-25): the video goes to Google Drive instead, and the work does not stop to ask. The size, the duration and the destination are reported.
- Drive folder: `TechTalk/01_TechTalk_Marathi/00_Standalone/<Topic_Name>/Video/`, with the same file name the video would have had on GitHub (for example `Git-Explained_Long_Form_Video.mp4`). `<Topic_Name>` is the topic slug in title case with underscores (for example `Git_Explained`). The DM PDF stays in the topic folder on Drive.
- The video stays private on Drive (no public link). A public link is made only if Kartik explicitly asks for one.
- GitHub gets a small pointer file instead: `video/VIDEO_ON_DRIVE_long.txt` (or `VIDEO_ON_DRIVE_short.txt`). It holds only the topic slug, Long or Short, the actual duration, the file size in MB, the Drive folder path, the date and the note "video stored on Google Drive because it exceeds GitHub's 100 MB limit". It has no link.

## Progress tracker

The "Standalone Videos Progress Tracker" issue (#2) lists every topic folder. Its checklist is filled in from the files on every push to this folder: Script, Audio Long, Audio Short, Thumbnail YouTube, Thumbnail Instagram, Video Long, Video Short, Metadata and DM PDF. DM PDF is ticked by the link file metadata/<Topic-Name>_Notes_PDF_LINK.txt (a .pdf in metadata/ also counts for older topics). Video Long and Video Short are ticked by the MP4 or by the pointer file (`video/VIDEO_ON_DRIVE_long.txt` or `VIDEO_ON_DRIVE_short.txt`); the label shows "(on Drive)" while only the pointer exists. The workflow is `.github/workflows/sync-standalone-tracker.yml`.
