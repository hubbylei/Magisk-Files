# Magisk (ae07276d-31100)

> app: fix missing letter in Persian flashing string (#10352)

> Generate Rust protobuf modules in Cargo OUT_DIR (#10363)<br>Parallel ABI builds can truncate a shared protobuf source while<br>rustc is reading it. Generate resetprop and OTA bindings in each<br>target's output directory and include the generated mod.rs to keep<br>existing module paths intact.<br>Assisted-by: GPT-6

> Isolate and unlink temporary module ZIPs (#10361)<br>Give each module download its own cache file. Unlink it before<br>writing any data and use the same seekable channel for repacking.<br>This prevents concurrent downloads from sharing a path and lets<br>the OS reclaim partial downloads when the process dies.<br>Assisted-by: GPT-6

> Remove Riru-specific module handling (#10360)<br>Load riru-core and modules with a riru directory under the same<br>rules as other modules when Zygisk is enabled. Remove the matching<br>suspension notice and its translations from the app.

