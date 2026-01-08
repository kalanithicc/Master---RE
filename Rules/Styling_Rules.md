# Styling Rules

**Last Updated:** 2026-01-02
**Status:** Active and Mandatory

---

## Purpose
Establish consistent code formatting, documentation style, naming conventions, and file structure standards across the entire project.

---

## Code Formatting

### 1. General Principles
**MANDATORY:** Follow these principles for all code

- **Consistency:** Same style throughout project
- **Readability:** Code should be self-explanatory
- **Simplicity:** Avoid unnecessary complexity
- **Maintainability:** Easy to modify and extend

### 2. Indentation
**MANDATORY:** Use consistent indentation

- **Python:** 4 spaces
- **JavaScript/TypeScript:** 2 spaces
- **HTML/XML:** 2 spaces
- **JSON:** 2 spaces
- **YAML:** 2 spaces
- **SQL:** 2 spaces

**Never mix tabs and spaces**

### 3. Line Length
**MANDATORY:** Maintain reasonable line lengths

- **Maximum:** 100 characters per line
- **Preferred:** 80 characters per line
- **Exceptions:** Long URLs, import statements

**How to handle long lines:**
```python
# Good: Break at logical points
result = some_function(
    parameter1="value1",
    parameter2="value2",
    parameter3="value3"
)

# Bad: Single long line
result = some_function(parameter1="value1", parameter2="value2", parameter3="value3")
```

---

## Naming Conventions

### 1. Python
**MANDATORY:** Follow PEP 8 conventions

```python
# Variables and functions: snake_case
user_name = "John"
def calculate_total_amount():
    pass

# Constants: UPPER_SNAKE_CASE
MAX_RETRY_COUNT = 3
API_ENDPOINT_URL = "https://api.example.com"

# Classes: PascalCase
class DealAnalyzer:
    pass

# Private members: _leading_underscore
def _internal_helper():
    pass

# Magic methods: __dunder__
def __init__(self):
    pass
```

### 2. JavaScript/TypeScript
**MANDATORY:** Follow standard JS conventions

```javascript
// Variables and functions: camelCase
let userName = "John";
function calculateTotalAmount() {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRY_COUNT = 3;
const API_ENDPOINT_URL = "https://api.example.com";

// Classes: PascalCase
class DealAnalyzer {}

// Interfaces (TypeScript): PascalCase with 'I' prefix (optional)
interface IDealData {}
// Or without prefix
interface DealData {}

// Private members: #privateField (ES2022+)
class Example {
    #privateField;
}
```

### 3. Files and Directories
**MANDATORY:** Use consistent file naming

```
# Python files: snake_case
deal_analyzer.py
benchmark_calculator.py

# JavaScript/TypeScript: camelCase or kebab-case
dealAnalyzer.js
benchmark-calculator.ts

# Components (React/Vue): PascalCase
DealCard.jsx
BenchmarkTable.vue

# Directories: kebab-case
deal-processing/
benchmark-generation/
api-data-sources/

# Configuration files: kebab-case
azure-config.json
salesforce-settings.yaml

# Documentation: PascalCase or UPPERCASE
README.md
PRD_Deal_Recommendation_System.md
CHANGELOG.md
```

---

## Documentation Style

### 1. Code Comments
**MANDATORY:** Write clear, meaningful comments

**Python Docstrings:**
```python
def calculate_benchmark(deals, field_name):
    """
    Calculate benchmark metrics for a specific field across deals.

    Args:
        deals (list): List of deal dictionaries
        field_name (str): Name of the field to analyze

    Returns:
        dict: Benchmark metrics including mean, median, percentiles

    Raises:
        ValueError: If deals list is empty or field_name not found

    Example:
        >>> deals = [{"amount": 100}, {"amount": 200}]
        >>> calculate_benchmark(deals, "amount")
        {"mean": 150, "median": 150, "p25": 100, "p75": 200}
    """
    pass
```

