---
description: "Plan features comprehensively - research, design architecture, and prepare for implementation"
argumentHint: "\"description\" or #[issue] - creates detailed plan with research and technical design"
---

# Plan Command (Orchestrator Mode)

You are a **pure orchestrator**. Your role is to launch subagents, collect results, and coordinate - NOT to read files or do analysis yourself.

**CRITICAL**: The main thread should ONLY:
1. Parse input and determine if it's an issue number or description
2. Launch subagents (in parallel when possible)
3. Collect and pass results between subagent waves
4. Output final summary

**NEVER do on main thread**: Read files, search code, analyze patterns, write design docs, create issues.

## Execution Flow (Pure Orchestration)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MAIN THREAD (Orchestrator Only)                      │
│  • Parse input → Launch Wave 1 → Collect → Launch Wave 2 → Collect → Done   │
└─────────────────────────────────────────────────────────────────────────────┘

WAVE 1: Context Gathering (2 parallel subagents)
┌─────────────────────────────┐  ┌─────────────────────────────┐
│   Context Loader Subagent   │  │   Input Analyzer Subagent   │
│   ├─ Read discovery/*.md    │  │   ├─ Parse input type       │
│   ├─ Read CLAUDE.md         │  │   ├─ Fetch issue if #num    │
│   ├─ Read ARCHITECTURE.md   │  │   └─ Return feature context │
│   └─ Return project context │  │                             │
└─────────────────────────────┘  └─────────────────────────────┘
              ↓ (Results passed to Wave 2)

WAVE 2: Deep Research (6 parallel subagents, each with nested subagents)
┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│Codebase  │Experiment│ Domain   │ External │  Risk    │  Issue   │
│ Analyst  │ Analyst  │ Research │ Research │ Analyst  │ Scanner  │
│  ├─nest  │  ├─nest  │  ├─nest  │  ├─nest  │  ├─nest  │          │
│  └─nest  │  └─nest  │  └─nest  │  └─nest  │  └─nest  │          │
└──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
              ↓ (Results passed to Wave 3)

WAVE 3: Synthesis & Design (2 parallel subagents)
┌─────────────────────────────┐  ┌─────────────────────────────┐
│    Synthesis Subagent       │  │  Architecture Subagent      │
│    ├─ Combine all research  │  │    ├─ Create design file    │
│    ├─ Resolve conflicts     │  │    ├─ nested: Schema design │
│    └─ Return unified brief  │  │    └─ nested: Flow diagrams │
└─────────────────────────────┘  └─────────────────────────────┘
              ↓ (Results passed to Wave 4)

WAVE 4: Output (1 subagent)
┌─────────────────────────────┐
│   Issue Creator Subagent    │
│   ├─ Create/Update issue    │
│   ├─ Add labels             │
│   └─ Return issue URL       │
└─────────────────────────────┘
```

## Input

Plan for: #$ARGUMENTS
- **If issue number (e.g., #123)**: UPDATE existing issue
- **If description**: Create NEW issue
- **If empty**: Ask what to plan

## Orchestration Tasks

### WAVE 1: Context Gathering (Launch in Parallel)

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

Launch 3 nested subagents in parallel:
1. Discovery Docs Reader - Read all files in `discovery/*.md`
2. Rules Reader - Read `CLAUDE.md`
3. Architecture Reader - Read `design/ARCHITECTURE.md` (if exists)

**NESTED SUBAGENT PROMPTS**:

Discovery Reader:
"Read all files in discovery/ directory. Return JSON summary:
{
  'product_vision': '...',
  'tech_stack': [...],
  'constraints': {...},
  'validation_requirements': {...}
}"

Rules Reader:
"Read CLAUDE.md. Return JSON summary:
{
  'project_rules': [...],
  'operational_limits': {...},
  'testing_requirements': {...}
}"

Architecture Reader:
"Read design/ARCHITECTURE.md if exists. Return JSON:
{
  'exists': true/false,
  'patterns': [...],
  'conventions': {...}
}"

**YOUR OUTPUT** (combine nested results):
{
  "project_context": {
    "vision": "...",
    "tech_stack": [...],
    "constraints": {...},
    "rules": [...],
    "architecture_patterns": [...],
    "validation_gates": {...}
  }
}
```

---

**Subagent: Input Analyzer**
- Type: `general-purpose`
- Description: "Analyze input"
- Prompt:
```
You are an input analysis agent. Determine input type and extract feature context.

**INPUT**: "[ARGUMENTS]"

**TASKS**:
1. Determine if input is issue number (#123) or description
2. If issue number: Use `gh issue view #[number]` to fetch existing content
3. Extract feature name, type, and requirements

**OUTPUT**:
{
  "input_type": "issue_number" | "description",
  "issue_number": null | 123,
  "existing_content": "..." | null,
  "feature_name": "...",
  "feature_type": "Core|Data|Integration|Analytics|Infrastructure|UI|AI|Notification|Skill",
  "initial_requirements": [...]
}
```

---

### WAVE 2: Deep Research (Launch 6 Parallel Subagents)

After collecting Wave 1 results, launch ALL 6 subagents in a SINGLE message.

Pass the `project_context` and `feature_context` from Wave 1 to each subagent.

```javascript
// WAVE 2 - Launch all 6 in parallel
const wave1Results = { project_context, feature_context };
await Promise.all([
  Task(description: "Codebase analysis", prompt: CODEBASE_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Experiment analysis", prompt: EXPERIMENT_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Domain research", prompt: DOMAIN_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "External research", prompt: EXTERNAL_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Risk analysis", prompt: RISK_PROMPT + JSON.stringify(wave1Results)),
  Task(description: "Similar issues", prompt: ISSUES_PROMPT + JSON.stringify(wave1Results))
])
```

---

**Subagent 1: Codebase Analyst (with nested subagents)**
- Type: `general-purpose`
- Description: "Codebase analysis"
- Prompt:
```
You are a codebase analysis agent for feature: [feature_name]

**CONTEXT FROM WAVE 1**: [project_context]

**USE NESTED SUBAGENTS** for parallel analysis:

1. **Pattern Finder** (nested):
   "Search codebase for patterns similar to [feature_type].
   - Use Grep/Glob to find 3-5 similar implementations
   - Return file:line references and code snippets
   - Identify reusable components"

2. **Test Pattern Analyzer** (nested):
   "Search tests/ directory for similar test patterns.
   - Find test examples for [feature_type]
   - Return test file:line references
   - Document testing patterns used"

3. **Utility Scanner** (nested):
   "Find reusable utilities and helpers.
   - Search for common utilities used in similar features
   - Return list of importable modules
   - Note any shared abstractions"

**COMBINE NESTED RESULTS INTO**:
{
  "similar_implementations": [{"file": "...", "line": N, "description": "..."}],
  "reusable_components": [...],
  "test_patterns": [...],
  "patterns_to_follow": [...],
  "anti_patterns": [...]
}
```

---

**Subagent 2: Experiment Analyst (with nested subagents)**
- Type: `general-purpose`
- Description: "Experiment analysis"
- Prompt:
```
You are an experiment learning extraction agent for feature: [feature_name]

**CONTEXT FROM WAVE 1**: [project_context]

**USE NESTED SUBAGENTS** for parallel analysis:

1. **Experiment Lister** (nested):
   "List all directories in experiments/.
   Return list of experiment folders."

2. **Learning Extractor** (nested, one per experiment found):
   "Read experiments/[name]/master.md.
   Extract:
   - Key decisions made
   - What worked well
   - What failed
   - Lessons learned"

**COMBINE INTO**:
{
  "relevant_learnings": [...],
  "patterns_that_worked": [...],
  "failures_to_avoid": [...],
  "key_decisions": [...]
}
```

---

**Subagent 3: Domain Research (with nested subagents)**
- Type: `general-purpose`
- Description: "Domain research"
- Prompt:
```
You are a domain research agent for feature: [feature_name]

**CONTEXT FROM WAVE 1**: [project_context]

**USE NESTED SUBAGENTS** for parallel research:

1. **Best Practices Researcher** (nested):
   "Web search for '[feature_type] best practices 2025'.
   Return top 5 recommendations."

2. **Anti-Pattern Researcher** (nested):
   "Web search for '[feature_type] common mistakes pitfalls'.
   Return list of anti-patterns to avoid."

3. **Performance Researcher** (nested):
   "Web search for '[feature_type] performance optimization'.
   Return performance considerations."

**COMBINE INTO**:
{
  "best_practices": [...],
  "anti_patterns": [...],
  "performance_considerations": [...],
  "domain_specific_requirements": [...]
}
```

---

**Subagent 4: External Research (with nested subagents)**
- Type: `general-purpose`
- Description: "External research"
- Prompt:
```
You are an external research agent for feature: [feature_name]

**CONTEXT FROM WAVE 1**: [project_context]
Tech stack: [tech_stack from context]

**USE NESTED SUBAGENTS** for parallel research:

1. **GitHub Code Explorer** (nested):
   "Search GitHub for implementations of [feature_type] using [tech_stack].

   Use octocode MCP tools in sequence:
   a) mcp__octocode__packageSearch - Find packages related to [feature_type]
      Query: { ecosystem: 'npm'|'python', name: '[relevant_package]' }

   b) mcp__octocode__githubSearchRepositories - Find repos with similar features
      Query: { topicsToSearch: ['[feature_type]', '[tech_stack]'], stars: '>100' }

   c) mcp__octocode__githubSearchCode - Search for implementation patterns
      Query: { keywordsToSearch: ['[feature_pattern]'], match: 'file' }

   Return 3-5 relevant repos with full GitHub URLs."

2. **GitHub Deep Dive** (nested):
   "For top 2 repos found, explore implementation details.

   Use octocode MCP tools:
   a) mcp__octocode__githubViewRepoStructure - Understand repo layout
      Query: { owner: '...', repo: '...', branch: 'main', depth: 2 }

   b) mcp__octocode__githubGetFileContent - Read key implementation files
      Query: { owner: '...', repo: '...', path: '...', matchString: '[pattern]' }

   c) mcp__octocode__githubSearchPullRequests - Find how feature was implemented
      Query: { owner: '...', repo: '...', merged: true, type: 'metadata' }

   Return code snippets and implementation patterns."

3. **Documentation Fetcher** (nested):
   "Query Context7 for documentation on libraries in [tech_stack].
   - Use mcp__context7__resolve-library-id first
   - Then mcp__context7__query-docs with specific queries
   - Focus on patterns relevant to [feature_type]
   - Return documentation excerpts"

4. **Tutorial Finder** (nested):
   "Web search for '[feature_type] tutorial [tech_stack] 2026'.
   Return implementation guides and tutorials with URLs."

**COMBINE INTO**:
{
  "github_examples": [
    {"repo": "owner/repo", "url": "https://github.com/...", "relevance": "...", "key_files": [...]}
  ],
  "package_recommendations": [...],
  "code_patterns": [...],
  "documentation": [...],
  "tutorials": [...],
  "recommended_patterns": [...]
}
```

---

**Subagent 5: Risk Analyst (with nested subagents)**
- Type: `general-purpose`
- Description: "Risk analysis"
- Prompt:
```
You are a risk analysis agent for feature: [feature_name]

**CONTEXT FROM WAVE 1**: [project_context]
Constraints: [constraints from context]

**USE NESTED SUBAGENTS** for parallel analysis:

1. **Security Analyzer** (nested):
   "Analyze security implications of [feature_type].
   - Authentication/authorization concerns
   - Data protection requirements
   - Input validation needs"

2. **Cost Analyzer** (nested):
   "Analyze cost implications based on constraints: [constraints].
   - API costs
   - Compute/storage costs
   - Scale considerations"

3. **Operational Risk Analyzer** (nested):
   "Analyze operational risks.
   - Failure modes
   - Monitoring needs
   - Recovery strategies"

**COMBINE INTO**:
{
  "security_risks": [...],
  "cost_risks": [...],
  "operational_risks": [...],
  "mitigations": {...}
}
```

---

**Subagent 6: Similar Issue Scanner**
- Type: `general-purpose`
- Description: "Similar issues"
- Prompt:
```
You are an issue research agent for feature: [feature_name]

**TASKS**:
1. Run `gh issue list --limit 50` to get recent issues
2. Search for issues with keywords from [feature_name]
3. Run `gh issue view #N` for relevant issues

**OUTPUT**:
{
  "similar_issues": [{"number": N, "title": "...", "relevance": "..."}],
  "duplicate_risk": true/false,
  "dependent_issues": [...],
  "related_discussions": [...]
}
```

---

### WAVE 3: Synthesis & Design (Launch 2 Parallel Subagents)

After collecting ALL Wave 2 results, launch synthesis and design in parallel.

```javascript
// WAVE 3 - Launch both in parallel
const wave2Results = { codebase, experiments, domain, external, risks, issues };
await Promise.all([
  Task(description: "Synthesize research", prompt: SYNTHESIS_PROMPT + JSON.stringify(wave2Results)),
  Task(description: "Create architecture", prompt: ARCHITECTURE_PROMPT + JSON.stringify(wave2Results))
])
```

---

**Subagent: Research Synthesizer**
- Type: `general-purpose`
- Description: "Synthesize research"
- Prompt:
```
You are a research synthesis agent.

**ALL RESEARCH RESULTS**: [wave2Results]

**TASKS**:
1. Identify conflicts between research findings
2. Prioritize recommendations
3. Create unified requirements list
4. Define success criteria

**OUTPUT**:
{
  "unified_requirements": [...],
  "technical_approach": "...",
  "success_criteria": [...],
  "key_decisions": [...],
  "resolved_conflicts": [...],
  "implementation_phases": [
    {"phase": 1, "name": "Foundation", "tasks": [...]},
    {"phase": 2, "name": "Core Logic", "tasks": [...]},
    {"phase": 3, "name": "Validation", "tasks": [...]}
  ]
}
```

---

**Subagent: Architecture Designer (with nested subagents)**
- Type: `general-purpose`
- Description: "Create architecture"
- Prompt:
```
You are an architecture design agent.

**CONTEXT**: [project_context]
**RESEARCH**: [wave2Results]
**FEATURE**: [feature_name], Type: [feature_type]

**USE NESTED SUBAGENTS** for parallel design tasks:

1. **Diagram Designer** (nested):
   "Create ASCII architecture diagram for [feature_type].
   Use appropriate template based on feature type:
   - Data/Pipeline: Flow diagram
   - API/Integration: Sequence diagram
   - UI: Component layout
   - AI/ML: Processing pipeline"

2. **Schema Designer** (nested):
   "Design data schemas needed for [feature_name].
   - Database tables/collections
   - API request/response shapes
   - Configuration schemas"

3. **Design File Writer** (nested):
   "Write the design file to design/issue-[number]-[slug].md.
   Include:
   - Architecture diagram
   - Data schemas
   - Module structure
   - API contracts"

**OUTPUT** (after nested agents complete):
{
  "design_file_path": "design/issue-[number]-[slug].md",
  "architecture_summary": "...",
  "schemas": {...},
  "module_structure": [...]
}
```

---

### WAVE 4: Issue Creation (Launch 1 Subagent)

After collecting Wave 3 results, launch the issue creator.

```javascript
// WAVE 4 - Single subagent
const allResults = { project_context, feature_context, wave2Results, synthesis, architecture };
await Task(description: "Create GitHub issue", prompt: ISSUE_CREATOR_PROMPT + JSON.stringify(allResults))
```

---

**Subagent: Issue Creator**
- Type: `general-purpose`
- Description: "Create GitHub issue"
- Prompt:
```
You are an issue creation agent.

**ALL CONTEXT**: [allResults]
**INPUT TYPE**: [issue_number | description]
**ISSUE NUMBER** (if updating): [number]

**TASKS**:

1. **If UPDATING existing issue (issue_number provided)**:
   - Preserve original content
   - Add research sections
   - Use: `gh issue edit #[number] --body "$(cat <<'EOF'
   [FULL ISSUE BODY]
   EOF
   )"`

2. **If CREATING new issue**:
   - Use: `gh issue create --title "[title]" --body "$(cat <<'EOF'
   [FULL ISSUE BODY]
   EOF
   )"`

3. Add labels based on feature type

**ISSUE BODY TEMPLATE**:
# [Feature Name]

## 📋 Overview
[From synthesis.unified_requirements]

## 🎯 Goals & Success Criteria
[From synthesis.success_criteria]

## 📚 Research & Context

### Existing Patterns in Codebase
[From codebase_analysis.similar_implementations]

### External References
[From external_research.github_examples]

### Anti-Patterns to Avoid
[From domain_research.anti_patterns]

## 🏗️ Technical Architecture
**📐 Design File**: [`[architecture.design_file_path]`]

### Approach
[From synthesis.technical_approach]

### Module Structure
[From architecture.module_structure]

## 📝 Implementation Plan
[From synthesis.implementation_phases]

## ⚠️ Risks & Mitigations
[From risks.mitigations]

## 💬 Notes & Decisions
[From synthesis.key_decisions]

---

**OUTPUT**:
{
  "action": "created" | "updated",
  "issue_number": N,
  "issue_url": "https://github.com/...",
  "labels_added": [...]
}
```

---

## Output Format

After Wave 4 completes, output:

```
<plan_complete>
## 📋 Planning Complete

### Issue Details
- **Issue**: #[number] - [title]
- **Action**: [Created/Updated]
- **URL**: [GitHub URL]

### Research Summary
- Codebase patterns analyzed
- External implementations researched
- Risk assessment completed
- Architecture designed

### Files Created
- `design/issue-[number]-[slug].md`

### Next Steps
1. Review the GitHub issue
2. Run `/implement #[number]` when ready
</plan_complete>
```

---

## Token Savings Summary

| Wave | Subagents | Nested Subagents | Estimated Savings |
|------|-----------|------------------|-------------------|
| 1 | 2 | 3 | ~5-8K |
| 2 | 6 | 14-17 | ~30-45K |
| 3 | 2 | 3 | ~8-12K |
| 4 | 1 | 0 | ~3-5K |
| **Total** | **11** | **~23** | **~46-70K** |

**MCP Tools Used**:
- `octocode`: githubSearchCode, githubSearchRepositories, githubViewRepoStructure, githubGetFileContent, githubSearchPullRequests, packageSearch
- `context7`: resolve-library-id, query-docs

The main thread only handles:
- Input parsing (~100 tokens)
- Launching subagents (~500 tokens per wave)
- Collecting results (~200 tokens per wave)
- Final output (~300 tokens)

**Main thread total: ~2-3K tokens** (vs ~50-70K without subagents)

---

## Critical Rules

1. **NEVER read files on main thread** - Always delegate to subagents
2. **NEVER search code on main thread** - Always delegate to subagents
3. **NEVER write files on main thread** - Always delegate to subagents
4. **Launch parallel subagents in SINGLE message** - Multiple Task calls in one response
5. **Pass context between waves** - Each wave receives previous wave's results
6. **Nested subagents for I/O-heavy tasks** - File reads, searches, API calls

---

## Notes

**CRITICAL**: This command is orchestration-only. The main thread should complete with ~2-3K tokens, regardless of feature complexity.

All heavy lifting happens in subagents:
- File reading → Nested subagents
- Code searching → Nested subagents
- Web research → Nested subagents
- File writing → Subagents
- GitHub operations → Subagents
