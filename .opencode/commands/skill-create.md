---
description: Generate skills from git history analysis
agent: build
---

# Skill Create Command

Analyze git history to generate skills: $ARGUMENTS

## Your Task

1. **Analyze commits** - Pattern recognition from history
2. **Extract patterns** - Common practices and conventions
3. **Generate SKILL.md** - Structured skill documentation

## Analysis Process

### Step 1: Gather Commit Data

**IMPORTANT**: Analyze only the commits on the current branch (relative to the base branch), not the last N commits of the entire history — otherwise other branches and merged code will end up in the analysis.

```bash
# Determine the base branch (origin/HEAD or main/master)
BASE_BRANCH=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
BASE_BRANCH=${BASE_BRANCH:-main}

# Commits on the current branch only
git log --oneline "$BASE_BRANCH"..HEAD

# Commits by file type (current branch only)
git log --name-only --pretty=format: "$BASE_BRANCH"..HEAD | sort | uniq -c | sort -rn

# Most changed files (current branch only)
git log --pretty=format: --name-only "$BASE_BRANCH"..HEAD | sort | uniq -c | sort -rn | head -20
```

If the base branch is named differently (for example, `master` or `develop`), replace `main` with it.

### Step 2: Identify Patterns

**Commit Message Patterns**:
- Common prefixes (feat, fix, refactor)
- Naming conventions
- Co-author patterns

**Code Patterns**:
- File structure conventions
- Import organization
- Error handling approaches

**Review Patterns**:
- Common review feedback
- Recurring fix types
- Quality gates

### Step 3: Generate SKILL.md

```markdown
# [Skill Name]

## Overview
[What this skill teaches]

## Patterns

### Pattern 1: [Name]
- When to use
- Implementation
- Example

### Pattern 2: [Name]
- When to use
- Implementation
- Example

## Best Practices

1. [Practice 1]
2. [Practice 2]
3. [Practice 3]

## Common Mistakes

1. [Mistake 1] - How to avoid
2. [Mistake 2] - How to avoid

## Examples

### Good Example
```[language]
// Code example
```

### Anti-pattern
```[language]
// What not to do
```
```

## Output

Creates:
- `.opencode/skills/[name]/SKILL.md` - Skill documentation

---

**TIP**: Review generated skills with `/code-review` after creation.
