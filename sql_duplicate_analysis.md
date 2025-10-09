# SQL Query Duplicate Analysis

## Issue
The query is returning duplicate rows for employee 1051758 - exactly 2 identical rows for each period of service.

## Root Causes

### 1. **Grade/Rate Values Join (Most Likely Cause)**
The joins to `PER_RATE_VALUES_F` and `PER_RATES_F` tables can cause duplicates:

```sql
AND PAAM.GRADE_ID = PGF.GRADE_ID (+)
AND PGF.GRADE_ID = PRVF.RATE_OBJECT_ID (+)
AND PRVF.RATE_OBJECT_TYPE(+) = 'GRADE'
AND PRVF.RATE_ID = PRF.RATE_ID (+)
AND PRF.RATE_ID = PRF_TL.RATE_ID (+)
```

**Problem**: A single grade can have multiple rate values (PRVF records) at the same effective date, creating a cartesian product.

### 2. **Other Potential Causes**
- Multiple records in translation tables (TL) with the same language
- Multiple phone/email/address records satisfying the date conditions
- Duplicate entries in lookup tables

## Solutions

### Solution 1: Add DISTINCT (Quick Fix)
```sql
SELECT DISTINCT
    PAPF.PERSON_NUMBER AS "Person Code",
    -- rest of columns
```
**Pros**: Simple, immediate fix
**Cons**: Doesn't address root cause, may hide other data quality issues

### Solution 2: Add ROW_NUMBER to Filter Duplicates from Rate Tables (Recommended)
Wrap the problematic rate joins in a subquery with ROW_NUMBER to get only one rate per grade:

```sql
-- Replace the current rate joins with:
LEFT JOIN (
    SELECT 
        RATE_OBJECT_ID,
        RATE_ID,
        EFFECTIVE_START_DATE,
        EFFECTIVE_END_DATE,
        ROW_NUMBER() OVER (
            PARTITION BY RATE_OBJECT_ID, EFFECTIVE_START_DATE 
            ORDER BY RATE_ID
        ) as rn
    FROM PER_RATE_VALUES_F
    WHERE RATE_OBJECT_TYPE = 'GRADE'
) PRVF ON PGF.GRADE_ID = PRVF.RATE_OBJECT_ID 
    AND POS.DATE_START BETWEEN PRVF.EFFECTIVE_START_DATE AND PRVF.EFFECTIVE_END_DATE
    AND PRVF.rn = 1
```

### Solution 3: Use MAX/MIN Aggregation on Rates
If you only need one rate value, use aggregation:

```sql
LEFT JOIN (
    SELECT 
        RATE_OBJECT_ID,
        EFFECTIVE_START_DATE,
        EFFECTIVE_END_DATE,
        MAX(RATE_ID) as RATE_ID
    FROM PER_RATE_VALUES_F
    WHERE RATE_OBJECT_TYPE = 'GRADE'
    GROUP BY RATE_OBJECT_ID, EFFECTIVE_START_DATE, EFFECTIVE_END_DATE
) PRVF ON ...
```

### Solution 4: Investigate and Add Filters
Add these diagnostic queries to identify the exact source:

```sql
-- Check for multiple rate values per grade
SELECT PGF.GRADE_ID, COUNT(*)
FROM PER_GRADES_F PGF
JOIN PER_RATE_VALUES_F PRVF ON PGF.GRADE_ID = PRVF.RATE_OBJECT_ID
WHERE PRVF.RATE_OBJECT_TYPE = 'GRADE'
  AND :POS_DATE_START BETWEEN PRVF.EFFECTIVE_START_DATE AND PRVF.EFFECTIVE_END_DATE
GROUP BY PGF.GRADE_ID
HAVING COUNT(*) > 1;

-- Check for duplicate translation records
SELECT PRF_TL.RATE_ID, PRF_TL.LANGUAGE, COUNT(*)
FROM PER_RATES_F_TL PRF_TL
WHERE PRF_TL.LANGUAGE = 'US'
GROUP BY PRF_TL.RATE_ID, PRF_TL.LANGUAGE
HAVING COUNT(*) > 1;
```

## Recommended Fix

**Best approach**: Use Solution 2 (ROW_NUMBER) for the rate-related joins. This ensures you get exactly one rate per grade while maintaining data integrity.

Additionally, you may want to add primary flag checks or row number partitioning for these tables if duplicates persist:
- `PER_EMAIL_ADDRESSES` - might have multiple work emails
- `PER_PHONES` - might have multiple phones of same type
- Address tables - might have multiple addresses of same type

## Quick Verification
After implementing the fix, verify by checking the count:
```sql
SELECT PAPF.PERSON_NUMBER, COUNT(*)
FROM [your modified query]
GROUP BY PAPF.PERSON_NUMBER
HAVING COUNT(*) > 1;
```

This should return no rows if duplicates are eliminated.