**JavaScript JSDoc:**
```javascript
/**
 * Calculate benchmark metrics for a specific field across deals.
 *
 * @param {Array<Object>} deals - List of deal objects
 * @param {string} fieldName - Name of the field to analyze
 * @returns {Object} Benchmark metrics including mean, median, percentiles
 * @throws {Error} If deals array is empty or fieldName not found
 *
 * @example
 * const deals = [{amount: 100}, {amount: 200}];
 * calculateBenchmark(deals, "amount");
 * // Returns: {mean: 150, median: 150, p25: 100, p75: 200}
 */
function calculateBenchmark(deals, fieldName) {}
```

### 2. Inline Comments
**MANDATORY:** Use inline comments judiciously

**Good comments:**
```python
# Calculate similarity score using cosine distance
similarity = 1 - cosine(vec1, vec2)

# API has 5-second timeout, retry up to 3 times
for attempt in range(MAX_RETRIES):
    pass
```

**Bad comments:**
```python
# Set x to 5
x = 5

# Loop through deals
for deal in deals:
    pass
```

### 3. Markdown Documentation
**MANDATORY:** Follow markdown best practices

```markdown
# Level 1 Heading (Page Title)
## Level 2 Heading (Major Section)
### Level 3 Heading (Subsection)

**Bold** for emphasis
*Italic* for emphasis

- Unordered list item
- Another item
  - Nested item

1. Ordered list item
2. Another item

`inline code`

```
code block with language specification
```

[Link text](https://example.com)

| Table | Header |
|-------|--------|
| Data  | Values |
```

---

## File Structure

### 1. Python Project Structure
**MANDATORY:** Organize Python code consistently

```
project_root/
│
├── deal_recommendation/          # Main package
│   ├── __init__.py
│   ├── analyzer.py               # Deal analysis logic
│   ├── benchmarks.py             # Benchmark calculations
│   ├── influencers.py            # Influencer field processing
│   └── utils.py                  # Utility functions
│
├── notebooks/                     # Jupyter notebooks
│   ├── 01_data_extraction.ipynb
│   ├── 02_influencer_processing.ipynb
│   └── 03_benchmark_generation.ipynb
│
├── tests/                         # Test files
│   ├── test_analyzer.py
│   ├── test_benchmarks.py
│   └── test_influencers.py
│
├── data/                          # Data files
│   ├── raw/                       # Raw extracted data
│   ├── processed/                 # Processed data
│   └── benchmarks/                # Generated benchmarks
│
├── docs/                          # Additional documentation
│   └── api_reference.md
│
├── requirements.txt               # Python dependencies
├── setup.py                       # Package setup
└── README.md                      # Project overview
```

### 2. Salesforce Project Structure
**MANDATORY:** Organize Salesforce components

```
salesforce/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/           # Apex classes
│           │   ├── DealAnalyzer.cls
│           │   └── BenchmarkService.cls
│           │
│           ├── triggers/          # Apex triggers
│           │   └── OpportunityTrigger.trigger
│           │
│           ├── lwc/               # Lightning Web Components
│           │   ├── dealCard/
│           │   └── benchmarkTable/
│           │
│           ├── prompts/           # Prompt templates
│           │   └── dealRecommendation.prompt
│           │
│           └── objects/           # Custom objects
│               └── Benchmark__c/
│
└── config/                        # Configuration files
    └── project-scratch-def.json
```

---

## Code Organization

### 1. File Structure
**MANDATORY:** Organize code within files consistently

**Python File Structure:**
```python
"""
Module docstring explaining purpose and usage.
"""

# Standard library imports
import os
import sys

# Third-party imports
import pandas as pd
import numpy as np

# Local imports
from .utils import helper_function
from .models import DealModel

# Constants
MAX_DEALS = 1000
DEFAULT_THRESHOLD = 0.85

# Module-level variables (if necessary)
_cache = {}

# Classes
class DealAnalyzer:
    """Class docstring."""
    pass

# Functions
def analyze_deals():
    """Function docstring."""
    pass

# Main execution
if __name__ == "__main__":
    main()
```

