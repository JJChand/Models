# Models Repo

## Overview
- `datasets_yolocp/` stores shared datasets required for our experiments; teammates are encouraged to push updates when new or cleaned data is available.
- `model/` houses exported model artifacts. Use the naming pattern `name-architecture-date` (e.g. `chandler-yolov8m-1025`) so everyone can track ownership, architecture, and training date at a glance.

## Directory Structure
- `datasets_yolocp/`: Data collections organized by project or source. Keep dataset-specific README files up to date with preprocessing notes, labeling changes, and download instructions if applicable.
- `model/`: Checkpoints, ONNX exports, TensorRT engines, or other model outputs. Include short notes or configs alongside new models when helpful.

## Contribution Guidelines
- Sync before you start: `git pull origin main`
- Stage and review changes: `git status`, `git add <path>`
- Commit with context: `git commit -m "feat: add yolov8m crop/weed dataset v2"`
- Push your work: `git push origin <branch>`
- Open a pull request if your changes touch shared datasets or models so others can review.

## Useful Git Commands
- Initialize local repo: `git clone <repo-url>`
- Check branch status: `git branch` / `git switch <branch>`
- Undo staged change: `git reset <path>`
- View commit history: `git log --oneline`
- Compare branches: `git diff main..feature-branch`
