# Issues Analysis

## Summary

| Type | Critical | High | Medium | Low | Total |
|------|----------|------|--------|-----|-------|
| Product Issues | 1 | 2 | 2 | 1 | 6 |
| Code Issues | 1 | 2 | 2 | 2 | 7 |

---

## Product Issues

### [P1] Duplicate Problem Title Will Cause Migration Failure

**Severity**: Critical

**Location**: 'problems/views.py:298,382' and 'problems/models.py:58'

**Description**:
When two Polygon problems have the same title, the second migration fails with a database error. Users see a technical error message instead of a clear explanation.

**Impact**:
- Can't migrate problems with duplicate titles
- User can't see second problem migrated
- Users see confusing technical error messages

**Suggested Fix**:
1. Make slug generation unique by adding polygon_id: 'slug = slugify(f"{title}-{polygon_id}")'

---

### [P2] Data Inconsistency: Truncated Test Cases in DB vs Full in Azure

**Severity**: High

**Location**: 'problems/views.py:540-541' and 'polygon_api.py:791'

**Description**:
Test cases are cut to 260 bytes when saved to the database, but full test cases are stored in Azure. Users viewing test cases from the database see incomplete data, while systems reading from Azure see complete data.

**Impact**:
- Users see incomplete test cases when viewing from database
- Inconsistent data between what users see in DB vs what systems use from Azure

**Suggested Fix**:
Store full test cases in database in same collection or store full test cases in another collection giving reference in current using collection.

---

### [P3] Missing Validation for Empty Problem ID (Open System for user)

**Severity**: Medium

**Location**: 'problems/views.py:124,139'

**Description**:
Code checks 'if polygon_id:' but doesn't trim whitespace. Empty strings can pass and break API calls.

**Impact**:
- Users can submit empty/whitespace IDs without clear validation feedback
- Wasted time waiting for API calls that will fail

**Suggested Fix**:
Add '.strip()' and check for empty string before processing. Show clear validation message: "Please provide a valid Polygon Problem ID."

---

### [P4] No Retry in Azure Blob Deletion

**Severity**: High

**Location**: 'problems/AzureTestcase.py:83-103'

**Description**:
'empty_blob' catches exceptions and only logs them. If deletion fails, migration continues and old blobs stay in Azure.

**Impact**:
- Users see updated data in database but old data in Azure
- Systems reading from Azure get stale/incorrect test cases

**Suggested Fix**:
Apply some retries in empty_blob catch

---

### [P5] No User Interaction When Problem Has No Sample Test Cases

**Severity**: Low

**Location**: 'problems/views.py:453-477'

**Description**:
When there are 0 sample test cases, migration succeeds. Users don't know if this is expected or an error.

**Impact**:
- Users can't tell if migration worked correctly
- Uncertainty about whether missing samples are expected

**Suggested Fix**:
Show an info message: "Migration successful. No sample test cases found in Polygon for this problem."

---

### [P6] Slow Polygon API Calls Impact User Experience

**Severity**: Medium

**Location**: 'problems/polygon_api.py:351-407'

**Description**:
Sequential Polygon API calls for fetching test cases. For problems with many test cases, migration is very slow.

**Impact**:
- Slow user experience
- Long wait times during migration

**Suggested Fix**:
Use parallel requests or batch API calls to speed up migration.

---

## Code Issues

### [C1] Azure Operations Not Rolled Back on Transaction Failure

**Severity**: Critical

**Location**: 'problems/views.py:186-246'

**Description**:
Azure operations run inside 'transaction.atomic()' but Azure isn't transactional. If DB fails after Azure uploads, DB rolls back but Azure blobs stay.

**Impact**:
- DB and Azure get out of sync

**Suggested Fix**:
Move Azure ops outside transaction or add cleanup logic in exception/catch handler.

---

### [C2] Inconsistent Redis Key Patterns

**Severity**: High

**Location**: 'problems/polygon_api.py:813-839,841-886,888-941'

**Description**:
'delete_problem_test_case_cache' uses 'oj_dev_with_redis_storage_test_cases_{db_problem_id}' but store/get use 'polygon_migration_test_cases_{polygon_id}'. So, delete will not work.

**Impact**:
- Cache deletion fails
- Data Accumulation

**Suggested Fix**:
Use same key pattern everywhere.

---

### [C3] Missing Input Validation for Polygon ID Format

**Severity**: Medium

**Location**: 'problems/views.py:124,139'

**Description**:
No format validation for polygon_id. Invalid IDs cause confusing API errors.

**Impact**:
- Wasted API calls

