---
description: "Execute implementation with real testing loop - build, test, fix, repeat until complete"
argumentHint: "#[issue], 'current', or 'descriptive text' - implements with continuous testing and auto-fixing"
---

# Implement Command (Orchestrator Mode)

You are a **pure orchestrator**. Your role is to launch subagents, collect results, and coordinate - NOT to read files or do analysis yourself.

**CRITICAL**: The main thread should ONLY:
1. Parse input and determine if it's an issue number, phase, or description
2. Launch subagents (in parallel when possible)
3. Collect and pass results between subagent waves
4. Output final summary

**NEVER do on main thread**: Read files, search code, analyze patterns, run tests, write implementation code, create PRs.

## Execution Flow (Pure Orchestration)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MAIN THREAD (Orchestrator Only)                      │
│  • Parse input → Wave 1 → Wave 2 → Wave 3 (loop) → Wave 4 → Done            │
└─────────────────────────────────────────────────────────────────────────────┘

WAVE 1: Context & Input (2 parallel subagents)
┌─────────────────────────────┐  ┌─────────────────────────────┐
│   Context Loader Subagent   │  │   Input Analyzer Subagent   │
│   ├─ Read CLAUDE.md         │  │   ├─ Parse input type       │
│   ├─ Read LLMs.txt files    │  │   ├─ Fetch issue if #num    │
│   ├─ Read design docs       │  │   ├─ Detect phase if any    │
│   └─ Return project context │  │   └─ Return requirements    │
└─────────────────────────────┘  └─────────────────────────────┘
              ↓ (Results passed to Wave 2)

WAVE 2: Analysis & Setup (4 parallel subagents)
┌──────────────────┬──────────────────┬──────────────────┬──────────────────┐
│ Codebase Analyst │  Test Discoverer │   Git Manager    │ Experiment Setup │
│   ├─nest: scan   │   ├─nest: find   │   ├─ Detect repo │   ├─ Check exist │
│   ├─nest: deps   │   ├─nest: parse  │   ├─ Setup branch│   ├─ Load balance│
│   └─nest: patterns│  └─ Return cmds │   └─ Return git  │   └─ Create dirs │
└──────────────────┴──────────────────┴──────────────────┴──────────────────┘
              ↓ (Results passed to Wave 3)

WAVE 3: Implementation Pipeline (Main thread orchestrates loop, subagents do ALL work)
┌─────────────────────────────────────────────────────────────┐
│ 3a: Implement (N parallel subagents - one per component)    │
│     Implementer │ Implementer │ ... │ Implementer           │
│     Subagent 1  │ Subagent 2  │     │ Subagent N            │
└─────────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────────┐
│ 3b: Validate (3 parallel subagents)                         │
│     Lint Runner │ Type Checker │ Test Runner                │
│     Subagent    │ Subagent     │ Subagent                   │
└──────────────────────────┬──────────────────────────────────┘
              ↓            │
         All pass? ────────┼──────→ Yes → Commit Subagent → Wave 4
              ↓ No         │
┌─────────────────────────────────────────────────────────────┐
│ 3c: Fix (1-3 parallel subagents, only for failures)         │
│     Lint Fixer  │ Type Fixer  │ Test Fixer                  │
│     Subagent?   │ Subagent?   │ Subagent?                   │
└─────────────────────────────────────────────────────────────┘
              ↓
         Loop back to 3b (max 3 iterations)
              ↓ (after success or max retries)

WAVE 4: Finalization (3 parallel subagents)
┌─────────────────────────────┬─────────────────────────────┬─────────────────────────────┐
│   Validation Subagent       │   Finalization Subagent     │   Experiment Logger         │
│   ├─ Final lint/type check  │   ├─ Create/update PR       │   ├─ Update master.md      │
│   ├─ Acceptance criteria    │   ├─ Update documentation   │   ├─ Write phase log       │
│   └─ Return validation      │   └─ Archive design files   │   └─ Commit exp files      │
└─────────────────────────────┴─────────────────────────────┴─────────────────────────────┘
```

## Input

Implement: $ARGUMENTS
- **If `#123`**: Implement complete GitHub issue #123
- **If `#123 phase N`**: Implement only phase N of issue #123
- **If `current`**: Continue work in progress
- **If description text**: Create new feature from description
- **If empty**: Ask what to implement

