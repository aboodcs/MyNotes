
---

### `DVC/03_update_data.md`

```markdown
# 3. Update Tracked Data

```bash
# Edit the file, e.g. try.txt or data.txt
dvc add try.txt            # Re-add updated file to DVC
git add try.txt.dvc         # Stage DVC metafile
git commit -m "update try.txt in DVC"

Each dvc add updates the corresponding .dvc metafile.

Git tracks only the metafile, not the raw data.