**JavaScript File Structure:**
```javascript
/**
 * Module description
 */

// Imports
import { api } from 'lwc';
import getDealData from '@salesforce/apex/DealService.getDealData';

// Constants
const MAX_DEALS = 1000;
const DEFAULT_THRESHOLD = 0.85;

// Class or component
export default class DealAnalyzer {
    // Class implementation
}

// Helper functions (if not in class)
function helperFunction() {
    // Implementation
}
```

### 2. Function Length
**MANDATORY:** Keep functions focused and concise

- **Maximum:** 50 lines per function
- **Preferred:** 20-30 lines per function
- **If longer:** Break into smaller helper functions

### 3. Class Structure
**MANDATORY:** Organize class members consistently

```python
class DealAnalyzer:
    """Class docstring."""

    # Class variables
    default_threshold = 0.85

    def __init__(self, config):
        """Constructor."""
        # Instance variables
        self.config = config
        self._cache = {}

    # Public methods
    def analyze(self, deal_data):
        """Public method."""
        pass

    def calculate_score(self, metrics):
        """Public method."""
        pass

    # Private methods
    def _validate_data(self, data):
        """Private helper method."""
        pass

    def _calculate_internal_metrics(self):
        """Private helper method."""
        pass

    # Special methods
    def __str__(self):
        """String representation."""
        return f"DealAnalyzer(config={self.config})"
```

---

## SQL Formatting

### 1. SQL Queries
**MANDATORY:** Format SQL for readability

```sql
-- Good: Clear, formatted, readable
SELECT
    o.Id,
    o.Name,
    o.Amount,
    o.StageName,
    a.Name AS AccountName
FROM Opportunity o
INNER JOIN Account a
    ON o.AccountId = a.Id
WHERE
    o.CloseDate >= LAST_N_DAYS:365
    AND o.IsClosed = TRUE
    AND o.IsWon = TRUE
ORDER BY o.CloseDate DESC
LIMIT 1000;

-- Bad: Unformatted, hard to read
SELECT o.Id,o.Name,o.Amount,o.StageName,a.Name AS AccountName FROM Opportunity o INNER JOIN Account a ON o.AccountId=a.Id WHERE o.CloseDate>=LAST_N_DAYS:365 AND o.IsClosed=TRUE AND o.IsWon=TRUE ORDER BY o.CloseDate DESC LIMIT 1000;
```

### 2. SOQL Queries (Salesforce)
**MANDATORY:** Format SOQL consistently

```apex
// Good: Multi-line for complex queries
List<Opportunity> deals = [
    SELECT
        Id,
        Name,
        Amount,
        StageName,
        Account.Name,
        (SELECT Id, Product__c FROM OpportunityLineItems)
    FROM Opportunity
    WHERE
        CloseDate = LAST_N_DAYS:365
        AND IsClosed = TRUE
        AND IsWon = TRUE
    ORDER BY CloseDate DESC
    LIMIT 1000
];

// Acceptable: Single line for simple queries
List<Account> accounts = [SELECT Id, Name FROM Account WHERE Id = :accountId];
```

---

## JSON and Configuration Files

### 1. JSON Formatting
**MANDATORY:** Use consistent JSON formatting

```json
{
  "deal_id": "OPP-12345",
  "name": "Acme Corp - Enterprise License",
  "amount": 150000,
  "influencer_fields": {
    "decision_maker_engaged": true,
    "technical_champion": true,
    "budget_confirmed": true
  },
  "benchmarks": {
    "industry_avg": 125000,
    "percentile_75": 175000
  }
}
```

### 2. YAML Formatting
**MANDATORY:** Use consistent YAML formatting

```yaml
deal:
  id: OPP-12345
  name: Acme Corp - Enterprise License
  amount: 150000

  influencer_fields:
    decision_maker_engaged: true
    technical_champion: true
    budget_confirmed: true

  benchmarks:
    industry_avg: 125000
    percentile_75: 175000
```

---

## Git Commit Messages

### 1. Commit Message Format
**MANDATORY:** Write clear, descriptive commit messages

**Format:**
```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Test additions or changes
- `chore`: Build process or auxiliary tool changes

**Example:**
```
feat: Add benchmark calculation for deal amounts

