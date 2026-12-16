# si-capstone-srs
Capstone project documents (SRS, sprint planning) for SAPA, tracked in git (remote: capstone-doc-srs).

## Working across machines
I switch between my Mac and a Windows PC. This repo syncs via git (private GitHub).
- At session start: run `git pull`, then read HANDOFF.md. Do not re-scan the whole project unless it says something is missing.
- After each meaningful step and before stopping: update HANDOFF.md (Goal / Done / In progress / Next / Decisions), then commit and `git push`.
- Never commit secrets (.env), dependencies (.venv, node_modules) or anything listed in .gitignore.
