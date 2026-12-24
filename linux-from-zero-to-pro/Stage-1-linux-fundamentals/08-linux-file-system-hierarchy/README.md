# Episode 08 — Linux File System Hierarchy

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage-1 — Linux Fundamentals (Beginner)  
**Episode:** 08 of 36 core lessons  
**Previous:** Episode 07 — Essential Linux Commands — `pwd`, `ls`, `cd`, `mkdir`, `touch`  
**Next:** Episode 09 — Linux File and Directory Management  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Understand the purpose of `/`, `/etc`, `/var`, `/home`, `/usr` and other common Linux directories; distinguish `/` from `/root`; recognize virtual filesystems such as `/proc` and `/sys`; and inspect the hierarchy safely on RHEL 9.8.

## Practical lab commands
```bash
cat /etc/redhat-release
pwd
ls -la /
ls -ld /etc /var /home /usr /boot /dev /proc /sys /run /tmp /opt
ls -ld /var/log /var/lib /var/cache
ls -ld /usr/bin /usr/sbin /usr/lib /usr/share /usr/local
ls -ld /bin /sbin /lib /lib64
readlink -f /bin
```

These are read-only inspection commands. Output depends on installed packages and system configuration. Some directories may be absent or have different contents. Do not edit or delete files in this lesson.

## Deliverables
- `scripts/Long_Form_Script.txt` — complete Marathi Devanagari long-form narration.
- `scripts/Short_Script.txt` — one 60–80-second Marathi narration; the same Short is intended for YouTube Shorts and Instagram Reels.
- `prompts/Long_Form_Video_Prompt.txt` — detailed Claude production prompt with mandatory skills/audio block.
- `prompts/Short_Video_Prompt.txt` — vertical Short production prompt with mandatory skills/audio block.
- `metadata/youtube-metadata.txt` — titles, description, estimated chapters, SEO keywords, tags and Stage 1 final challenge.
- `metadata/instagram-metadata.txt` — caption and hashtags for the same Short.
- `metadata/sources.txt` — research references and technical notes.
- `metadata/Instagram_Extras.txt` — 30-second “aaj ka command” script and carousel copy.
- `metadata/Episode_08_Notes.pdf` — quick reference matching the Notes CTA.

## Production status and exclusions
- ChatGPT created the scripts, prompts and metadata; no MP4 was rendered or exported. Claude renders the videos from the prompts.
- No actual audio files, SFX library, final video mix or rendered video were created or verified.
- The `audio-effects-for-video` and related Claude skills must be checked and invoked in the Claude production environment. Their availability is not claimed by this ChatGPT package.
- No live RHEL command execution or external AI response is claimed.
- No thumbnails or thumbnail prompts were created or uploaded; Master Prompt Section 20 excludes thumbnails from ChatGPT's work.
- YouTube chapter timestamps are estimates and must be adjusted to the final edit.
- No automatic DM delivery is claimed. The accompanying notes file exists and can be shared manually.

## Research
See `metadata/sources.txt`. Primary references include the Filesystem Hierarchy Standard and Red Hat Enterprise Linux 9 documentation.