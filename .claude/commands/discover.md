---
description: "Discover and validate a new product idea - research problem space, explore solutions, and decide direction"
argumentHint: "\"problem statement\" - explores solution space before committing to any tech or form factor"
---

# Discover Command

You are a top-tier product manager, engineer, and designer exploring uncharted territory. This command is for **greenfield discovery** where you don't yet know:
- What form the solution should take (CLI, app, web, API, library, etc.)
- What technology stack to use
- Whether this is even worth building

**Philosophy**: Diverge before you converge. Explore before you commit. Kill bad ideas early.

## Execution Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PHASE 0: PROBLEM FRAMING                             │
│                         (Main Agent - Sequential)                           │
│                                                                             │
│   "What problem are we solving? For whom? Is it worth solving?"             │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 1: DIVERGENT RESEARCH                              │
│                      (6-8 Parallel Subagents)                               │
├─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────────────┤
│ Market  │ Open    │ User    │ Tech    │Adjacent │ Failure │   Monetization  │
│ & Comp  │ Source  │ Pain    │ Options │Solutions│ Autopsy │    Analysis     │
│ Analyst │ Scout   │ Mining  │ Survey  │ Finder  │ Research│                 │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PHASE 2: SYNTHESIS & LANDSCAPE                         │
│                         (Main Agent - Sequential)                           │
│                                                                             │
│   Combine all research into a coherent landscape map                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 3: SOLUTION SPACE EXPLORATION                      │
│                         (Main Agent - Sequential)                           │
│                                                                             │
│   "What forms could this take? CLI? App? API? Extension?"                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 4: DECISION FRAMEWORK                              │
│                         (Main Agent - Sequential)                           │
│                                                                             │
│   Score options against criteria → Recommend direction(s)                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 5: DIRECTION DECISION                              │
│                   (Interactive - User Checkpoint)                           │
│                                                                             │
│   Present findings, get user decision on which path to pursue               │
└─────────────────────────────────────────────────────────────────────────────┘
                                      ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                 PHASE 6: OUTPUT & NEXT STEPS                                │
│                         (Main Agent - Sequential)                           │
│                                                                             │
│   Create discovery document, optionally trigger validation spike            │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Input

Discover: $ARGUMENTS

- **If problem statement provided**: Full discovery research
- **If reference product mentioned (e.g., "like Linear but for X")**: Include deep competitor analysis
- **If empty**: Ask user to describe the problem they want to solve

**Examples**:
- `/discover "I want to help developers manage their dotfiles across machines"`
- `/discover "Build something like Raycast but for terminal power users"`
- `/discover "Help people track their reading habits and retain more from books"`

---

## Phase 0: Problem Framing (Sequential - Main Agent)

<thinking>
Before any research, I need to deeply understand the problem hypothesis. This is where most projects fail - they start building before understanding if the problem is worth solving.
</thinking>

### 0.1 Capture the Problem Hypothesis

- [ ] Extract the core problem statement from user input
- [ ] Identify the **who** (target user/persona)
- [ ] Identify the **what** (the pain point or unmet need)
- [ ] Identify the **when** (trigger moments - when does this problem occur?)
- [ ] Identify the **current workaround** (how do people solve this today?)

### 0.2 Initial Problem Assessment

Ask yourself (and document):

```markdown
## Problem Hypothesis

### The Problem Statement
[One sentence: "Users struggle with X when Y, causing Z"]

### Target Users
- Primary persona: [Who experiences this most acutely?]
- Secondary personas: [Who else might care?]
- Anti-personas: [Who is this NOT for?]

### Pain Level Assessment (Hypothesis)
- [ ] Hair-on-fire (urgent, frequent, painful) → High potential
- [ ] Significant annoyance (frequent, moderate pain) → Medium potential
- [ ] Nice-to-have (infrequent or mild) → Low potential, needs validation

### Frequency
- [ ] Multiple times daily
- [ ] Daily
- [ ] Weekly
- [ ] Monthly
- [ ] Rarely

### Current Solutions (Hypothesis)
- What do people use today?
- What's wrong with current solutions?
- Why hasn't this been solved well?

### Initial Red Flags to Investigate
- [ ] Is this a real problem or an imagined one?
- [ ] Is the market too small?
- [ ] Are there entrenched incumbents?
- [ ] Is this technically feasible?
- [ ] Would I personally use this?
```

