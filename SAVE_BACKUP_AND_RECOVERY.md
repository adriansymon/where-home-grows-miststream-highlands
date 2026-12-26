# Save Backup and Recovery

- Browser saves belong to the exact website origin where the game was played.
- Moving the same HTML file to another domain does not automatically move progress.
- Before replacing a live `index.html`, keep the previous file and verify the new file checksum in `SHA256SUMS.txt` and `manifest.json`.
- Keep `rollback.html` beside `index.html` on the same origin for recovery. In this package it is identical to `index.html`.
- Do not clear browser site data unless a verified backup exists.
- If a replace or erase-save warning appears, stop and ask Apollo first.
