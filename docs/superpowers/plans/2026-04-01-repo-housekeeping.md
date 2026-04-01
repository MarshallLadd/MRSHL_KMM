# Repo Housekeeping Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Get the repo into a clean tracking state with proper .gitignore coverage before dependency and feature work begins.

**Architecture:** Pure git operations — no code changes. Create a branch, commit CLAUDE.md, patch .gitignore with targeted additions, untrack already-committed files that should be ignored, then open a PR to develop.

**Tech Stack:** Git, GitHub (gh CLI)

---

### Task 1: Create the housekeeping branch

**Files:**
- No file changes — branch creation only

- [ ] **Step 1: Create and switch to the branch**

Run from `develop`:
```bash
git checkout develop
git checkout -b chore/repo-housekeeping
```
Expected: `Switched to a new branch 'chore/repo-housekeeping'`

- [ ] **Step 2: Verify branch**

```bash
git branch
```
Expected: `* chore/repo-housekeeping` shown as current.

---

### Task 2: Commit CLAUDE.md

**Files:**
- Stage: `CLAUDE.md`

- [ ] **Step 1: Verify CLAUDE.md is untracked**

```bash
git status CLAUDE.md
```
Expected: shown under "Untracked files".

- [ ] **Step 2: Stage and commit**

```bash
git add CLAUDE.md
git commit -m "chore: add CLAUDE.md for Claude Code guidance"
```
Expected: 1 file changed, new file committed.

---

### Task 3: Update .gitignore

**Files:**
- Modify: `.gitignore`

- [ ] **Step 1: Open `.gitignore` and append the following block at the end**

Current file ends at line 19. Add after the last blank line:

```
# iOS / CocoaPods
iosApp/Pods/

# Xcode user data
xcuserdata/
*.xcuserstate

# KMM build artifacts
*.klib
*.framework
xcframeworks/
```

- [ ] **Step 2: Verify the patterns are syntactically correct**

```bash
git check-ignore -v iosApp/Pods/Manifest.lock
```
Expected output contains `.gitignore:21:iosApp/Pods/` (line number may vary).

```bash
git check-ignore -v iosApp/iosApp.xcodeproj/xcuserdata/marshallladd.xcuserdatad/xcschemes/xcschememanagement.plist
```
Expected output contains `.gitignore` and `xcuserdata/`.

- [ ] **Step 3: Commit the updated .gitignore**

```bash
git add .gitignore
git commit -m "chore: add iOS, Xcode user data, and KMM artifact ignores"
```
Expected: 1 file changed.

---

### Task 4: Untrack iosApp/Pods/ files

**Files:**
- Remove from index (keep on disk): all 24 files under `iosApp/Pods/`

- [ ] **Step 1: Remove the entire Pods directory from git tracking**

```bash
git rm -r --cached iosApp/Pods/
```
Expected: 24 lines of `rm 'iosApp/Pods/...'` output.

- [ ] **Step 2: Verify files still exist on disk**

```bash
ls iosApp/Pods/
```
Expected: directory contents still present (Manifest.lock, Pods.xcodeproj, Target Support Files, etc.)

- [ ] **Step 3: Commit the untracking**

```bash
git commit -m "chore: untrack iosApp/Pods/ (CocoaPods generated)"
```
Expected: 24 files deleted from index.

---

### Task 5: Untrack Xcode user data files

**Files:**
- Remove from index (keep on disk):
  - `iosApp/iosApp.xcodeproj/xcuserdata/marshallladd.xcuserdatad/xcschemes/xcschememanagement.plist`
  - `iosApp/iosApp.xcodeproj/project.xcworkspace/xcuserdata/marshallladd.xcuserdatad/UserInterfaceState.xcuserstate`
  - `iosApp/iosApp.xcworkspace/xcuserdata/marshallladd.xcuserdatad/UserInterfaceState.xcuserstate`

- [ ] **Step 1: Remove xcuserdata directories from tracking**

```bash
git rm -r --cached iosApp/iosApp.xcodeproj/xcuserdata/
git rm -r --cached iosApp/iosApp.xcodeproj/project.xcworkspace/xcuserdata/
git rm -r --cached iosApp/iosApp.xcworkspace/xcuserdata/
```
Expected: 4 lines of `rm 'iosApp/...'` output total across the three commands.

- [ ] **Step 2: Verify nothing else was accidentally staged**

```bash
git status
```
Expected: only the 4 xcuserdata files shown as deleted. No other changes.

- [ ] **Step 3: Commit**

```bash
git commit -m "chore: untrack Xcode user data (xcuserdata, xcuserstate)"
```
Expected: 4 files deleted from index.

---

### Task 6: Verify clean state

- [ ] **Step 1: Confirm no gitignored files remain tracked**

```bash
git ls-files --cached | grep -E "xcuserdata|\.xcuserstate|iosApp/Pods/" 
```
Expected: no output (empty).

- [ ] **Step 2: Confirm ignored files are correctly ignored now**

```bash
git status --short
```
Expected: working tree clean (no modified or untracked files shown that shouldn't be there).

- [ ] **Step 3: Confirm Podfile.lock is still tracked**

```bash
git ls-files --cached iosApp/Podfile.lock
```
Expected: `iosApp/Podfile.lock` printed (still tracked as intended).

---

### Task 7: Push branch and open PR to develop

- [ ] **Step 1: Push the branch**

```bash
git push -u origin chore/repo-housekeeping
```
Expected: branch pushed, tracking set.

- [ ] **Step 2: Open PR**

```bash
gh pr create \
  --base develop \
  --title "chore: repo housekeeping — gitignore audit and untrack stale files" \
  --body "$(cat <<'EOF'
## Summary
- Adds CLAUDE.md for Claude Code guidance
- Patches .gitignore with iOS/CocoaPods, Xcode user data, and KMM artifact entries
- Untracks 28 files that were incorrectly committed (Pods/, xcuserdata/)
- Podfile.lock intentionally remains tracked (app target convention)

## Test plan
- [ ] Verify `git ls-files --cached | grep -E "xcuserdata|Pods/"` returns nothing
- [ ] Verify `git ls-files --cached iosApp/Podfile.lock` returns the file
- [ ] Verify repo clones cleanly and `pod install` regenerates Pods/ locally
EOF
)"
```
Expected: PR URL printed.