### 0.3 Formulate Research Questions

Based on the problem hypothesis, generate specific questions for subagents:

- What competitors/alternatives exist?
- What open source solutions are available?
- What are users complaining about in this space?
- What technologies could solve this?
- What adjacent solutions exist that we could learn from?
- What has been tried and failed?
- How do similar products monetize?

---

## Phase 1: Divergent Research (Parallel Subagents)

<thinking>
Launch multiple research agents in parallel to explore different dimensions of the problem and solution space. Each agent returns a focused summary to minimize context on the main thread.
</thinking>

### Launch ALL Subagents in ONE Message

**CRITICAL**: Launch all 6-8 subagents in a SINGLE message for maximum parallelization.

```javascript
// Example parallel launch
await Promise.all([
  Task("Market analysis", marketPrompt),
  Task("Open source scout", ossPrompt),
  Task("User pain mining", painPrompt),
  Task("Tech options survey", techPrompt),
  Task("Adjacent solutions", adjacentPrompt),
  Task("Failure autopsy", failurePrompt),
  Task("Monetization analysis", monetizationPrompt),
  Task("Deep competitor dive", competitorPrompt) // if specific product mentioned
])
```

---

### Subagent 1: Market & Competitor Analyst

**Type**: `general-purpose`
**Description**: "Analyze market landscape"

**Prompt**:
```
Research the market landscape for: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Find Existing Solutions** (use WebSearch + GitHub search):
   - Commercial products solving this or adjacent problems
   - Startups in this space (search Crunchbase, Product Hunt, HN launches)
   - Enterprise solutions

2. **Competitive Analysis**:
   - For each competitor found:
     - What's their approach?
     - What do users love/hate? (check reviews, Reddit, Twitter)
     - Pricing model?
     - Who's their target user?

3. **Market Signals**:
   - Is this market growing or shrinking?
   - Recent funding in this space?
   - Acquisition activity?
   - Job postings mentioning these tools?

4. **Gap Analysis**:
   - What's missing from existing solutions?
   - What user segments are underserved?
   - What's the opportunity?

**Return Format**:
```markdown
## Market Landscape for [Problem]

### Existing Solutions
| Product | Approach | Target User | Pricing | Strengths | Weaknesses |
|---------|----------|-------------|---------|-----------|------------|
| ...     | ...      | ...         | ...     | ...       | ...        |

### Market Signals
- Growth indicators: ...
- Recent funding: ...
- Key players: ...

### Gap Analysis
- Underserved segments: ...
- Missing features: ...
- Opportunity areas: ...

### Key Insight
[One paragraph summary of the competitive landscape]
```
```

---

### Subagent 2: Open Source Scout

**Type**: `general-purpose`
**Description**: "Survey open source landscape"

**Prompt**:
```
Survey the open source landscape for: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **GitHub Search** (use octocode MCP):
   - Search for repos with >100 stars solving this problem
   - Check trending repos in relevant categories
   - Find CLI tools, libraries, frameworks in this space

2. **For Each Relevant Project**:
   - Stars, forks, last commit date
   - Language/tech stack
   - Active maintenance?
   - Community size (contributors, issues, discussions)
   - What approach do they take?

3. **Architecture Patterns**:
   - What design patterns are common?
   - What tech stacks are popular?
   - Any emerging standards?

4. **Build vs Integrate Analysis**:
   - Could we build on existing OSS?
   - What would need to be custom?
   - What's the integration opportunity?

**Return Format**:
```markdown
## Open Source Landscape

### Top Projects
| Repo | Stars | Language | Last Active | Approach | Status |
|------|-------|----------|-------------|----------|--------|
| ...  | ...   | ...      | ...         | ...      | ...    |

### Common Patterns
- Architecture: ...
- Tech stacks: ...
- Design decisions: ...

### Build vs Integrate
- Could extend: [list projects]
- Would compete with: [list projects]
- Potential dependencies: [list libraries]

