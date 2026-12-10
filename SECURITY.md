# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.18.x | ✅ |
| 0.17.x (upstream) | upstream tracker |

## Reporting

Private advisory. Never paste a seed, a full password or a wallet file — a target address and the last 4 characters of a password are enough.

Include: version, wallet format, KDF, GPU, and which wizard step fails.

In scope: wallet file handling, checkpoint format, KDF correctness, seed model false negatives, anything that writes outside the run folder.

## Targets

Ack 48 h · assessment 7 days · fix 14 days. Key-correctness issues jump the queue.

## What counts as critical

* A false negative that makes the wizard skip a valid candidate space.
* Any write to the original wallet file.
* Any path where the recovered password or seed reaches a log or report the user did not request.

## Build provenance

* Tag linked in release notes; PyInstaller build on a clean VM (Windows 11 23H2, Python 3.11 pinned).
* Dependency hashes recorded in `requirements.lock`.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.

## Offline expectation

No telemetry, no update phoning home, no explorer call unless an address check is triggered.
