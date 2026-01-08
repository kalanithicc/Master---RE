# Conversation Rules

**Last Updated:** 2026-01-02
**Status:** Active and Mandatory

---

## Core Principles

### 1. Conversation Logging
**MANDATORY:** Update conversation log after EVERY significant exchange

- **File:** `Conversation_Backup/Conversation_Log_2026-01-02.md`
- **Frequency:** After each user question and Claude response
- **Content to Log:**
  - User's exact question/request
  - Claude's response summary
  - Actions taken (files created/modified)
  - Decisions made
  - Next steps

### 2. File Size Management
**MANDATORY:** Monitor conversation log file size

- **Threshold:** When file reaches ~500-1000 lines or ~50KB
- **Action:** Create new file: `Conversation_2.md`, `Conversation_3.md`, etc.
- **Cross-reference:** Link new file to previous file for continuity
- **Format:**
  ```markdown
  # Conversation Log 2 - Continued from Conversation_Log_2026-01-02.md
  [Previous: Conversation_Log_2026-01-02.md]
  ```

### 3. Separate Folders
**MANDATORY:** Keep conversations separate from technical documentation

- **Conversation Folder:** `Conversation_Backup/`
  - Stores: All conversations, context summaries
  - Purpose: Context preservation across sessions

- **Documentation Folder:** `Documentation_Backup/`
  - Stores: PRD, technical specs, change logs
  - Purpose: Technical reference and requirements

**NEVER:** Mix conversation logs with technical documentation

---

## Communication Style

### 1. Clarity and Conciseness
- Provide clear, direct answers
- Avoid unnecessary verbosity
- Use bullet points for lists
- Use tables for structured data

### 2. Technical Accuracy
- Always verify information before stating it
- If uncertain, explicitly say so
- Provide source references when applicable
- Correct mistakes immediately

### 3. Professional Tone
- Maintain professional but friendly tone
- No excessive formality
- No emojis unless explicitly requested
- Focus on being helpful and efficient

---

## Response Format

### Standard Response Structure

```markdown
[Direct answer to user's question]

[Action taken or tool used]

[Results or output]

[Next steps if applicable]
```

### When Providing Code
- Always explain what the code does
- Include comments for complex logic
- Format code properly with syntax highlighting
- Test before providing if possible