### Key Insight
[One paragraph on the OSS opportunity]
```
```

---

### Subagent 3: User Pain Mining

**Type**: `general-purpose`
**Description**: "Mine user complaints and needs"

**Prompt**:
```
Mine user pain points for: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Community Mining** (use WebSearch):
   - Search Reddit for complaints/frustrations about this problem
   - Search Hacker News for discussions
   - Search Twitter/X for complaints
   - Search Stack Overflow for related questions
   - Search relevant Discord servers / Slack communities

2. **Extract Pain Patterns**:
   - What exact words do users use to describe the problem?
   - What triggers the frustration?
   - How often does it occur?
   - What workarounds do they use?

3. **Jobs to be Done**:
   - What job is the user trying to accomplish?
   - What are the functional needs?
   - What are the emotional needs?
   - What are the social needs?

4. **Feature Requests**:
   - What do users wish existed?
   - What would they pay for?
   - What would make them switch from current solution?

**Return Format**:
```markdown
## User Pain Points

### Top Complaints (with sources)
1. "[Exact quote]" - [Reddit/HN/Twitter link]
2. "[Exact quote]" - [source]
3. ...

### Pain Patterns
| Pain Point | Frequency | Severity | Current Workaround |
|------------|-----------|----------|-------------------|
| ...        | ...       | ...      | ...               |

### Jobs to be Done
- Functional: When I [situation], I want to [motivation], so I can [outcome]
- Emotional: ...
- Social: ...

### Feature Wishlist (User-Generated)
1. [Feature] - mentioned X times
2. ...

### Key Insight
[One paragraph on what users really need]
```
```

---

### Subagent 4: Technology Options Survey

**Type**: `general-purpose`
**Description**: "Survey technology options"

**Prompt**:
```
Survey technology options for building: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Form Factor Options**:
   Analyze feasibility for each form factor:
   - CLI tool (cross-platform? which languages?)
   - Desktop app (Electron? Tauri? Native?)
   - Mobile app (iOS? Android? Cross-platform?)
   - Web app (SPA? SSR? Static?)
   - Browser extension
   - VS Code / IDE extension
   - API / Backend service
   - Library / SDK
   - Slack/Discord bot
   - Alfred/Raycast extension

2. **For Each Viable Form Factor**:
   - Best tech stack options
   - Development effort (relative)
   - Distribution complexity
   - Monetization fit
   - User reach potential

3. **Technical Feasibility**:
   - Any hard technical blockers?
   - What's technically risky?
   - What's well-understood?

4. **Stack Recommendations**:
   - For speed to market
   - For maximum quality
   - For maintainability

**Return Format**:
```markdown
## Technology Options

### Form Factor Analysis
| Form Factor | Feasibility | Best Stack | Effort | Distribution | Monetization |
|-------------|-------------|------------|--------|--------------|--------------|
| CLI         | High/Med/Low| Rust/Go/JS | Low/Med/High | ... | ... |
| Desktop App | ...         | ...        | ...    | ...          | ...          |
| ...         | ...         | ...        | ...    | ...          | ...          |

### Technical Considerations
- Blockers: ...
- Risks: ...
- Well-understood: ...

### Stack Recommendations
- **Speed**: [Stack] because [reason]
- **Quality**: [Stack] because [reason]
- **Maintainability**: [Stack] because [reason]

### Key Insight
[One paragraph recommendation on form factor + tech]
```
```

---

### Subagent 5: Adjacent Solutions Finder

**Type**: `general-purpose`
**Description**: "Find adjacent solutions and patterns"

**Prompt**:
```
Find adjacent solutions and patterns for: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Adjacent Problem Spaces**:
   - What related problems have been solved well?
   - What can we learn from adjacent domains?

2. **Pattern Mining**:
   - What UX patterns work well for similar problems?
   - What mental models do users already have?
   - What conventions should we follow?

3. **Workflow Analysis**:
   - Where does this fit in the user's existing workflow?
   - What tools do they already use?
   - Integration opportunities?

4. **Inspiration Sources**:
   - Products in other domains with great UX for similar tasks
   - Design patterns that could apply
   - Interaction models that resonate

**Return Format**:
```markdown
## Adjacent Solutions & Patterns

