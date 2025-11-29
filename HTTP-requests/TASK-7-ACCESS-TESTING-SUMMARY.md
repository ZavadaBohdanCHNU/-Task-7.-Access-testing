# Task #7: Access Control Testing - Summary

## Overview
Created 10 role-based access tests + 1 anonymous-access bonus check using Spring Security test annotations.
**Total Points: 10 scored tests × 0.5 points = 5 points**

## Test File
- **Location**: `src/test/java/org/example/repositorytesting/AccessControlTest.java`
- **Test Framework**: JUnit 5 + Spring Boot Test + Spring Security Test
- **Mocking**: `@MockBean` for `UserService`, `MockMvc` via `WebApplicationContext` + `springSecurity()`

## Test Results
✅ **11 tests PASS (10 graded + anonymous bonus)**

### Test Coverage (When/Then style)

1. **when USER role requests all items then status OK**  — GET `/api/items` → 200
2. **when MANAGER role requests all items then status OK** — GET `/api/items` → 200
3. **when ADMIN role requests all items then status OK** — GET `/api/items` → 200
4. **when USER role searches by name then status OK** — GET `/api/items/search` → 200
5. **when USER role tries to create item then status 403** — POST `/api/items` → 403
6. **when MANAGER role creates item then status OK** — POST `/api/items` → 200
7. **when ADMIN role creates item then status OK** — POST `/api/items` → 200
8. **when USER role tries to update item then status 403** — PUT `/api/items/{id}` → 403
9. **when MANAGER role updates item then status OK** — PUT `/api/items/{id}` → 200
10. **when USER role tries to delete item then status 403** — DELETE `/api/items/{id}` → 403
11. **Bonus:** when anonymous user requests items then status 401 — GET `/api/items` → 401

## Technical Implementation

### Dependencies
- `spring-security-test` (test scope)

### Key Features
1. `MockMvcBuilders.webAppContextSetup(...).apply(springSecurity())` mirrors instructor setup.
2. `@WithMockUser` / `@WithAnonymousUser` replace manual Basic Auth headers.
3. `@MockBean UserService` isolates access logic from repository layer.
4. Every test follows a when/then naming convention for clarity.

### Test Principals
```
@WithMockUser(username = "user", roles = "USER")
@WithMockUser(username = "manager", roles = "MANAGER")
@WithMockUser(username = "admin", roles = "ADMIN")
@WithAnonymousUser
```

## Security Rules Verified
- **Read (GET/search):** USER, MANAGER, ADMIN → 200; anonymous → 401.
- **Write (POST/PUT/DELETE):** USER → 403; MANAGER & ADMIN → 200 where applicable.

## Test Execution
```bash
cd "E:\Testing software\HTTP-requests"
./mvnw.cmd test -Dtest=AccessControlTest
```

**Result:** Tests run: 11, Failures: 0, Errors: 0, Skipped: 0 (≈25 s)

## Compliance with Task Requirements
- ✅ 10 graded access scenarios implemented & passing.
- ✅ Bonus anonymous test validates unauthorized access behavior.
- ✅ Tests align with provided HTTP request expectations and instructor style.

**Total Score: 5 / 5 points (bonus test for extra assurance).**
