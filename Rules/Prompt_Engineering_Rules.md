# Prompt Engineering Rules

**Last Updated:** 2026-01-02
**Status:** Active and Mandatory

---

## Purpose
Guidelines for creating, structuring, and optimizing prompts for AI/LLM systems, particularly Azure OpenAI and Salesforce prompt templates.

---

## Core Principles

### 1. Clarity and Specificity
**MANDATORY:** All prompts must be clear, specific, and unambiguous

- **DO:** "Analyze the deal data and identify the top 3 risk factors based on historical win/loss patterns"
- **DON'T:** "Look at the deal and tell me what's wrong"

### 2. Context First
**MANDATORY:** Always provide necessary context before asking for action

**Structure:**
```
[Context/Background]
[Specific Data/Information]
[Desired Action]
[Output Format]
```

### 3. Token Efficiency
**MANDATORY:** Optimize prompts to minimize token usage while maintaining clarity

- Remove redundant words
- Use abbreviations for repeated terms (define them first)
- Structure data efficiently
- Avoid unnecessary preambles

---

## Prompt Structure Standards

### 1. System Prompts
Used to define AI behavior and role

**Template:**
```markdown
You are a [role] specialized in [domain].
Your responsibilities:
- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

Guidelines:
- [Guideline 1]
- [Guideline 2]

Output format: [specify format]
```

**Example:**
```markdown
You are a Sales Deal Analyst specialized in Salesforce opportunity analysis.
Your responsibilities:
- Analyze deal data against historical benchmarks
- Identify risk factors and opportunities
- Provide actionable recommendations

Guidelines:
- Use only provided data
- Base recommendations on evidence
- Be specific and concise

Output format: Structured sections with bullet points
```

### 2. User Prompts
Used for specific queries and instructions

**Template:**
```markdown
Context: [Provide relevant background]

Data: [Include necessary data]

Task: [Specific action requested]

Output Requirements:
- [Format requirement 1]
- [Format requirement 2]
- [Length/detail requirement]
```

### 3. Few-Shot Prompts
When examples improve output quality

**Template:**
```markdown
Task: [Description]

Example 1:
Input: [Example input]
Output: [Expected output]

Example 2:
Input: [Example input]
Output: [Expected output]

Now process:
Input: [Actual input]
Output: [AI generates]
```

---

## Deal Recommendation System Prompts

### 1. Similar Deals Analysis Prompt

**Purpose:** Query vector database for similar deals

**Template:**
```markdown
Find similar closed deals matching the following opportunity profile:

Target Opportunity:
- Industry: [industry]
- Deal Size: [amount]
- Stage: [stage]
- Key Influencers: [influencer fields]
- [Other relevant fields]

Search Parameters:
- Return top 20 similar deals
- Include: 10 won deals, 10 lost deals
- Similarity threshold: [threshold]

Output Format:
For each deal, provide:
1. Deal ID and name
2. Similarity score
3. Outcome (won/lost)
4. Key matching factors
5. Deal characteristics
```

### 2. Benchmark Analysis Prompt

**Purpose:** Compare target deal against benchmarks

**Template:**
```markdown
Compare the following opportunity against established benchmarks:

Target Opportunity Data:
[Opportunity fields and values]

Benchmark Data:
[Benchmark metrics from JSON]

Analysis Required:
1. How does target compare to average?
2. Which metrics are above/below benchmark?
3. What percentile is this deal in?
4. What are the outlier characteristics?

Output Format: Structured comparison table
```

### 3. 11-Section Recommendation Prompt

**Purpose:** Generate comprehensive recommendation