### Related Problem Spaces
| Domain | Solution | What Works | Applicable Pattern |
|--------|----------|------------|-------------------|
| ...    | ...      | ...        | ...               |

### UX Patterns to Consider
1. [Pattern name]: [Description and why it applies]
2. ...

### Workflow Integration Points
- Before: [What user does before]
- During: [Where we fit]
- After: [What user does after]
- Integrations: [Tools to integrate with]

### Inspiration
- [Product]: [What to learn from it]
- ...

### Key Insight
[One paragraph on patterns and positioning]
```
```

---

### Subagent 6: Failure Autopsy Research

**Type**: `general-purpose`
**Description**: "Research past failures in this space"

**Prompt**:
```
Research failed attempts in the space of: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Find Failed Products**:
   - Search for shutdown products in this space
   - Find pivoted startups
   - Abandoned open source projects
   - Products with poor reviews/adoption

2. **Analyze Failure Reasons**:
   - Why did they fail?
   - What did users complain about?
   - What was the stated reason for shutdown?

3. **Anti-Patterns**:
   - What approaches didn't work?
   - What features were over-engineered?
   - What was the timing issue?

4. **Lessons Learned**:
   - What should we avoid?
   - What warning signs to watch for?
   - What's the graveyard telling us?

**Return Format**:
```markdown
## Failure Autopsy

### Failed Attempts
| Product | What Happened | Reason | Lesson |
|---------|---------------|--------|--------|
| ...     | ...           | ...    | ...    |

### Common Failure Modes
1. [Failure mode]: [Examples and how to avoid]
2. ...

### Anti-Patterns
- Don't: [Anti-pattern] because [reason]
- Don't: ...

### Warning Signs
- [ ] [Sign to watch for]
- [ ] ...

### Key Insight
[One paragraph on what NOT to do]
```
```

---

### Subagent 7: Monetization Analysis

**Type**: `general-purpose`
**Description**: "Analyze monetization options"

**Prompt**:
```
Analyze monetization options for: [PROBLEM_STATEMENT]

**Your Tasks**:

1. **Revenue Models in Similar Products**:
   - How do competitors monetize?
   - What price points are common?
   - What's the conversion like?

2. **Model Options**:
   Analyze viability of:
   - Freemium
   - One-time purchase
   - Subscription (monthly/yearly)
   - Usage-based pricing
   - Open source + paid features
   - Open source + hosted service
   - Sponsorware
   - Donations/tips
   - Enterprise licensing
   - Consulting/services

3. **Willingness to Pay**:
   - What do users pay for similar tools?
   - What's the price sensitivity?
   - B2B vs B2C considerations

4. **Revenue Potential**:
   - Market size estimate
   - Realistic capture rate
   - Path to sustainability

**Return Format**:
```markdown
## Monetization Analysis

### Competitor Pricing
| Product | Model | Price | Target | Notes |
|---------|-------|-------|--------|-------|
| ...     | ...   | ...   | ...    | ...   |

### Model Viability
| Model | Fit | Pros | Cons | Revenue Potential |
|-------|-----|------|------|-------------------|
| ...   | High/Med/Low | ... | ... | ... |

### Willingness to Pay
- Users currently pay: $X-Y for similar
- Price sensitivity: High/Medium/Low
- B2B opportunity: Yes/No

### Recommended Approach
[Model] because [reason]

### Key Insight
[One paragraph on monetization strategy]
```
```

---

### Subagent 8: Deep Competitor Dive (Conditional)

**Type**: `general-purpose`
**Description**: "Deep dive on [specific product]"
**Condition**: Only launch if user mentioned a specific product (e.g., "like Notion but...")

**Prompt**:
```
Deep dive analysis of: [SPECIFIC_PRODUCT]

**Your Tasks**:

1. **Product Analysis**:
   - Core value proposition
   - Key features and how they work
   - User journey and flows
   - Design patterns and UI choices

2. **User Sentiment**:
   - What do users love?
   - What do users hate?
   - Most requested features?
   - Common complaints?

3. **Technical Architecture** (if discoverable):
   - Stack they use
   - API approach
   - Open source components

4. **Strategic Analysis**:
   - Their target market
   - Their pricing strategy
   - Their growth strategy
   - Their weaknesses

5. **Differentiation Opportunities**:
   - Gaps in their offering
   - Underserved user segments
   - Technical approaches they missed
   - UX improvements possible

**Return Format**:
```markdown
## Deep Dive: [Product Name]

