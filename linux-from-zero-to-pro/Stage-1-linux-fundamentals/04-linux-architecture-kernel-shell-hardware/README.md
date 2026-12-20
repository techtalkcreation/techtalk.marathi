# Episode 04 — Linux Architecture: Kernel, Shell and Hardware

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage-1 — Linux Fundamentals (Beginner)  
**Episode:** 04 of 36 core lessons  
**Previous:** Episode 03 — Linux Distributions Explained  
**Next:** Episode 05 — Linux Installation: RHEL 9.8 on VirtualBox / VMware  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Explain the relationship between Hardware, the Linux Kernel and User Space; distinguish Kernel, Shell and Terminal; describe system calls and the simplified command execution flow; and identify the architecture using read-only RHEL commands.

## Deliverables
- `scripts/Long_Form_Script.txt` — complete Marathi Devanagari long-form narration.
- `scripts/Short_Script.txt` — one 60–80-second Marathi narration; the same Short is used on YouTube Shorts and Instagram Reels.
- `prompts/Long_Form_Video_Prompt.txt` — scene-by-scene Claude production prompt with the mandatory skills/audio block.
- `prompts/Short_Video_Prompt.txt` — vertical Short production prompt with the mandatory skills/audio block.
- `metadata/youtube-metadata.txt` — title, description, estimated chapters, SEO keywords, tags, hashtags and Stage 1 pinned-comment challenge.
- `metadata/instagram-metadata.txt` — caption and hashtags for the same Short.
- `metadata/sources.txt` — official documentation and technical/editorial notes.
- `metadata/Instagram_Extras.txt` — 30-second “aaj ka command” narration, carousel copy and comment keyword reply.
- `metadata/Linux-Architecture-Quick-Reference.pdf` — one-page free quick-reference sheet (created locally; not uploaded by the text-only GitHub file action).

## Practical lab commands
```bash
uname -r
cat /etc/redhat-release
cat /etc/os-release
echo "$SHELL"
ps -p $$ -o comm=
lscpu
free -h
lsblk
```
These are read-only inspection commands. Output varies by machine and installed updates. No live command execution or terminal output capture is claimed.

## Production status and exclusions
- ChatGPT created the scripts, prompts and metadata listed above; no MP4 was rendered or exported. Claude renders the videos from the prompts.
- No actual audio files, SFX library, final video mix or rendered video were created or verified.
- No live RHEL command execution or external AI response is claimed.
- No thumbnails or thumbnail prompts were created or uploaded; Master Prompt Section 20 excludes them from ChatGPT's work.
- YouTube chapter timestamps are estimates and must be adjusted to the final edit.
- The quick-reference PDF was created locally. Share it using the verified download attachment; do not invent a public URL.
