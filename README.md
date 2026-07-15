# Project Dynamo — Fix-the-Broken-Task: `dynamo/log-report`

This repo contains the corrected Terminal-Bench 2 (Harbor) task, fixed from a broken
starting bundle where the authoring — not the underlying software engineering task —
was defective across `task.toml`, the environment Dockerfile, the verifier, and the
instructions.

Run it yourself with:

```bash
harbor run -p log-report -a oracle     # expect reward 1
harbor run -p log-report --agent nop   # expect reward 0
```

## Why is the original verifier bad?

`test_outputs.py` originally contained a single check: that `/app/report.json`
existed and had non-zero size. It never opened the file or inspected a single value.
Under that verifier, an agent could write `{}`, dump the raw log into `report.json`,
or hardcode arbitrary numbers, and still receive a full reward — the check measured
whether a file was touched, not whether the task was solved. Separately, the original
`test.sh` wrote its pass/fail marker to `/app/reward.txt` instead of
`/logs/verifier/reward.txt` (the path Harbor actually reads), and never passed
pytest's `--ctrf` flag, so `ctrf.json` was never produced. Together, this meant a
correctly-solved task could still be scored as a failure by the harness, independent
of the agent's actual work.

## Summary of defects, by axis

**Format (`task.toml`)** — `artifacts` was a bare string, `"/app/out.json"`, instead
of a TOML array, and it named a file the task never produces (the real output is
`/app/report.json`). Since the declared artifact disagreed with what the task
actually writes, the harness had no reliable path to score against. Fixed to
`artifacts = ["/app/report.json"]`, matching the instruction, the solution, and the
verifier.

**Environment (`environment/Dockerfile`)** — Three issues. The base image was
`python:latest`, an unpinned floating tag; fixed by pinning to
`python:3.13-slim-bookworm` at a specific `@sha256` digest. The Dockerfile also
`COPY`'d `solution_hint.py` — a full working copy of the reference solution — directly
into the agent's container, letting the task be defeated by just running that file;
fixed by removing it from the build context entirely. The `COPY` line itself was also
broken (a truncated path pointing at a `data/` subdirectory that didn't match where
the log actually lived); fixed to `COPY access.log /app/access.log`, matching the
log's real location directly under `environment/`.

**Verifier (`tests/`)** — Covered above: the original suite checked existence only
and never values, and its runner wrote results to the wrong path while skipping
`ctrf.json` generation. Fixed by splitting the check into six discrete tests — file
exists, file is a JSON object, the key set is exactly `{total_requests, unique_ips,
top_path}`, and then the three values themselves — each carrying a docstring naming
the exact numbered instruction criterion it verifies, so the tests map one-to-one
onto the instruction with nothing left unchecked and nothing tested that wasn't
disclosed. `test.sh` was corrected to write both `reward.txt` and `ctrf.json` under
`/logs/verifier/`.

**Instructions (`instruction.md`)** — The original prompt never stated an absolute
output path or the required JSON schema, so an agent had no way to know in advance
what the verifier would check — the format requirements were effectively undisclosed.
It also had no numbered success criteria. Rewritten with the exact absolute output
path, the exact three-key schema, and four numbered criteria, so the instruction and
verifier are fully aligned.

## Proving the verifier catches a wrong solution

A local copy of `solution/solve.py` was modified to deliberately emit a wrong value:

```python
with open("/app/report.json", "w") as out:
    json.dump(
        {
            "total_requests": 999,  # deliberately wrong; correct value is 6
            "unique_ips": len(ips),
            "top_path": paths.most_common(1)[0][0],
        },
        out,
    )
```

Running the oracle agent against this bugged solution is caught by
`test_total_requests_correct`, which asserts `_load()["total_requests"] == 6`. With
`999` written instead, that assertion fails, pytest exits non-zero, and `test.sh`
writes `0` to `reward.txt` — despite a well-formed JSON file with correct
`unique_ips` and `top_path` values being produced. This is exactly the case the
original file-existence-only verifier would have missed.

## Calibration evidence

**Oracle run** — `harbor run -p . --agent oracle`
```
Reward: 1.0   Count: 1   Mean: 1.000   Exceptions: 0
```

**Nop run** — `harbor run -p . --agent nop`
```
Reward: 0.0   Count: 1   Mean: 0.000   Exceptions: 0
```

**Bugged solution run** (`total_requests = 999`) — `harbor run -p . --agent oracle`,
run against a copy of `solve.py` with `"total_requests": 999` hardcoded in place of
the computed value
```
Reward: 0.0   Count: 1   Mean: 0.000   Exceptions: 0
```
`test_total_requests_correct` asserts `total_requests == 6`; with `999` written
instead, the assertion fails and `reward.txt` is written as `0`, even though the file
was otherwise well-formed with correct `unique_ips` and `top_path` values. A
file-existence-only verifier would have scored this `1`; the corrected verifier
catches it because it checks the actual value.

Together, these three runs demonstrate: the correct oracle solution passes, a no-op
agent that produces nothing fails, and a solution that produces a well-formed file
with a wrong value also fails — confirming the verifier grades real correctness, not
file presence.

## Repo layout

```
log-report/
├── task.toml
├── instruction.md
├── environment/
│   ├── Dockerfile
│   └── access.log
├── solution/
│   ├── solve.sh
│   └── solve.py
└── tests/
    ├── test.sh
    └── test_outputs.py
```
