# Git Repository Setup Guide

## Current Status
✅ Git repository initialized
✅ Initial commit created
✅ Branch set to `main`

## Connecting to a Remote Repository

### Option 1: GitHub (Recommended)

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Name it (e.g., "reasoning-model-research")
   - Choose public or private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)

2. **Connect your local repository to GitHub:**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```

### Option 2: GitLab

1. **Create a new project on GitLab:**
   - Go to https://gitlab.com/projects/new
   - Create a blank project

2. **Connect your local repository:**
   ```bash
   git remote add origin https://gitlab.com/YOUR_USERNAME/YOUR_PROJECT_NAME.git
   git push -u origin main
   ```

## Keeping Your Repository Updated

### Manual Updates (Recommended for now)

After making changes to your files:

```bash
# Check what files have changed
git status

# Add all changes
git add .

# Or add specific files
git add filename.py

# Commit with a descriptive message
git commit -m "Description of your changes"

# Push to remote repository
git push
```

### Quick Update Script

You can create an alias for quick updates. Add this to your `~/.bashrc`:

```bash
alias gitup='git add . && git commit -m "Update" && git push'
```

Then use: `gitup` (but remember to write meaningful commit messages!)

## Useful Git Commands

- `git status` - See what files have changed
- `git log` - View commit history
- `git diff` - See what changed in files
- `git pull` - Pull latest changes from remote
- `git push` - Push your changes to remote

## Next Steps

1. Create a remote repository (GitHub/GitLab)
2. Run the connection commands above
3. Start making changes and committing them regularly!