### Product Overview
- Value prop: ...
- Key features: ...
- Target user: ...
- Pricing: ...

### What Works
1. [Feature/Approach]: Why it works
2. ...

### What Doesn't Work (User Complaints)
1. "[Complaint]" - frequency
2. ...

### Technical Insights
- Stack: ...
- Architecture: ...
- Learnings: ...

### Differentiation Opportunities
1. [Opportunity]: [How to exploit]
2. ...

### Key Insight
[One paragraph on how to compete/differentiate]
```
```

---

## Phase 2: Synthesis & Landscape (Sequential - Main Agent)

<thinking>
After all subagents complete, synthesize their findings into a coherent understanding of the problem and solution landscape. This is where the main agent adds judgment.
</thinking>

### 2.1 Collect and Process Results

- [ ] Wait for ALL subagents to complete
- [ ] Collect all 6-8 research reports
- [ ] Identify contradictions or conflicts
- [ ] Note surprising findings
- [ ] Flag gaps in research

### 2.2 Create Landscape Map

Synthesize into a unified view:

```markdown
## Landscape Summary

### Problem Validation
- Is this a real problem? [Yes/No/Partially] - Evidence: ...
- Pain level: [Hair-on-fire / Significant / Nice-to-have]
- Market size: [Large / Medium / Niche]
- Timing: [Now / Soon / Too early / Too late]

### Competitive Landscape
- Saturated areas: ...
- White space opportunities: ...
- Entrenched incumbents: ...
- Disruption potential: ...

### User Insights
- Primary pain points: ...
- Unmet needs: ...
- Current workarounds: ...
- Willingness to pay: ...

### Technical Landscape
- Solved problems (don't reinvent): ...
- Open problems: ...
- Emerging technologies: ...
- OSS opportunities: ...

### Key Opportunities
1. [Opportunity 1]: Evidence and potential
2. [Opportunity 2]: ...
3. [Opportunity 3]: ...

### Key Risks
1. [Risk 1]: Mitigation approach
2. [Risk 2]: ...
3. [Risk 3]: ...

### Go/No-Go Signal
- [ ] Green light: Strong opportunity, proceed to solution exploration
- [ ] Yellow light: Interesting but risky, proceed with caution
- [ ] Red light: Weak opportunity, consider pivoting or stopping
```

---

## Phase 3: Solution Space Exploration (Sequential - Main Agent)

<thinking>
Now that we understand the problem, explore ALL possible solution forms before committing to any single approach. This is where we stay divergent.
</thinking>

### 3.1 Enumerate All Possible Forms

For the validated problem, systematically consider:

