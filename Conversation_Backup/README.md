# Conversation Backup Folder

## Purpose
This folder stores all conversations between you and Claude Code. This ensures context is preserved across sessions and when conversation compacting occurs.

---

## What's Stored Here

### Conversation Logs
- **File Format:** `Conversation_Log_YYYY-MM-DD.md`
- **Contains:**
  - All questions you asked
  - All responses Claude provided
  - Decisions made during conversations
  - Action items and next steps

### Context Summary
- **File:** `Context_Summary.md`
- **Contains:**
  - Quick overview of where we left off
  - Current status of the project
  - Important context for next session
  - Open questions and blockers

---

## How to Use

### Starting a New Session
1. Tell Claude: "Read the Conversation_Backup folder"
2. Claude will review all previous conversations
3. Continue from where you left off without repeating information

### After Conversation Compacting
- All conversation history is preserved here
- Claude can restore full context from these files
- No information is lost

---

## Folder Structure

```
Conversation_Backup/
│
├── README.md                           # This file
├── Conversation_Log_2026-01-02.md      # Today's conversation
├── Conversation_Log_2026-01-03.md      # Tomorrow's conversation
├── Context_Summary.md                   # Current context summary
└── [Future conversation logs...]
```

---

## Rules

### DO:
- Keep all conversations logged here
- Update after every significant discussion
- Create new log file each day if conversations continue
- Update Context_Summary at end of each session

### DON'T:
- Don't mix with project documentation
- Don't delete conversation history
- Don't store code or technical docs here (use Documentation_Backup instead)
- Don't store temporary files

---

## Separate from Documentation

**This folder:** Conversation history between you and Claude
**Documentation_Backup folder:** Project PRD, technical specs, change logs

They are separate to keep conversations distinct from technical documentation.

---

## Last Updated
**Date:** 2026-01-02
**Session:** 001
