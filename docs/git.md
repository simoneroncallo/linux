# git
git config --global user.name "username" # Set username
git config --global user.email "you@example.com" # Set email address

git clone https://github.com//<username>/<repo>.git # Clone repository
git status # Show modified/staged files
git log --oneline --graph --decorate --all # Print graphical log 

git config --local user.name "Your Name" # Set username in current repository
git config --local user.email "you@example.com" # Set email in current repository

# push
git add . # Stage changes
git commit -m <string> # Commit changes
git push origin main # Merge 'local' to 'remote'

# pull
git fetch origin # Sync 
git pull origin main # Merge 'remote' into 'local'
git pull --rebase origin main

# tag
git tag -a v0.1.0 # Create tag with version v0.1.0
git tag # Show tags
git push origin v0.1.0 # Push specific tag
git push origin --tags # Push all tags

# branch
git switch <branch> # Switch branch
git switch -c <branch> # Create branch

git branch # Local branches
git branch -r # Remote branches
git branch -d <branch> -d Delete branch

git commit --amend # Update last commit
git push --force-with-lease origin branch-name # Force push

git fetch -p origin # Prune deleted branches 
git diff --cached # View changes

git restore <file> # Restore file
git merge <branch> # Merge target branch into the current one
git checkout <branch> -- <path> # Selective merge from branch
git reset --soft HEAD~1 # Unstage last commit
git reset --soft HEAD~n # Unstage n-last commit

# submodule
git submodule add <repo-url> <path> # Add (clone) submodule to folder
git submodule update --init --recursively # Checkout and initialize submodules
git submodule update --remote --recursive # Fetch and pull submodules
git submodule sync --recursive # Sync submodules remote URLs with .gitmodules 

git submodule status # Show submodules commits tracked by the parent repository

# worktree
git worktree add ../<folder> -b <branch> # Create new branch as worktree
git worktree add ../<folder> <branch> # Add worktree for an existing branch

# bundle
git bundle create <name>.bundle --all # Bundle repository into a single file
git pull <name>.bundle <branch> # Fetch and merge branch from bundle 