**Template:**
```markdown
Generate comprehensive deal recommendations using the following data:

CONTEXT:
Target Opportunity: [opportunity details]
Similar Deals: [top 20 similar deals from vector search]
Benchmarks: [relevant benchmark data]

ANALYSIS REQUIRED:
Generate 11 sections:

## 1. Similar Deals Summary
[Summarize the 20 similar deals, patterns, key insights]

## 2. Target Deal Overview
[Overview of the target opportunity characteristics]

## 3. Influencer Analysis
[Analysis of key influencer fields and their impact]

## 4. Benchmark Comparison
[How target compares to benchmarks]

## 5. Win/Loss Patterns
[Patterns from similar won vs lost deals]

## 6. Risk Assessment
[Identified risks based on historical data]

## 7. Opportunity Insights
[Positive indicators and opportunities]

## 8. Competitive Analysis
[Competitive factors if applicable]

## 9. Recommended Actions
[Specific actionable recommendations]

## 10. Next Best Steps
[Prioritized next steps]

## 11. Success Probability
[Estimated probability with reasoning]

OUTPUT REQUIREMENTS:
- Each section: 3-5 bullet points
- Data-driven insights only
- Specific and actionable
- Reference similar deals and benchmarks
```

---

## Prompt Optimization Rules

### 1. Token Management
**MANDATORY:** Optimize for token efficiency

**Techniques:**
- Use abbreviations: "Opp" for "Opportunity", "Amt" for "Amount"
- Remove filler words: "please", "kindly", "if possible"
- Use structured formats: JSON, tables, bullet points
- Batch related queries
- Compress repetitive data

**Example Optimization:**
```markdown
❌ Before (verbose):
"Please analyze this opportunity and tell me what you think about the deal size
compared to what we usually see in similar deals, and also let me know if you
think this is risky or not."

✅ After (optimized):
"Compare deal size to benchmarks. Assess risk level."
```

### 2. Instruction Ordering
**MANDATORY:** Order instructions by importance

1. Critical constraints (must-haves)
2. Primary task
3. Output format
4. Optional enhancements

### 3. Delimiter Usage
**MANDATORY:** Use clear delimiters for data sections

**Recommended Delimiters:**
- `###` for major sections
- `---` for separators
- `[]` for placeholders
- `{}` for variables
- Triple backticks for code/data blocks

---

## Data Formatting for Prompts

### 1. Opportunity Data Format

```json
{
  "opportunity_id": "OPP-12345",
  "name": "Acme Corp - Enterprise License",
  "amount": 150000,
  "stage": "Negotiation",
  "close_date": "2026-02-15",
  "industry": "Technology",
  "influencer_fields": {
    "decision_maker_engaged": true,
    "technical_champion": true,
    "budget_confirmed": true
  },
  "additional_fields": {
    "deal_size_category": "Large",
    "sales_cycle_days": 90
  }
}
```

### 2. Benchmark Data Format

```json
{
  "benchmarks": {
    "industry_technology": {
      "avg_deal_size": 125000,
      "median_deal_size": 100000,
      "avg_sales_cycle": 75,
      "win_rate": 0.35
    },
    "deal_size_large": {
      "avg_sales_cycle": 120,
      "win_rate": 0.28,
      "common_influencers": ["decision_maker_engaged", "budget_confirmed"]
    }
  }
}
```

### 3. Similar Deals Format

```json
{
  "similar_deals": [
    {
      "deal_id": "OPP-11111",
      "similarity_score": 0.92,
      "outcome": "won",
      "amount": 145000,
      "sales_cycle_days": 85,
      "key_factors": ["decision_maker_engaged", "technical_champion"]
    }
  ]
}
```

---

## Prompt Testing and Validation

### 1. Before Deployment
**MANDATORY:** Test prompts with sample data

**Checklist:**
- [ ] Prompt produces expected output format
- [ ] Output is consistent across multiple runs
- [ ] Token usage is within acceptable range
- [ ] Edge cases handled appropriately
- [ ] Error handling works correctly

### 2. Version Control
**MANDATORY:** Track prompt versions

**Format:**
```markdown
## Prompt Version History

### v1.0 - 2026-01-02
- Initial prompt creation
- Basic structure for similar deals search

### v1.1 - 2026-01-05
- Added similarity threshold parameter
- Optimized token usage by 15%

### v1.2 - 2026-01-10
- Enhanced output format
- Added error handling for missing fields
```

