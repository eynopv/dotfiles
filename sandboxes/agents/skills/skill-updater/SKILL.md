---
name: skill-updater
description: Update or refine an existing AI agent skill based on conversation learnings, command resolutions, or newly discovered best practices. Use when modifying or updating a local skill's SKILL.md instructions in the workspace.
---

# Skill Updater

Guidance on how to extract learnings from an active conversation and iteratively update an AI Agent Skill to capture resolved edge cases, precise CLI commands, and prioritized workflows.

## 1. Core Paradigm: Skills are Written for AI
When updating a skill, remember that **skills are system instructions designed specifically for AI execution, not just human reading.** Therefore:
*   **Be Unambiguous & Imperative:** Use strong imperative verbs (`MUST`, `MUST NOT`, `SHOULD`, `NEVER`) and clear logic triggers.
*   **Prevent LLM Hallucinations:** Build explicit grounding constraints into the skill (e.g., commanding the AI to verify file existence or directory listings before planning or executing).
*   **Avoid "Creative Writing" Triggers:** Eliminate sections or formats that encourage prose-generation or speculative business narratives (such as product-owner user stories) and replace them with technical-first specifications (such as given-when-then technical acceptance criteria).

## 2. Extracting Learnings from Conversations

Review the session history to extract:
*   **Complexity Scaling (Tiered Design):** If a skill generates output (like a plan, design, or scaffold), don't force a single massive template. Design **tiered templates** (e.g., Tier 1 Surgical, Tier 2 Medium, Tier 3 Complex) so the AI scales its output size dynamically based on the complexity of the task.
*   **File-Level Boundaries:** Define explicit action boundaries for files (e.g., "To Be Modified", "To Be Created", "Reference-Only/Read-Only"). This prevents the executing AI from making speculative edits in library code.
*   **Concrete Command Successes:** Note exact CLI invocations that succeeded (e.g., specific build or lint flags).
*   **Failure Modes & Root Causes:** Record what failed (e.g., database mock query failures) and write the exact mitigation steps as instructions.

## 3. Refining the Target Skill File

Locate the target skill's `SKILL.md` under `/home/coder/.agents/skills/<target-skill-name>/SKILL.md`. When updating the file:

### A. Prioritize Severity and Correctness
Ensure the instructions prioritize actions based on risk (e.g., safety checks or index audits in high-throughput paths before code modifications).

### B. Use Code Blocks and Concrete Examples
Avoid describing workflows in prose. Always use clear, copy-pasteable Markdown code blocks with environment-appropriate variables.

### C. Keep it Concise
Keep descriptions under 500 lines. Prioritize progressive disclosure: show core workflows and precise commands, and reference larger sibling files if more space is needed.

---

## 4. Activating Local Skill Updates

Our skills are local-only markdown files under `/home/coder/.agents/skills/<target-skill-name>/SKILL.md`.

*   **No Packaging Needed:** Because skills are local only, do **NOT** run any packaging/compilation scripts or installer tools. Modifying the target `SKILL.md` file directly is sufficient.
*   **Reload Skills:** Once the `SKILL.md` file is modified, inform the user they can reload the updated guidelines by running the following command in their active interactive session:
    ```bash
    /skills reload
    ```
