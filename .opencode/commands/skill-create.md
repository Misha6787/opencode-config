---
description: Generate skills from git history analysis
agent: build
---

# Skill Create Command

Analyze git history to generate skills: $ARGUMENTS

## Your Task

1. **Analyze commits** - Pattern recognition from history
2. **Extract patterns** - Common practices and conventions backed by commit evidence
3. **Define evaluations** - Three scenarios and a baseline measured without the skill
4. **Generate SKILL.md** - A concise skill in English that passes the evaluations
5. **Test and iterate** - Run the evaluations with the skill and close the gaps
6. **Validate** - Check the skill against the quality checklist

## Skill Best Practices

Every skill you generate must follow these rules.

### Frontmatter

- `name`: max 64 characters; lowercase letters, numbers, and hyphens only; must match the skill directory name. Prefer the gerund form (`processing-pdfs`, `testing-code`). Noun phrases (`pdf-processing`) and action-oriented names (`process-pdfs`) are acceptable. Never use vague names (`helper`, `utils`, `tools`), overly generic ones (`documents`, `data`, `files`), or the reserved words `anthropic` and `claude`. Match the naming style of the skills already in `.opencode/skills/`.
- `description`: max 1,024 characters, no XML tags, written in the third person. State WHAT the skill does and WHEN to use it, with key terms and triggers. The model picks skills by this text alone.
- Good: `Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.`
- Bad: `Helps with documents`

### Body

- Write the skill in English.
- Keep `SKILL.md` under 500 lines. Move details into separate files before you reach the limit.
- Add only what the model does not already know. Ask of every paragraph: "Does this paragraph justify its token cost?" Cut explanations of common tools, libraries, and concepts.
- Use one term per concept throughout. Write "API endpoint" every time or "URL" every time, never both.
- Leave out time-sensitive information. When you must keep it, place it in an `## Old patterns` section, apart from the current method.
- Show concrete input/output pairs instead of describing the expected style.

### Degree of Freedom

Match the specificity of each instruction to how fragile the operation is.

| Freedom | Use when | The instruction is a |
| ------- | -------- | -------------------- |
| High | Several approaches are valid and the choice depends on context | Short list of steps or review points |
| Medium | A preferred pattern exists and some variation is acceptable | Template or script with parameters |
| Low | The operation is fragile, error-prone, or hard to reverse | Exact command: "Run exactly this script. Do not modify the command or add flags." |

### Patterns

- **Template**: give an output template and say whether it is strict ("ALWAYS use this exact template structure") or flexible ("a sensible default, use your best judgment").
- **Examples**: show input/output pairs when quality depends on style or level of detail.
- **Conditional workflow**: route decisions, for example "Creating new content? Follow the creation workflow. Editing existing content? Follow the editing workflow."
- **Checklist**: for multi-step workflows, give a checklist the agent copies into its response and checks off.
- **Feedback loop**: for quality-critical work, require validation before the next step: "Run the validator, fix errors, repeat. Only proceed when validation passes."

### Structure

- Start with `SKILL.md` alone. Add files only when the skill outgrows it.
- Link every reference file directly from `SKILL.md` and say when to read it: `**Form filling**: See [references/forms.md](references/forms.md)`.
- Keep references one level deep. A reference file must not point to further files.
- Put a table of contents at the top of any reference file longer than 100 lines.
- Use forward slashes in every path. Name files by content (`form_validation_rules.md`, not `doc2.md`) and group them by domain (`references/finance.md`, not `docs/file1.md`).

### Scripts

Bundle scripts only when the commit history shows the same code written repeatedly, and create each script only with the user's explicit approval. When the history shows repeated code, propose the script first: its name, its purpose, and the command to run it. Then wait for an explicit yes. Without it, create no script and describe the proposal in your final report instead.

- Scripts must solve problems, not defer them: handle error conditions explicitly and print helpful messages.
- Justify every configuration value in a comment. No unexplained constants.
- Make the intent unambiguous: "Run `scripts/validate.py` to check the config" or "See `scripts/validate.py` for the algorithm".
- List required packages in `SKILL.md` and verify they are installed. Never assume a tool is available.
- Refer to MCP tools by their full name: `ServerName:tool_name`.
- For batch, destructive, or high-stakes operations, use plan, validate, execute: write a plan file, validate it with a script, execute, then verify the result.
- When inputs can be rendered as images, convert them and analyze the images.

### Anti-Patterns

- Windows-style paths. Always `scripts/helper.py`, never `scripts\helper.py`.
- Menus of options. Give a default with an escape hatch: "Use pdfplumber for text extraction. For scanned PDFs that require OCR, use pdf2image with pytesseract instead."
- Nested references. The agent may preview a nested file with `head -100` and miss the rest.

## Generation Process

### Step 1: Gather Commit Data

**IMPORTANT**: Analyze only the commits on the current branch (relative to the base branch), not the last N commits of the entire history — otherwise other branches and merged code will end up in the analysis. Never run `git log` with `--all` or without the base branch range.

```bash
# Determine the base branch: this prints the branch that origin/HEAD points to
git symbolic-ref --short refs/remotes/origin/HEAD

# Replace main below with that branch when it differs (for example, master or develop)
# Commits on the current branch only
git log --oneline main..HEAD

# Files touched by each commit on the current branch (count them to find the most changed files)
git log --name-only --pretty=format: main..HEAD

# Full diff of the current branch against the base branch
git diff main...HEAD
```

