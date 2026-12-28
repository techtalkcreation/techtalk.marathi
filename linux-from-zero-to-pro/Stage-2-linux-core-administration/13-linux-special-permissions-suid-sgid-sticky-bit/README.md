# Episode 13 — Linux Special Permissions: SUID, SGID, Sticky Bit

**Series:** LINUX FROM ZERO TO PRO — A Complete Marathi Linux Learning Journey  
**Stage:** Stage 2 — Linux Core Administration (Beginner to Intermediate)  
**Episode:** 13 of 36 core lessons  
**Previous:** Episode 12 — Linux File Permissions — chmod, chown, chgrp  
**Next:** Episode 14 — Linux Package Management — APT, DNF, RPM  
**Primary lab:** Red Hat Enterprise Linux 9.8 (RHEL 9.8)  
**Brand:** @techtalk.marathi

## Learning outcome
Understand why Linux has special permission bits; distinguish SUID, SGID and Sticky Bit; read lowercase and uppercase s/t markers; set and remove special bits using symbolic and octal chmod; verify modes safely; understand real-world examples such as /usr/bin/passwd and /tmp; and identify security and mount-option limitations.

## Practical safety
Use an isolated, disposable RHEL 9.8 test VM and dedicated paths under /srv. Never experiment on production binaries or shared system directories. Do not change permissions on /usr/bin/passwd, /tmp, /usr, /bin or other system paths. Do not create a root-owned custom SUID program. Terminal output is illustrative expected output unless explicitly captured live; no live RHEL execution is claimed.

## Deliverables
- scripts/Long_Form_Script.txt
- scripts/Short_Script.txt
- prompts/Long_Form_Video_Prompt.txt
- prompts/Short_Video_Prompt.txt
- metadata/youtube-metadata.txt
- metadata/instagram-metadata.txt
- metadata/sources.txt
- metadata/Instagram_Extras.txt
- metadata/Episode_13_Notes.txt

## Production status
Scripts, prompts and metadata are prepared; no MP4, audio or sound-effect mix was rendered or verified. Claude must inspect and invoke the mandatory audio-effects-for-video skill during production; use is not claimed here. No thumbnails were created, prompted, uploaded or committed. Notes text exists; PDF creation and Google Drive verification are a separate Short-job workflow.

## Technical scope
SUID on an executable changes the effective user identity to the file owner when execution honors the bit. SGID on an executable changes the effective group identity; SGID on directories causes new entries to inherit the directory's group, subject to filesystem and application behavior. Sticky Bit on directories restricts deletion/renaming to the entry owner, directory owner or a privileged process. It does not make files immutable. See metadata/sources.txt.