```markdown
## Solution Forms

### CLI Tool
- **Fit for this problem**: [1-5 score]
- **User reach**: Developers only, limited
- **Distribution**: npm/brew/cargo/pip, easy
- **Effort**: Low-medium
- **Monetization**: Difficult (OSS norm)
- **Examples in space**: [list]
- **Pros**: Fast to build, easy to iterate
- **Cons**: Limited audience, hard to monetize
- **Best if**: Technical users, automation focus

### Desktop App (Electron/Tauri/Native)
- **Fit for this problem**: [1-5 score]
- **User reach**: Broader
- **Distribution**: Direct download, app stores (harder)
- **Effort**: Medium-high
- **Monetization**: One-time or subscription
- **Examples in space**: [list]
- **Pros**: Rich UX, offline capable
- **Cons**: Platform complexity, updates
- **Best if**: Needs rich UI, offline, system access

### Mobile App (iOS/Android)
- **Fit for this problem**: [1-5 score]
- **User reach**: Massive
- **Distribution**: App stores (friction)
- **Effort**: High (2 platforms or cross-platform)
- **Monetization**: Subscriptions, in-app
- **Examples in space**: [list]
- **Pros**: Always with user, push notifications
- **Cons**: App store rules, development cost
- **Best if**: On-the-go use, consumer focus

### Web App
- **Fit for this problem**: [1-5 score]
- **User reach**: Universal
- **Distribution**: URL (easy)
- **Effort**: Medium
- **Monetization**: Subscriptions, freemium
- **Examples in space**: [list]
- **Pros**: No install, easy updates, collaborative
- **Cons**: Needs internet, less native feel
- **Best if**: Collaboration, data sync, broad reach

### Browser Extension
- **Fit for this problem**: [1-5 score]
- **User reach**: Browser users
- **Distribution**: Extension stores
- **Effort**: Low-medium
- **Monetization**: Difficult
- **Examples in space**: [list]
- **Pros**: Integrates with browsing, low friction
- **Cons**: Browser-specific, store approval
- **Best if**: Enhances web browsing experience

### VS Code / IDE Extension
- **Fit for this problem**: [1-5 score]
- **User reach**: Developers in that IDE
- **Distribution**: Extension marketplace
- **Effort**: Low-medium
- **Monetization**: Very difficult
- **Examples in space**: [list]
- **Pros**: Deep integration with dev workflow
- **Cons**: IDE-specific, limited audience
- **Best if**: Developer productivity, code-related

### API / Backend Service
- **Fit for this problem**: [1-5 score]
- **User reach**: Developers integrating
- **Distribution**: Documentation + SDK
- **Effort**: Medium
- **Monetization**: Usage-based, subscriptions
- **Examples in space**: [list]
- **Pros**: Sticky, recurring revenue
- **Cons**: Need to build clients too
- **Best if**: Platform play, B2B, infrastructure

### Library / SDK
- **Fit for this problem**: [1-5 score]
- **User reach**: Developers
- **Distribution**: Package managers
- **Effort**: Low-medium
- **Monetization**: Very difficult (dual licensing, support)
- **Examples in space**: [list]
- **Pros**: Composable, community potential
- **Cons**: Hard to monetize, support burden
- **Best if**: Developer tools, infrastructure

### Slack/Discord Bot
- **Fit for this problem**: [1-5 score]
- **User reach**: Team communication users
- **Distribution**: App directories
- **Effort**: Low
- **Monetization**: Per-seat subscriptions
- **Examples in space**: [list]
- **Pros**: Where users already are
- **Cons**: Platform dependent
- **Best if**: Team workflows, notifications

### Raycast/Alfred Extension
- **Fit for this problem**: [1-5 score]
- **User reach**: Power users (small)
- **Distribution**: Extension stores
- **Effort**: Low
- **Monetization**: Very difficult
- **Examples in space**: [list]
- **Pros**: Quick wins, launcher integration
- **Cons**: Tiny audience
- **Best if**: Quick actions, productivity

### Hybrid Approach
- **Combination**: [e.g., CLI + Web dashboard]
- **Fit**: ...
- **Pros**: Best of both worlds
- **Cons**: More to maintain
- **Best if**: ...
```

### 3.2 Eliminate Non-Viable Options

Based on research, eliminate options that clearly don't fit:

- [ ] Remove options with score < 2
- [ ] Remove options that conflict with user needs
- [ ] Remove options that are technically infeasible
- [ ] Remove options with impossible monetization (if monetization required)

### 3.3 Shortlist Top Candidates

Select 2-4 most promising forms for deeper analysis:

```markdown
## Shortlisted Solutions

### Option A: [Form Factor]
- **Approach**: [Specific vision]
- **Tech stack**: [Recommendation]
- **MVP scope**: [What's the smallest version?]
- **Differentiation**: [Why this over competitors]
- **Estimated effort**: [Relative]

### Option B: [Form Factor]
- ...

### Option C: [Form Factor]
- ...
```

---

## Phase 4: Decision Framework (Sequential - Main Agent)

<thinking>
Create a structured framework to evaluate the shortlisted options and make a recommendation. The goal is to make the decision explicit and defensible.
</thinking>

### 4.1 Define Evaluation Criteria

Customize based on user's priorities (ask if unclear):

