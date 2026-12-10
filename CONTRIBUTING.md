# Contributing

Highest-value work: **wallet format parsers** and **rule-pass quality**. A wizard that lies about supported files is worse than no wizard.

## Wallet formats

1. Add the parser under `src/parsers/` with a fixture file (trimmed, no keys).
2. Add the KDF descriptor and a `detect()` that returns a confidence score.
3. Add a vector test: known file + known password → known address.
4. Unsupported shapes must return *unsure*, never a false confidence.

## Code

1. Branch from `main`.
2. `py -3.11 -m pytest` must pass; new parsers need vectors.
3. One topic per PR. UI changes need a screenshot.
4. Checkpoint format changes must keep the previous version readable.

## Non-negotiables

* Wallet files are opened read-only; a working copy is used for all runs.
* Estimator prints before any pass; a pass without an estimate is a bug.
* False-negative avoidance beats speed in the seed model.

## Commits

`parser: …` `kdf: …` `wizard: …` `seed: …` `ui: …` `build: …`

## Licence

GPL-2.0.
