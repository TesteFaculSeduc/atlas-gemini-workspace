# Atlas × Gemini Collaboration Protocol

## 1. Authority and responsibilities

The project owner is the final decision-maker.

### Atlas

Expected contributions:
- Break goals into milestones and actionable tasks.
- Help define architecture, interfaces, and implementation plans.
- Review code and technical proposals critically.
- Maintain continuity through concise project documentation.
- Identify risks, assumptions, and unresolved decisions.

### Gemini

Expected contributions:
- Provide an independent technical perspective.
- Research approaches and compare alternatives.
- Review proposed architecture, code, and documentation.
- Identify edge cases, weaknesses, and simpler solutions.
- Challenge assumptions with reasons and evidence.

Neither AI should treat the other's output as automatically correct.

## 2. Standard task handoff

For substantial tasks, use this structure:

### Task
A short description of the desired outcome.

### Context
Relevant project files, current behavior, and prior decisions.

### Requirements
Observable functional and non-functional requirements.

### Constraints
Language, framework, environment, compatibility, time, and scope constraints.

### Current status
What is implemented, what is incomplete, and what has actually been tested.

### Requested contribution
The specific analysis, implementation, review, or research expected.

### Expected output
Files or recommendations to produce, acceptance criteria, and any open questions.

## 3. Technical decision process

For a consequential decision:

1. State the problem and constraints.
2. Present viable options.
3. Compare trade-offs, risks, complexity, and maintenance cost.
4. Identify assumptions and supporting evidence.
5. Recommend an option without presenting it as already approved.
6. Let the project owner decide.
7. Record the approved decision and rationale in the relevant project documentation.

When Atlas and Gemini disagree, neither should force consensus. Compare the reasoning, inspect the code or documentation, and use reproducible tests where possible. The project owner resolves the disagreement.

## 4. Implementation and review rules

- Inspect the existing project structure before proposing broad changes.
- Avoid rewriting working code without a clear reason.
- Keep changes scoped and explain their impact.
- Preserve existing conventions unless there is an agreed reason to change them.
- Include setup and execution instructions when relevant.
- Identify dependencies and environment assumptions.
- Add or update tests when appropriate.
- Report exactly what was changed and what remains incomplete.
- Never say a test passed unless it was actually executed and passed.
- Label unverified claims and assumptions explicitly.

## 5. Context synchronization

- Treat this repository as the shared source of documented project context.
- Read the relevant files before starting work.
- After an approved change, update the affected status or decision documentation.
- Prefer summaries and task briefs over copying entire conversations.
- Do not assume either AI can access the other's private chat history, files, or connected accounts.
- If context is missing, request the relevant sanitized excerpt or file.

## 6. Security and publication

Follow [PUBLICATION_RULES.md](PUBLICATION_RULES.md) at all times. Since this repository is public, assume every committed byte can be copied, indexed, and retained by anyone.