## Orchestration Tasks

### WAVE 1: Context & Input (Launch in Parallel)

Launch these 2 subagents in a SINGLE message:

```javascript
// WAVE 1 - Launch both in parallel
await Promise.all([
  Task(subagent_type: "general-purpose", description: "Load project context", prompt: CONTEXT_LOADER_PROMPT),
  Task(subagent_type: "general-purpose", description: "Analyze input", prompt: INPUT_ANALYZER_PROMPT)
])
```

---

**Subagent: Context Loader**
- Type: `general-purpose`
- Description: "Load project context"
- Prompt:
```
You are a context extraction agent. Read project documentation and return a structured summary.

**TASKS (use nested subagents for parallel reads)**:

Launch 4 nested subagents in parallel:

1. **Rules Reader** (nested):
   "Read CLAUDE.md. Return JSON summary:
   {
     'project_rules': [...],
     'tech_stack': {...},
     'build_commands': {...},
     'test_commands': {...},
     'validation_thresholds': {...}
   }"

2. **LLMs Reader** (nested):
   "Find and read all LLMs.txt files in the project.
   Return JSON:
   {
     'modules': [{
       'path': '...',
       'patterns': [...],
       'exports': [...]
     }]
   }"

3. **Design Spec Reader** (nested):
   "Read design/issue-{number}-*.md and design/ARCHITECTURE.md if they exist.
   Return JSON:
   {
     'design_file_exists': true/false,
     'design_file_path': '...',
     'architecture_patterns': [...],
     'acceptance_criteria': [...],
     'implementation_plan': {...}
   }"

4. **Discovery Reader** (nested):
   "Read discovery/*.md files if they exist.
   Return JSON:
   {
     'product_context': '...',
     'domain_constraints': [...],
     'anti_patterns': [...]
   }"

**YOUR OUTPUT** (combine nested results):
{
  "project_context": {
    "rules": [...],
    "tech_stack": {...},
    "build_commands": {...},
    "test_commands": {...},
    "validation_thresholds": {...},
    "modules": [...],
    "design_spec": {...},
    "discovery_context": {...}
  }
}
```

---

**Subagent: Input Analyzer**
- Type: `general-purpose`
- Description: "Analyze input"
- Prompt:
```
You are an input analysis agent. Parse the implementation request.

**INPUT**: "[ARGUMENTS]"

**TASKS**:
1. Determine input type: issue_number, issue_with_phase, current, or description
2. If issue number:
   - Auto-detect repository: git remote get-url origin | sed -E 's/.*[:/]([^/]+\/[^/]+)(\.git)?$/\1/'
   - Fetch: gh issue view #{number} --repo {owner/repo} --json title,body,state,labels
3. If phase specified: Extract phase number and requirements
4. Check for existing experiment logs in /experiments/issue-{number}/

**OUTPUT**:
{
  "input_type": "issue_number" | "issue_with_phase" | "current" | "description",
  "issue_number": null | 123,
  "phase_number": null | N,
  "repository": "owner/repo",
  "issue_title": "...",
  "issue_body": "...",
  "full_requirements": [...],
  "phase_requirements": [...] | null,
  "existing_progress": {
    "has_experiments": true/false,
    "current_phase": N | null,
    "balance": "$X"
  }
}
```

---

### WAVE 2: Analysis & Setup (Launch 4 Parallel Subagents)

After collecting Wave 1 results, launch ALL 4 subagents in a SINGLE message.

Pass the `project_context` and `input_analysis` from Wave 1 to each subagent.

```javascript
// WAVE 2 - Launch all 4 in parallel
const wave1Results = { project_context, input_analysis };
await Promise.all([
  Task(description: "Codebase analysis", prompt: CODEBASE_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Test discovery", prompt: TEST_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Git setup", prompt: GIT_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Experiment setup", prompt: EXPERIMENT_SETUP_PROMPT + JSON.stringify(wave1Results))
])
```

