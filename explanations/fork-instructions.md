# fork instructions
This file is an explanation of how to fork this repository and add your own work while still staying up-to-date with the main branch

## Prerequisite Software 
* [GitHub CLI](https://cli.github.com/)
* [Git](https://git-scm.com/install/)


## Forking and setting upstream
1. Login with GitHub CLI
```bash
gh auth login
```

2. Clone the repository and clone to current directory
```bash
gh repo fork KaleSG/awesome-open-access --clone --forkname "fork-name-here"
```

3. Navigate to fork local repository and add upstream remote
```bash
cd awesome-open-access

git remote add upstream https://github.com/KaleSG/awesome-open-access
```

## Pulling, syncing, and pushing

### Updating from upstream repository
```bash
git checkout main # ensure main branch on local fork
git pull upstream main # pull upstream changes to local branch
```

### Pushing Changes to your fork
```bash
git add .
git commit -m "message"
git push origin main # pushes to your fork
```