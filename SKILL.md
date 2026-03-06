---
name: patch-merger
description: Automatically merge an existing patch with current workspace changes in a git repository. This skill removes an old patch from git history using revert, cherry-picks it back to workspace, merges with unstaged changes, and generates a new combined patch file.
location: project
---

# Patch Merger Skill

## Description
Automatically merge an existing patch with current workspace changes in a git repository. This skill removes an old patch from git history using revert, cherry-picks it back to workspace, merges with unstaged changes, and generates a new combined patch file.

## When to Use
- When you need to update an existing patch file with new changes
- When consolidating multiple commits/changes into a single patch
- When working with Yocto/OpenEmbedded recipes that apply patches to source code
- When you have a committed patch in git history and new workspace changes that should be combined

## Input Parameters

| Parameter | Type | Required | Default | Description | Example |
|-----------|------|----------|---------|-------------|----------|
| **repository_path** | String | ✓ Yes | - | Absolute path to the git repository workspace | `/bmc/sources/intel-ipmi-oem` |
| **patch_commit** | String/Hash | ✓ Yes | - | Commit hash or message substring to identify the target commit | `1070763` or `"Refactor FRU discovery"` |
| **recipe_path** | String | Optional | `None` | Absolute path to the .bbappend file that references the patch | `/bmc/meta-inventec/recipes-phosphor/ipmi/intel-ipmi-oem_%.bbappend` |
| **patch_directory** | String | Optional | Auto-detect | Directory where patch files are stored (auto-detected from recipe if not provided) | `/bmc/meta-inventec/recipes-phosphor/ipmi/intel-ipmi-oem/` |

**Parameter Notes:**
- If `patch_commit` is a substring, the skill will search git log for matching commits and prompt if multiple matches found
- If `recipe_path` is provided but `patch_directory` is not, the directory will be auto-detected using Yocto naming convention: `<recipe_dir>/<package_name>/`
- All paths must be absolute paths

## Decision Flow

Visual representation of the skill's execution logic:

```
┌─────────────────────────────────────────────────────────────────┐
│                          START                                  │
└────────────────────────┬────────────────────────────────────────┘
                         ↓
              ┌──────────────────────┐
              │ Validate repository  │
              │ path exists?         │
              └──────┬───────────────┘
                     │ NO → Error: Invalid repository path
                     ↓ YES
              ┌──────────────────────┐
              │ Search for commit    │
              │ by hash/message      │
              └──────┬───────────────┘
                     │ NOT FOUND → Error: Commit not found
                     │ MULTIPLE → Prompt user to select
                     ↓ FOUND
              ┌──────────────────────┐
              │ Check workspace      │
              │ status               │
              └──────┬───────────────┘
                     │
        ┌────────────┴────────────┐
        │ Has uncommitted changes?│
        └────┬───────────────┬────┘
             │ NO            │ YES
             │               ↓
             │        ┌──────────────────┐
             │        │ Stash changes    │
             │        │ with message     │
             │        └──────┬───────────┘
             │               │
             └───────────────┴──────→ ┌──────────────────────┐
                                      │ Revert target commit │
                                      └──────┬───────────────┘
                                             ↓
                                      ┌──────────────────────┐
                                      │ Cherry-pick -n       │
                                      │ (no auto-commit)     │
                                      └──────┬───────────────┘
                                             │
                            ┌────────────────┴────────────────┐
                            │ Cherry-pick successful?         │
                            └────┬──────────────────────┬─────┘
                                 │ CONFLICT             │ SUCCESS
                                 ↓                      ↓
                    ┌─────────────────────┐    ┌────────────────────┐
                    │ Abort cherry-pick   │    │ Pop stashed changes│
                    │ Report error        │    │ (if any)           │
                    │ → MANUAL FIX NEEDED │    └────────┬───────────┘
                    └─────────────────────┘             │
                                                         │
                                            ┌────────────┴────────────┐
                                            │ Stash pop successful?   │
                                            └────┬──────────────┬─────┘
                                                 │ CONFLICT     │ SUCCESS
                                                 ↓              ↓
                                    ┌─────────────────────┐  ┌──────────────┐
                                    │ Mark conflicts      │  │ Stage all    │
                                    │ Guide resolution    │  │ changes      │
                                    │ Wait for user       │  └──────┬───────┘
                                    └─────────────────────┘         ↓
                                                           ┌──────────────────┐
                                                           │ Commit with      │
                                                           │ original message │
                                                           └────────┬─────────┘
                                                                    ↓
                                                           ┌──────────────────┐
                                                           │ Generate patch   │
                                                           │ with format-patch│
                                                           └────────┬─────────┘
                                                                    │
                                                       ┌────────────┴────────────┐
                                                       │ Recipe path provided?   │
                                                       └────┬──────────────┬─────┘
                                                            │ NO           │ YES
                                                            ↓              ↓
                                                    ┌──────────────┐  ┌────────────────┐
                                                    │   END        │  │ Copy new patch │
                                                    │ (patch in    │  │ Remove old     │
                                                    │  repo root)  │  │ Update .bbappend│
                                                    └──────────────┘  └────────┬───────┘
                                                                               ↓
                                                                      ┌──────────────────┐
                                                                      │   END (Complete) │
                                                                      └──────────────────┘
```