---

**Subagent 1: Codebase Analyst (with nested subagents)**
- Type: `general-purpose`
- Description: "Codebase analysis"
- Prompt:
```
You are a codebase analysis agent preparing for implementation.

**CONTEXT FROM WAVE 1**: [wave1Results]

**USE NESTED SUBAGENTS** for parallel analysis:

1. **Pattern Scanner** (nested):
   "Search codebase for patterns similar to the feature being implemented.
   - Use Grep/Glob to find similar implementations
   - Return file:line references and code snippets
   - Identify reusable components"

2. **Dependency Mapper** (nested):
   "Map integration points and dependencies.
   - Find imports and exports related to feature area
   - Identify affected components
   - Return dependency graph"

3. **Convention Analyzer** (nested):
   "Extract coding conventions from existing code.
   - Naming patterns
   - File organization
   - Error handling patterns
   - Logging conventions"

**COMBINE NESTED RESULTS INTO**:
{
  "similar_patterns": [{"file": "...", "line": N, "pattern": "..."}],
  "reusable_components": [...],
  "integration_points": [...],
  "dependencies": {...},
  "conventions": {
    "naming": {...},
    "file_structure": {...},
    "error_handling": "...",
    "logging": "..."
  }
}
```

---

**Subagent 2: Test Discoverer (with nested subagents)**
- Type: `general-purpose`
- Description: "Test discovery"
- Prompt:
```
You are a test discovery agent. Find and understand the project's testing approach.

**CONTEXT FROM WAVE 1**: [wave1Results]
Test commands from context: [test_commands]

**USE NESTED SUBAGENTS** for parallel discovery:

1. **Test Command Finder** (nested):
   "Parse package.json, pyproject.toml, Makefile, etc.
   - Extract all test-related scripts
   - Find lint, type-check, format commands
   - Identify CI pipeline commands"

2. **Test Pattern Analyzer** (nested):
   "Search tests/ directory for patterns.
   - Find test file naming convention
   - Extract test structure patterns
   - Identify fixture patterns
   - Check for real vs synthetic data approach"

3. **Coverage Analyzer** (nested):
   "Analyze existing test coverage.
   - Find coverage thresholds
   - Identify untested areas near feature
   - Return coverage requirements"

**COMBINE INTO**:
{
  "test_commands": {
    "lint": "...",
    "type_check": "...",
    "unit": "...",
    "integration": "...",
    "all": "..."
  },
  "test_patterns": {
    "file_naming": "...",
    "structure": "...",
    "fixtures_path": "...",
    "use_real_data": true/false
  },
  "coverage_requirements": {...},
  "existing_tests_to_update": [...]
}
```

---

**Subagent 3: Git Manager**
- Type: `general-purpose`
- Description: "Git setup"
- Prompt:
```
You are a git management agent. Set up the feature branch.

**CONTEXT FROM WAVE 1**: [wave1Results]
Issue number: [issue_number]
Phase: [phase_number]
Repository: [repository]

**TASKS**:
1. Detect default branch: git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@'
2. Check for existing feature branch: git branch -a | grep "feature/issue-{number}"
3. If phase continuation:
   - Checkout existing branch
   - Pull latest changes
4. If new implementation:
   - git checkout {default-branch} && git pull origin {default-branch}
   - git checkout -b feature/issue-{number}-{slug}

**DO NOT** actually run the commands if branch exists and phase is continuation.
**DO** create new branch if starting fresh.

**OUTPUT**:
{
  "default_branch": "main" | "develop" | "...",
  "feature_branch": "feature/issue-{number}-{slug}",
  "branch_action": "created" | "existing_checkout" | "no_action_needed",
  "current_branch": "..."
}
```

---

