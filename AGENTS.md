# AGENTS.md — AI Contribution Policy

## Testing Requirements

All changes must pass `python test_environment.py` before committing.
Any code added to `src/` must have a corresponding test in `tests/`
that passes with `pytest tests/ -v`.

## Secrets Policy

Do not include API keys, database passwords, file paths containing
personal data, or raw data content in any prompt. Never commit
`.env`, `*.key`, or any file containing credentials. Never include
patient data or hospital records in any prompt.

## Scope Boundaries

Agents may edit files in `src/` and `notebooks/`.
Do not modify `requirements.txt` without human review.
Do not modify `setup.sh` without running and testing the result locally.
Do not touch `.gitignore` without confirming the change does not
accidentally exclude source files.
Do not modify `data/raw/` — all raw data files are read-only.

## Reproducibility Standard

All AI-assisted changes require local-first execution: the change
must run locally and produce the expected output before it is
committed or pushed. "The AI generated it" is not a substitute
for running it. All changes must be verified with `./setup.sh`
before submission.