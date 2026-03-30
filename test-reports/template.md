# Test Report: [Project Name] - Sprint [X]

## Executive Summary
| Metric | Value |
|--------|-------|
| Test Period | YYYY-MM-DD to YYYY-MM-DD |
| Build Version | X.Y.Z (Build ###) |
| Test Environment | Staging / Production |
| Total Test Cases | ### |
| Passed | ### (%) |
| Failed | ### (%) |
| Blocked | ### (%) |
| New Bugs Found | ## |
| Status | ✅ Pass / ⚠️ Conditional Pass / ❌ Fail |

## Test Scope
### In Scope
- [List tested features]

### Out of Scope
- [Explicitly excluded]

## Device Coverage
| Device | OS Version | Status | Notes |
|--------|-----------|--------|-------|
| iPhone 15 Pro | iOS 17.3 | ✅ Tested | Primary device |
| Samsung S24 | Android 14 | ✅ Tested | One UI 6.1 |
| Pixel 8 | Android 14 | ✅ Tested | Vanilla Android |

## Test Results by Module

### 1. [Feature Name]
| Test Case ID | Description | Status | Bug ID |
|-------------|-------------|--------|--------|
| TC-001 | User can log in with valid credentials | ✅ Pass | - |
| TC-002 | Error message displays for invalid password | ❌ Fail | BUG-015 |
| TC-003 | Biometric login works on supported devices | ✅ Pass | - |

## Critical Issues Summary
| Priority | Count | Description |
|----------|-------|-------------|
| P0 | 2 | Payment flow broken, App crash on rotation |
| P1 | 3 | Performance degradation, UI glitches |
| P2 | 5 | Minor UI inconsistencies |

## Recommendations
1. **Block release:** P0 bugs must be fixed
2. **Fix before GA:** P1 bugs in next patch
3. **Monitor:** Performance metrics in production

## Sign-off
| Role | Name | Date | Decision |
|------|------|------|----------|
| QA Lead | [Name] | YYYY-MM-DD | Conditional Pass |
| Product Manager | [Name] | YYYY-MM-DD | [Pending] |