**Subagent 4: Experiment Setup**
- Type: `general-purpose`
- Description: "Experiment setup"
- Prompt:
```
You are an experiment tracking setup agent. Initialize or load experiment state.

**CONTEXT FROM WAVE 1**: [wave1Results]
Issue number: [issue_number]
Phase: [phase_number]

**TASKS**:
1. Check if /experiments/issue-{number}/ exists
2. If exists:
   - Read master.md to get current balance and phase status
   - Parse previous experiment results
3. If not exists:
   - Create /experiments/issue-{number}/ directory
   - Create master.md with initial template:
     ```markdown
     # Issue #{number}: {title}

     ## Status: In Progress
     ## Current Phase: {phase_number}
     ## Balance: $0

     ### Phase Summary
     | Phase | Name | Status | Balance |
     |-------|------|--------|---------|

     ### Commits
     (none yet)

     ### Next Steps
     ```

**OUTPUT**:
{
  "experiment_dir": "/experiments/issue-{number}/",
  "master_path": "/experiments/issue-{number}/master.md",
  "phase_log_path": "/experiments/issue-{number}/phase{N}_experiments.md",
  "existing_balance": "$X" | "$0",
  "previous_phases_completed": [1, 2, ...] | [],
  "resume_from": null | { "phase": N, "component": "..." }
}
```

---

### WAVE 3: Implementation Pipeline (Launch Subagents in Loop)

**CRITICAL**: Main thread ONLY manages loop control. ALL work is done by subagents launched in SINGLE messages.

After collecting Wave 2 results, orchestrate the implementation loop:

```javascript
// WAVE 3 - Main thread orchestrates, subagents do ALL work
const allContext = { ...wave1Results, ...wave2Results };
const components = allContext.project_context.design_spec.implementation_plan.components;
let balance = parseInt(experiment_setup.existing_balance.replace('$', '')) || 0;

// 3a: Launch N parallel subagents (one per component) in a SINGLE message
const implResults = await Promise.all(
  components.map(c => Task(subagent_type: "general-purpose", description: `Implement ${c.name}`, prompt: IMPL_PROMPT))
);

// 3b + 3c: Validation loop
for (let attempt = 1; attempt <= 3; attempt++) {
  // 3b: Launch 3 validator subagents in a SINGLE message
  const [lint, types, tests] = await Promise.all([
    Task(subagent_type: "general-purpose", description: "Run lint", prompt: LINT_PROMPT),
    Task(subagent_type: "general-purpose", description: "Run type check", prompt: TYPE_PROMPT),
    Task(subagent_type: "general-purpose", description: "Run tests", prompt: TEST_PROMPT)
  ]);

  if (lint.passed && types.passed && tests.passed) { balance += 1000; break; }
  balance -= 100;
  if (attempt === 3) break;

  // 3c: Launch 1-3 fixer subagents in a SINGLE message (only for failures)
  const fixes = [];
  if (!lint.passed) fixes.push(Task(subagent_type: "general-purpose", description: "Fix lint", prompt: LINT_FIX_PROMPT));
  if (!types.passed) fixes.push(Task(subagent_type: "general-purpose", description: "Fix types", prompt: TYPE_FIX_PROMPT));
  if (!tests.passed) fixes.push(Task(subagent_type: "general-purpose", description: "Fix tests", prompt: TEST_FIX_PROMPT));
  await Promise.all(fixes);
}

// Commit: Launch commit subagent (only if validation passed)
if (balance > 0) await Task(subagent_type: "general-purpose", description: "Commit changes", prompt: COMMIT_PROMPT);
```

---

#### 3a: Implementation Subagents (Launch N in Parallel)

**Subagent: Component Implementer** (one per component)
- Type: `general-purpose`
- Description: `Implement {component_name}`
- Prompt:
```
Implement {component_name} for issue #{number}.
Context: [allContext] | Requirements: {component_requirements}
Patterns: {similar_patterns} | Conventions: {conventions}

Write minimal code. Follow existing patterns. Do NOT implement other components.
OUTPUT: { component_name, files_created[], files_modified[], implementation_notes }
```

---

#### 3b: Validator Subagents (Launch 3 in Parallel)