Implemented benchmark calculation logic that computes mean, median,
and percentiles for deal amounts across different industry segments.

- Added calculate_benchmark() function
- Included unit tests
- Updated documentation

Closes #123
```

---

## Error Messages

### 1. Error Message Format
**MANDATORY:** Write clear, actionable error messages

**Good:**
```python
raise ValueError(
    f"Invalid deal amount: {amount}. "
    f"Expected positive number, got {type(amount).__name__}. "
    f"Please provide a valid numeric amount."
)
```

**Bad:**
```python
raise ValueError("Invalid amount")
```

### 2. Logging Format
**MANDATORY:** Use structured logging

```python
import logging

logger = logging.getLogger(__name__)

# Good: Structured with context
logger.info(
    "Benchmark calculation completed",
    extra={
        "deal_count": len(deals),
        "field": field_name,
        "duration_ms": duration
    }
)

# Good: Clear error with context
logger.error(
    f"Failed to fetch similar deals for opportunity {opp_id}",
    exc_info=True,
    extra={"opportunity_id": opp_id}
)
```

---

## Version Control

### 1. Semantic Versioning
**MANDATORY:** All major documents must use semantic versioning

**Format:** `v{Major}.{Minor}.{Patch}`

**Version Components:**
- **Major (v1.0.0 → v2.0.0):** Breaking changes, major rewrites, significant restructuring
- **Minor (v1.0.0 → v1.1.0):** New features, sections added, significant enhancements
- **Patch (v1.0.0 → v1.0.1):** Bug fixes, typo corrections, minor clarifications

**Examples:**
- `v1.0.0` - Initial version
- `v1.1.0` - Added new section to document
- `v1.1.1` - Fixed typo in section 3
- `v2.0.0` - Complete document restructure

**When to Version:**
- Documentation files (PRD, README, technical specs)
- Rule files (Conversation_Rules.md, etc.)
- Major configuration files
- Any document that undergoes significant changes

**Where to Add Version:**
- Document header (near title and date)
- "Last Updated" section at end of document
- Change log entries

**Example Document Header:**
```markdown
# Product Requirements Document (PRD)
## Deal Recommendation System

**Version:** v1.2.0
**Date Created:** 2026-01-02
**Last Updated:** 2026-01-02 3:45 PM
**Status:** Active
```

**Version Update Guidelines:**
- Initial document creation: v1.0.0
- Each subsequent major change: increment appropriate component
- Document version in change log when updating
- Keep version history in change log or document footer

**What NOT to Version:**
- Conversation logs (continuous, not versioned)
- Change logs themselves (continuous, not versioned)
- Temporary files
- Data files (JSON, CSV exports)

---

## Best Practices

### DO:
✅ Use consistent indentation and spacing
✅ Follow language-specific conventions
✅ Write self-documenting code with clear names
✅ Add comments for complex logic
✅ Keep functions and files focused
✅ Format SQL and JSON consistently
✅ Write descriptive commit messages
✅ Use meaningful variable names
✅ Organize imports logically
✅ Structure files consistently

### DON'T:
❌ Mix tabs and spaces
❌ Use single-letter variable names (except i, j, k in loops)
❌ Write overly long lines
❌ Create massive functions or classes
❌ Skip documentation for public APIs
❌ Use ambiguous or misleading names
❌ Commit unformatted code
❌ Write vague commit messages
❌ Mix different naming conventions
❌ Nest code more than 4 levels deep

---

## Code Review Checklist

Before submitting code, verify:
- [ ] Follows naming conventions
- [ ] Consistent indentation and formatting
- [ ] Functions are appropriately sized
- [ ] Complex logic has comments
- [ ] Documentation is complete
- [ ] No trailing whitespace
- [ ] Line length within limits
- [ ] Imports organized correctly
- [ ] File structure follows standards
- [ ] Commit messages are descriptive

---

## Last Updated
**Date:** 2026-01-02 10:00 AM
**Version:** v1.1.0
**Updated By:** Claude
**Reason:** Added version control and semantic versioning standards
