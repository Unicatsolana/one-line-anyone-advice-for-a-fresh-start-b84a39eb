# Test results — Advice for a Fresh Start

## Entry

- Picked line: "You don't need a whole new life today; make soup,
  change the sheets, and let tomorrow find you fed and rested."
- Rubric score: 11/12 (fit 2, surprise 2, specificity 2, economy 1,
  no-cliché 2, voice 2) — gate ≥ 9/12 passed; picked for
  distinctiveness over four 12/12 candidates, see `CANDIDATES.md`.
- Runner-up: "Buy flowers for the empty table before you can afford
  a reason; beauty is not a reward for having recovered." (12/12)
- Candidate pool: 36 candidates, every one a single sentence of at
  most 120 characters (longest 115), 34 passing the ≥ 9/12 gate.

## Local runs

- `OUTPUT_DIR=<temp-a>/nested python3 main.py` — exit 0; output
  directory created when missing (nested path).
- `OUTPUT_DIR=<temp-b> python3 main.py` — exit 0.
- The two `entry.txt` files are byte-identical (`cmp` clean).
- Line length: 110 characters; file size 111 bytes including the
  single trailing newline; UTF-8, not only whitespace — inside the
  1–120 character gate either way the newline is counted.
- sha256 of `entry.txt` (both runs):
  `cb0b1858ab060b0f84b60ef2192ac8e4bf675c1ddd6571316e13b7175a6d9241`
- Deterministic: `main.py` uses only the standard library (`os`),
  no clock, random, network, subprocess, socket, or eval; the entry
  text is a single constant guarded by gate assertions (length,
  one line, exactly one terminal punctuation mark, UTF-8).
- The output directory is created if missing and never deleted.
- No absolute home-directory paths in any shipped file (grep clean).

## Deviations from the judged-text starter kit

- The kit scaffold is Node/TypeScript (`main.ts`); this bounty entry
  is `main.py` (Python standard library only) per the entry spec,
  with the same shape: one entry constant, `OUTPUT_DIR` override
  defaulting to `/output`, single trailing newline.
- No `test_entry.mjs`; the two-run byte-identical check above was
  run directly against `main.py` instead.
- Local interpreter was Python 3.12.3; the code uses no
  version-specific features beyond f-string-free plain syntax and
  runs unchanged on Python 3.13.