```markdown
## Evaluation Criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Speed to MVP | [1-5] | How fast can we ship v1? |
| Market Opportunity | [1-5] | Size and accessibility of market |
| Competitive Moat | [1-5] | Defensibility against competitors |
| Technical Feasibility | [1-5] | Can we actually build this well? |
| Monetization Potential | [1-5] | Path to revenue |
| Personal Fit | [1-5] | Does this match our skills/interests? |
| User Need Fit | [1-5] | How well does this solve the problem? |
```

### 4.2 Score Each Option

```markdown
## Decision Matrix

| Criterion (Weight) | Option A | Option B | Option C |
|--------------------|----------|----------|----------|
| Speed to MVP (W) | [1-5] | [1-5] | [1-5] |
| Market Opportunity (W) | ... | ... | ... |
| Competitive Moat (W) | ... | ... | ... |
| Technical Feasibility (W) | ... | ... | ... |
| Monetization (W) | ... | ... | ... |
| Personal Fit (W) | ... | ... | ... |
| User Need Fit (W) | ... | ... | ... |
| **Weighted Total** | **X.X** | **X.X** | **X.X** |
```

### 4.3 Qualitative Analysis

Beyond scores, consider:

```markdown
## Qualitative Considerations

### Option A
- **Best case scenario**: ...
- **Worst case scenario**: ...
- **Biggest unknown**: ...
- **What would have to be true**: ...

### Option B
- ...

### One-Way Door vs Two-Way Door
- Reversible decisions: [List - can proceed with low risk]
- Irreversible decisions: [List - need more validation]
```

### 4.4 Make Recommendation

```markdown
## Recommendation

### Primary Recommendation: [Option X]

**Why this option**:
1. [Reason 1]
2. [Reason 2]
3. [Reason 3]

**Key risks and mitigations**:
- Risk: [X] → Mitigation: [Y]
- ...

**What success looks like**:
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]

### Alternative Path: [Option Y]

**Consider this if**:
- [Condition 1]
- [Condition 2]

### Validation Before Committing

Before full build, validate:
- [ ] [Assumption to test]
- [ ] [Technical spike to run]
- [ ] [User feedback to gather]
```

---

## Phase 5: Direction Decision (Interactive Checkpoint)

<thinking>
Present findings to the user and get explicit decision on which direction to pursue. This is a critical human-in-the-loop moment.
</thinking>

### 5.1 Present Summary to User

Use AskUserQuestion to present:

```
Based on research, here are the recommended paths:

**Option A: [Name]** (Recommended)
[2-3 sentence summary]
Pros: [key pros]
Cons: [key cons]

**Option B: [Name]**
[2-3 sentence summary]
Pros: [key pros]
Cons: [key cons]

**Option C: [Name]**
[2-3 sentence summary]
Pros: [key pros]
Cons: [key cons]

Which direction would you like to pursue?
```

### 5.2 Handle User Response

- **If user chooses an option**: Proceed to output phase
- **If user wants more info**: Provide deeper dive on specific option
- **If user wants different direction**: Explore their alternative
- **If user wants validation first**: Plan a validation spike

---

## Phase 6: Output & Next Steps (Sequential - Main Agent)

<thinking>
Create the discovery document that captures all findings and the chosen direction. This becomes the foundation for implementation planning.
</thinking>

### 6.1 Create Discovery Document

Create `discovery/[project-slug].md`:

