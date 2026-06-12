# Team Workflow

## Branch Rules

- Do not push directly to `main`.
- Create a new branch for every task.
- Branch from `dev`, not from `main`.
- Open a Pull Request into `dev`.

## Commit Rules

- Keep commits small.
- Use clear commit messages.
- Do not commit large data files, rosbags, videos, or logs.

## Code Rules

- Put CARLA scripts in `scripts/`.
- Put configs in `configs/`.
- Put experiment notes in `experiments/`.
- Update documentation when setup or commands change.

## Review Rules

Before merging, check:

- Code runs without obvious errors.
- File names are clear.
- No temporary files are committed.
- README or docs are updated if needed.