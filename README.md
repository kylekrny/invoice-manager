# Enterprise Invoice Manager (Pluggable Backend Architecture)

An architectural framework demonstrating how a decoupled, contract-first frontend dashboard can interface seamlessly with entirely different enterprise backend environments. 

This project simulates taking fragmented, unstructured operational data and normalizing it into a relational PostgreSQL database, featuring an interactive, spreadsheet-style invoice data view.

## Architectural Layout

/api-spec          --> TypeSpec definition acting as the single source of truth (compiles to OpenAPI v3)
/frontend          --> Vue.js SPA dashboard (Strictly decoupled UI engine)
/backend-php        --> PHP implementation pointing to PostgreSQL (Targeting Aerospace/Manufacturing stacks)

## The Pluggable Concept

Because the frontend engine and backend servers communicate strictly via the API contract maintained in `/api-spec`, the entire server infrastructure can be hot-swapped. Switching the operational backend from PHP to C# ASP.NET Core requires zero modifications to the presentation layer—only a transition of the environment variable endpoint.

## Core Relational Schema

To eliminate data duplication and enforce strict transactional integrity, data is normalized across three relational tables in PostgreSQL:

*   **`clients`**: Primary company records, billing information, and metadata.
*   **`invoices`**: Unique operational records bound to a client via foreign key relationships (`client_id`), managing totals, dates, and payment statuses.
*   **`invoice_items`**: Line-item granular details linked explicitly to parent invoices (`invoice_id`), isolating polymorphic service or product entries.
