# Practice lab

Open this folder in **Git Bash** (right-click the folder > "Open Git Bash here").
Run the steps in order. Replace `YOUR_NAME`, `YOUR_EMAIL` and `YOUR_USERNAME`.
If Git opens a Vim editor: press `Esc`, type `:wq`, press Enter.
Keep this file open in Notepad while you type in Git Bash.

## 1. Setup
```bash
git --version
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
git config --list
```

## 2. Basic commands
```bash
git init -b main
git status
git add README.md
git status
git add .
git commit -m "Initial commit"
git log
echo 'print("second line")' >> app.py
git diff
git add app.py
git diff --staged
git commit -m "Add second line"
git log --oneline
```

## 3. Connect to GitHub and push
On github.com: **New repository** > name `git-exam-lab` > leave README, .gitignore and licence **unticked** > Create.
Sign in through the browser window if Git asks.
```bash
git remote add origin https://github.com/YOUR_USERNAME/git-exam-lab.git
git remote -v
git push -u origin main
```

## 4. Pull and fetch
On github.com, open `README.md`, click the pencil, add a line, **Commit changes**. Then:
```bash
git fetch origin
git log main..origin/main --oneline
git pull origin main
```

## 5. Clone
```bash
cd ..
git clone https://github.com/YOUR_USERNAME/git-exam-lab.git git-exam-clone
cd git-exam-lab
```

## 6. Branches: create, switch, merge
```bash
git branch
git branch feature-login
git switch feature-login
echo "login page" > login.txt
git add login.txt
git commit -m "Add login page"
git switch main
git merge feature-login
git checkout -b feature-signup
echo "signup page" > signup.txt
git add signup.txt
git commit -m "Add signup page"
git checkout main
git merge --no-ff feature-signup -m "Merge feature-signup"
git log --oneline --graph --all
git branch -d feature-login feature-signup
```

## 7. Merge conflict (very common in exams)
```bash
git switch -c conflict-branch
echo 'print("Hello from branch")' > app.py
git commit -am "Change greeting in branch"
git switch main
echo 'print("Hello from main")' > app.py
git commit -am "Change greeting in main"
git merge conflict-branch
```
Git now reports a **CONFLICT**. That is expected.
```bash
git status
cat app.py
```
You see `<<<<<<<`, `=======`, `>>>>>>>`. Keep the text you want and delete the markers (in any editor, or with the command below).
```bash
echo 'print("Hello from main and branch")' > app.py
git add app.py
git commit -m "Resolve merge conflict"
```
To cancel a merge instead of resolving it: `git merge --abort`.

## 8. Rebase
```bash
git switch -c feature-rebase
echo "rebase work" > rebase.txt
git add rebase.txt
git commit -m "Work on feature-rebase"
git switch main
echo "main work" > main.txt
git add main.txt
git commit -m "Work on main"
git switch feature-rebase
git rebase main
git log --oneline --graph -5
git switch main
git merge feature-rebase
```
If a rebase conflicts: fix the file, `git add <file>`, `git rebase --continue` (or `git rebase --abort`).

## 9. Cherry-pick (copy one commit)
```bash
git switch -c feature-pick
echo "bug fix" > fix.txt
git add fix.txt
git commit -m "Important bug fix"
echo "unfinished" > draft.txt
git add draft.txt
git commit -m "Unfinished work"
git switch main
git cherry-pick feature-pick~1
git log --oneline -3
```
`main` gets `fix.txt` but not `draft.txt`.

## 10. Stash
```bash
echo "# half done" >> app.py
git stash
git status
git stash list
git stash pop
git restore app.py
```

## 11. Undo: restore, amend, reset, revert
```bash
echo "oops" >> app.py
git restore app.py
echo "temp" > temp.txt
git add temp.txt
git restore --staged temp.txt
rm temp.txt

echo "one" > undo.txt
git add undo.txt
git commit -m "Commit to amend"
git commit --amend -m "Better message"

git reset --soft HEAD~1
git status
git commit -m "Commit again"

git reset --mixed HEAD~1
git status
git add undo.txt
git commit -m "Commit once more"

git reset --hard HEAD~1
git reflog -5

echo "bad change" > bad.txt
git add bad.txt
git commit -m "Bad commit"
git revert HEAD --no-edit
git log --oneline -3
```
`reset --hard` deletes work. Use `revert` for commits already pushed.

## 12. Interactive rebase (squash)
```bash
echo "a" > a.txt
git add a.txt
git commit -m "Add a"
echo "b" > b.txt
git add b.txt
git commit -m "Add b"
git rebase -i HEAD~2
```
In the editor, change `pick` to `squash` on the **second** line. Save and close, then save the commit message.

## 13. Tags and releases
```bash
git tag v0.1
git tag -a v1.0 -m "Version 1.0"
git tag
git show v1.0 --stat
git push origin main
git push origin --tags
```
On github.com: **Releases** > Draft a new release > choose `v1.0` > Publish.

## 14. Pull request and issue
```bash
git switch -c feature-pr
echo "pr feature" > feature.txt
git add feature.txt
git commit -m "Add feature for pull request"
git push -u origin feature-pr
```
On github.com:
1. **Issues** > New issue > "Add feature file". Note its number.
2. **Compare & pull request** > write `Closes #1` (use your issue number) > Create.
3. **Files changed** > add a review comment.
4. **Merge pull request** > Confirm.

Then:
```bash
git switch main
git pull origin main
git branch -d feature-pr
git push origin --delete feature-pr
```

## 15. Fork
1. Open any public repository (for example `octocat/Spoon-Knife`) and click **Fork**.
2. Clone **your** fork, then add the original as `upstream`:
```bash
cd ..
git clone https://github.com/YOUR_USERNAME/Spoon-Knife.git
cd Spoon-Knife
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git fetch upstream
git remote -v
cd ../git-exam-lab
```

## 16. Actions and Projects
- **Actions** tab: the CI workflow runs on every push. A green tick means it passed.
- **Projects** tab: create a board with To Do, In Progress and Done, and add your issue.
