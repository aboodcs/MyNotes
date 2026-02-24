
---

### `DVC/06_workflow.md`

```markdown
# 6. Typical DVC Workflow

```bash
# 1. Initialize project
git init
dvc init
git commit -m "dvc init"

# 2. Add data file
dvc add data.txt
git add data.txt.dvc .gitignore
git commit -m "track data.txt with DVC"

# 3. Edit file and update
nano data.txt
dvc add data.txt
git add data.txt.dvc
git commit -m "update data.txt in DVC"

# 4. Experiment with a new file
nano try.txt
dvc add try.txt
git add try.txt.dvc .gitignore
git commit -m "experiment: add try.txt to DVC"

# 5. Revert to previous version if needed
git checkout <commit-hash>
dvc checkout

Key Takeaways:

DVC tracks data, not code; Git tracks .dvc metafiles.

dvc add → update DVC index, creates .dvc file.

dvc checkout → sync workspace data with Git commit.

Always commit .dvc files and .gitignore.	
