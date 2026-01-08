# Conversation Log - Session Started: 2026-01-02

## Session Overview
- **Date:** 2026-01-02
- **Session ID:** 001
- **Project:** Deal Recommendation System with AI-Powered Benchmarking

---

## Conversation History

### [2026-01-02 9:00 AM] - Initial Request
**User Request:**
- Generate PRD file based on workflow table provided in image
- Create documentation backup system to store all conversations
- Ensure documentation is maintained for context preservation across sessions
- Keep documentation separate from other project activities

**Action Taken:**
1. Created `Documentation_Backup` folder
2. Generated comprehensive PRD: `PRD_Deal_Recommendation_System.md`
3. Created conversation log system: `Conversation_Log_2026-01-02.md`
4. Created README: `README_Documentation_System.md`

**Files Created:**
- `Documentation_Backup/PRD_Deal_Recommendation_System.md`
- `Documentation_Backup/Change_Log.md`
- `Documentation_Backup/README_Documentation_System.md`
- `Documentation_Backup/README.md`
- `Conversation_Backup/Conversation_Log_2026-01-02.md`
- `Conversation_Backup/Context_Summary.md`
- `Conversation_Backup/README.md`

**Folder Structure:**
- `Conversation_Backup/` - All conversations between user and Claude
- `Documentation_Backup/` - Technical documentation, PRD, change logs

---

## Key Decisions Made

### Decision 1: Documentation Structure
**Context:** Need to maintain conversation history across sessions
**Decision:** Create timestamped conversation logs with comprehensive tracking
**Rationale:** Enables context restoration when conversation compacting occurs

### Decision 2: PRD Format
**Context:** Document 8-step workflow for Deal Recommendation System
**Decision:** Create detailed PRD with all technical specifications
**Rationale:** Provides complete reference for development and future sessions

---

## Technical Details Captured

### System Architecture
- 8-step workflow from Salesforce data extraction to AI recommendations
- Integration with Azure Search + RAG
- Jupyter processing for influencer fields and benchmarks
- Salesforce API Data Sources for real-time queries

### Key Components
1. Manual data extraction (1 year closed deals)
2. Jupyter processing (Influencer fields, derived fields, combination fields)
3. Benchmark generation (JSON output)
4. Azure Search vector database with RAG
5. Similar deals API (Top 20 won/lost deals)
6. Benchmark API
7. 11-section recommendation generator

### Engineering Changes
- **Step 5:** Added RAG Sync support with Azure search
- **Step 8:** Requires modifications to calculate opportunity-specific benchmarks

---

## Open Items
1. Define specific fields in "Influencer Fields"
2. Determine benchmark refresh frequency
3. Specify vector similarity thresholds
4. Document error handling procedures
5. Create detailed API specifications

---

## Next Steps
- Review and approve PRD
- Define data dictionary
- Clarify open questions
- Begin implementation planning

---

---

### [2026-01-02 9:05 AM] - Folder Location Question
**User Question:**
- "Where is the PRD file and where is the conversation backup folder?"

**Claude Response:**
- Showed that files were created in: `C:\CC\Project_SFDC\RE\Master - RE\Documentation_Backup\`
- Listed all 5 files created in the Documentation_Backup folder

**User Feedback:**
- User wanted a SEPARATE folder for conversations
- Wanted conversations backed up separately from technical documentation

---

### [2026-01-02 9:10 AM] - Reorganization: Separate Folders
**User Request:**
- "For conversation I need different folder. I want to backup conversation between us not the documentation"

**Action Taken:**
1. Created new `Conversation_Backup/` folder separate from `Documentation_Backup/`
2. Moved conversation-related files to new folder:
   - `Conversation_Log_2026-01-02.md`
   - `Context_Summary.md`
3. Created `Conversation_Backup/README.md` to explain conversation backup system
4. Updated `Documentation_Backup/README.md` to clarify it's for technical docs only
5. Updated all cross-references between folders

**Final Structure:**
```
Project Root/
├── Conversation_Backup/          (Our conversations)
│   ├── Conversation_Log_2026-01-02.md
│   ├── Context_Summary.md
│   └── README.md
│
└── Documentation_Backup/          (Technical documentation)
    ├── PRD_Deal_Recommendation_System.md
    ├── Change_Log.md
    ├── README_Documentation_System.md
    └── README.md
