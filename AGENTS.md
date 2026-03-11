# AI Contribution Policy (AGENTS.md)

## Testing Requirements
All changes generated or assisted by AI must pass `python test_environment.py` before committing. 
Any new analysis code added to `src/` must be verified manually to ensure the hospital data logic is correct.

## Secrets Policy
Do not include API keys, database passwords, or raw patient/hospital data content in any AI prompt. 
Never commit `.env`, `*.key`, or any file containing credentials that the AI might generate.

## Scope Boundaries
AI Agents may edit files in `src/` and `notebooks/` for data visualization and analysis.
- **Human Review Required:** Do not modify `requirements.txt` or `setup.sh` using AI without manual verification.
- **Strict Guardrail:** Do not touch `.gitignore` via AI to prevent accidental exposure of data files.

## Reproducibility Standard
All AI-assisted changes require "Local-First" execution. The code must run on this machine and produce the expected hospital record output before it is pushed to GitHub. "The AI said it works" is not an acceptable excuse for broken code.