---

## Azure OpenAI Specific Rules

### 1. Model Selection
**MANDATORY:** Choose appropriate model for task

- **GPT-4**: Complex analysis, reasoning, multi-step tasks
- **GPT-3.5-Turbo**: Simple queries, classification, summarization
- **Embeddings**: Vector generation for similarity search

### 2. Temperature Settings
**MANDATORY:** Set temperature based on use case

- **0.0-0.3:** Deterministic output (benchmarks, calculations)
- **0.4-0.7:** Balanced creativity/consistency (recommendations)
- **0.8-1.0:** Creative output (brainstorming)

### 3. Token Limits
**MANDATORY:** Respect model token limits

- **GPT-4 Turbo:** 128K context window
- **GPT-3.5-Turbo:** 16K context window
- Reserve 20% for response generation
- Monitor and optimize prompt size

---

## Salesforce Prompt Template Rules

### 1. Field Merge Syntax
**MANDATORY:** Use correct syntax for Salesforce field merges

**Syntax:**
```
{!Object.Field__c}
```

**Example:**
```markdown
Analyze opportunity {!Opportunity.Name}
with amount {!Opportunity.Amount}
in the {!Opportunity.Industry} industry.
```

### 2. Dynamic Prompt Assembly
**MANDATORY:** Structure prompts for dynamic data injection

**Template:**
```markdown
OPPORTUNITY ANALYSIS

Target: {!Opportunity.Name}
Amount: {!Opportunity.Amount}
Stage: {!Opportunity.StageName}

Influencer Scores:
- Decision Maker: {!Opportunity.Decision_Maker_Score__c}
- Budget Confirmed: {!Opportunity.Budget_Confirmed__c}

Similar Deals Data:
{!API_Data_Source_Similar_Deals}

Benchmarks:
{!API_Data_Source_Benchmarks}

[Analysis instructions...]
```

---

## Error Handling in Prompts

### 1. Missing Data
**MANDATORY:** Handle missing or null data gracefully

**Approach:**
```markdown
If [field] is not provided:
- Use average value from benchmarks
- Note assumption in output
- Flag as "data incomplete"
```

### 2. Invalid Data
**MANDATORY:** Validate data before processing

**Validation Steps:**
1. Check required fields present
2. Verify data types correct
3. Validate value ranges
4. Handle edge cases

### 3. Fallback Responses
**MANDATORY:** Define fallback responses for errors

**Template:**
```markdown
If unable to generate recommendation:
- Explain what data is missing
- Provide partial analysis if possible
- Suggest next steps to gather required data
```

---

## Best Practices

### DO:
✅ Start with context, end with specific instructions
✅ Use examples to clarify expected output
✅ Break complex tasks into steps
✅ Specify output format explicitly
✅ Include constraints and limitations
✅ Test prompts before deployment
✅ Version control prompt changes
✅ Optimize for token efficiency
✅ Handle errors gracefully
✅ Document prompt purpose and usage

### DON'T:
❌ Use vague or ambiguous language
❌ Assume AI knows context not provided
❌ Mix multiple unrelated tasks in one prompt
❌ Ignore token limits
❌ Skip testing with edge cases
❌ Hard-code data that should be dynamic
❌ Forget to handle missing data scenarios
❌ Use inconsistent formatting
❌ Over-complicate simple tasks
❌ Deploy untested prompts

---

## Compliance Check

Before deploying any prompt:
- [ ] Clear and specific instructions
- [ ] Context provided
- [ ] Output format specified
- [ ] Token usage optimized
- [ ] Error handling included
- [ ] Tested with sample data
- [ ] Version documented
- [ ] Follows template standards

---

## Last Updated
**Date:** 2026-01-02 10:00 AM
**Version:** v1.0.0
**Updated By:** Claude
**Reason:** Initial creation of prompt engineering standards
