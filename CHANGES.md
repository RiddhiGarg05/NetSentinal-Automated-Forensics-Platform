# Final UI simplification: changes

Backend (parser, detection, SQLite, crypto, tampering, verification, reports) is unchanged. Only `ui/`, `app.py` and the UI tests changed.

## Changes
- Five pages kept; each has one short description line and a Step 1..4 workflow where relevant.
- Page 1: 4 metrics, 2 bar charts, incident table + selector; packets, flows, alerts, attack graph and integrity check moved into one "Advanced Packet Details" section (tabs).
- Page 2: File / Type / Incident / Status table with short hashes; full hashes, HMAC, signature and audit trail in one details section. Status "Compromised" is displayed as "Modified".
- Page 3: no preview expander, no history table; success message and Defender button appear right under the Simulate button; no verdict shown.
- Page 4: three-row result table, big verdict banner, one avalanche visual, compact history.
- Page 5: three tabs (Performance, Security, Reports); one button per tab for the experiments.
- Each page has its own incident selector; the choice is shared between pages.
- Sidebar page numbers now display ("1 - ...").

## Graphs removed or simplified
- Removed: incident timeline; communication graph on the main screen (kept under Advanced); duplicate avalanche charts; second set of per-evidence benchmark points; error bars on the RSA chart; separate waveform and zoom clutter on the attacker page (waveforms stay for audio, pixel zoom stays for the pixel method).
- Simplified: protocol chart is a vertical bar chart; benchmark graphs use file-size labels (1 KB ... 10 MB); collision test shows three metrics instead of a long table.

## Errors fixed
1. `StreamlitAPIException: Expanders may not be nested inside other expanders` (`analysis_page._section_perf`). Reproduced and fixed; a test now guards against it.
2. Selectboxes could hold a stale value after the incident changed; now validated before use.
3. Pages 1 and 2 shared a `_flash` key with different formats; separated.
4. Page 5 had no active incident in a fresh session with existing data; now falls back to the first incident.
5. A missing simulation record raised outside the error guard; now guarded.
6. Sidebar page numbers were swallowed by Markdown; fixed.
7. Packet statistics now use SQL `COUNT/DISTINCT` instead of loading every row.

## Tests
60 tests pass (54 backend unchanged, 6 UI). New: nested-expander check, page-1 layout, Vault table, all 12 tamper methods followed by Defender verification, Page 5 benchmark/security/report. Also exercised in headless Firefox with real file uploads (manual script, not part of the suite).
Not tested: macOS and Python 3.11.9 (tested on Linux with Python 3.11.15 and the pinned requirements).

## Educational Key Vault (added)
- New module `evidence/demo_key_vault.py`: disposable RSA-2048 + 256-bit HMAC demo keys, sample SHA-256/HMAC/RSA-PSS operations, and a 5-page in-memory PDF (ReportLab, BytesIO). It never imports `KeyStore` or the database.
- UI: new tab "Educational Key Vault" inside the Evidence Vault expander, now called "Advanced Cryptographic Details" (a tab, so there is still no nested expander). Demo PIN gate, Generate / Discard / Lock buttons, compact summary table, PDF download.
- Keys live only in session state. Locking also wipes them. Nothing is saved, logged or stored in SQLite.
- Tests: `tests/test_demo_key_vault.py` (17 tests). Whole suite: 77 passed.
