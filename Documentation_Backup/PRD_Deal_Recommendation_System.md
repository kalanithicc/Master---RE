# Product Requirements Document (PRD)
## Deal Recommendation System with AI-Powered Benchmarking

**Version:** v1.3.0
**Date Created:** 2026-01-02 9:00 AM
**Last Updated:** 2026-01-08 10:45 AM
**Status:** Active

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [System Architecture](#system-architecture)
4. [Detailed Requirements](#detailed-requirements)
5. [Technical Specifications](#technical-specifications)
6. [Data Flow](#data-flow)
7. [Integration Points](#integration-points)
8. [Success Metrics](#success-metrics)
9. [Timeline & Milestones](#timeline--milestones)

---

## Executive Summary

This document outlines the requirements for building an AI-powered Deal Recommendation System that leverages Salesforce data, Azure Search RAG (Retrieval-Augmented Generation), and machine learning to provide intelligent deal recommendations with benchmarking capabilities.

### Key Objectives
- Analyze historical closed deals to generate actionable benchmarks
- Provide similar deal recommendations based on vector similarity search
- Generate comprehensive 11-section recommendations for target opportunities
- Integrate seamlessly with Salesforce CRM

---

## Project Overview

### Purpose
To create an intelligent system that helps sales teams make data-driven decisions by:
- Analyzing historical deal patterns
- Providing benchmark comparisons
- Recommending similar successful deals
- Generating actionable recommendations

### Stakeholders
- **Primary Users:** Sales Representatives, Sales Managers
- **Data Source:** Salesforce CRM
- **Processing Environment:** Jupyter Notebooks
- **AI Infrastructure:** Azure Search with RAG capabilities

---

## System Architecture

### High-Level Components

```
Salesforce (Data Source)
    ↓
Manual Data Export (JSON)
    ↓
Jupyter Processing Layer
    ↓
Azure Search + RAG (Vector Database)
    ↓
Salesforce API Data Sources
    ↓
Prompt Command Generator
    ↓
11-Section Recommendations (Output)
```

---

## Detailed Requirements

### Step 1: Data Extraction
**Activity:** Extract one year of closed deals
**Tool:** Manual
**Engineering Change:** No Change

**Requirements:**
- Extract all closed deals from the last 12 months
- Output format: JSON
- Data must include:
  - Opportunity details
  - Related quotes
  - Related contacts
  - Deal history
  - Win/loss information

**Input:**
- System admin profile user access to Salesforce

**Output:**
- JSON file containing opportunity details, related quotes, etc.

---

### Step 2: Influencer Field Processing
**Activity:** Process deals in Jupyter - Influencer Fields
**Tool:** Jupyter Notebook
**Engineering Change:** No Change

**Requirements:**
- Process extracted JSON data
- Calculate derived fields
- Generate combination fields
- Identify key influencers in deals

**Input:**
- JSON containing opportunity details, related quotes, etc.
- Jupyter code by Sunil for influencer field processing

**Output:**
- Influencer field metrics
- Derived fields
- Combination fields

**Technical Notes:**
- Derived Fields: Calculated metrics based on raw data
- Combination Fields: Aggregated or transformed field combinations

---

### Step 3: Benchmark Generation
**Activity:** Generate benchmarks by Influencer Fields and Combination Field Derived Fields
**Tool:** Jupyter Notebook
**Engineering Change:** No Change

**Requirements:**
- Create statistical benchmarks from processed data
- Segment by influencer fields
- Generate combination field benchmarks
- Output in JSON format

**Input:**
- Influencer field data
- Derived fields
- Combination fields
- Benchmark generation code

**Output:**
- Benchmarks JSON file

---

### Step 4: Benchmark Loading to Salesforce
**Activity:** Load benchmarks into Salesforce
**Tool:** Salesforce
**Engineering Change:** No Change

**Requirements:**
- Create mechanism to attach JSON file to Salesforce prompt records
- Store benchmarks as attachments
- Ensure data is accessible to API data sources

**Input:**
- Benchmarks JSON file

**Output:**
- Prompt record No.1 - UI
- Related item: Files and Attachments - 'Benchmark' file

**Technical Notes:**
- Attach JSON file on prompt record
- Make available for downstream processing

---

### Step 5: AI Mass Processing - Vector Database Population
**Activity:** Run AI Mass processing to create embeddings and populate Azure Search with vector database
**Tool:** Azure Search In RAG
**Engineering Change:** **Engg added support for RAG Sync with Azure search**

**Process Overview:**
This step uses **Prompt No.1 (Benchmark)** + **API Data source No.1 (Vector text)** to process opportunity records through AI Mass processing.

**Requirements:**
1. **Extract Opportunity Records** from Salesforce
   - Pull all closed deals (1 year historical data)
   - Include Security Audit records
   - Include all influencer fields and relevant deal data

2. **Create Vector Text with Embeddings**
   - Convert numeric data into embeddings
   - Format: `"Vector_text": "Embeddings_value"`
   - Process PII (Personally Identifiable Information) - add processed/masked PII to records

3. **Generate JSONL File**
   - Combine: PII Added + Vector Text embeddings
   - Format: JSONL (JSON Lines format)
   - Each line represents one deal record with its embedding

4. **RAG Sync with Azure Search**
   - Upload JSONL to Azure Search
   - Create vector search index
   - Enable semantic similarity search capabilities
   - Sync embeddings for real-time retrieval

**Input:**
- **Prompt No.1** - Contains benchmark configuration
- **Opportunity Records** from Salesforce
  - Deal details
  - Security Audit records
  - Influencer fields
  - Historical closed deals
- **API Data Source No.1** - Vector text generation service

**Output:**
- **JSONL File** containing:
  - Processed PII (masked/secured)
  - Vector text embeddings for each deal
- **Azure Search Index** populated with:
  - All deal vectors
  - Metadata for filtering (won/lost, amount, industry, etc.)
  - Searchable embeddings for similarity queries

**Technical Implementation:**
```
Flow:
Opportunity Records → Create VectorText (Numeric → Embeddings)
                   ↓
Security Audit Record → "Vector_text":"Embeddings_value"
                   ↓
Processed PII Added → JSONL (PII + Vector Text)
                   ↓
RAG Sync → Azure Search (Vector Database)
```

**Technical Notes:**
- Each deal record converted to vector embedding (high-dimensional numerical representation)
- Embeddings capture semantic meaning of deal characteristics
- Supports semantic similarity search (not just keyword matching)
- Enables RAG for context-aware recommendations
- PII must be processed/masked before adding to vector database for security compliance

---

### Step 6: Similar Deals Retrieval - API Data Source No.2.1 (Method 1)
**Activity:** API data source to fetch top 20 similar deals from Azure Search vector database
**Tool:** Salesforce API Data Source
**Engineering Change:** No Change

**Purpose:**
Query Azure Search vector database to find the most similar historical deals to help predict outcomes and provide context for the target opportunity.

**Requirements:**
1. **Create API Data Source** in Salesforce (API Data Source No.2.1 - Method 1)
2. **Vector Similarity Search**
   - Take target opportunity's field data
   - Convert to embedding (vector representation)
   - Query Azure Search for most similar deals
3. **Retrieve Top 20 Closed Deals:**
   - **10 Won deals** (positive examples)
   - **10 Lost deals** (negative examples)
4. **Return as JSON** containing similar deal information

**Input:**
- **To be Analysed Record Fields** (Target Opportunity):
  - Opportunity ID
  - Amount
  - Industry
  - Stage
  - Influencer field values
  - Other relevant characteristics
- **Azure Search** vector database (populated in Step 5)
- **Query:** "Get me Top 20 Closed deals (won 10 + loss 10)"

**Process Flow:**
```
To be Analysed Record Fields
         ↓
Azure Search + Query (Vector Similarity Search)
         ↓
Top 20 Similar Closed Deals:
  - 10 Won deals
  - 10 Lost deals
         ↓
JSON (Similar Deals)
```

**Output:**
- **JSON containing Similar Deals Dataset:**
  ```json
  {
    "similar_deals": [
      {
        "deal_id": "OPP-12345",
        "deal_name": "Acme Corp Deal",
        "similarity_score": 0.95,
        "outcome": "won",
        "amount": 150000,
        "industry": "Technology",
        "sales_cycle_days": 90,
        "key_factors": ["decision_maker_engaged", "budget_confirmed"]
      },
      // ... 19 more deals
    ]
  }
  ```

**Query Parameters:**
- Target opportunity embedding vector
- Similarity threshold: TBD (e.g., > 0.70)
- Result limit: 20 deals
- Filter criteria:
  - IsClosed = true
  - 10 with IsWon = true
  - 10 with IsWon = false
- Sort by: Similarity score (descending)

**Technical Notes:**
- Uses cosine similarity or similar metric to find closest matches
- Balances won/lost deals to provide both positive and negative patterns
- Returns deals with highest similarity scores
- Similar deals help identify success/failure patterns

---

### Step 7: Benchmark Data Retrieval - API Data Source No.2.2 (Method 2)
**Activity:** API data source to fetch benchmark data from Prompt No.1's attached file
**Tool:** Salesforce API Data Source
**Engineering Change:** No Change

**Purpose:**
Retrieve the benchmark JSON file (generated in Step 3, stored in Step 4) to compare target opportunity against industry/segment averages and metrics.

**Requirements:**
1. **Create API Data Source** in Salesforce (API Data Source No.2.2 - Method 2)
2. **Access Prompt Record No.1**
   - Navigate to Prompt record created in Step 4
   - Locate attached benchmark file in Files and Attachments
3. **Retrieve Benchmark JSON File**
   - Read benchmark file from attachment
   - Parse JSON content
   - Extract relevant benchmark metrics for target opportunity

**Input:**
- **Prompt No.1's Benchmark File** (from Step 4)
  - Stored as attachment on Prompt record
  - Contains benchmarks by:
    - Industry
    - Deal size category
    - Sales cycle length
    - Influencer field combinations
    - Other segmentation criteria

**Process Flow:**
```
API Data Source No.2.2 (Method 2)
         ↓
Pick Prompt 1's Benchmark File
         ↓
Parse JSON Benchmark Data
         ↓
Return Relevant Benchmarks for Target Opportunity
```

**Output:**
- **Benchmark Data JSON:**
  ```json
  {
    "benchmarks": {
      "industry_technology": {
        "avg_deal_size": 125000,
        "median_deal_size": 100000,
        "p25_deal_size": 75000,
        "p75_deal_size": 175000,
        "avg_sales_cycle_days": 75,
        "win_rate": 0.35,
        "common_influencers": ["decision_maker_engaged", "budget_confirmed"]
      },
      "deal_size_large": {
        "avg_sales_cycle_days": 120,
        "win_rate": 0.28,
        "typical_close_stages": ["Negotiation", "Proposal"]
      },
      "target_opportunity_segment": {
        // Specific benchmarks for this opportunity's characteristics
      }
    }
  }
  ```

**Technical Notes:**
- Benchmark file contains pre-calculated statistical metrics
- Metrics segmented by various dimensions (industry, size, etc.)
- Target opportunity characteristics used to select relevant benchmark segments
- Provides comparison baseline for opportunity analysis

---

### Step 8: AI-Powered Recommendation Generation - Multi-Prompt Orchestration
**Activity:** Execute sequential prompt chain (8.1 to 8.8) to generate comprehensive RE (Recommendation Engine) response with 11 sections
**Tool:** GPTfy.ai + Salesforce Prompt Templates + Apex Chaining Framework
**Engineering Change:** Multi-prompt orchestration with prompt action chaining

**Purpose:**
Generate intelligent, actionable 11-section recommendations by orchestrating 7-8 sequential LLM prompts, each responsible for specific analysis sections, with responses compiled in GPTfy Canvas for UI display.

**Architecture Overview:**
Instead of a single monolithic prompt, Step 8 uses a **prompt chaining pattern** where:
1. Each prompt handles specific recommendation sections
2. Prompts execute sequentially via Salesforce Prompt Action framework
3. Each prompt creates an `AI_Response__c` record with LLM response
4. Apex class orchestrates the chain: Prompt 1 → Prompt 2 → ... → Prompt 8
5. All responses compiled into final HTML by GPTfy Canvas
6. All prompts receive full dataset (target opportunity, similar deals, benchmarks, historical context)

---

## Prompt Chaining Architecture

### Technical Pattern: `AIPromptActionInterface`

**Mechanism:**
1. **Prompt Execution** → LLM API callout via GPTfy.ai
2. **Response Capture** → Creates `AI_Response__c` record
   - LLM response stored in: `ccai__AI_Processed_Data_PII_Added__c`
3. **Prompt Action Trigger** → Executes configured Apex class
4. **Apex Orchestrator** → Invokes next prompt in sequence
5. **Repeat** → Until all 7-8 prompts complete
6. **Final Compilation** → GPTfy Canvas combines all responses into HTML

**Apex Class Structure:**
```apex
global class RecommendationPromptOrchestrator implements AIPromptActionInterface {

    // Entry point for all prompt completions
    global static void invokeApex(AI_Response__c promptResponse) {
        // Route to appropriate method based on prompt sequence
        String promptName = getPromptName(promptResponse);

        if (promptName == 'RE_Prompt_8_1') {
            invokePrompt_8_2(promptResponse.Id);
        } else if (promptName == 'RE_Prompt_8_2') {
            invokePrompt_8_3(promptResponse.Id);
        }
        // ... continue for all prompts
    }

    @future(callout=true)
    public static void invokePrompt_8_2(String previousResponseId) {
        // Query previous response for data passthrough
        AI_Response__c prevResponse = [
            SELECT Id, Record_Id__c, ccai__AI_Processed_Data_PII_Added__c
            FROM AI_Response__c WHERE Id = :previousResponseId
        ];

        // Get next prompt configuration
        AI_Prompt__c nextPrompt = [
            SELECT Id FROM AI_Prompt__c WHERE Name = 'RE_Prompt_8_2'
        ];

        // Prepare request with all data sources + previous response
        AIPromptProcessingInvokable.RequestWrapper request =
            new AIPromptProcessingInvokable.RequestWrapper();
        request.recordId = prevResponse.Record_Id__c;
        request.customPromptCommand = buildPromptWithContext(prevResponse);

        // Invoke next prompt
        AIPromptProcessingInvokable.ResponseWrapper response =
            new AIPromptProcessingInvokable.ResponseWrapper();
        AIPromptProcessingInvokable.invokeCallout(request, response, nextPrompt.Id);
    }

    // Repeat for invokePrompt_8_3() through invokePrompt_8_8()
}
```

**Key Implementation Notes:**
- **Single Apex Class:** All prompt methods in `RecommendationPromptOrchestrator.cls`
- **Method Naming:** `invokePrompt_8_X()` where X = sub-step number
- **Data Passthrough:** Previous prompt responses accessible via `AI_Response__c` queries
- **Async Execution:** `@future(callout=true)` required for LLM API calls
- **Maintainability:** Centralized logic, easy to add/modify prompts

---

## Sub-Step Breakdown: Step 8.1 to 8.8

### Common Data Inputs for All Prompts
**CRITICAL:** Every prompt (8.1 to 8.8) receives the FULL dataset:

**Input Data Package:**
1. **Target Opportunity Data** (Salesforce Record)
   - Opportunity ID, Name, Amount, Stage, Close Date
   - Industry, Product Line, Region
   - Influencer field values
   - All relevant deal characteristics

2. **Similar Deals Dataset** (from Step 6 - API Data Source No.2.1)
   - Top 20 similar deals (10 won + 10 lost)
   - Similarity scores and deal characteristics
   - Success/failure patterns

3. **Benchmark Data** (from Step 7 - API Data Source No.2.2)
   - Industry benchmarks
   - Deal size category benchmarks
   - Historical performance metrics
   - Statistical comparisons

4. **Historical Context** (from Azure Search Vector Database)
   - Historical deal patterns
   - Market trends
   - Competitive intelligence

5. **Previous Prompt Responses** (passed via Apex)
   - Data from Prompt 8.1 available to 8.2
   - Data from 8.1 + 8.2 available to 8.3
   - Cumulative context builds with each step

### Step 8.1: Similar Deals Summary (Section 1)
**Prompt Name:** `RE_Prompt_8_1`
**Responsibility:** Analyze similar deals and generate Section 1

**Prompt Task:**
- Analyze Top 20 similar deals (10 won + 10 lost)
- Identify key patterns across won vs lost deals
- Highlight similarity scores and relevance
- Summarize success/failure indicators

**Output (AI_Response__c record):**
- Section 1: Similar Deals Summary
- Stored in: `ccai__AI_Processed_Data_PII_Added__c`
- Format: HTML fragment for Section 1

**Prompt Action:**
- Apex Class: `RecommendationPromptOrchestrator`
- Triggers: `invokePrompt_8_2()` method

---

### Step 8.2: Target Deal Overview (Section 2)
**Prompt Name:** `RE_Prompt_8_2`
**Responsibility:** Summarize target opportunity and generate Section 2

**Prompt Task:**
- Summarize target opportunity characteristics
- Highlight current stage and progress
- Display key metrics snapshot
- Reference Section 1 context if needed

**Input Addition:**
- Previous response from Step 8.1 (Similar Deals Summary)

**Output (AI_Response__c record):**
- Section 2: Target Deal Overview
- Stored in: `ccai__AI_Processed_Data_PII_Added__c`

**Prompt Action:**
- Triggers: `invokePrompt_8_3()` method

---

### Step 8.3: Influencer Analysis (Section 3)
**Prompt Name:** `RE_Prompt_8_3`
**Responsibility:** Evaluate influencer fields and generate Section 3

**Prompt Task:**
- Evaluate target opportunity's influencer field values
- Compare to successful similar deals
- Identify gaps, strengths, and improvement areas
- Link to patterns from Section 1

**Input Addition:**
- Previous responses from Steps 8.1 and 8.2

**Output (AI_Response__c record):**
- Section 3: Influencer Analysis

**Prompt Action:**
- Triggers: `invokePrompt_8_4()` method

---

### Step 8.4: Benchmark Comparison + Win/Loss Patterns (Sections 4-5)
**Prompt Name:** `RE_Prompt_8_4`
**Responsibility:** Generate benchmark comparison and win/loss pattern analysis

**Prompt Task:**
- **Section 4: Benchmark Comparison**
  - Compare target to industry/segment benchmarks
  - Calculate percentile ranking
  - Show above/below benchmark metrics
  - Provide variance analysis

- **Section 5: Win/Loss Patterns**
  - Patterns from won deals (positive indicators)
  - Patterns from lost deals (warning signs)
  - Categorize where target falls

**Input Addition:**
- Previous responses from Steps 8.1, 8.2, 8.3
- Benchmark data (Step 7)

**Output (AI_Response__c record):**
- Sections 4-5: Benchmark Comparison + Win/Loss Patterns

**Prompt Action:**
- Triggers: `invokePrompt_8_5()` method

---

### Step 8.5: Risk Assessment + Opportunity Insights (Sections 6-7)
**Prompt Name:** `RE_Prompt_8_5`
**Responsibility:** Generate risk assessment and opportunity insights

**Prompt Task:**
- **Section 6: Risk Assessment**
  - Identified risk factors from data
  - Red flags from historical patterns
  - Risk mitigation suggestions

- **Section 7: Opportunity Insights**
  - Positive indicators and strengths
  - Competitive advantages
  - Favorable characteristics
  - Growth opportunities

**Input Addition:**
- Previous responses from Steps 8.1 through 8.4

**Output (AI_Response__c record):**
- Sections 6-7: Risk Assessment + Opportunity Insights

**Prompt Action:**
- Triggers: `invokePrompt_8_6()` method

---

### Step 8.6: Competitive Analysis (Section 8)
**Prompt Name:** `RE_Prompt_8_6`
**Responsibility:** Generate competitive analysis

**Prompt Task:**
- Analyze competitive factors
- Assess market positioning
- Identify differentiation opportunities
- Recommend competitive strategies

**Input Addition:**
- Previous responses from Steps 8.1 through 8.5
- Competitive intelligence data

**Output (AI_Response__c record):**
- Section 8: Competitive Analysis

**Prompt Action:**
- Triggers: `invokePrompt_8_7()` method

---

### Step 8.7: Recommended Actions + Next Best Steps (Sections 9-10)
**Prompt Name:** `RE_Prompt_8_7`
**Responsibility:** Generate actionable recommendations

**Prompt Task:**
- **Section 9: Recommended Actions**
  - Specific, actionable next steps
  - Prioritized recommendations
  - Who should do what
  - Clear action items

- **Section 10: Next Best Steps**
  - Immediate actions to take
  - Sequence of activities
  - Timeline suggestions
  - Quick wins vs long-term actions

**Input Addition:**
- Previous responses from Steps 8.1 through 8.6
- All analysis context

**Output (AI_Response__c record):**
- Sections 9-10: Recommended Actions + Next Best Steps

**Prompt Action:**
- Triggers: `invokePrompt_8_8()` method

---

### Step 8.8: Success Probability + Final HTML Compilation (Section 11)
**Prompt Name:** `RE_Prompt_8_8`
**Responsibility:** Generate success probability and compile final output

**Prompt Task:**
- **Section 11: Success Probability**
  - Estimated win probability percentage
  - Rationale based on all analysis
  - Confidence level
  - Key factors influencing probability
  - Data-driven justification

- **Final Compilation:**
  - Ensure all 11 sections are complete
  - Apply consistent formatting
  - Add summary/executive overview if needed

**Input Addition:**
- ALL previous responses from Steps 8.1 through 8.7
- Complete context from all 10 sections

**Output (AI_Response__c record):**
- Section 11: Success Probability

**Prompt Action:**
- **NONE** - This is the final prompt
- All sections now available for GPTfy Canvas compilation

---

## GPTfy Canvas Compilation

**After Step 8.8 completes:**

1. **Query All AI_Response__c Records:**
   - 8 records (one per prompt: 8.1 to 8.8)
   - Each contains section HTML in `ccai__AI_Processed_Data_PII_Added__c`

2. **GPTfy Canvas Combines Responses:**
   - Sections 1-11 compiled into single HTML document
   - Applied styling and formatting
   - Added navigation/table of contents
   - Mobile-responsive design

3. **Display in Salesforce UI:**
   - Full recommendation report displayed on Opportunity record
   - Interactive sections
   - Export/print capabilities
   - Shareable with stakeholders

**Final Output Structure:**
```html
<div class="recommendation-engine-output">
  <h1>Deal Recommendation Report</h1>
  <div class="executive-summary">...</div>

  <!-- Section 1: From Prompt 8.1 -->
  <section id="similar-deals-summary">...</section>

  <!-- Section 2: From Prompt 8.2 -->
  <section id="target-deal-overview">...</section>

  <!-- Sections 3-11: From Prompts 8.3 through 8.8 -->
  ...

  <footer>Generated by AI Recommendation Engine</footer>
</div>
```

---

## Process Flow Diagram

```
User Initiates Recommendation on Opportunity
    ↓
[Step 8.1] RE_Prompt_8_1 Executes
    ↓ (GPTfy LLM API Callout)
    ↓ (Creates AI_Response__c #1 with Section 1)
    ↓ (Prompt Action: RecommendationPromptOrchestrator.invokeApex())
    ↓
[Step 8.2] RE_Prompt_8_2 Executes
    ↓ (Receives: Full Data + Section 1)
    ↓ (Creates AI_Response__c #2 with Section 2)
    ↓
[Step 8.3] RE_Prompt_8_3 Executes
    ↓ (Receives: Full Data + Sections 1-2)
    ↓ (Creates AI_Response__c #3 with Section 3)
    ↓
[Step 8.4] RE_Prompt_8_4 Executes
    ↓ (Receives: Full Data + Sections 1-3)
    ↓ (Creates AI_Response__c #4 with Sections 4-5)
    ↓
[Step 8.5] RE_Prompt_8_5 Executes
    ↓ (Receives: Full Data + Sections 1-5)
    ↓ (Creates AI_Response__c #5 with Sections 6-7)
    ↓
[Step 8.6] RE_Prompt_8_6 Executes
    ↓ (Receives: Full Data + Sections 1-7)
    ↓ (Creates AI_Response__c #6 with Section 8)
    ↓
[Step 8.7] RE_Prompt_8_7 Executes
    ↓ (Receives: Full Data + Sections 1-8)
    ↓ (Creates AI_Response__c #7 with Sections 9-10)
    ↓
[Step 8.8] RE_Prompt_8_8 Executes
    ↓ (Receives: Full Data + Sections 1-10)
    ↓ (Creates AI_Response__c #8 with Section 11)
    ↓ (No further prompt action)
    ↓
GPTfy Canvas Queries 8 AI_Response__c Records
    ↓
Compiles All Sections into Final HTML
    ↓
Displays in Salesforce UI
    ↓
✓ Complete 11-Section Recommendation Report
```

---

## Technical Implementation Requirements

### 1. Apex Class Development

**File:** `RecommendationPromptOrchestrator.cls`

**Methods Required:**
- `global static void invokeApex(AI_Response__c promptResponse)` - Entry point
- `private static String getPromptName(AI_Response__c response)` - Get prompt identifier
- `@future(callout=true) public static void invokePrompt_8_2(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_3(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_4(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_5(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_6(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_7(String prevResponseId)`
- `@future(callout=true) public static void invokePrompt_8_8(String prevResponseId)`
- `private static String buildPromptWithContext(AI_Response__c prevResponse)` - Helper

**Governor Limits Considerations:**
- Each @future method counts toward daily async limit
- SOQL queries to retrieve previous responses
- Callout limits for LLM API calls
- Consider bulkification for production scale

### 2. GPTfy.ai Prompt Configuration

**For Each Prompt (8.1 to 8.8):**

**Prompt Record Setup:**
- **Name:** `RE_Prompt_8_X` (where X = 1-8)
- **Prompt Template:** Contains instructions for specific sections
- **API Data Sources:** Linked to Steps 6 & 7 (Similar Deals + Benchmarks)
- **Prompt Action:** Configured with `RecommendationPromptOrchestrator` class name
- **Model Settings:** Temperature, max tokens, model selection
- **Output Format:** HTML fragment for sections

**Prompt Action Configuration:**
```
Prompt Action Framework:
- Action Type: Apex Class
- Class Name: RecommendationPromptOrchestrator
- Trigger Condition: On Success
- Error Handling: Log and notify on failure
```

### 3. AI_Response__c Record Management

**Record Structure:**
- **Id:** Unique identifier for each prompt response
- **Record_Id__c:** Target Opportunity ID (passed through all prompts)
- **ccai__AI_Processed_Data_PII_Added__c:** LLM response HTML
- **Prompt_Name__c:** Which prompt generated this response
- **Sequence_Number__c:** Order in chain (1-8)
- **Created_Date:** Timestamp for audit trail

**Data Retention:**
- Keep all 8 AI_Response__c records for audit trail
- Link records via parent-child relationship
- Query pattern: `WHERE Record_Id__c = :opportunityId ORDER BY Sequence_Number__c`

### 4. Data Passthrough Pattern

**buildPromptWithContext() Implementation:**
```apex
private static String buildPromptWithContext(AI_Response__c prevResponse) {
    String context = '';

    // Get all previous responses for this opportunity
    List<AI_Response__c> previousResponses = [
        SELECT Sequence_Number__c, ccai__AI_Processed_Data_PII_Added__c
        FROM AI_Response__c
        WHERE Record_Id__c = :prevResponse.Record_Id__c
          AND Sequence_Number__c < :prevResponse.Sequence_Number__c
        ORDER BY Sequence_Number__c
    ];

    // Build cumulative context
    for (AI_Response__c resp : previousResponses) {
        context += 'SECTION ' + resp.Sequence_Number__c + ':\n';
        context += resp.ccai__AI_Processed_Data_PII_Added__c + '\n\n';
    }

    return context;
}
```

### 5. Error Handling & Retry Logic

**Failure Scenarios:**
- LLM API timeout or failure
- Apex future limit reached
- Invalid response format
- Prompt configuration missing

**Mitigation Strategy:**
- Implement retry logic with exponential backoff
- Log all errors to custom Error_Log__c object
- Send notifications to administrators
- Provide fallback UI message to users

### 6. Performance Considerations

**Optimization Strategies:**
- Cache similar deals and benchmarks (Steps 6-7 already executed)
- Use platform cache for frequently accessed data
- Optimize SOQL queries with selective filters
- Consider parallel execution for independent sections (if GPTfy supports)

**Expected Timing:**
- Each prompt: 5-15 seconds (LLM API call)
- Total chain: 40-120 seconds (8 prompts sequential)
- User experience: Show progress indicator during execution

### 7. Testing Requirements

**Unit Tests:**
- Mock GPTfy API responses
- Test each invokePrompt_8_X() method
- Verify data passthrough logic
- Test error handling paths
- Achieve >75% code coverage

**Integration Tests:**
- End-to-end test with real GPTfy sandbox
- Verify all 8 prompts chain correctly
- Validate AI_Response__c record creation
- Test GPTfy Canvas compilation

### 8. Monitoring & Observability

**Metrics to Track:**
- Prompt chain completion rate
- Average execution time per prompt
- API failure rate
- User satisfaction scores
- Token usage and costs

**Dashboards:**
- Real-time prompt execution monitoring
- Historical performance trends
- Error rate alerts
- Cost tracking per opportunity

---

## Example Prompt Template (Prompt 8.1)

**Prompt Name:** RE_Prompt_8_1
**Section:** Similar Deals Summary

**Template:**
```
You are an expert Sales Deal Analyst specializing in pattern recognition.

TASK: Analyze the following similar deals and generate Section 1: Similar Deals Summary

TARGET OPPORTUNITY:
{Opportunity.Name}, Amount: {Opportunity.Amount}, Industry: {Opportunity.Industry}

SIMILAR DEALS DATA (Top 20):
{similar_deals_json_from_step_6}

INSTRUCTIONS:
1. Identify key patterns across the 20 similar deals
2. Compare won deals (10) vs lost deals (10)
3. Highlight similarity scores and relevance
4. Note critical success/failure indicators
5. Provide 3-5 key insights

OUTPUT FORMAT:
Generate HTML with the following structure:
<div class="section-1-similar-deals">
  <h2>1. Similar Deals Summary</h2>
  <div class="insights">
    <h3>Key Patterns</h3>
    <ul>...</ul>
  </div>
  <div class="won-vs-lost">
    <h3>Won vs Lost Analysis</h3>
    <p>...</p>
  </div>
</div>

Keep response concise, data-driven, and actionable.
```

---

## Technical Specifications

### Data Formats
- **Primary Format:** JSON
- **Encoding:** UTF-8
- **Size Limits:** TBD based on Salesforce and Azure limits

### APIs and Integrations

#### Salesforce APIs
- Salesforce REST API for data extraction
- Salesforce API Data Sources for runtime queries

#### Azure Search
- Azure Cognitive Search API
- Vector Search capabilities
- RAG Sync integration

#### Jupyter Environment
- Python 3.x
- Required libraries:
  - pandas
  - numpy
  - scikit-learn
  - Azure SDK
  - Salesforce API client

### Security Requirements
- System admin profile for data extraction
- API authentication for Azure Search
- Secure storage of JSON files
- Encryption for sensitive deal data

---

## Data Flow

### Phase 1: Data Collection & Processing
1. Extract closed deals from Salesforce (Manual)
2. Process in Jupyter to calculate influencer fields
3. Generate benchmarks from processed data

### Phase 2: AI & Vector Database Setup
4. Load benchmarks to Salesforce prompt records
5. Create embeddings and populate Azure Search vector database

### Phase 3: Real-Time Recommendation
6. Query vector database for similar deals
7. Fetch benchmark data
8. Generate 11-section recommendation using prompt command

---

## Integration Points

### Salesforce Integration
- Data extraction via manual export
- Benchmark file attachment on prompt records
- API Data Sources for runtime queries
- Recommendation display in Salesforce UI

### Azure Search Integration
- Vector embedding generation
- RAG Sync for continuous updates
- Similarity search queries
- AI Mass processing support

### Jupyter Integration
- Data processing workflows
- Benchmark calculations
- Field derivation logic

---

## Success Metrics

### Performance Metrics
- Query response time < 5 seconds
- Vector search accuracy > 90%
- Benchmark calculation accuracy

### Business Metrics
- User adoption rate
- Recommendation acceptance rate
- Impact on deal close rates
- Time saved in deal analysis

### Technical Metrics
- API uptime > 99.5%
- Data freshness (< 24 hours lag)
- Error rate < 1%

---

## Timeline & Milestones

### Milestone 1: Data Pipeline Setup
- Step 1-3: Data extraction and processing
- Deliverable: Benchmark JSON generation

### Milestone 2: Vector Database Implementation
- Step 4-5: Azure Search integration
- Deliverable: Functional vector database with RAG support

### Milestone 3: API Data Source Development
- Step 6-7: Salesforce API Data Sources
- Deliverable: Working similar deals and benchmark queries

### Milestone 4: Recommendation Engine
- Step 8: Prompt command and 11-section generation
- Deliverable: Complete recommendation system

---

## Open Questions & Decisions Needed

1. What is the refresh frequency for benchmark data?
2. How many historical months of data should be maintained?
3. What are the specific fields included in "Influencer Fields"?
4. What thresholds determine similarity in vector search?
5. How should the system handle incomplete deal data?
6. What is the expected concurrent user load?

---

## Appendices

### Appendix A: Data Dictionary
TBD - Define all fields used in the system

### Appendix B: API Specifications
TBD - Detailed API endpoint documentation

### Appendix C: Error Handling
TBD - Error codes and handling procedures

### Appendix D: User Stories
TBD - Detailed user stories and use cases

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| v1.0.0 | 2026-01-02 9:00 AM | Claude | Initial PRD creation based on workflow table |
| v1.1.0 | 2026-01-02 9:30 AM | Claude | Enhanced Steps 5-8 with detailed technical specifications, process flows, JSON examples |
| v1.2.0 | 2026-01-02 10:00 AM | Claude | Updated version format to semantic versioning, added timestamps |
| v1.3.0 | 2026-01-02 10:30 AM | Claude | Transformed Step 8 into multi-prompt orchestration (8.1-8.8), added prompt chaining architecture with AIPromptActionInterface, Apex class structure, and GPTfy Canvas compilation |
| v1.3.0 | 2026-01-08 10:45 AM | Claude | Corrected "Date Created" field to original date (2026-01-02), updated "Last Updated" to current date |

---

## Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Engineering Lead | | | |
| Stakeholder | | | |