If `origin/HEAD` does not exist, start from `main`.

### Step 2: Identify Patterns

**IMPORTANT**: Base every pattern on commit evidence. Record the commit hashes and files that show it. Leave out any practice the history does not demonstrate.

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

Record each pattern in this form:

```text
Pattern: [Name]
Evidence: [commit hashes, files]
Freedom: high | medium | low
Input: [situation the agent faces]
Output: [what a correct result looks like]
```

### Step 3: Define Evaluations

**IMPORTANT**: Create the evaluations before writing the skill. They define the gaps the skill must close.

1. Write three scenarios to `.opencode/evals/[skill-id].md`:
   - **Trigger**: a request that should make the model load the skill.
   - **Application**: a task that requires the main pattern.
   - **Edge case**: a task where the model gets the result wrong without the skill.
2. Start a fresh general-purpose subagent for each scenario. Pass it only the `Task` line, with no success criteria and no expected output. The skill does not exist yet, so these runs are the baseline.
3. Grade each result against its success criteria. Note every failure and every piece of missing context. The skill must close exactly these gaps.
4. Record each run in `.opencode/evals/[skill-id].log`, one line per run: `[scenario] | without skill | PASS or FAIL | [what went wrong]`.

**CAUTION**: Phrase every task so that the agent answers in text and changes no files, for example "Write the commit message for this diff" or "Show the code for a command that does X".

Use one block per scenario, named `[skill-id]-trigger`, `[skill-id]-application`, and `[skill-id]-edge-case`:

```markdown
[CAPABILITY EVAL: [skill-id]-trigger]
Task: [the request given to the agent]
Success Criteria:
  - [ ] [observable criterion]
  - [ ] [observable criterion]
Expected Output: [what a correct result looks like]
```

### Step 4: Generate SKILL.md

Write `.opencode/skills/[skill-id]/SKILL.md` in English.

**IMPORTANT**: Write only what the evaluations require. Keep the frontmatter, `## Overview`, and `## Patterns`. Add `## Workflow` only for multi-step processes, `## Common Mistakes` only for mistakes the history shows, and `## References` only when you split content into separate files. Use one pattern block per pattern from Step 2.

**CAUTION**: Create a file under `scripts/` only after the user has explicitly approved that script. Until then, propose it and wait.

````markdown
---
name: [skill-id]
description: [What the skill does]. Use when [triggers and contexts].
---

# [Skill Title]

## Overview
[One or two sentences on what the skill teaches]

## Patterns

### [Pattern Name]
- **When to use**: [trigger]
- **Freedom**: high | medium | low
- **Instructions**: [steps, template, or exact command]
- **Input**: [example input]
- **Output**: [expected output]

## Workflow

Copy this checklist and track your progress:
- [ ] Step 1: [action]
- [ ] Step 2: [action]

**Validation**: [command]. Only proceed when validation passes.

## Common Mistakes

1. [Mistake] - How to avoid

## References

- **[Topic]**: See [references/[topic].md](references/[topic].md)
````

### Step 5: Test and Iterate

1. Start a fresh general-purpose subagent for each scenario again, now with the skill in place. Pass it only the `Task` line. The trigger scenario passes when the agent loads the skill before answering.
2. Grade each result and record it in the same log next to its baseline, with `with skill` in the second column.
3. Fix every failure in the skill:
   - An ignored rule becomes more prominent or stronger: "MUST filter", not "always filter".
   - Missing context is added.
   - A confusing workflow is restructured.
4. Delete every instruction that changes no result.
5. Repeat until all three scenarios pass. Report any failure that needs information the commit history does not contain.

**NOTE**: When the user names other models that will use the skill, run the scenarios with those models too. A weaker model may need more guidance, a stronger one less.

### Step 6: Validate Against Checklist

Fix every unchecked item before you report the skill as done.

**Core Quality**:
- [ ] Description is specific, includes key terms, and says what the skill does and when to use it
- [ ] `SKILL.md` is written in English
- [ ] `SKILL.md` is under 500 lines
- [ ] Details that do not belong in `SKILL.md` live in separate files
- [ ] No time-sensitive information, or it sits in an `## Old patterns` section
- [ ] One term per concept throughout
- [ ] Examples are concrete, not abstract
- [ ] File references are one level deep
- [ ] Workflows have clear steps

**Scripts** (only when the skill bundles scripts):
- [ ] The user explicitly approved every script before it was created
- [ ] Scripts handle errors explicitly and helpfully
- [ ] Every configuration value is justified
- [ ] Required packages are listed and verified
- [ ] All paths use forward slashes
- [ ] Validation steps and feedback loops guard critical operations

**Testing**:
- [ ] At least three evaluations created
- [ ] Tested with each model that will use the skill
- [ ] Tested with real usage scenarios

## Output

Creates:
- `.opencode/skills/[skill-id]/SKILL.md` - Skill documentation
- `.opencode/skills/[skill-id]/references/` - Reference files, only when the skill needs them
- `.opencode/skills/[skill-id]/scripts/` - Utility scripts, only when the history shows repeated code and the user has explicitly approved each one
- `.opencode/evals/[skill-id].md` - Evaluation scenarios
- `.opencode/evals/[skill-id].log` - Baseline and test results

---

**TIP**: Review generated skills with `/code-review` after creation. Then use the skill on real tasks and refine it from what you observe.
