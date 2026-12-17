# Magisk (abfc6936-31100)

> Fix patching images with special characters (#10328)<br>adb shell joins its arguments with spaces without escaping, so<br>the device shell parses the image filename. A name like<br>boot(5).img fails with a syntax error before adb_patch.sh even<br>starts. Quote the remote path with shlex.quote at the adb shell<br>boundary, and quote the filename variables in adb_patch.sh and<br>boot_patch.sh so spaces and glob characters survive too.<br>Assisted-by: Gemini 4 Neon High