**Suggested Fix**:
Validate polygon_id format before API calls.

---

### [C4] Hardcoded Timeout Values

**Severity**: Low

**Location**: 'problems/polygon_api.py:537'

**Description**:
Timeout is hardcoded ('timeout=30'). Can't change without editing code.

**Impact**:
- Not configurable

**Suggested Fix**:
Move timeout to Django settings.

---

### [C5] Potential Race Condition in Redis Cache Operations

**Severity**: High

**Location**: 'problems/polygon_api.py:841-886'

**Description**:
'store_test_cases_in_redis' stores test cases one by one and another process reading in between.

**Impact**:
- Cache inconsistency

**Suggested Fix**:
Use locks in storing and reading testcases in redis or store all at once.

---

### [C6] Hardcoded Redis Key Prefixes

**Severity**: Low

**Location**: 'problems/polygon_api.py:865,912'

**Description**:
Redis key prefix '"polygon_migration_test_cases_"' is hardcoded. Can't change for different environments.

**Impact**:
- Not configurable

**Suggested Fix**:
Move prefix to Django settings.

---

### [C7] Sequential Polygon API Calls Cause Performance Issues

**Severity**: Medium

**Location**: 'problems/polygon_api.py:351-407'

**Description**:
'get_all_test_cases' makes sequential API calls for each test case (2 calls per test: input and output). For 20 test cases, that's 40 sequential calls. No batching or parallelization.

**Impact**:
- Slow migration for problems with many test cases
- Poor user experience

**Suggested Fix**:
Use parallel requests or batch API calls if Polygon supports it.

---

## Edge Case Analysis

### Question 1: Empty Sample Test Cases

> A Polygon problem has **0 sample test cases** but **15 regular test cases**. What happens when you migrate this problem?

**Analysis**:

First migration: No sample test cases created. Works fine.

Re-migration after samples removed: Old sample test cases stay in database. Code only updates/creates, never deletes.

**Code**: 'views.py:453-477' - Loop updates/creates but doesn't delete old samples

---

### Question 2: Test Case Count Reduction

> A problem is migrated with **20 test cases**. Later, the problem setter removes 8 test cases on Polygon (now 12 remain). The problem is re-migrated. What happens?

**Analysis**:

Database: Still has 20 records. Only first 12 get updated. Records 13-20 stay with old data. 'test_case_count' updates to 12 but 20 records exist.

Azure: 'empty_blob()' deletes all blobs, then uploads 12 new ones. Matches Polygon.

**Problem**: DB has 20 records, Polygon and Azure have 12. Data is inconsistent.

**Code**: 'views.py:530-563' - Updates/creates but never deletes old test cases

---

### Question 3: Duplicate Problem Titles

> Two different Polygon problems have the exact same title: "Two Sum". You migrate the first one successfully. Then you try to migrate the second one. What happens?

**Analysis**:

Slug is generated from title . Slug has 'unique=True' constraint.

First problem: Creates successfully with slug.

Second problem: Tries to create with same slug. Gets error at creating problem. Transaction rolls back.

**Code**: 'views.py:298' generates slug, 'views.py:382' fails on create, 'models.py:58' has unique constraint

---

### Question 4: Data Truncation

> When test cases are saved to the database via "Migrate Test Cases to DB", some data is intentionally discarded. What data is lost? Why might this cause problems?

**Analysis**:

Test cases are cut to 260 bytes in DB ('input_data[:260]', 'output_data[:260]'). Azure stores full test cases.

**Problem**: DB has 260 bytes, Azure has full data. Same test case, different content.

**Impact**: Can't trust DB data. Apps reading from DB get incomplete test cases. No warning about truncation.

**Code**: 'views.py:540-541' truncates, 'polygon_api.py:791' uploads full data to Azure

---

## Severity Guidelines

Use these definitions when assigning severity:

| Severity | Definition | Examples |
|----------|------------|----------|
| **Critical** | System broken, security vulnerability, data loss | SQL injection, authentication bypass, data corruption |
| **High** | Major functionality broken, significant data integrity risk | Feature doesn't work, orphaned records, race conditions |
| **Medium** | Feature partially broken, poor UX, code maintainability | Missing validation, confusing errors, code duplication |
| **Low** | Minor issues, cosmetic, best practice violations | Unused imports, inconsistent formatting, missing logs |

---

## Notes

- Slug generation doesn't handle very long titles (may exceed 255 chars when slugified) or special characters don't slugify well.
- Similar code patterns for handling sample test cases and regular test cases could be refactored to reduce duplication.
- No progress indicator during long migration operations (number of testcases can be shown to user).


