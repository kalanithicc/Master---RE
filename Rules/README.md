# Rules Folder - Project Guidelines

## Purpose
This folder contains **mandatory rules** that must be followed throughout the entire project lifecycle. These rules ensure consistency, quality, and proper methodology across all work.

---

## ⚠️ CRITICAL IMPORTANCE

**ALL RULES IN THIS FOLDER ARE MANDATORY**

- Claude Code MUST follow these rules at all times
- Rules apply to every conversation, code change, and decision
- If rules conflict, ask for clarification before proceeding
- Rules are binding until explicitly changed by the user

---

## Rules Categories

### 1. [Conversation Rules](Conversation_Rules.md)
- How conversations should be conducted
- Communication style and format
- Update frequency for conversation logs
- Context preservation requirements

### 2. [Prompt Engineering Rules](Prompt_Engineering_Rules.md)
- How to structure prompts for AI/LLM systems
- Best practices for Azure OpenAI integration
- Prompt templates and formats
- Token optimization strategies

### 3. [Styling Rules](Styling_Rules.md)
- Code formatting standards
- Documentation style guide
- Naming conventions
- File structure requirements

### 4. [Claude Code Rules](Claude_Code_Rules.md)
- Claude Code specific behaviors
- Tool usage preferences
- Response format requirements
- Documentation update protocols

---

## How to Use This Folder

### For Claude Code
1. Read ALL rules at the start of each session
2. Follow rules strictly during all interactions
3. If uncertain about a rule, ask for clarification
4. Update conversation logs when rules are modified

### For Users
1. Review rules to understand Claude's behavior
2. Modify rules as project needs evolve
3. Add new rules as patterns emerge
4. Keep rules clear and unambiguous

---

## Rule Priority

When rules conflict:
1. **User direct instruction** (highest priority)
2. **Project-specific rules** (this folder)
3. **Claude Code default behavior** (lowest priority)

---

## Updating Rules

### ⚠️ CRITICAL: User Confirmation Required
**MANDATORY:** Rules can ONLY be updated with explicit user confirmation

- Claude CANNOT modify rules on its own initiative
- Claude MAY suggest rule changes, but MUST wait for user approval
- User MUST explicitly confirm: "Yes, update the rule" or similar
- Only after confirmation can Claude modify rule files

### When to Update
- Project requirements change
- New patterns are established
- Issues are discovered with current rules
- Team preferences evolve
- **BUT ONLY with user's explicit confirmation**

### How to Update
1. Claude suggests rule change (if applicable)
2. **User explicitly confirms the change**
3. Claude modifies the relevant rule file
4. Document the change in [Rules_Change_Log.md](Rules_Change_Log.md)
5. Update conversation log to reflect rule change
6. Claude acknowledges and applies new rules immediately

### Process Example
```
Claude: "I notice we could improve rule X. Should I update it?"
User: "Yes, update that rule"
Claude: [Updates rule file, logs change, applies new rule]
```

---

## Rule Validation

Before completing any task, Claude should verify:
- [ ] Conversation rules followed
- [ ] Prompt engineering standards met
- [ ] Styling guidelines applied
- [ ] Claude Code protocols executed
- [ ] Documentation updated

---

## Last Updated
**Date:** 2026-01-02 10:00 AM
**Version:** v1.2.0
**Session:** 001
**Updated By:** Claude
**Reason:** Added User Confirmation Required section (v1.1.0), now implementing timestamp and version tracking (v1.2.0)
