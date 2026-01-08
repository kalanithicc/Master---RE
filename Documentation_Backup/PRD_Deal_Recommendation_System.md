# Product Requirements Document (PRD)
## Deal Recommendation System with AI-Powered Benchmarking

**Version:** v1.2.0
**Date Created:** 2026-01-02 9:00 AM
**Last Updated:** 2026-01-02 10:00 AM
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

**Requirements:**
1. **Build Prompt No.2 (Major Prompt)**
   - Create comprehensive prompt template
   - Include instructions for 11-section analysis
   - Integrate data from multiple sources

2. **Leverage API Data Sources:**
   - **Step 6:** Similar deals from Azure Search
   - **Step 7:** Benchmark data from Prompt 1

3. **Modify Existing Code:**
   - Update benchmark calculation logic
   - Make benchmarks opportunity-specific (not generic)
   - Calculate percentiles, comparisons, variances

4. **Generate RE Response Prompt**
   - Process through AI model
   - Apply business logic
   - Format recommendations

**Input (3 Data Sources):**

**Source 1: Similar Deals** (from Step 6)
- Top 20 similar closed deals (10 won + 10 lost)
- Deal characteristics and outcomes
- Similarity scores
- Success/failure patterns

**Source 2: Benchmark Data** (from Step 7)
- Industry benchmarks
- Deal size category benchmarks
- Historical performance metrics
- Statistical comparisons

**Source 3: To be Analysed Record Field's Data** (Target Opportunity)
- Opportunity ID and Name
- Amount
- Stage
- Close Date
- Industry
- Influencer field values
- All relevant opportunity fields

**Process Flow:**
```
Prompt No.2 (Major Prompt)
    ↓
Inputs:
  → Similar Deals (Azure search + Step 6)
  → Benchmark Data (Step 7)
  → To be Analysed Record Field's Data (Target Opportunity)
    ↓
RE Response Prompt Processing
    ↓
Output → HTML Response
    ↓
Display in UI → Recommendations in 11 Sections
```

**Output:**
- **HTML Response** displayed in Salesforce UI
- **Recommendations in 11 Sections:**

  **1. Similar Deals Summary**
  - Overview of 20 similar deals found
  - Key patterns across won vs lost deals
  - Similarity score analysis

  **2. Target Deal Overview**
  - Current opportunity characteristics
  - Stage and progress summary
  - Key metrics snapshot

  **3. Influencer Analysis**
  - Evaluation of influencer field values
  - Comparison to successful deals
  - Gaps or strengths identification

  **4. Benchmark Comparison**
  - How target compares to industry average
  - Percentile ranking
  - Above/below benchmark metrics
  - Variance analysis

  **5. Win/Loss Patterns**
  - Patterns from won deals (positive indicators)
  - Patterns from lost deals (warning signs)
  - Which category target falls into

  **6. Risk Assessment**
  - Identified risk factors
  - Red flags from historical data
  - Risk mitigation suggestions

  **7. Opportunity Insights**
  - Positive indicators and strengths
  - Competitive advantages
  - Favorable characteristics

  **8. Competitive Analysis**
  - Competitive factors (if applicable)
  - Market positioning
  - Differentiation opportunities

  **9. Recommended Actions**
  - Specific, actionable next steps
  - Prioritized recommendations
  - Who should do what

  **10. Next Best Steps**
  - Immediate actions to take
  - Sequence of activities
  - Timeline suggestions

  **11. Success Probability**
  - Estimated win probability with rationale
  - Confidence level
  - Key factors influencing probability

**Technical Modifications Required:**

**Action Item 1: Modify Benchmark Calculation Code**
- Current: Generic benchmarks for all opportunities
- **New Required:** Opportunity-specific benchmark calculations
  - Calculate based on target opportunity's characteristics
  - Select relevant benchmark segments
  - Compute dynamic comparisons
  - Generate percentile rankings

**Action Item 2: Integrate Multiple Data Sources**
- Combine similar deals JSON (Step 6)
- Combine benchmark data JSON (Step 7)
- Combine target opportunity fields
- Pass all data to AI prompt

**Action Item 3: Implement Prompt Command Structure**
- Create Prompt No.2 template
- Define system instructions for AI
- Structure data injection into prompt
- Format output requirements

**Action Item 4: Format Output as HTML**
- Generate structured HTML response
- Create 11 distinct sections with headers
- Apply Salesforce styling
- Ensure mobile-responsive display

**Example Prompt Structure:**
```
You are a Sales Deal Analyst. Analyze the following data:

TARGET OPPORTUNITY:
{opportunity_data}

SIMILAR DEALS (20 found):
{similar_deals_json}

BENCHMARK DATA:
{benchmark_data_json}

Generate comprehensive recommendations in exactly 11 sections:
1. Similar Deals Summary - [instructions]
2. Target Deal Overview - [instructions]
...
11. Success Probability - [instructions]

Output as HTML with proper formatting.
```

**Technical Notes:**
- This is the most complex step, orchestrating all previous work
- Requires AI/LLM integration (Azure OpenAI or similar)
- Output must be human-readable and actionable
- HTML response displayed directly in Salesforce UI
- Prompt engineering critical for quality output (see Prompt_Engineering_Rules.md)
- Token optimization important for cost and latency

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

---

## Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Engineering Lead | | | |
| Stakeholder | | | |