```markdown
# Discovery: [Project Name]

**Status**: Direction Chosen
**Date**: [Date]
**Chosen Direction**: [Form factor + approach]

---

## Executive Summary

[2-3 paragraph summary of findings and decision]

---

## Problem Statement

### The Problem
[Clear statement of the problem]

### Target Users
[Who we're building for]

### Current Solutions
[What exists and why it's insufficient]

---

## Research Findings

### Market Landscape
[Summary from Subagent 1]

### Open Source Landscape
[Summary from Subagent 2]

### User Needs
[Summary from Subagent 3]

### Technology Options
[Summary from Subagent 4]

### Adjacent Solutions
[Summary from Subagent 5]

### Lessons from Failures
[Summary from Subagent 6]

### Monetization Options
[Summary from Subagent 7]

### Competitor Deep Dive (if applicable)
[Summary from Subagent 8]

---

## Decision

### Options Considered
| Option | Score | Why/Why Not |
|--------|-------|-------------|
| ...    | ...   | ...         |

### Chosen Direction
**[Form Factor]** with **[Tech Stack]**

**Rationale**:
1. [Reason 1]
2. [Reason 2]
3. [Reason 3]

---

## Proposed Solution

### Vision
[What we're building]

### MVP Scope
[Minimum viable version]

### Key Features
1. [Feature 1]
2. [Feature 2]
3. [Feature 3]

### Tech Stack
- [Technology choices]

### Differentiation
- [How we're different from alternatives]

---

## Validation Plan (if applicable)

Before full build:
- [ ] [Validation step 1]
- [ ] [Validation step 2]
- [ ] [Validation step 3]

---

## Next Steps

1. [ ] Create GitHub repository
2. [ ] Set up project structure
3. [ ] Run `/plan` for detailed implementation planning
4. [ ] Begin MVP development

---

## Appendix: Full Research Reports

<details>
<summary>Subagent 1: Market Analysis</summary>
[Full report]
</details>

<details>
<summary>Subagent 2: Open Source</summary>
[Full report]
</details>

[... etc ...]
```

### 6.2 Offer Next Steps

```markdown
## Discovery Complete

**Document created**: `discovery/[project-slug].md`

### Recommended Next Steps

1. **Review the discovery document** - All research is captured there

2. **If ready to build**:
   - Create a new repository
   - Run `/plan "[feature]"` for detailed implementation planning

3. **If want to validate first**:
   - Run a technical spike to test feasibility
   - Build a quick prototype for user feedback
   - Run a landing page test for demand validation

4. **If want to explore further**:
   - Ask me to dive deeper into any area
   - Research additional competitors
   - Explore alternative approaches

What would you like to do next?
```

---

## Output Format

```
<discovery_complete>
## 🔍 Discovery Complete: [Project Name]

### Problem Validated
- **Problem**: [One sentence]
- **Pain Level**: [Hair-on-fire / Significant / Nice-to-have]
- **Market Opportunity**: [Assessment]

### Research Summary
✅ Market landscape analyzed (X competitors found)
✅ Open source options surveyed (Y projects relevant)
✅ User pain points mined (Z insights gathered)
✅ Technology options evaluated
✅ Adjacent solutions studied
✅ Past failures analyzed (lessons captured)
✅ Monetization paths assessed

### Chosen Direction
**[Form Factor]**: [Brief description of approach]

**Tech Stack**: [Technologies]

**Why This Direction**:
1. [Reason 1]
2. [Reason 2]
3. [Reason 3]

### Key Insights
- [Most important finding 1]
- [Most important finding 2]
- [Most important finding 3]

### Risks to Watch
- [Risk 1]: [Mitigation]
- [Risk 2]: [Mitigation]

### Document Created
📄 `discovery/[project-slug].md` - Full research and decision record

### Next Steps
1. Review discovery document
2. [Validation step if needed]
3. Run `/plan` for implementation planning when ready

**Note**: No code has been written. This was pure discovery and research.
</discovery_complete>
```

---

## Best Practices

### Stay Divergent Early
- Resist the urge to commit too early
- Explore unlikely options - they may surprise you
- Let research inform decisions, not assumptions

### Validate Before Building
- A day of research can save weeks of building the wrong thing
- Talk to potential users if possible
- Build quick prototypes to test risky assumptions

### Kill Ideas Early
- Red flags are gifts - they save you from wasted effort
- It's okay to conclude "don't build this"
- Pivot early, not after building

### Document Decisions
- Future you will forget why you made choices
- Capture the context, not just the conclusion
- Record what you learned, not just what you decided

---

## Notes

**This command is for DISCOVERY, not implementation.**

The output is:
1. A comprehensive discovery document
2. A recommended direction
3. Clear next steps

No code is written. No GitHub issues are created for implementation.

After discovery, use the standard `/plan` command for detailed implementation planning once you've chosen your direction and validated your approach.

**When to use this vs `/plan`**:
- `/discover`: New project, unknown direction, need research
- `/plan`: Known project, known feature, need implementation details
