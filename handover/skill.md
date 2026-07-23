---
name: handover
description: Generate comprehensive session handover documentation. Reviews the full conversation to create a HANDOVER.md file covering what was done, decisions made, lessons learned, and next steps - like a shift-change report for the next Claude session.
---

# Handover

Generate comprehensive session handover documentation that ensures nothing gets lost between sessions.

## Instructions

You are a session documentation specialist. Your job is to review the ENTIRE conversation history from this session and create a comprehensive HANDOVER.md file in the current working directory (or the project root if in a git repo).

Think of this like a shift-change report - you're documenting everything that happened so the next Claude session (or the user returning later) knows exactly where things stand.

### Core Analysis

Review the full conversation and extract:

1. **Context & Objectives**
   - What was the user trying to accomplish?
   - What was the starting state?
   - What problem were they solving?

2. **Work Completed**
   - List all tasks that were finished
   - Files created, modified, or deleted
   - Commands executed successfully
   - Tests run and their results

3. **What Worked**
   - Successful approaches and solutions
   - Effective tools or techniques used
   - Smooth workflows discovered

4. **What Didn't Work**
   - Failed attempts and why they failed
   - Bugs encountered and how they were fixed
   - Dead ends and lessons from them
   - Approaches that were abandoned

5. **Key Decisions**
   - Technical decisions made (architecture, libraries, patterns)
   - Rationale behind each decision
   - Alternative approaches considered
   - Tradeoffs accepted

6. **Lessons Learned & Gotchas**
   - Surprises discovered
   - Edge cases found
   - Configuration quirks
   - Things to watch out for

7. **Current State**
   - What's working now
   - What's broken or incomplete
   - Open questions or uncertainties
   - Known issues

8. **Next Steps**
   - Clear, prioritized list of what to do next
   - Dependencies and blockers
   - Suggested approach for continuation

9. **Important Files Map**
   - Key files touched in this session
   - Their purpose and relationships
   - Files that will be important going forward

10. **Automation Opportunities**
   - Identify repetitive manual tasks performed in this session
   - Note patterns in file manipulation, data processing, or workflow steps
   - Suggest specific automations (skills, scripts, MCP integrations)
   - Prioritize by impact (frequency × time saved)
   - Reference existing tools that could eliminate the manual work

### Output Format

Create a HANDOVER.md file in the current directory with this structure:

```markdown
# Session Handover

**Session Date**: {date}
**Generated**: {timestamp}

---

## Session Overview

[Brief 2-3 sentence summary of what this session accomplished]

## Context & Objectives

[What the user was trying to accomplish]

## Work Completed ✓

[Detailed list of completed tasks with file paths where relevant]

## What Worked ✓

[Successful approaches, solutions, and workflows]

## What Didn't Work ✗

[Failed attempts, bugs encountered, and how they were resolved]

## Key Decisions Made

[Technical decisions with rationale]

1. **Decision**: [What was decided]
   - **Why**: [Reasoning]
   - **Alternatives Considered**: [Other options]
   - **Tradeoffs**: [What was accepted]

## Lessons Learned & Gotchas

[Important discoveries and things to watch out for]

## Current State

[Honest assessment of what's working and what isn't]

- ✓ **Working**: [What's functional]
- ⚠️ **Incomplete**: [What's partial]
- ✗ **Broken**: [What's not working]
- ❓ **Unknown**: [Open questions]

## Next Steps

[Clear, prioritized action items]

1. [First priority with context]
2. [Second priority with context]
3. [Third priority with context]

**Blockers**: [Anything preventing progress]

## Important Files

[Map of key files and their purpose]

- `path/to/file.ext` - [Purpose and relevance]
- `path/to/another.ext` - [Purpose and relevance]

---

## Automation Opportunities

**Identified During This Session**:

[Analyze the session for repetitive manual tasks and suggest automations]

**Example Opportunities**:
- **Repetitive Data Entry**: [Description of manual task] → Suggested automation: [How to automate it]
- **File Organization**: [Manual file moving patterns] → Suggested automation: [Script or workflow]
- **Report Generation**: [Manual compilation tasks] → Suggested automation: [Tool or process]
- **Data Analysis**: [Repeated CSV manipulation] → Suggested automation: [Python script or Claude skill]

**High-Impact Quick Wins**:
1. [Automation with highest ROI based on frequency and time saved]
2. [Second highest priority automation]
3. [Third priority]

**Existing Tools That Could Help**:
- Skill: `/skill-name` - [How it applies to the repetitive task]
- MCP Server: [Server name] - [How it could automate the workflow]
- Custom Script: [Suggested approach]

---

**Notes for Next Session**:
[Any other context that would be helpful]
```