```

**Locations:**
- Conversations: `C:\CC\Project_SFDC\RE\Master - RE\Conversation_Backup\`
- Documentation: `C:\CC\Project_SFDC\RE\Master - RE\Documentation_Backup\`

---

### [2026-01-02 9:12 AM] - Conversation Log Update Instructions
**User Request:**
- Update conversation log continuously after each discussion
- When the .md file becomes heavy/large, create new files like:
  - `Conversation_2.md`
  - `Conversation_3.md`
  - And so on...

**Claude Acknowledgment:**
- Will update this conversation log after every exchange
- Will monitor file size
- When file becomes too large (~500-1000 lines or ~50KB), will create:
  - `Conversation_Backup/Conversation_2.md` for continued conversations
  - Link between files for continuity
- Each new file will reference the previous one

**Update Frequency:**
- After every significant conversation exchange
- Include user questions and Claude responses
- Track all decisions and actions taken

---

---

### [2026-01-02 9:15 AM] - Rules Folder Creation
**User Request:**
- Create a Rules folder that contains mandatory rules for entire project
- Rules should cover: conversations, prompt engineering, styling, Claude Code behavior
- All rules must be followed throughout project completion
- Rules are binding and mandatory

**Action Taken:**
1. Created `Rules/` folder
2. Created comprehensive rule files:
   - `README.md` - Rules folder overview and importance
   - `Conversation_Rules.md` - How conversations should be conducted, logging protocols
   - `Prompt_Engineering_Rules.md` - AI/LLM prompt standards and best practices
   - `Styling_Rules.md` - Code formatting, naming conventions, documentation style
   - `Claude_Code_Rules.md` - Claude Code specific behaviors and protocols
   - `Rules_Change_Log.md` - Track all rule changes

**Files Created:**
- `Rules/README.md`
- `Rules/Conversation_Rules.md`
- `Rules/Prompt_Engineering_Rules.md`
- `Rules/Styling_Rules.md`
- `Rules/Claude_Code_Rules.md`
- `Rules/Rules_Change_Log.md`

**Key Rules Established:**

**Conversation Rules:**
- Update conversation log after EVERY exchange (MANDATORY)
- Monitor file size, create new conversation files when heavy (~500-1000 lines)
- Maintain separate folders for conversations vs documentation
- Preserve context across all sessions
- Professional, objective communication style

**Prompt Engineering Rules:**
- Clear, specific prompts with context first
- Optimize for token efficiency
- Follow structured templates for deal analysis, benchmarks, recommendations
- Version control all prompts
- Handle errors and edge cases
- Azure OpenAI specific guidelines (model selection, temperature, token limits)
- Salesforce prompt template syntax

**Styling Rules:**
- Python: snake_case variables, PascalCase classes, 4-space indentation
- JavaScript: camelCase variables, PascalCase classes, 2-space indentation
- 100 character max line length (80 preferred)
- Comprehensive documentation standards (docstrings, JSDoc, comments)
- File and directory naming conventions
- SQL/SOQL formatting standards
- Git commit message format
- Project structure organization

**Claude Code Rules:**
- Always follow ALL rules in Rules/ folder
- Read files before editing (MANDATORY)
- Use specialized tools over bash commands
- Update documentation for every significant action
- Absolute file paths with markdown links
- Parallel tool execution when possible
- Security-first code generation
- Never over-engineer solutions
- Strict git commit protocol
- Task management with TodoWrite for complex tasks
- Professional objectivity in communication
- Self-validation before completing responses

**Rule Priority:**
1. User direct instruction (highest)
2. Project-specific rules (Rules/ folder)
3. Claude Code default behavior (lowest)

**Compliance:**
- Claude Code must validate compliance before every response
- Check that all rules followed
- Update documentation appropriately
- Verify technical accuracy
- Ensure security if code generated

**Location:**
`C:\CC\Project_SFDC\RE\Master - RE\Rules\`

---

---

### [2026-01-02 9:18 AM] - Rules Application Clarification
**User Question:**
- "Whether these rules will be read always"

**Claude Response:**
- Clarified that rules are active for current session once read
- For NEW sessions, user must explicitly say: "Read the Rules folder and Conversation_Backup folder"
- This restores full context and activates all rules
- Explained why: context compacting and new session isolation
- Documented this requirement in Context_Summary.md and Conversation_Log

**Key Point:**
- Rules don't automatically carry over to new sessions
- User must request context restoration at start of each new session
- Command: "Read the Rules/ folder and Conversation_Backup/ folder to restore context"

**Best Practice Established:**
At start of new session, say:
```
"Read the Rules/ folder and Conversation_Backup/ folder to restore context"
```

---

### [2026-01-02 9:19 AM] - Conversation Log Update Protocol Reminder
**User Question:**
- "Ok. What about conversation update for each chat?"

**Claude Acknowledgment:**
- User correctly pointed out that conversation log should be updated after EVERY exchange
- Per Conversation_Rules.md: "Update conversation log after EVERY exchange (MANDATORY)"
- Claude should have updated log after previous exchange but didn't
- Updating now to include recent discussions
- Will maintain this practice going forward

**Action Taken:**
- Updating conversation log with:
  1. Rules application clarification exchange
  2. This conversation update protocol reminder

**Commitment:**
- Will update conversation log after EVERY significant exchange from now on
- This is a MANDATORY rule per Rules/Conversation_Rules.md
- Ensures complete conversation history is preserved

---

---

### [2026-01-02 9:20 AM] - System Reminders Clarification & Rule Update Protocol
**User Question:**
- "Are those part of rules too?" (referring to system reminders)
- "Now on you will always work according to the rules. let's update these rules, whenever I confirm in future"

**Claude Response:**
- Clarified that system reminders (gray boxes) are NOT part of project rules
- System reminders are automatic from Claude Code system, not project-specific
- They inform about external file modifications (by user or linters)
- Project rules are in Rules/ folder and ARE mandatory

**User Directive:**
- From now on, always work according to the rules
- Rules can be updated in future, but ONLY when user confirms

**Action Taken:**
1. Updated `Rules/README.md`:
   - Added section: "⚠️ CRITICAL: User Confirmation Required"
   - Specified rules can ONLY be updated with explicit user confirmation
   - Claude CANNOT modify rules on own initiative
   - Added process example for rule updates

2. Updated `Rules/Claude_Code_Rules.md`:
   - Added section: "Rule Modification Protocol"
   - Detailed protocol for suggesting and implementing rule changes
   - Added to prohibited actions: "Modify rules without explicit user confirmation"

3. Updated `Rules/Rules_Change_Log.md`:
   - Logged this rule modification
   - Documented rationale and impact

**Key Rule Established:**
- **MANDATORY:** All rule changes require explicit user confirmation
- Claude may suggest changes but must wait for approval
- User must say: "Yes, update the rule" or similar confirmation
- Only after confirmation can Claude modify rule files

**Files Modified:**
- [Rules/README.md](../Rules/README.md)
- [Rules/Claude_Code_Rules.md](../Rules/Claude_Code_Rules.md)
- [Rules/Rules_Change_Log.md](../Rules/Rules_Change_Log.md)

**Commitment:**
- Will always follow all rules in Rules/ folder
- Will never modify rules without user's explicit confirmation
- Will suggest improvements when appropriate, but always wait for approval

---

---

### [2026-01-02 9:30 AM] - PRD Enhancement for Steps 5-8
**User Request:**
- Provided detailed architecture diagram showing Steps 5-8 data flows
- "Use this for PRD document for step 5 to 8. make it more clear"

**Diagram Content:**
- **Step 5:** AI Mass Processing flow
  - Uses Prompt No.1 (Benchmark) + API Data source No.1 (Vector text)
  - Opportunity Records → VectorText → JSONL (PII + Vector Text) → Azure Search
- **Step 6:** API Data Source No.2.1 (Method 1)
  - To be analysed record fields → Azure Search query → Top 20 deals (10 won + 10 lost) → JSON
- **Step 7:** API Data Source No.2.2 (Method 2)
  - Pick Prompt 1's Benchmark file
- **Step 8:** Prompt No.2 (Major Prompt)
  - Inputs: Similar deals + Benchmark + To be Analysed Record fields
  - Output: HTML response → 11 section recommendations → UI

**Action Taken:**
Significantly enhanced [PRD_Deal_Recommendation_System.md](../Documentation_Backup/PRD_Deal_Recommendation_System.md) Steps 5-8:

**Step 5 - AI Mass Processing Enhancement:**
- Changed title to: "AI Mass Processing - Vector Database Population"
- Added "Process Overview" section
- Broke down into 4 clear sub-requirements:
  1. Extract Opportunity Records
  2. Create Vector Text with Embeddings
  3. Generate JSONL File
  4. RAG Sync with Azure Search
- Added detailed input/output specifications
- Added flow diagram showing exact process
- Documented PII processing requirements
- Clarified JSONL format (JSON Lines)
- Added technical notes on embeddings and semantic search

**Step 6 - Similar Deals Retrieval Enhancement:**
- Changed title to: "Similar Deals Retrieval - API Data Source No.2.1 (Method 1)"
- Added "Purpose" section
- Detailed 4-step process
- Added complete process flow diagram
- Provided JSON output example with structure
- Clarified 10 won + 10 lost deals requirement
- Documented query parameters (similarity threshold, filters, sorting)
- Added technical notes on cosine similarity

**Step 7 - Benchmark Retrieval Enhancement:**
- Changed title to: "Benchmark Data Retrieval - API Data Source No.2.2 (Method 2)"
- Added "Purpose" section explaining benchmark comparison
- Detailed 3-step retrieval process
- Added process flow diagram
- Provided JSON output example with benchmark structure
- Documented segmentation dimensions (industry, size, cycle, influencers)
- Added technical notes on metric usage

**Step 8 - Recommendation Generation Enhancement:**
- Changed title to: "AI-Powered Recommendation Generation - Prompt No.2 (Major Prompt)"
- Added "Purpose" and "Process Overview" sections
- Broke down into 4 clear requirements
- Detailed all 3 data source inputs with clear labeling:
  - Source 1: Similar Deals (Step 6)
  - Source 2: Benchmark Data (Step 7)
  - Source 3: To be Analysed Record Fields (Target Opportunity)
- Added comprehensive process flow diagram
- Expanded 11-section output with detailed description of each section's content
- Added 4 detailed "Technical Modifications Required" action items
- Provided example prompt structure template
- Clarified HTML output for UI display
- Referenced Prompt_Engineering_Rules.md for best practices
- Added notes about token optimization and cost considerations

**Files Modified:**
- [PRD_Deal_Recommendation_System.md](../Documentation_Backup/PRD_Deal_Recommendation_System.md) - Steps 5-8 sections (~400 lines enhanced)
- [Change_Log.md](../Documentation_Backup/Change_Log.md) - Logged this documentation update

**Key Improvements:**
- Clear distinction between Prompt No.1 vs Prompt No.2
- Clear distinction between API Data Source No.2.1 vs No.2.2
- Added flow diagrams for each step
- Added JSON examples for data structures
- Detailed technical implementation notes
- Made requirements unambiguous and actionable
- Aligned documentation with actual architecture design

**Impact:**
- Development team has much clearer implementation guidance
- Reduces ambiguity in requirements
- Enables better estimation and planning
- Provides concrete examples to follow
- Documents exact data flows for reference

---

### [2026-01-02 9:55 AM] - Timestamp and Version Tracking Request
**User Request:**
- "may be created and updated has to have the time also"
- "12-hour format"
- "versions also need to change for each update"

**Claude Response:**
- Proposed timestamp format: `YYYY-MM-DD H:MM AM/PM` (12-hour format)
- Proposed version format: `v{Major}.{Minor}.{Patch}` (semantic versioning)
- Will apply to all documentation, conversation logs, change logs

**User Confirmation:**
- "yes add the rules and update the PRDs and other things"

**Actions Taken:**
1. Added "Timestamp Requirements" section to [Conversation_Rules.md](../Rules/Conversation_Rules.md)
   - Specified 12-hour format with examples
   - Guidelines for when to add timestamps
   - Updated conversation log template
   - Version: v1.0.0 → v1.1.0

2. Added "Version Control" section to [Styling_Rules.md](../Rules/Styling_Rules.md)
   - Comprehensive semantic versioning standards
   - Format: v{Major}.{Minor}.{Patch}
   - Guidelines for version components and when to version
   - Version: v1.0.0 → v1.1.0

3. Updated all Rules files with versions and timestamps:
   - [Claude_Code_Rules.md](../Rules/Claude_Code_Rules.md): v1.1.0 → v1.2.0
   - [README.md](../Rules/README.md): v1.1.0 → v1.2.0
   - [Prompt_Engineering_Rules.md](../Rules/Prompt_Engineering_Rules.md): v1.0.0 (added version)

4. Updated [PRD_Deal_Recommendation_System.md](../Documentation_Backup/PRD_Deal_Recommendation_System.md):
   - Version: v1.1.0 → v1.2.0
   - Added timestamps to header and change log
   - Updated change log with version history

5. Updated [Change_Log.md](../Documentation_Backup/Change_Log.md):
   - Added timestamps to all existing entries (9:00 AM, 9:15 AM, 9:30 AM, etc.)
   - Added new entry for timestamp/version tracking implementation
   - Updated "Last Updated" with timestamp

6. Updated [Rules_Change_Log.md](../Rules/Rules_Change_Log.md):
   - Added comprehensive entry documenting timestamp and version tracking rules
   - Added timestamps to existing entries
   - Updated "Last Updated" with timestamp

7. Retroactively updated all Conversation_Log entries with approximate timestamps

**Files Modified:**
- [Rules/Conversation_Rules.md](../Rules/Conversation_Rules.md) - v1.1.0
- [Rules/Styling_Rules.md](../Rules/Styling_Rules.md) - v1.1.0
- [Rules/Claude_Code_Rules.md](../Rules/Claude_Code_Rules.md) - v1.2.0
- [Rules/README.md](../Rules/README.md) - v1.2.0
- [Rules/Prompt_Engineering_Rules.md](../Rules/Prompt_Engineering_Rules.md) - v1.0.0
- [Documentation_Backup/PRD_Deal_Recommendation_System.md](../Documentation_Backup/PRD_Deal_Recommendation_System.md) - v1.2.0
- [Documentation_Backup/Change_Log.md](../Documentation_Backup/Change_Log.md)
- [Rules/Rules_Change_Log.md](../Rules/Rules_Change_Log.md)
- [Conversation_Backup/Conversation_Log_2026-01-02.md](Conversation_Log_2026-01-02.md) (this file)

**Impact:**
- All future documentation will use consistent timestamp format (12-hour)
- All major documents will use semantic versioning
- Better version tracking and change history
- Clearer audit trail for all modifications
- Professional documentation standards established

**Standards Established:**
- **Timestamp Format:** YYYY-MM-DD H:MM AM/PM
- **Version Format:** v{Major}.{Minor}.{Patch}
- **Major:** Breaking changes, major rewrites
- **Minor:** New features, sections added
- **Patch:** Bug fixes, typo corrections

---

### [2026-01-02 10:15 AM] - Apex Class Analysis & Multi-Prompt Orchestration Architecture
**User Request:**
- Provided Apex class sample: `SamplePromptActionUsingApex`
- Explained prompt chaining pattern via `AIPromptActionInterface`
- Asked Claude to understand class and how it relates to 7-8 prompt solution

**Claude Response:**
- Analyzed `SamplePromptActionUsingApex` implementation
- Identified pattern: Prompt completion → AI_Response__c → invokeApex() → @future callout → next prompt
- Explained how class implements prompt chaining for sequential execution

**User Clarification:**
User provided critical architecture details:
1. **Data Distribution:** All prompts receive full dataset (target opp, benchmarks, similar deals, historical context)
2. **HTML Compilation:** GPTfy Canvas combines all responses into final HTML
3. **Prompt Action Framework:** Each prompt's action triggers next prompt via Apex class method
4. **Single Apex Class:** Use one class with multiple methods (better maintainability)
5. **Value Passthrough:** Previous prompt responses passed to next prompt via Apex
6. **Record Structure:** Each prompt creates separate AI_Response__c record
7. **Step 8 Structure:** Now becomes 8.1 to 8.8 sub-steps

**Action Taken:**
Completely restructured Step 8 in PRD from single monolithic prompt to multi-prompt orchestration:

1. **Updated PRD Architecture Overview:**
   - Changed from "Major Prompt" to "Multi-Prompt Orchestration"
   - Added sequential chaining pattern (8.1 → 8.2 → ... → 8.8)
   - Documented AIPromptActionInterface mechanism

2. **Added Prompt Chaining Technical Pattern:**
   - API callout mechanism via GPTfy.ai
   - AI_Response__c record creation
   - Field: `ccai__AI_Processed_Data_PII_Added__c` for LLM response
   - Apex orchestrator structure

3. **Added Apex Class Structure:**
   - Class name: `RecommendationPromptOrchestrator`
   - Entry point: `global static void invokeApex(AI_Response__c promptResponse)`
   - Methods: `invokePrompt_8_2()` through `invokePrompt_8_8()`
   - Data passthrough: `buildPromptWithContext()` helper method
   - Async execution: `@future(callout=true)` for LLM API calls

4. **Documented Common Data Inputs:**
   - Target Opportunity Data
   - Similar Deals Dataset (Step 6)
   - Benchmark Data (Step 7)
   - Historical Context (Azure Search)
   - Previous Prompt Responses (cumulative context)

5. **Created Sub-Steps 8.1 to 8.8:**
   - **Step 8.1:** Similar Deals Summary (Section 1) → triggers 8.2
   - **Step 8.2:** Target Deal Overview (Section 2) → triggers 8.3
   - **Step 8.3:** Influencer Analysis (Section 3) → triggers 8.4
   - **Step 8.4:** Benchmark Comparison + Win/Loss (Sections 4-5) → triggers 8.5
   - **Step 8.5:** Risk Assessment + Opportunity Insights (Sections 6-7) → triggers 8.6
   - **Step 8.6:** Competitive Analysis (Section 8) → triggers 8.7
   - **Step 8.7:** Recommended Actions + Next Best Steps (Sections 9-10) → triggers 8.8
   - **Step 8.8:** Success Probability (Section 11) → final, no trigger

6. **Added GPTfy Canvas Compilation Section:**
   - Query all 8 AI_Response__c records
   - Compile sections into single HTML
   - Display in Salesforce UI
   - Final HTML structure example

7. **Created Process Flow Diagram:**
   - Complete sequential flow from 8.1 to 8.8
   - Data inputs at each step
   - AI_Response__c record creation
   - GPTfy Canvas compilation

8. **Added Technical Implementation Requirements:**
   - Apex class method structure
   - Governor limits considerations
   - GPTfy.ai prompt configuration
   - AI_Response__c record management (Id, Record_Id__c, ccai__AI_Processed_Data_PII_Added__c, Prompt_Name__c, Sequence_Number__c)
   - Data passthrough pattern with code example
   - Error handling and retry logic
   - Performance optimization strategies
   - Testing requirements (unit and integration)
   - Monitoring and observability metrics

9. **Added Example Prompt Template:**
   - Complete template for Step 8.1 (Similar Deals Summary)
   - Shows data inputs, instructions, and HTML output format

**Files Modified:**
- [PRD_Deal_Recommendation_System.md](../Documentation_Backup/PRD_Deal_Recommendation_System.md) - v1.2.0 → v1.3.0
- [Change_Log.md](../Documentation_Backup/Change_Log.md)
- [Conversation_Log_2026-01-02.md](Conversation_Log_2026-01-02.md) (this file)

**Key Technical Decisions:**
- **Single Apex Class Approach:** RecommendationPromptOrchestrator with multiple methods for maintainability
- **Sequential Execution:** 7-8 prompts chained together (not parallel)
- **Full Data Package:** Every prompt receives complete dataset
- **Cumulative Context:** Each prompt receives previous responses
- **GPTfy Canvas Compilation:** Final HTML assembly happens in GPTfy, not Apex

**Impact:**
- Clear implementation roadmap for development team
- ~600 lines of detailed Step 8 documentation added
- Prompt chaining architecture fully specified
- Apex class structure defined with code examples
- Testing and monitoring requirements established
- Production-ready architecture documented

**Estimated Execution Time:**
- Each prompt: 5-15 seconds
- Total chain: 40-120 seconds (8 prompts sequential)
- User experience: Progress indicator recommended

**Example Flow:**
```
User clicks "Generate Recommendation"
    ↓
Step 8.1 executes (15 sec) → Section 1 created
    ↓
Step 8.2 executes (12 sec) → Section 2 created
    ↓
... continues through 8.8 ...
    ↓
GPTfy Canvas compiles HTML (5 sec)
    ↓
Display complete 11-section report (~90 sec total)
```

---

## Notes for Future Sessions
- All project context is captured in PRD file (in Documentation_Backup/)
- All conversations are logged here (in Conversation_Backup/)
- ALL RULES must be followed (in Rules/ folder)
- **Rules can ONLY be changed with user's explicit confirmation**
- Refer to this conversation log for decisions made
- Update logs whenever new changes or decisions occur
- Three folders: Conversation_Backup, Documentation_Backup, Rules
- When this file gets large, create Conversation_2.md
- At session start: Read Rules/ folder first, then Conversation_Backup/
- **Current file size:** ~430 lines (still room before ~500-1000 threshold)
