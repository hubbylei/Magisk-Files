# Magisk (8f7824af-31100)

> init: handle skip_initramfs before charger mode (#10327)<br>On legacy SAR devices, magiskinit must mount the system root before<br>it can exec init. Since 0675a18a, off-mode charging can skip that<br>mount and leave /init pointing to an unavailable /system/bin/init.<br>When execve fails with ENOENT, PID 1 exits and the kernel panics.<br>Check charger mode after skip_initramfs but before force_normal_boot<br>so Motorola devices still skip Magisk during off-mode charging.<br>Fixes #10292<br>Assisted-by: GPT-6

> app: update es translation

> Complete the Brazilian Portuguese (pt-BR) translation

> Fix typos in comments and docs

> Update and fix Hebrew translation (#10229)

> Reject truncated cpio records (#10136)<br>Check the available header, name, file data and padding before reading<br>each newc record. Truncated archives should produce a logged error<br>instead of terminating magiskboot with a bounds-check panic.<br>Add regressions for truncated records, oversized length fields, empty<br>archives and concatenated archives.<br>Assisted-by: GPT-6

