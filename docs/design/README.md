# Design Documents

This directory contains detailed design documents for feature implementation.

## What are Design Documents?

Design documents describe **how a feature or system will be built**. Each design
document includes:

- **Overview**: What is being designed and why
- **Goals and Non-Goals**: Scope boundaries
- **Detailed Design**: Architecture, APIs, data models
- **Testing Strategy**: How the design will be validated
- **Migration Plan**: How to roll out the changes

## Creating a New Design Document

```bash
docz create design "Your Design Title"
```

## Design Status

- **Draft**: Initial draft, still being written
- **In Review**: Ready for review and feedback
- **Approved**: Approved and ready for implementation
- **Implemented**: Design has been fully implemented
- **Abandoned**: Design was not pursued

<!-- BEGIN DOCZ AUTO-GENERATED -->
## All DESIGNs

| ID | Title | Status | Date | Author | Link |
|----|-------|--------|------|--------|------|
| DESIGN-0001 | rfc-api HTTP server: Go + net/http structure | Implemented | 2026-04-19 | Donald Gifford | [0001-rfc-api-http-server-go-net-http-structure.md](0001-rfc-api-http-server-go-net-http-structure.md) |
| DESIGN-0002 | DocumentType: extensibility for multiple content types | Implemented | 2026-04-19 | Donald Gifford | [0002-documenttype-extensibility-for-multiple-content-types.md](0002-documenttype-extensibility-for-multiple-content-types.md) |
| DESIGN-0003 | listDocs filter and sort query parameter contract | Draft | 2026-05-12 | Donald Gifford | [0003-listdocs-filter-and-sort-query-parameter-contract.md](0003-listdocs-filter-and-sort-query-parameter-contract.md) |
| DESIGN-0004 | RFC status sync via PR labels and docz CLI | Draft | 2026-05-31 | Donald Gifford | [0004-rfc-status-sync-via-pr-labels-and-docz-cli.md](0004-rfc-status-sync-via-pr-labels-and-docz-cli.md) |
<!-- END DOCZ AUTO-GENERATED -->