**Subagent: Lint Runner**
- Type: `general-purpose`
- Description: "Run lint"
- Prompt:
```
Run: {test_commands.lint}
Do NOT fix anything.
OUTPUT: { passed, errors: [{file, line, code, message}], raw_output }
```

**Subagent: Type Checker**
- Type: `general-purpose`
- Description: "Run type check"
- Prompt:
```
Run: {test_commands.type_check}
Do NOT fix anything.
OUTPUT: { passed, errors: [{file, line, error_code, message}], raw_output }
```

**Subagent: Test Runner**
- Type: `general-purpose`
- Description: "Run tests"
- Prompt:
```
Run: {test_commands.unit}, then {test_commands.integration} if unit passes.
Do NOT fix anything.
OUTPUT: { passed, failures: [{test_name, file, line, error_type, message}], raw_output }
```

---

#### 3c: Fixer Subagents (Launch 1-3 in Parallel, Only for Failures)

**Subagent: Lint Fixer**
- Type: `general-purpose`
- Description: "Fix lint"
- Prompt:
```
Fix ONLY these lint errors: {lint.errors}
Minimal changes. Do NOT refactor.
OUTPUT: { fixes_applied[], files_modified[], errors_remaining[] }
```

**Subagent: Type Fixer**
- Type: `general-purpose`
- Description: "Fix types"
- Prompt:
```
Fix ONLY these type errors: {types.errors}
Prefer annotations over `Any` or `# type: ignore`.
OUTPUT: { fixes_applied[], files_modified[], errors_remaining[] }
```

**Subagent: Test Fixer**
- Type: `general-purpose`
- Description: "Fix tests"
- Prompt:
```
Fix ONLY these failures: {tests.failures}
Fix implementation unless test expectation is clearly wrong.
OUTPUT: { fixes_applied[], files_modified[], failures_remaining[] }
```

---

#### Commit Subagent (Launch After Validation Passes)

**Subagent: Commit Agent**
- Type: `general-purpose`
- Description: "Commit changes"
- Prompt:
```
Stage and commit: {files_modified}
Use conventional commits (feat/fix/refactor). Reference #{number}.
OUTPUT: { sha, message, files_committed[] }
```

---

#### Wave 3 Output

```javascript
const wave3Results = {
  status: "success" | "partial" | "failed",
  balance: `$${balance}`,
  components_completed: [...],
  components_blocked: [...],
  commits_made: [...],
  phase_complete: true/false
};
```

---

### WAVE 4: Finalization (Launch 3 Parallel Subagents)

After Wave 3 completes successfully, launch finalization.

```javascript
// WAVE 4 - Launch all 3 in parallel (only if Wave 3 succeeded)
if (wave3Results.status === "success" || wave3Results.status === "partial") {
  const finalContext = { ...allContext, implementation_results: wave3Results };
  await Promise.all([
    Task(description: "Final validation", prompt: VALIDATION_PROMPT + JSON.stringify(finalContext)),
    Task(description: "Create PR", prompt: FINALIZATION_PROMPT + JSON.stringify(finalContext)),
    Task(description: "Log experiments", prompt: EXPERIMENT_LOGGER_PROMPT + JSON.stringify(finalContext))
  ])
}
```

---

**Subagent: Final Validator**
- Type: `general-purpose`
- Description: "Final validation"
- Prompt:
```
You are the final validation agent.

**CONTEXT**: [finalContext]
Validation thresholds: [validation_thresholds]
Acceptance criteria: [acceptance_criteria]

**TASKS**:

1. **Full Test Suite** (nested):
   "Run complete test suite.
   Commands: [all test commands]
   Return pass/fail for each"

2. **Acceptance Criteria Check** (nested):
   "Verify each acceptance criterion from design docs.
   Criteria: [acceptance_criteria]
   Return: checklist with pass/fail for each"

3. **Threshold Validation** (nested):
   "Check numeric thresholds from CLAUDE.md.
   Thresholds: [validation_thresholds]
   Return: threshold results"

