 Basic Git Commands

Working with Git day to day relies on three core commands that move your changes from your working folder into project history.
`git status` shows which branch you are on and lists any modified, staged, or untracked files so you always know what changed.
`git add` moves selected changes from your working directory into the staging area, preparing them for the next snapshot.
`git commit` permanently records everything in the staging area as a new version in your local repository with a descriptive message.
Checking status before adding and committing helps prevent accidental edits from slipping into your history.

Example Commands

```bash
git status
git add docs/basic-commands.md
git commit -m "Add basic commands page" 
```