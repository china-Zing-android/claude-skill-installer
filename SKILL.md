---
name: installing-skill-from-zip
description: Use when user asks to install a skill from a zip file in ~/Downloads/
---

# Installing Skill from Zip

## Overview

Automate installing Claude Code skills from zip files in ~/Downloads/ with validation and conflict handling.

## When to Use

- User says "安装 skill" or "install skill" with a filename
- User provides a .zip filename (with or without extension)
- Skill zip files are always in ~/Downloads/

## Installation Workflow

```dot
digraph install_flow {
    "User requests install" [shape=doublecircle];
    "Validate inputs" [shape=box];
    "Zip exists?" [shape=diamond];
    "Extract to /tmp" [shape=box];
    "Has SKILL.md?" [shape=diamond];
    "Valid YAML?" [shape=diamond];
    "Skill exists?" [shape=diamond];
    "Ask user" [shape=box];
    "Overwrite?" [shape=diamond];
    "Install to ~/.claude/skills" [shape=box];
    "Delete zip" [shape=box];
    "Report success" [shape=box];
    "Error: not found" [shape=box];
    "Error: invalid structure" [shape=box];
    "Error: invalid YAML" [shape=box];
    "Cancel install" [shape=box];

    "User requests install" -> "Validate inputs";
    "Validate inputs" -> "Zip exists?";
    "Zip exists?" -> "Extract to /tmp" [label="yes"];
    "Zip exists?" -> "Error: not found" [label="no"];
    "Extract to /tmp" -> "Has SKILL.md?";
    "Has SKILL.md?" -> "Valid YAML?" [label="yes"];
    "Has SKILL.md?" -> "Error: invalid structure" [label="no"];
    "Valid YAML?" -> "Skill exists?" [label="yes"];
    "Valid YAML?" -> "Error: invalid YAML" [label="no"];
    "Skill exists?" -> "Ask user" [label="yes"];
    "Skill exists?" -> "Install to ~/.claude/skills" [label="no"];
    "Ask user" -> "Overwrite?";
    "Overwrite?" -> "Install to ~/.claude/skills" [label="yes"];
    "Overwrite?" -> "Cancel install" [label="no"];
    "Install to ~/.claude/skills" -> "Delete zip";
    "Delete zip" -> "Report success";
}
```

## Required Steps

**NEVER skip these steps. Every installation MUST:**

1. **Normalize filename** - Add .zip if missing
2. **Check zip exists** - Fail fast if ~/Downloads/{filename} not found
3. **Extract to /tmp** - NEVER extract directly to ~/.claude/skills
4. **Validate structure** - Verify {skill-name}/SKILL.md exists in zip
5. **Validate YAML** - Check frontmatter has `name` and `description` fields
6. **Check conflicts** - If ~/.claude/skills/{skill-name} exists, ask user using AskUserQuestion
7. **Install** - Move from /tmp to ~/.claude/skills
8. **Delete zip** - Remove ~/Downloads/{filename} on success
9. **Report** - Tell user skill name, location, and that zip was deleted

## Implementation

### Step 1: Validate Input

```bash
# Normalize filename
filename="skill-name.zip"  # Add .zip if missing
zip_path="$HOME/Downloads/$filename"

# Check exists
if [ ! -f "$zip_path" ]; then
  echo "Error: $zip_path not found"
  exit 1
fi
```

### Step 2: Extract and Validate

```bash
# Extract to temp
temp_dir=$(mktemp -d)
unzip -q "$zip_path" -d "$temp_dir"

# Find skill directory (should be exactly one top-level dir)
skill_dir=$(ls -1 "$temp_dir")
skill_name="$skill_dir"
skill_md="$temp_dir/$skill_dir/SKILL.md"

# Validate structure
if [ ! -f "$skill_md" ]; then
  echo "Error: Invalid structure - missing SKILL.md"
  rm -rf "$temp_dir"
  exit 1
fi
```

### Step 3: Validate YAML Frontmatter

```bash
# Check YAML frontmatter has name and description
if ! grep -q "^name:" "$skill_md" || ! grep -q "^description:" "$skill_md"; then
  echo "Error: Invalid YAML - missing name or description"
  rm -rf "$temp_dir"
  exit 1
fi
```

### Step 4: Check Conflict

**CRITICAL: Use AskUserQuestion tool, NOT text output**

When skill exists, you MUST use the AskUserQuestion tool:

```typescript
// Check if skill exists
const targetDir = `~/.claude/skills/${skillName}`;
if (skillExists(targetDir)) {
  // MUST use AskUserQuestion tool
  AskUserQuestion({
    questions: [{
      question: `Skill "${skillName}" already exists. Overwrite it with the version from ${filename}?`,
      header: "Conflict",
      options: [
        { label: "Yes, overwrite", description: "Replace existing skill with new version" },
        { label: "No, cancel", description: "Keep existing skill, don't install" }
      ],
      multiSelect: false
    }]
  });

  // If user said no: cleanup and exit
  // If user said yes: continue to install
}
```

### Step 5: Install and Cleanup

```bash
# Move to skills directory
mv "$temp_dir/$skill_dir" "$target_dir"
rm -rf "$temp_dir"

# Delete zip
rm "$zip_path"

# Report
echo "✓ Installed: $skill_name"
echo "✓ Location: $target_dir"
echo "✓ Deleted: $zip_path"
```

## Quick Reference

| Input | Action |
|-------|--------|
| "安装 skill，文件名是 test.zip" | Install test.zip |
| "安装 skill test" | Auto-add .zip → test.zip |
| Zip not found | Error immediately, don't proceed |
| No SKILL.md | Error, cleanup temp files |
| Invalid YAML | Error, cleanup temp files |
| Skill exists | Ask user via AskUserQuestion |
| Success | Delete zip, report location |

## Common Mistakes

### ❌ Extract directly to ~/.claude/skills

**Why bad:** Can't validate before installing, leaves broken skills

**Fix:** Always extract to /tmp first, validate, then move

### ❌ Skip YAML validation

**Why bad:** Invalid skills break skill loading

**Fix:** Check `name:` and `description:` fields exist

### ❌ Forget to delete zip

**Why bad:** User expects cleanup, Downloads fills up

**Fix:** Always `rm $zip_path` on success

### ❌ Overwrite without asking

**Why bad:** User loses existing skill modifications

**Fix:** Use AskUserQuestion tool when skill exists

### ❌ Ask in text output instead of using tool

**Why bad:** User can't properly respond, breaks automation

**Fix:** MUST use AskUserQuestion tool, NOT "Do you want to...?" in output

## Red Flags - STOP

These mean you're doing it wrong:

- Asking user for paths → Paths are fixed: ~/Downloads/ and ~/.claude/skills/
- Skipping validation → MUST validate structure and YAML
- Leaving temp files → MUST cleanup /tmp on error
- Keeping zip → MUST delete on success
- Not checking conflicts → MUST ask user if skill exists

**All of these mean: Follow the workflow exactly.**
