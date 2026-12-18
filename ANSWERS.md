# Exam answers

## Phase 1: Basics
**Version control:** a system that records changes to files over time, so you can see history, go back and work with others.

**Git:** a free, distributed version control system created by Linus Torvalds in 2005. Every developer has the full history locally.

**GitHub:** a cloud platform that hosts Git repositories and adds pull requests, issues and automation.

| Git | GitHub |
|---|---|
| Tool installed on your computer | Website / cloud service |
| Works offline | Needs internet |
| Tracks versions | Hosts and shares repositories |
| Command line | Web interface with collaboration features |

**Why developers use them:** history, backup, parallel work on branches, teamwork, code review and easy rollback.

## Phase 2: Install and setup
**Install on Windows:** download from git-scm.com, run the installer, keep the defaults, check with `git --version`.

**Git Bash vs terminal:** Git Bash is a Unix-style shell installed with Git. CMD and PowerShell can also run Git.

**Configure:** `git config --global user.name "Name"` and `git config --global user.email "you@example.com"`. This identifies the author of each commit.

**Command form:** `git <command> [options] [arguments]`, with help from `git help <command>`.

**Three areas:** working directory → (`git add`) → staging area → (`git commit`) → local repository → (`git push`) → remote.

## Phase 3: Basic commands
| Command | Does |
|---|---|
| `git init` | Creates a new repository |
| `git status` | Shows changed, staged and untracked files |
| `git add` | Moves changes to the staging area |
| `git commit -m` | Saves staged changes as a snapshot |
| `git log` | Shows commit history |
| `git diff` | Shows unstaged changes (`--staged` for staged) |

## Phase 4: GitHub
**Account:** github.com > Sign up > verify email.

**Repository:** a project folder with its history. Create with **+ > New repository**.

**Connect:** `git remote add origin <url>`, then `git push -u origin main`.

| Command | Does |
|---|---|
| `git push` | Uploads local commits to the remote |
| `git fetch` | Downloads changes without merging |
| `git pull` | Fetch plus merge (or rebase) |
| `git clone` | Copies a remote repository with its history |

## Phase 5: Branching and merging
**Branch:** a movable pointer to a commit; an independent line of work.

**Create:** `git branch name`. **Switch:** `git switch name` or `git checkout name`. **Both:** `git switch -c name`.

**Merge:** `git merge name` brings that branch into the current one.
- *Fast-forward:* the current branch has no new commits, so the pointer just moves.
- *Three-way merge:* both have new commits, so Git makes a merge commit.

**Merge conflict:** both branches changed the same lines. Fix the file, remove markers, `git add`, `git commit`.

## Phase 6: Intermediate
**Fork:** your own copy of someone's repository on GitHub. (Clone is a copy on your computer.)

**Pull request:** a request to review and merge your branch into another.

**Issue:** a tracked bug, task or feature request.

**.gitignore:** lists files Git should not track, such as `.env` and `node_modules/`. It does not affect files already tracked.

**README:** the project's front page: what it is, how to install and use it.

**Remote:** a version of the repository hosted elsewhere.

**HEAD:** pointer to what you have checked out, normally the current branch. **origin:** default name of the remote you cloned from.

## Phase 7: Advanced
| Command | Does |
|---|---|
| `git rebase main` | Replays your commits on top of `main`; linear history |
| `git stash` | Shelves uncommitted changes; `pop` brings them back |
| `git reset --soft` | Moves HEAD; changes stay staged |
| `git reset --mixed` | Default; changes stay but are unstaged |
| `git reset --hard` | Discards commits and tracked changes |
| `git revert` | New commit that undoes an old one; safe when shared |
| `git cherry-pick <id>` | Copies one commit onto the current branch |
| `git rebase -i` | Reorder, edit, squash or drop commits |
| `git tag` | Names a commit, usually a version |

**Merge vs rebase:** merge keeps history as it happened and may add a merge commit. Rebase rewrites commits into a straight line. Do not rebase commits others are using.

**Reset vs revert:** reset rewrites history; revert adds to it.

**Release:** a GitHub page built on a tag, with notes and downloadable files.

## Phase 8: Professional workflow
**Team collaboration (GitHub flow):** pull `main` → create branch → commit → push → pull request → review → merge → delete branch.

**Code review:** teammates check a pull request for bugs, readability and tests, then comment, approve or request changes.

**GitHub Actions:** GitHub's automation. YAML files in `.github/workflows/` run jobs on events such as push.

**CI:** every change is built and tested automatically. **CD:** passing changes are prepared for release (delivery) or deployed automatically (deployment).

**Project management:** Issues, labels, milestones and Projects boards.

**Best practices:** small frequent commits, clear messages, never commit secrets, protect `main`, require reviews and passing checks, pull before you push.
