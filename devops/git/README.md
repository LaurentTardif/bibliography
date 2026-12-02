# Git

Quick start on Git.

## Introduction

From:

- <http://www.tecmint.com/install-nagios-in-linux/>

## Remote

### Idea

- Share code easily among two people
- Avoid remote server connection

### Example

Simple example of workflow:

- One person clones a remote, does some change.
- Someone else gets the change locally, and pushes it to master.

![Remote workflow](images/remoteworkflow.png)

## Worktree

### Idea

There are legitimate reasons why you may want/need multiple worktrees in the filesystem at once:

- Manipulating the checked out files while needing to make changes somewhere else (e.g. compiling/testing).
- Diffing the files via normal diff tools.
- During merge conflicts, navigating through the source code as it is on the source side while resolving conflicts in the files.
- If you need to switch back and forth a lot, avoiding the wasted time of checking out and re-checking out that you don't need with multiple worktrees.
- Avoiding the mental cost of context switching between branches via `git stash` — some people find that stashing has a mental cost that isn't there when simply opening files from a different directory.

### Examples

I tried this out locally.

```text
create a directory page1.
inside create the directory src and git init it.
in src create and add commit page1.html with a little content.

$ git branch ver0
$ git worktree add ../V0 ver0
in src master add more text to page1.html and add commit it.
$ git branch sty1
edit page1.html in the sty1 branch (add some distinctive CSS style) and add commit it.
$ git worktree add ../S1 sty1
```

You can now use a web browser to open and view these 3 versions simultaneously:

```text
..\page1\src\page1.html  // whatever git has as current
..\page1\V0\page1.html   // the initial version
..\page1\S1\page1.html   // the experimentally styled version
```

### Add / delete

To create a new worktree for a specific branch:

```bash
# create a new worktree in the repository foo_V0 using branch V0
git worktree add ..\foo_VO v0
```

To delete it (no direct deletion), you need to delete the repository physically, then prune it:

```text
C:\tmp\foo>git worktree list
C:/tmp/foo     2eaa4c9 [master]
C:/tmp/foo_V0  b46dc05 [v0]

# (delete it physically)
C:\tmp\foo>rmdir /S ..\foo_v0
C:\tmp\foo>git worktree prune

# the worktree has been removed
C:\tmp\foo>git worktree list
C:/tmp/foo  2eaa4c9 [master]
```

### Tips

- You cannot have a branch checked out at the same time in the main repository and in a worktree.

### Evaluate the impact of a git revert

```bash
#!/bin/bash

# ------------------------------------------------------------------------------
# Script: analyze_commit_evolution.sh
#
# Description:
#   Given a specific Git commit hash, this script:
#     1. Retrieves the list of files modified in that commit.
#     2. Iterates through all future commits in the linear history.
#     3. Tracks how many of the initially modified files are modified again.
#     4. Outputs:
#         - Each file from the initial commit that was modified again.
#         - The number of times each was modified in future commits.
#         - The total number of those files that were touched again.
#
# Requirements:
#   - Bash 4+
#   - Git repository (linear history assumed)
#
# Usage:
#   ./analyze_commit_evolution.sh <commit_hash>
# ------------------------------------------------------------------------------

COMMIT_ID="$1"

# Check if a commit hash is provided
if [ -z "$COMMIT_ID" ]; then
  echo "Usage: $0 <commit_hash>"
  exit 1
fi

# Step 1: Get files modified in the initial commit
declare -A INITIAL_SET
mapfile -t INITIAL_FILES < <(git diff-tree --no-commit-id --name-only -r "$COMMIT_ID")

# Create a set of initial files for quick lookup
for file in "${INITIAL_FILES[@]}"; do
  INITIAL_SET["$file"]=1
done

# Step 2: Prepare a hashmap to count future modifications
declare -A FILE_MOD_COUNT

# Step 3: Get future commits (after the given one)
FUTURE_COMMITS=$(git rev-list "$COMMIT_ID"..HEAD --reverse)

# Step 4: Analyze each future commit
for commit in $FUTURE_COMMITS; do
  # Get files modified in this commit
  mapfile -t MODIFIED_FILES < <(git diff-tree --no-commit-id --name-only -r "$commit")

  # Check if any of them were also in the initial commit
  for file in "${MODIFIED_FILES[@]}"; do
    if [[ -n "${INITIAL_SET["$file"]}" ]]; then
      ((FILE_MOD_COUNT["$file"]++))
    fi
  done
done

# Step 5: Display the results
echo "Results:"
echo "--------"
TOTAL_FILES=0
for file in "${!FILE_MOD_COUNT[@]}"; do
  echo "$file : ${FILE_MOD_COUNT[$file]} modification(s)"
  ((TOTAL_FILES++))
done

echo "--------"
echo "Total number of files from commit $COMMIT_ID modified again: $TOTAL_FILES"
```
