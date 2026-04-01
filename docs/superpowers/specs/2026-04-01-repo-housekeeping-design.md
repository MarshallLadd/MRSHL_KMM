# Repo Housekeeping Design

**Date:** 2026-04-01
**Branch:** `chore/repo-housekeeping`

## Goal

Clean up the repository's tracking state and configuration so the codebase is in good shape before dependency upgrades and feature work begin. This is a prerequisite for the upcoming dependency audit and build modernization.

## Scope

Three deliverables on a single branch (`chore/repo-housekeeping`), merged to `develop` via PR:

1. Commit `CLAUDE.md` (already written, not yet committed)
2. Update `.gitignore` with missing patterns
3. Untrack files that should have been ignored all along

## .gitignore Changes

**Approach:** Option C — targeted additions to existing structure. Keep all current entries; add the following grouped blocks:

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

**Podfile.lock:** Remains tracked. Standard practice for app targets — pins exact resolved versions so all contributors build against the same Pods.

## Files to Untrack

`git rm --cached` (remove from index, leave on disk) for:

| Path | Reason |
|---|---|
| `iosApp/Pods/` (24 files) | CocoaPods generated — never belongs in VCS |
| `iosApp/iosApp.xcodeproj/xcuserdata/` (2 files) | Personal Xcode state (schemes, UI state) |
| `iosApp/iosApp.xcworkspace/xcuserdata/` (2 files) | Personal Xcode workspace state |

Total: 28 files removed from index.

## Out of Scope

- Dependency version upgrades (separate branch/effort)
- Incomplete feature work (separate effort after build is green)
- iOS source changes
- Any changes to `shared/` or `androidApp/`
