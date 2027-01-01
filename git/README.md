# Tracking changes in Git

## Compare explicit staging with automatic staging

In a new scratch repository, run these commands with your Git author configured.

```bash
git init -b main
echo first > tracked.txt
git add tracked.txt
git commit -m 'Track the first file'
echo second >> tracked.txt
echo new > untracked.txt
git status --short
git commit -am 'Update the tracked file'
git status --short
```

The second commit includes changes to the tracked file. The new file stays untracked. For a selective commit, stage the paths explicitly and check `git diff --cached` before committing.

## Move one fix between branches

```bash
git switch -c experiment
echo feature > feature.txt
git add feature.txt
git commit -m 'Try a feature'
echo fix >> tracked.txt
git commit -am 'Fix the tracked file'
git switch main
git cherry-pick experiment
git log --oneline --all --graph
```

The tip of experiment changes only tracked.txt. Cherry-picking that tip leaves feature.txt on the experiment branch. If a real fix depends on earlier changes, review the diff and use `git cherry-pick --abort` to back out of a conflict.