**Key Decision Points:**
- **Workspace State Check**: Determines if stashing is needed
- **Conflict Detection**: Triggers manual intervention path
- **Recipe Integration**: Optional recipe update for Yocto/OpenEmbedded workflows

## Workflow

### Step 1: Locate the Target Commit
```bash
cd <repository_path>
git log --oneline -20
```
If commit message substring provided, search for matching commit.

### Step 2: Check and Stash Current Changes
```bash
git status
# If there are uncommitted changes:
git stash push -m "Workspace changes before patch merge"
```

### Step 3: Revert the Target Commit
```bash
git revert <commit_hash> --no-edit
```
This removes the patch from git history by creating a revert commit.

### Step 4: Cherry-pick Changes to Workspace
```bash
git cherry-pick -n <commit_hash>
```
The `-n` (--no-commit) flag prevents auto-commit, keeping changes in staging area.

### Step 5: Restore and Merge Stashed Changes
```bash
git stash pop
```
This merges the previously stashed changes with cherry-picked changes.

### Step 6: Stage All Changes
```bash
git add <modified_files>
```
Add all modified files to staging area.

### Step 7: Commit with Original Message
```bash
git commit -s -m "<original_commit_message>"
```
Preserve the original commit message for consistency. The `-s` flag adds Signed-off-by.

### Step 8: Generate New Patch File
```bash
git format-patch -1
```
This creates a `.patch` file from the most recent commit (e.g., `0001-refactor-FRU-discovery.patch`).

### Step 9: Update Recipe Files (if applicable)
If recipe path provided:
1. Copy new patch file to recipe patch directory
2. Remove old patch file (if filename differs)
3. Update .bbappend file to reference new patch filename (if needed)

## Output
- New `.patch` file in repository root
- Updated git history with revert commit + new combined commit
- Updated recipe files (if paths provided)
- Git log shows: `<new_commit>` → `<revert_commit>` → `<original_commit>`

## Rollback Strategy

If critical errors occur during execution, follow these recovery procedures:

### Emergency Rollback Procedures

#### Scenario 1: Operation Failed Before Commit
**Symptoms**: Cherry-pick or stash pop failed, no new commit created

**Recovery Steps:**
```bash
# 1. Check current state
cd <repository_path>
git status

# 2. Abort any ongoing operation
git cherry-pick --abort  # If cherry-pick in progress
git revert --abort       # If revert in progress

# 3. Restore workspace (if changes were stashed)
git stash list  # Verify stash exists
git stash pop   # Or git stash apply to keep stash

# 4. Verify clean state
git status
```

#### Scenario 2: Unwanted Commit Created
**Symptoms**: New commit created but result is incorrect

