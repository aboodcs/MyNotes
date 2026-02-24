
---

### `DVC/05_checkout.md`

```markdown
# 5. Revert Workspace to a Previous Version

```bash
git checkout <commit-hash> # Switch to an old Git commit
dvc checkout               # Align data files with that commit

Notes:

Ensures data files match the Git commit.

Useful for experiments or undoing changes.
