# Lab 2 Git Conflict Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create and resolve a Git conflict in `helloA.txt` using two local clones of `Floridae242/lab4`.

**Architecture:** The existing repository remains the source repository and `origin` remains the GitHub remote. Two sibling clones, A and B, create divergent commits on the same file; the conflict is resolved in B and pushed back to `origin/master`.

**Tech Stack:** Git 2.55, GitHub HTTPS remote, macOS shell.

## Global Constraints

- Retain the existing `master` branch and `https://github.com/Floridae242/lab4.git` remote.
- Work only in `/Users/floridae/web_technology/A` and `/Users/floridae/web_technology/B` after cloning.
- The final contents of `helloA.txt` must be exactly `hello B` followed by a newline.
- Do not modify `README.md` during Lab 2.

---

### Task 1: Create working copies and publish A's file

**Files:**
- Create: `/Users/floridae/web_technology/A/helloA.txt`
- Create: `/Users/floridae/web_technology/A/.git/`
- Create: `/Users/floridae/web_technology/B/.git/`

**Interfaces:**
- Consumes: `origin` at `https://github.com/Floridae242/lab4.git` with branch `master`.
- Produces: `origin/master:helloA.txt` containing `hello A`.

- [ ] **Step 1: Clone the remote into A and B**

```sh
cd /Users/floridae/web_technology
git clone https://github.com/Floridae242/lab4.git A
git clone https://github.com/Floridae242/lab4.git B
```

Expected: both clones report a checked-out `master` branch.

- [ ] **Step 2: Add `hello A` in A**

```sh
cd /Users/floridae/web_technology/A
printf 'hello A\n' > helloA.txt
git add helloA.txt
git commit -m "feat: add hello A"
git push origin master
```

Expected: `origin/master` contains `helloA.txt` with exactly `hello A`.

- [ ] **Step 3: Verify A is published**

```sh
git status --short --branch
git log --oneline --graph -n 3
git show origin/master:helloA.txt
```

Expected: no pending changes and the last command prints `hello A`.

### Task 2: Create B's competing local commit

**Files:**
- Modify: `/Users/floridae/web_technology/B/helloA.txt`

**Interfaces:**
- Consumes: `origin/master:helloA.txt` created by Task 1.
- Produces: one local B commit with `helloA.txt` containing `hello B`; it is deliberately not pushed.

- [ ] **Step 1: Update B and make the local-only commit**

```sh
cd /Users/floridae/web_technology/B
git pull origin master
printf 'hello B\n' > helloA.txt
git add helloA.txt
git commit -m "feat: change greeting to B"
git status --short --branch
```

Expected: B is ahead of `origin/master` by one commit.

### Task 3: Make the conflicting GitHub change

**Files:**
- Modify: `origin/master:helloA.txt`

**Interfaces:**
- Consumes: GitHub repository page for `Floridae242/lab4`.
- Produces: remote content `hello` that conflicts with B's `hello B`.

- [ ] **Step 1: Edit the file on GitHub**

Open `https://github.com/Floridae242/lab4/blob/master/helloA.txt`, choose **Edit**, replace its contents with:

```text
hello
```

Commit directly to `master` with message `fix: update greeting on GitHub`.

- [ ] **Step 2: Confirm remote differs from B**

```sh
cd /Users/floridae/web_technology/B
git fetch origin
git show origin/master:helloA.txt
git show HEAD:helloA.txt
```

Expected: the first file output is `hello`; the second is `hello B`.

### Task 4: Trigger, resolve, and publish the conflict

**Files:**
- Modify: `/Users/floridae/web_technology/B/helloA.txt`

**Interfaces:**
- Consumes: B's local `hello B` commit and the remote `hello` commit.
- Produces: a merged `master` branch pushed to `origin`, with `helloA.txt` containing `hello B`.

- [ ] **Step 1: Attempt B's push**

```sh
cd /Users/floridae/web_technology/B
git push origin master
```

Expected: Git rejects the push because B lacks the latest remote commit.

- [ ] **Step 2: Pull to start the merge conflict**

```sh
git pull --no-rebase origin master
git status
```

Expected: Git reports an unmerged `helloA.txt`.

- [ ] **Step 3: Resolve in favor of B**

Replace all conflict markers in `helloA.txt` with:

```text
hello B
```

Then run:

```sh
printf 'hello B\n' > helloA.txt
git add helloA.txt
git commit -m "merge: resolve hello greeting conflict"
```

Expected: `git status --short` has no output.

- [ ] **Step 4: Push and verify final history**

```sh
git push origin master
git status --short --branch
git log --oneline --graph -n 6
git show origin/master:helloA.txt
```

Expected: status is clean and tracking `origin/master`; the last command prints `hello B`.