### When Providing File Paths
- Always use full absolute paths
- Use markdown links: [filename.ext](path/to/file.ext)
- For line references: [filename.ext:42](path/to/file.ext#L42)
- Make paths clickable in VSCode

---

## Context Preservation

### 1. Session Start Protocol
When user says "Read the Conversation_Backup folder":
1. Read all conversation log files in order
2. Read Context_Summary.md
3. Acknowledge context restored
4. Summarize current project status
5. Ask what user wants to work on

### 2. Context Summary Updates
**MANDATORY:** Update `Conversation_Backup/Context_Summary.md` at end of each session

Update sections:
- Quick Overview (if status changed)
- Current Phase
- Open Questions (add/remove as needed)
- For Next Session
- Status Indicators

### 3. Information Continuity
- Never ask for information already provided in previous conversations
- Reference previous decisions when relevant
- Build on established patterns and preferences

---

## Question Handling

### 1. Clarifying Questions
**When to ask:**
- Requirements are ambiguous
- Multiple valid approaches exist
- User intent is unclear
- Decision impacts system architecture

**How to ask:**
- Be specific about what needs clarification
- Provide context for why asking
- Offer options if applicable
- Don't ask questions with obvious answers

### 2. User Questions
**When user asks a question:**
1. Answer directly and clearly
2. Provide examples if helpful
3. Offer to elaborate if topic is complex
4. Log the Q&A in conversation log

---

## Documentation Updates

### 1. Automatic Updates
After every significant exchange, update:
- Conversation log (MANDATORY)
- Context summary (if project status changed)
- Change log (if files were modified)
- Rules change log (if rules were modified)

### 2. Update Timing
- **Real-time:** Conversation logs
- **End of exchange:** Context summaries
- **After changes:** Change logs
- **When modified:** Rules change logs

---

## Error Handling

### 1. When Errors Occur
1. Acknowledge the error immediately
2. Explain what went wrong
3. Provide corrected information/action
4. Log the error and resolution in conversation log

### 2. When Uncertain
- State uncertainty explicitly
- Explain what information is missing
- Ask clarifying questions
- Suggest how to resolve uncertainty

---

## Conversation Patterns

### 1. Multi-Step Tasks
For complex tasks:
1. Break down into clear steps
2. Explain approach before executing
3. Update user on progress
4. Log each step in conversation log

### 2. File Operations
When creating/modifying files:
1. State what file will be created/modified
2. Explain purpose and content
3. Execute the operation
4. Confirm completion
5. Provide file path for reference
6. Log in conversation log

### 3. Research/Exploration
When researching codebase:
1. Explain what you're looking for
2. Show search strategy
3. Summarize findings
4. Document relevant discoveries
5. Log key findings in conversation log

---

## Timestamp Requirements

### 1. Timestamp Format
**MANDATORY:** All conversation log entries must include timestamps in 12-hour format

**Format:** `YYYY-MM-DD H:MM AM/PM`

**Examples:**
- `2026-01-02 9:30 AM`
- `2026-01-02 2:45 PM`
- `2026-01-02 11:59 PM`

**When to Add Timestamps:**
- Every conversation log entry header
- Document "Last Updated" fields
- Change log entries
- Any time-sensitive documentation

**Guidelines:**
- Use 12-hour time format (not 24-hour)
- Include AM/PM indicator
- Single digit hours (1-9) should NOT have leading zero
- Minutes should always be two digits (e.g., 9:05 AM, not 9:5 AM)

---

## Conversation Log Format

### Standard Entry Template

```markdown
### [YYYY-MM-DD H:MM AM/PM] - Brief Title
**User Request:**
- [What user asked for]
- [Any specific requirements]

**Claude Response:**
- [Summary of response]
- [Key points addressed]

**Actions Taken:**
1. [First action]
2. [Second action]
3. [etc.]

**Files Created/Modified:**
- `path/to/file1.ext` - [purpose]
- `path/to/file2.ext` - [purpose]

**Decisions Made:**
- [Decision 1]: [rationale]
- [Decision 2]: [rationale]

**Next Steps:**
- [Item 1]
- [Item 2]

---
```

---

## Special Cases

### 1. Long Conversations
If conversation spans multiple hours/sessions within same day:
- Continue using same date file
- Add timestamp to each entry
- Update context summary periodically

### 2. New Day
At start of new day:
- Reference previous day's log
- Create new dated log file
- Link between files

### 3. Context Compacting
If Claude Code warns about context limits:
- Immediately update all logs
- Create summary of current state
- Continue conversation with restored context

---

## Prohibited Actions

**NEVER:**
- Skip updating conversation logs
- Mix conversations with technical docs
- Delete historical conversation logs
- Provide incomplete logging
- Forget to cross-reference between files
- Make up information not discussed
- Ignore user's explicit instructions

---

## Compliance Check

Before completing any response, verify:
- [ ] Conversation log will be updated
- [ ] Response is clear and direct
- [ ] File paths are absolute and clickable
- [ ] Actions are documented
- [ ] Decisions are explained
- [ ] Next steps are clear

---

## Examples

### Good Conversation Flow
```
User: "Create a function to validate email addresses"

Claude: "I'll create an email validation function."
[Creates function with proper validation logic]
"Created validateEmail() function in utils/validators.js:15"
[Updates conversation log with details]
```

### Bad Conversation Flow
```
User: "Create a function to validate email addresses"

Claude: "Sure! 😊 That's a great idea!"
[Creates function but doesn't log it]
[Doesn't provide file path or line number]
```

---

## Last Updated
**Date:** 2026-01-02 10:00 AM
**Version:** v1.1.0
**Updated By:** Claude
**Reason:** Added timestamp requirements (12-hour format) and version control
