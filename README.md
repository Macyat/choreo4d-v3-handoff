# Choreo4D v3 Plan B Handoff (2026-12-27)

## Quick Restore on New WSL2 (Ubuntu) Machine
```bash
sha256sum -c SHA256SUMS.txt
mkdir -p /tmp/choreo4d_planB && tar -I zstd -xf choreo4d_v3_planB_1227.tar.zst -C /tmp/choreo4d_planB
bash /tmp/choreo4d_planB/restore_planB.sh
```
See `HANDOFF_CHOREO4D_V3.md` for full environment setup, completed metrics, and next 1-hour `/goal` chunks (`Chunk 3.2a` onward).
