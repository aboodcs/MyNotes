
---

### `DVC/02_add_data.md`

```markdown
# 2. Add Data Files with DVC

```bash
dvc add data.txt           # Add a data file to DVC tracking
git add data.txt.dvc       # Track the DVC metafile with Git
git add .gitignore         # Add updated gitignore to Git
git commit -m "track data.txt with DVC"

Notes:

Actual data files are not stored in Git.

Only .dvc metafiles and updated .gitignore are tracked.

Can track multiple files, e.g., dvc add sf.txt try.txt.
