# Episode 12 — Linux File Permissions: chmod, chown, chgrp

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage-2 — Linux Core Administration (Beginner to Intermediate)  
**Episode:** 12 of 36 core lessons  
**Previous:** Episode 11 — Linux Users and Groups Management  
**Next:** Episode 13 — Linux Special Permissions — SUID, SGID, Sticky Bit  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Read Linux permission strings; distinguish owner, group and others; understand read, write and execute on files versus directories; use numeric and symbolic chmod modes; change ownership with chown and chgrp; verify permission and ownership changes; and troubleshoot permission-denied errors safely.

## Practical lab scope
Use only an isolated, disposable RHEL 9.8 test VM and demo accounts. The package includes examples using `chmod`, `chown`, `chgrp`, `ls -l`, `ls -ld`, `stat`, `id`, `getent` and `namei -l`. No live RHEL command execution is claimed. Avoid recursive changes outside a dedicated test directory. Do not use production data or `chmod 777` as a generic fix.

## Deliverables
- `scripts/Long_Form_Script.txt` — complete Marathi Devanagari long-form narration.
- `scripts/Short_Script.txt` — one 60–80-second Marathi narration for the same Short used on YouTube Shorts and Instagram Reels.
- `prompts/Long_Form_Video_Prompt.txt` — scene-by-scene Claude production prompt with animation, CTA and mandatory skills/audio-effects block.
- `prompts/Short_Video_Prompt.txt` — vertical Short production prompt with animation, CTA and mandatory skills/audio-effects block.
- `metadata/youtube-metadata.txt` — title, description, editorial chapters, SEO and pinned challenge.
- `metadata/instagram-metadata.txt` — caption and hashtags for the same Short.
- `metadata/sources.txt` — official technical references and scope notes.
- `metadata/Instagram_Extras.txt` — 30-second command script, carousel copy and Notes resource details.
- `metadata/Episode_12_Notes.txt` — permission reference, commands, safe lab workflow, troubleshooting and interview revision.

## Production status and exclusions
- ChatGPT created the scripts, prompts and metadata; no MP4 was rendered or exported. Claude renders the videos from the prompts.
- No audio files, final video mix or rendered video were created or verified.
- The `audio-effects-for-video` and related Claude skills must be checked and invoked in the Claude production environment. Their availability or use is not claimed here.
- No live RHEL command execution or external AI response is claimed.
- No thumbnail images were generated or uploaded, following the creator's current instruction and the Master Prompt override.
- YouTube chapter timestamps are editorial estimates and must be adjusted to the final render.
- The Notes text exists in this folder. PDF creation and Google Drive public-link verification are a separate Claude step.

## Research
See `metadata/sources.txt`. Primary reference: Red Hat Enterprise Linux 9 documentation on managing file system permissions, supported by Linux man-pages for chmod, chown and chgrp.