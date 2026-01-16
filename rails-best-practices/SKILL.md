---
name: rails-best-practices
description: Ruby on Rails performance optimization guidelines. This skill should be used when writing, reviewing, or refactoring Rails code to ensure optimal performance patterns. Triggers on tasks involving Rails models, controllers, views, database queries, caching, or performance improvements.
license: MIT
metadata:
  author: myaji35
  version: "1.0.0"
---

# Rails Best Practices

Comprehensive performance optimization guide for Ruby on Rails applications. Contains 40 rules across 8 categories, prioritized by impact to guide automated refactoring and code generation.

## When to Apply

Reference these guidelines when:
- Writing new Rails models, controllers, or views
- Implementing database queries and ActiveRecord operations
- Reviewing code for performance issues (N+1 queries, etc.)
- Refactoring existing Rails code
- Optimizing page load times and database performance
- Implementing caching strategies

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Database Query Optimization | CRITICAL | `db-` |
| 2 | N+1 Query Prevention | CRITICAL | `n1-` |
| 3 | Caching Strategies | HIGH | `cache-` |
| 4 | ActiveRecord Performance | HIGH | `ar-` |
| 5 | Controller Optimization | MEDIUM | `controller-` |
| 6 | View Performance | MEDIUM | `view-` |
| 7 | Background Jobs | MEDIUM-HIGH | `job-` |
| 8 | Security & Best Practices | HIGH | `security-` |

## Quick Reference

### 1. Database Query Optimization (CRITICAL)

- `db-select-specific` - Use `select` to fetch only needed columns
- `db-pluck-vs-map` - Use `pluck` instead of `map` for single attributes
- `db-exists-vs-present` - Use `exists?` instead of `present?` for existence checks
- `db-find-each` - Use `find_each` for batch processing large datasets
- `db-counter-cache` - Use counter cache for association counts

### 2. N+1 Query Prevention (CRITICAL)

- `n1-includes` - Use `includes` to eager load associations
- `n1-preload` - Use `preload` when you don't need WHERE conditions on associations
- `n1-eager-load` - Use `eager_load` when you need LEFT OUTER JOIN
- `n1-bullet-gem` - Use Bullet gem to detect N+1 queries
- `n1-strict-loading` - Use `strict_loading` to prevent lazy loading

### 3. Caching Strategies (HIGH)

- `cache-fragment` - Use fragment caching for expensive view partials
- `cache-russian-doll` - Implement Russian Doll caching for nested resources
- `cache-low-level` - Use Rails.cache for low-level caching
- `cache-http` - Implement HTTP caching with ETags and Last-Modified
- `cache-query` - Cache expensive database queries

### 4. ActiveRecord Performance (HIGH)

- `ar-find-by-vs-where` - Use `find_by` instead of `where().first`
- `ar-update-columns` - Use `update_columns` to skip callbacks when safe
- `ar-bulk-insert` - Use `insert_all` for bulk inserts
- `ar-select-vs-pluck` - Choose between `select` and `pluck` appropriately
- `ar-readonly` - Use `readonly` for records you won't modify

### 5. Controller Optimization (MEDIUM)

- `controller-strong-params` - Always use strong parameters
- `controller-before-action` - Extract common logic to before_action
- `controller-concerns` - Use concerns for shared controller logic
- `controller-respond-to` - Use `respond_to` for multiple formats
- `controller-rescue-from` - Use `rescue_from` for exception handling

### 6. View Performance (MEDIUM)

- `view-partial-caching` - Cache expensive partials
- `view-collection-rendering` - Use collection rendering for lists
- `view-helper-methods` - Move complex logic to helper methods
- `view-avoid-queries` - Never query database directly in views
- `view-lazy-loading` - Implement lazy loading for images

### 7. Background Jobs (MEDIUM-HIGH)

- `job-sidekiq` - Use Sidekiq for background processing
- `job-idempotent` - Make jobs idempotent
- `job-retry-logic` - Implement proper retry logic
- `job-batch-processing` - Process records in batches
- `job-monitoring` - Monitor job performance and failures

### 8. Security & Best Practices (HIGH)

- `security-sql-injection` - Prevent SQL injection with parameterized queries
- `security-mass-assignment` - Protect against mass assignment
- `security-csrf` - Enable CSRF protection
- `security-secrets` - Use Rails credentials for secrets
- `security-sanitize` - Sanitize user input in views

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/db-select-specific.md
rules/n1-includes.md
rules/cache-fragment.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect code example with explanation
- Correct code example with explanation
- Additional context and references

## Full Compiled Document

For the complete guide with all rules expanded: `AGENTS.md`