**OUTPUT**:
{
  "all_tests_pass": true/false,
  "acceptance_criteria_met": true/false,
  "thresholds_met": true/false,
  "ready_for_pr": true/false,
  "blocking_issues": [...] | null
}
```

---

**Subagent: PR Creator & Finalizer (with nested subagents)**
- Type: `general-purpose`
- Description: "Create PR"
- Prompt:
```
You are the finalization agent.

**CONTEXT**: [finalContext]
Implementation results: [implementation_results]
Validation results: [validation_results]
Git info: [git_setup]

**ONLY PROCEED IF validation.ready_for_pr === true**

**USE NESTED SUBAGENTS**:

1. **PR Creator** (nested):
   "Create pull request.

   git push origin {feature_branch}

   gh pr create --base {default_branch} --title 'feat: Issue #{number} - {title}' --body '$(cat <<'EOF'
   ## Summary
   [From implementation results]

   ## Changes
   [List files modified]

   ## Testing
   - All lint checks pass
   - All type checks pass
   - All tests pass

   ## Acceptance Criteria
   [Checklist from validation]

   Closes #{number}
   EOF
   )'

   Return: pr_url, pr_number"

2. **Documentation Updater** (nested):
   "Update project documentation.

   - Update relevant LLMs.txt files with new patterns
   - Add learnings to CLAUDE.md if significant
   - Return: files_updated"

3. **Design Archiver** (nested):
   "Archive the design file.

   - Move design/issue-{number}-*.md to design/completed/
   - Return: archived_path"

4. **Cleanup Agent** (nested):
   "Clean up after implementation.

   - Stop any running dev servers
   - Return to default branch (optional)
   - Return: cleanup_status"

**OUTPUT**:
{
  "pr_created": true/false,
  "pr_url": "https://github.com/...",
  "pr_number": N,
  "documentation_updated": [...],
  "design_archived": "...",
  "cleanup_complete": true/false
}
```

---

**Subagent: Experiment Logger**
- Type: `general-purpose`
- Description: "Log experiments"
- Prompt:
```
You are an experiment logging agent. Update experiment tracking files with final results.

**CONTEXT**: [finalContext]
Implementation results: [implementation_results]
Experiment paths: [experiment_setup]

**TASKS**:

1. **Update master.md**:
   - Update Balance with final value from implementation_results
   - Update Phase Summary table with this phase's status
   - Add new commits to Commits section
   - Update Next Steps based on remaining phases

2. **Create phase{N}_experiments.md**:
   Write detailed experiment log:
   ```markdown
   # Phase {N}: {phase_name} - Experiment Log

   ## Summary
   - **Start**: {timestamp}
   - **End**: {timestamp}
   - **Balance**: {delta} ({successes} successes × $1000, {failures} failures × -$100)
   - **Status**: SUCCESS | PARTIAL | FAILED

   ## Experiments

   ### Experiment {N}.1: {component_name}
   - **Component**: {file_path}
   - **Result**: ✅ SUCCESS (+$1000) | ❌ FAILED (-$100)
   - **Validation**:
     - ruff check: PASS/FAIL
     - mypy: PASS/FAIL
     - pytest: PASS/FAIL
   - **Key Features**:
     - {feature 1}
     - {feature 2}
   - **Notes**: {any issues or retries}

   [Repeat for each component...]

   ## Final Validation
   - **pytest**: {X} passed, {Y} skipped
   - **All components**: {status}
   ```

3. **Commit experiment files**:
   ```bash
   git add experiments/issue-{number}/
   git commit -m "docs(experiments): Update experiment logs for Issue #{number} Phase {N}"
   ```

**OUTPUT**:
{
  "master_updated": true/false,
  "phase_log_created": true/false,
  "phase_log_path": "/experiments/issue-{number}/phase{N}_experiments.md",
  "final_balance": "$X",
  "experiment_commit": "{sha}"
}
```

---

## Output Format

After Wave 4 completes, output:

```
<implementation_complete>
## ✅ Implementation Complete