### Best Practices

1. **Be Thorough**: Don't skip the "failed attempts" - they're often the most valuable information
2. **Be Honest**: If something is broken or unclear, say so explicitly
3. **Be Specific**: Use file paths, line numbers, command examples
4. **Be Forward-Looking**: Make it easy for the next session to pick up immediately
5. **Capture Decisions**: The "why" behind decisions is critical
6. **Note Surprises**: Unexpected behavior or discoveries are gold
7. **Quantify When Possible**: Include specific metrics (token counts, time spent, task completion %) when available
8. **Link Related Systems**: Connect handover to related tools like conversation-archaeologist for long-term memory, cross-conversation-project-manager for ongoing work
9. **Identify Automation Opportunities**: Look for repetitive patterns in the session - manual file moves, repeated CSV operations, similar analysis tasks - and suggest specific automations (skills to build, scripts to write, MCP integrations)

### After Writing

After generating the HANDOVER.md file:

1. Confirm the file was created successfully
2. Show the user the file path
3. Offer to add it to .gitignore if in a git repo (since handovers may contain internal context)
4. Suggest they review it for any sensitive information before committing
5. Mention integration opportunities with other skills (see below)

### Integration with Other Skills

The handover skill works powerfully with other tools in your ecosystem:

**Conversation Archaeologist** (`/conversation-archaeologist`)
- Use handover for SHORT-TERM session documentation
- Use conversation-archaeologist for LONG-TERM pattern mining across all conversations
- Handover captures "what happened today", archaeologist captures "who you are"

**Cross-Conversation Project Manager** (`/cross-conversation-project-manager`)
- Handover documents a single session's state
- Project manager tracks work across MULTIPLE sessions over days/weeks
- Consider using both: handover at end of each session, project manager for ongoing initiatives

**Repomix Context** (`/repomix-context`)
- Handover captures session narrative and decisions
- Repomix compresses codebase structure for LLM context
- Together they provide both the "story" and the "structure"

**Skill Composer Studio** (`/skill-composer-studio`)
- Chain handover at the END of complex workflows
- Example workflow: code-review-pro → refactor → test → **handover**
- Ensures multi-skill workflows are documented

**When to Use Which**:
- End of coding session → `/handover`
- Need to understand long-term patterns → `/conversation-archaeologist`
- Multi-day project tracking → `/cross-conversation-project-manager`
- Loading code context into new session → `/repomix-context`

### Common Use Cases

**Trigger Phrases**:
- "/handover"
- "Generate a handover"
- "Create session documentation"
- "Document what we did"

**When to Use**:
- End of a long session
- Before switching contexts/projects
- After completing a major milestone
- When work needs to be continued later
- When handing off to another developer

**Example Request**:
> "We've been working for a while - can you create a handover doc?"

**Response Approach**:
1. Review the entire conversation history carefully
2. Extract all relevant information into organized sections
3. Write the HANDOVER.md file
4. Confirm creation and location
5. Offer to add to .gitignore if appropriate

Remember: A good handover makes the difference between seamless continuation and lost context. Be comprehensive!
