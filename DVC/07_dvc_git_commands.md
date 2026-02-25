# 7. DVC & Git Basic Commands

```bash
# 1. Initialize DVC
dvc init                     # Setup DVC in the repo
git add .dvc .gitignore      # Track DVC config files
git commit -m "Initialize DVC"

# 2. Add dataset to DVC
dvc add data/diabetes.csv    # Track dataset without storing in Git
git add data/diabetes.csv.dvc
git commit -m "Add diabetes dataset to DVC"

# 3. Set up remote storage
dvc remote add origin s3://dvc                 # Add remote storage
dvc remote modify origin endpointurl https://dagshub.com/aboodcs/demodagshub.s3
dvc remote modify origin --local access_key_id <your-access-key>
dvc remote modify origin --local secret_access_key <your-secret-key>

# 4. Push data to remote
dvc push -r origin           # Upload DVC-tracked data to remote storage

# 5. Push code and DVC files to Git
git add .
git commit -m "Track data with DVC and push to remote"
git push origin main         # Push code and DVC metafiles to Git

# 6. Pull data on another machine
git clone <repo-url>         # Get code and .dvc files
dvc pull -r origin           # Download large datasets from remote

# 7. Add or update new data files
dvc add data/new_data.csv    # Track new dataset
git add data/new_data.csv.dvc
git commit -m "Add new data"
dvc push -r origin           # Upload new data
git push                     # Push updated .dvc files
