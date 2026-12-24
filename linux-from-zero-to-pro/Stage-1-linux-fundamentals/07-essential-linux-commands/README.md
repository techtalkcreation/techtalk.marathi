# Episode 07 — Essential Linux Commands

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage-1 — Linux Fundamentals (Beginner)  
**Episode:** 07 of 36 core lessons  
**Previous:** Episode 06 — Linux Terminal and Shell Explained  
**Next:** Episode 08 — Linux File System Hierarchy — /, /etc, /var, /home, /usr  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Use `pwd`, `ls`, `cd`, `mkdir`, and `touch` to inspect the current working directory, list normal and hidden entries, navigate with absolute and relative paths, create nested directories, and create empty practice files.

## Practical lab commands
```bash
pwd
ls
ls -l
ls -a
ls -la
cd ~
cd ..
mkdir -p ~/linux-practice/episode07
cd ~/linux-practice/episode07
touch notes.txt day1.txt day2.txt
ls -l
```

Examples and output paths are illustrative. Output depends on the account, filesystem and current VM state. `touch` can update timestamps on existing files. Use a normal user and a test VM; no root access is required for this lab.

## Deliverables
- `scripts/Long_Form_Script.txt` — Marathi Devanagari long-form narration.
- `scripts/Short_Script.txt` — one 60–80-second Marathi narration; the same Short is intended for YouTube Shorts and Instagram Reels.
- `prompts/Long_Form_Video_Prompt.txt` — detailed Claude production prompt with mandatory skills/audio block.
- `prompts/Short_Video_Prompt.txt` — vertical Short production prompt with mandatory skills/audio block.
- `metadata/youtube-metadata.txt` — titles, description, estimated chapters, SEO keywords, tags and Stage 1 pinned-comment challenge.
- `metadata/instagram-metadata.txt` — caption and hashtags for the same Short.
- `metadata/sources.txt` — research references and technical notes.
- `metadata/Instagram_Extras.txt` — 30-second “aaj ka command” script and carousel copy.
- `metadata/Episode_07_Notes.txt` — concise command reference and safe lab notes, matching the Notes CTA.

## Production status and exclusions
- ChatGPT created the scripts, prompts and metadata; no MP4 was rendered or exported. Claude renders the videos from the prompts.
- No actual audio files, SFX library, final video mix or rendered video were created or verified.
- The `audio-effects-for-video` and related Claude skills must be checked and invoked in the Claude production environment. Their availability is not claimed by this ChatGPT package.
- No live RHEL command execution or external AI response is claimed.
- No thumbnails or thumbnail prompts were created or uploaded; Master Prompt Section 20 excludes thumbnails from ChatGPT's work.
- YouTube chapter timestamps are estimates and must be adjusted to the final edit.
- No automatic DM delivery is claimed. The accompanying notes file exists and can be shared manually.

## Research
See `metadata/sources.txt`. Primary references include the GNU Coreutils manual, Red Hat Enterprise Linux 9 documentation and Red Hat's Linux file-management guidance.