**Recovery Steps:**
```bash
# 1. Identify commits to remove
git log --oneline -5

# 2. Undo the merge commit (keep changes in workspace)
git reset --soft HEAD~1
# OR: Completely discard changes
git reset --hard HEAD~1

# 3. If revert commit also needs removal
git reset --hard HEAD~2  # Removes both merge and revert commits

# 4. Restore stashed changes if needed
git stash pop
```

#### Scenario 3: Recipe Files Corrupted
**Symptoms**: .bbappend file incorrectly modified or patch files missing

**Recovery Steps:**
```bash
# 1. Check recipe file changes
cd <recipe_directory>
git diff <recipe_file>.bbappend

# 2. Restore from git (if under version control)
git checkout HEAD -- <recipe_file>.bbappend

# 3. Restore patch files from backup or git history
git checkout HEAD -- intel-ipmi-oem/  # Restore entire patch directory

# 4. Verify bitbake can parse the recipe
bitbake-layers show-recipes | grep <package>
```

#### Scenario 4: Complete Workflow Failure
**Symptoms**: Multiple steps failed, uncertain state

**Nuclear Option - Full Reset:**
```bash
# 1. Save current HEAD for reference
git rev-parse HEAD > /tmp/failed_head.txt

# 2. Reset to tag before modification (if using devtool)
git reset --hard devtool-patched
# OR: Reset to specific known-good commit
git reset --hard <known_good_commit>

# 3. Force clean workspace
git clean -fdx  # WARNING: Removes all untracked files

# 4. Verify repository state
git status
git log --oneline -5

# 5. Retrieve any stashed work
git stash list
git stash pop  # If safe to restore
```

### Rollback Checklist

Before starting rollback:
- [ ] Document current HEAD commit: `git rev-parse HEAD`
- [ ] Check for stashed changes: `git stash list`
- [ ] Backup any untracked files you want to keep
- [ ] Verify you have proper git permissions

After rollback:
- [ ] Verify git status is clean or expected
- [ ] Confirm git log shows correct history
- [ ] Test recipe builds (if modified): `bitbake <package> -c compile`
- [ ] Document what went wrong for future reference

### Prevention Best Practices

1. **Create Safety Branch Before Starting:**
   ```bash
   git branch backup-before-patch-merge-$(date +%Y%m%d-%H%M%S)
   ```

2. **Use Git Reflog for Recovery:**
   ```bash
   git reflog  # Shows all HEAD movements
   git reset --hard HEAD@{n}  # Restore to specific reflog entry
   ```

3. **Dry Run When Possible:**
   - Review `git diff --staged` before committing
   - Use `git apply --check` to test patches before applying
   - Validate recipe syntax before deploying

4. **Keep Original Patch as Backup:**
   ```bash
   cp <old_patch>.patch <old_patch>.patch.backup
   ```

## Error Handling

### Merge Conflicts
If `git stash pop` causes conflicts:
```bash
# Manually resolve conflicts in affected files
# Look for conflict markers: <<<<<<<, =======, >>>>>>>
git add <resolved_files>
# Continue with commit step
```

### No Commit Found
If commit hash/message not found:
- List recent commits with `git log --oneline -30`
- Prompt user for correct commit hash or message pattern

### No Workspace Changes
If no stashed changes exist:
- Skip stash/pop steps
- Proceed with cherry-pick and commit only
- This effectively just regenerates the patch file

### Cherry-pick Conflicts
If cherry-pick fails:
```bash
git cherry-pick --abort
# Report error to user and suggest manual resolution
```

## Example Usage

**Scenario 1**: Update existing FRU discovery patch with new debugging code

**Input**:
- Repository: `/bmc/openbmc/build/k895g6/workspace/sources/intel-ipmi-oem`
- Commit: `1070763` or "refactor FRU discovery"
- Recipe: `/bmc/openbmc/meta-inventec/meta-common/recipes-phosphor/ipmi/intel-ipmi-oem_%.bbappend`
- Patch Dir: `/bmc/openbmc/meta-inventec/meta-common/recipes-phosphor/ipmi/intel-ipmi-oem/`

