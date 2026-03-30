# SaaS Data Migration Testing Checklist

## Pre-Migration Planning

### Source Analysis
- [ ] Data volume quantified (rows, GB, documents)
- [ ] Data types cataloged (structured, unstructured, blobs)
- [ ] Data quality assessment (nulls, duplicates, orphans)
- [ ] Schema mapping documented (source → target)
- [ ] Transformation rules defined (format changes, encoding)
- [ ] Sensitive data identified (PII, encryption requirements)

### Migration Strategy
| Strategy | Use Case | Risk Level |
|----------|----------|------------|
| Big Bang | Small dataset, maintenance window | High |
| Phased | Large dataset, can split by tenant/date | Medium |
| Parallel | Zero downtime, dual-write period | Low |
| Blue/Green | Instant cutover, rollback capability | Low |

## Migration Execution

### Schema Migration
- [ ] DDL scripts version controlled
- [ ] Indexes created post-data load (performance)
- [ ] Foreign key constraints disabled during load, enabled after
- [ ] Default values set for new required columns
- [ ] Triggers disabled during migration (re-enable after)

### Data Transformation
- [ ] Character encoding handled (UTF-8 conversion)
- [ ] Date/time timezone conversion
- [ ] Decimal precision preserved (financial data)
- [ ] JSON/XML parsing validated
- [ ] File attachments transferred (checksum verified)

### Incremental Sync (if applicable)
- [ ] Change data capture (CDC) configured
- [ ] Delta detection logic tested
- [ ] Conflict resolution rules defined
- [ ] Sync lag monitoring &lt; 5 minutes target

## Validation & Verification

### Row Count Verification
```sql
-- Source
SELECT COUNT(*) FROM users WHERE tenant_id = 'abc123';
-- Target
SELECT COUNT(*) FROM users WHERE tenant_id = 'abc123';
-- Must match exactly