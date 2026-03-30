# API Testing Template

## Authentication Scenarios

### OAuth 2.0
| Test Case | Expected Result |
|-----------|-----------------|
| Valid authorization code exchange | Access token + refresh token returned |
| Expired authorization code | 400 Bad Request, "invalid_grant" |
| Invalid client credentials | 401 Unauthorized |
| Token refresh with valid refresh token | New access token issued |
| Token refresh with revoked refresh token | 400 Bad Request |
| Access protected resource with valid token | 200 OK, resource returned |
| Access protected resource with expired token | 401 Unauthorized, "token_expired" |
| Access protected resource with malformed token | 401 Unauthorized, "invalid_token" |

### API Key
| Test Case | Expected Result |
|-----------|-----------------|
| Request with valid API key | 200 OK |
| Request with missing API key | 401 Unauthorized |
| Request with invalid API key | 401 Unauthorized |
| Request with revoked API key | 401 Unauthorized, "key_revoked" |
| Rate limit exceeded | 429 Too Many Requests |

## CRUD Operations

### POST / Create
- [ ] Valid payload creates resource, returns 201
- [ ] Duplicate unique field returns 409 Conflict
- [ ] Missing required fields returns 400 with validation errors
- [ ] Invalid data types returns 400
- [ ] XSS/SQL injection attempts sanitized or rejected
- [ ] Request body size limit enforced

### GET / Read
- [ ] Existing resource returns 200 with full object
- [ ] Non-existent resource returns 404
- [ ] List endpoint supports pagination (limit/offset or cursor)
- [ ] List endpoint supports filtering
- [ ] List endpoint supports sorting
- [ ] Field selection (sparse fieldsets) works if implemented

### PUT/PATCH / Update
- [ ] Full update (PUT) replaces all fields
- [ ] Partial update (PATCH) modifies only provided fields
- [ ] Optimistic locking (ETag/If-Match) prevents lost updates
- [ ] Update non-existent resource returns 404
- [ ] Read-only fields ignored or return error

### DELETE
- [ ] Existing resource returns 204 or 200
- [ ] Non-existent resource returns 404 or 204 (idempotent)
- [ ] Cascading delete behavior verified
- [ ] Soft delete vs hard delete confirmed

## Error Handling
- [ ] Consistent error response format (RFC 7807 Problem Details)
- [ ] Appropriate HTTP status codes used
- [ ] Error messages don't expose sensitive info
- [ ] Request ID in error response for tracing
- [ ] Stack traces not exposed in production

## Performance
- [ ] Response time &lt; 200ms for simple queries
- [ ] Response time &lt; 500ms for complex queries
- [ ] Pagination limits prevent timeouts
- [ ] Rate limiting headers present (X-RateLimit-*)