**Expected Output**:
- New patch: `0001-refactor-FRU-discovery-and-hash-calculation.patch`
- Git history shows revert commit + new combined commit
- Old patch removed, new patch copied to recipe directory
- Recipe .bbappend updated with new patch filename (if changed)

**Scenario 2**: Regenerate patch without new changes

**Input**:
- Repository: `/bmc/openbmc/sources/some-package`
- Commit: `abc1234`
- Recipe: Not provided

**Expected Output**:
- New patch file generated in repository root
- No recipe files updated
- Use this when you just want to extract a commit as a patch file

## Integration Notes

### With Yocto/OpenEmbedded
- Patch directory follows convention: `<recipe_dir>/<package_name>/`
- .bbappend uses `FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"`
- .bbappend references patches in `SRC_URI` with `file://` prefix
- After updating patches, rebuild with: 
  ```bash
  bitbake <package> -c cleanall && bitbake <package>
  ```

### With devtool
If using devtool workspace:
```bash
devtool modify <package>
# Apply this skill's workflow in devtool workspace
devtool update-recipe <package>  # Alternative to manual recipe update
```

### Patch File Naming Convention
- Format: `####-brief-description.patch`
- Example: `0001-add-new-feature.patch`
- Numbers indicate application order (0001, 0002, etc.)

## Validation Steps

After generating the patch, verify:

1. **Patch Statistics**
   ```bash
   diffstat <patch_file>
   # Check lines added/removed match expectations
   ```

2. **Patch Content**
   ```bash
   cat <patch_file> | head -50
   # Verify author, date, commit message, and changes
   ```

3. **Patch Applies Cleanly**
   ```bash
   git checkout <base_branch>
   git apply --check <patch_file>
   # Should report no errors
   ```

4. **Git History**
   ```bash
   git log --oneline -5
   # Verify commit structure is correct
   ```

## Best Practices

1. **Always verify git status** before starting to understand current state
2. **Review staged changes** with `git diff --staged` before committing
3. **Test new patch** by applying to clean source tree before deployment
4. **Keep commit messages consistent** with original for traceability
5. **Document significant changes** in patch description or commit body
6. **Backup old patches** before removing them from recipe directories
7. **Use descriptive stash messages** to identify what was stashed
8. **Check for dependent patches** that might also need updating

## Limitations

- Only handles single patch/commit at a time
- Requires manual conflict resolution if merge conflicts occur
- Does not automatically update dependent patches
- Assumes git repository is in clean state (no ongoing merge/rebase)
- Cannot handle patches that were manually edited outside of git

## Related Commands

- `git log --grep="<pattern>"` - Search commits by message
- `git show <commit>` - View commit details and diff
- `diffstat <patch_file>` - Show patch statistics (files changed, lines added/removed)
- `git apply --check <patch>` - Verify patch applies cleanly without applying
- `git format-patch <commit>^..<commit>` - Generate patch for specific commit range
- `git stash list` - View all stashed changes
- `git cherry-pick --continue` - Continue cherry-pick after resolving conflicts
- `git cherry-pick --abort` - Abort cherry-pick operation

## Troubleshooting

### Issue: Stash pop fails with conflicts
**Solution**: 
```bash
git stash show -p  # View stashed changes
git checkout --theirs <file>  # or --ours to choose version
git add <file>
```

### Issue: Commit message not preserved
**Solution**: Retrieve original message:
```bash
git log <commit_hash> --format=%B -n 1
```

### Issue: Patch file not generated
**Solution**: Check that commit was created:
```bash
git log -1  # Verify last commit exists
git format-patch -1 --stdout  # Try outputting to stdout first
```

### Issue: Old patch file still referenced after update
**Solution**: 
- Verify .bbappend file was updated
- Check for cached layers with `bitbake-layers show-layers`
- Clear bitbake cache if needed

## See Also

- Git Cherry-pick documentation: https://git-scm.com/docs/git-cherry-pick
- Git Format-patch documentation: https://git-scm.com/docs/git-format-patch
- Yocto Project Patching Guide: https://docs.yoctoproject.org/dev-manual/common-tasks.html#patching-code
