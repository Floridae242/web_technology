# Lab 2 Git Conflict Design

## Goal

Demonstrate and resolve a Git merge conflict in the personal repository `Floridae242/lab4`.

## Scope

- Keep the existing `master` branch and `origin` remote unchanged.
- Create sibling working copies `A` and `B` by cloning the personal repository.
- In `A`, add and push `helloA.txt` containing `hello A`.
- In `B`, change that file to `hello B` and commit it locally without pushing.
- Change the same line remotely to `hello` through GitHub, then push the `B` commit so Git reports a conflict.
- Pull in `B`, resolve the conflict by accepting the local `hello B` content, commit the merge, and push it.

## Data Flow

`origin/master` is cloned into `A` and `B`. The A and GitHub changes advance the remote branch. B's independent commit then conflicts with the GitHub edit of the same line. The merge resolution in B becomes the final remote state.

## Safety and Verification

- No source files other than `helloA.txt` are changed during the exercise.
- Each remote push is verified with `git status --branch` and `git log --oneline --graph`.
- The final `origin/master:helloA.txt` must contain exactly `hello B`.
