# Episode 05 — Linux Installation: RHEL 9.8 on VirtualBox / VMware

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage-1 — Linux Fundamentals (Beginner)  
**Episode:** 05 of 36 core lessons  
**Previous:** Episode 04 — Linux Architecture: Kernel, Shell and Hardware  
**Next:** Episode 06 — Linux Terminal and Shell Explained  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Create a RHEL 9.8 virtual machine using VirtualBox or VMware; understand Host OS, Hypervisor, VM and Guest OS; verify the installation ISO; complete the RHEL installer safely on a virtual disk; and validate the installed release, kernel, network, storage and memory.

## Repository deliverables
- `scripts/Long_Form_Script.txt` — complete Marathi Devanagari long-form narration.
- `scripts/Short_Script.txt` — one 60–80-second Marathi narration; the same Short is used on YouTube Shorts and Instagram Reels.
- `prompts/Long_Form_Video_Prompt.txt` — scene-by-scene Claude production prompt with the mandatory skills/audio block.
- `prompts/Short_Video_Prompt.txt` — vertical Short production prompt with the mandatory skills/audio block.
- `metadata/youtube-metadata.txt` — title, description, estimated chapters, SEO keywords, tags and Stage 1 pinned-comment challenge.
- `metadata/instagram-metadata.txt` — caption and hashtags for the same Short.
- `metadata/sources.txt` — official documentation and technical/editorial notes.
- `metadata/Instagram_Extras.txt` — 30-second “aaj ka command” narration, carousel copy and comment keyword reply.
- `metadata/RHEL-9-8-Installation-Quick-Reference.pdf` — concise setup and verification resource created for this episode.

## Recommended learning-lab configuration
- 4 GB RAM
- 2 virtual CPUs
- 60 GB dynamically allocated virtual disk
- NAT networking

These are recommended lab settings, not official minimum requirements. RHEL 9 documentation lists 1.5 GiB minimum RAM for local-media installation on x86_64 and 10 GiB minimum available disk space. Keep adequate resources for the host OS.

## Verification commands
```bash
cat /etc/redhat-release
cat /etc/os-release
uname -r
hostnamectl
ip -br addr
df -h
free -h
sudo -v
sudo dnf repolist
```

`uname -r` reports the running kernel release, not the complete distribution version. Output varies by machine and installed updates. No live command execution or terminal output capture is claimed in this content package.

## Production status and exclusions
- ChatGPT created the scripts, prompts and metadata; no MP4 was rendered or exported. Claude renders the videos from the prompts.
- No actual audio files, SFX library, final video mix or rendered video were created or verified.
- The `audio-effects-for-video` and related Claude skills must be checked and invoked in the Claude production environment. Their availability is not claimed by this ChatGPT package.
- No live RHEL installation, AI response or external terminal output is claimed.
- No thumbnails or thumbnail prompts were created or uploaded; Master Prompt Section 20 excludes them from ChatGPT's work.
- YouTube chapter timestamps are estimates and must be adjusted to the final edit.

## GitHub upload status
- Verified on `main`: `README.md` and `scripts/Long_Form_Script.txt` are committed.
- The remaining scripts, both production prompts, metadata files and the quick-reference PDF are created locally and included in the Episode 05 package ZIP; they are not yet committed to this repository folder.
- No thumbnails or MP4 files are included. Claude is responsible for rendering the MP4 files from the prompts.
