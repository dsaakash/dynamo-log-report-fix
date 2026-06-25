# Dynamo Log Report Task

This repository contains the fixed Terminal-Bench 2 (Harbor) task for parsing an Apache-style access log into a JSON summary report.

## Overview

The original task had several defects that broke Harbor format, including:
1. **Format:** `artifacts` in `task.toml` was a string instead of an array.
2. **Environment:** The Dockerfile used an unpinned `python:latest` image and leaked the reference solution.
3. **Verifier:** The verifier tests in `tests/test_outputs.py` were highly gameable, only checking for file existence. The `tests/test.sh` script also failed to properly output `ctrf.json` and wrote the reward to the wrong directory.
4. **Instruction:** The agent instructions lacked clear, numbered success criteria mapping to the verifier's checks.

## Fixes

All the above issues have been corrected in this repository:
- `task.toml` correctly defines `artifacts` and all required `metadata` fields.
- `environment/Dockerfile` uses a pinned `python:3.12-slim` image via sha256 digest and no longer leaks the solution.
- `instruction.md` has been rewritten with explicit JSON structure expectations and exact success criteria.
- `tests/test.sh` successfully outputs Harbor-compliant logs and reports.
- `tests/test_outputs.py` robustly parses the output JSON and verifies all values.
