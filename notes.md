# Magisk (51ec9ecc-31100)

> Restore su notifications for non-app UIDs (#10351)<br>Android's content call parses --user as an integer and rejects<br>"current". Notify each user returned by get_users() for non-app<br>UIDs, retaining the existing headless system user filtering.<br>Keep app notifications scoped to the requesting app's user.<br>Cache the manager UID resolved during policy lookup in SuInfo.<br>Use its user ID to notify the selected manager once and avoid<br>enumerating users again for non-app requests.

> Share child monitoring and forward signals (#10349)<br>Share a monitor for scripts and su notifications. Keep the shared<br>35-second post-fs-data deadline without extra timer or supervisor<br>processes and reap scripts that outlive the deadline.

> Validate the header after legacy gzip magic (#10345)<br>The zImage parser scans for the payload at 4-byte aligned offsets<br>first. If the real payload is not aligned, that pass runs through the<br>compressed data, and any aligned 1f 9e in there is detected as gzip,<br>because check_gzip accepts the legacy magic on those 2 bytes alone.<br>Unpacking then fails with "invalid gzip header".<br>The legacy magic is followed by the same header as the normal one, so<br>apply the same checks to both.<br>Fix #10339<br>Assisted-by: Claude Opus 5.6

