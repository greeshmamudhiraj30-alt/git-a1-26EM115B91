cat > ANSWERS.md <<'EOF'

\# Assignment 1 - Answers



\### 1. What happens if we try to commit an untracked file without adding it?



Git does not include untracked files in a commit. We must use git add first to stage the file.



\### 2. What is the difference between git diff and git diff --staged?



git diff shows changes that are not staged yet.

git diff --staged shows changes that have been staged using git add.



\### 3. If we add manager.env to .gitignore, will Git stop tracking it if it was already committed?



No. Adding a file to .gitignore does not stop tracking a file that Git already tracks. We can use git rm --cached manager.env to stop tracking it while keeping the file on our computer.



\### 4. What is the difference between git restore and git restore --staged?



git restore filename discards unstaged changes and restores the last committed version.

git restore --staged filename unstages the file but keeps the changes in the working directory.



\### 5. How can we rewrite our most recent commit message?



We can use git commit --amend -m "New commit message" to change the most recent commit message. This should only be done carefully on commits that have not been shared or pushed.