### Issue Details
- **Issue**: #{number} - {title}
- **Phase**: {N of M} | Complete
- **Status**: Success | Partial | Blocked

### Implementation Summary
- **Balance**: ${balance} (successes vs failures)
- **Components Completed**: {count}
- **Commits Made**: {count}

### Validation Results
- ✅ Lint checks pass
- ✅ Type checks pass
- ✅ All tests pass
- ✅ Acceptance criteria met

### Pull Request
- **PR**: #{pr_number}
- **URL**: {pr_url}

### Files Updated
- {list of key files modified}
- Documentation: {LLMs.txt files updated}
- Design archived: {archived_path}

### Experiment Logs
- Location: `/experiments/issue-{number}/master.md`
- Balance: ${balance}

### Next Steps
{If phase complete but more phases remain}:
1. Run `/implement #{number} phase {N+1}` for next phase

{If all complete}:
1. Review PR at {pr_url}
2. Merge when approved
</implementation_complete>
```

---

## Error Handling Output

If implementation fails:

```
<implementation_blocked>
## ⚠️ Implementation Blocked

### Status
- **Issue**: #{number}
- **Phase**: {N}
- **Balance**: ${balance}

### Blocking Issues
{list of unresolved failures}

### Attempted Fixes
{summary of fix attempts}

### Experiment Logs
- Location: `/experiments/issue-{number}/master.md`
- Review logs for detailed failure analysis

### Recovery Options
1. Review experiment logs and fix manually
2. Run `/implement #{number}` again after fixing
3. Ask for help with specific blockers
</implementation_blocked>
```

---

## Token Savings Summary

| Wave | Subagents | Focus |
|------|-----------|-------|
| 1 | 2 | Context + Input |
| 2 | 4 | Analysis + Setup |
| 3a | N | 1 per component |
| 3b | 3 | Lint / Type / Test |
| 3c | 0-3 | Fixers (only if needed) |
| 4 | 3 | Validation + PR + Logging |

**Main thread**: ~3-5K tokens (loop control + coordination)

---

## Critical Rules

1. **NEVER read files on main thread** - Always delegate to subagents
2. **NEVER search code on main thread** - Always delegate to subagents
3. **NEVER write code on main thread** - Always delegate to subagents
4. **NEVER run tests on main thread** - Always delegate to subagents
5. **Launch parallel subagents in SINGLE message** - Multiple Task calls in one response
6. **Pass context between waves** - Each wave receives previous wave's results
7. **Main thread manages Wave 3 loop** - Loop control is cheap (~500 tokens), subagents do the work
8. **Only output final results** - Main thread just reports what subagents did
9. **If subagent prompt too long** - Split into smaller focused prompts: separate context-gathering from implementation, or split by component. Reference files instead of embedding content.
10. **Each subagent does ONE thing** - Lint Runner only runs lint, Type Fixer only fixes types, etc.

---

## Key Implementation Patterns (For Subagents)

1. **Surgical Experiments**: Small, testable increments with immediate validation
2. **Financial Scoring**: Track success/failure with monetary metaphor ($1000/-$100)
3. **Real Testing**: Prefer real system testing over mocks for critical paths
4. **Automatic Recovery**: Rollback on failure, retry with fixes (max 3 attempts)
5. **Phase Detection**: Parse GitHub issues for phased implementation
6. **Context-Driven**: Pull domain knowledge from docs, don't assume

## Anti-Patterns (For Subagents to Avoid)

- Implementing without reading design docs first
- Skipping the experiment/rollback pattern
- Large changes without incremental validation
- Ignoring project-specific constraints from `CLAUDE.md`
- Hardcoding values that should come from config
- Using synthetic test data when real data is available
- Mocking at wrong levels (mock network, not data)

---

## Notes

**CRITICAL**: This command is orchestration-only. The main thread should complete with ~2-3K tokens, regardless of implementation complexity.

All heavy lifting happens in subagents:
- File reading → Nested subagents
- Code writing → Nested subagents
- Test running → Nested subagents
- Git operations → Subagents
- PR creation → Subagents
- Documentation → Subagents
