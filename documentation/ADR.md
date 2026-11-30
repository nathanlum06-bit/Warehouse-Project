# ADR-001: One System for One Warehouse

**Status:** Accepted  
**Date:** 2026-11-29

## Context

Should the system account for multiple warehouse companies?

## Decision

The system will be designed for one warehouse company rather than supporting multiple warehouse companies within the same system.

## Alternatives Considered

- Design the system to support multiple warehouse companies so that the same solution could be sold to multiple companies.

## Rationale

Supporting only one warehouse company keeps the system simpler and is within the scope of this project.

## Consequences

### Positive

- The system can be customized for the specific warehouse company.
- The system can be changed to meet the company's specific needs without needing to support multiple companies.

### Negative

- The system cannot directly support multiple warehouse companies.
- The same solution would require additional changes to support another company.

# ADR-002: SKU Numbers are Different from Supplier to Company

**Status:** Accepted  
**Date:** 2026-11-29

## Context

The supplier's SKU numbers for products are different from the warehouse company's SKU numbers used to identify products.

## Decision

The warehouse company will use its own SKU numbers to identify products while also accounting for the supplier's SKU numbers.

## Alternatives Considered

- Use the same SKU numbers as the supplier.

## Rationale

The decision was made based on the stakeholder's requirements.

## Consequences

### Positive

- The warehouse company has its own independent SKU numbering system.
- The company can identify products independently from the supplier's SKU system.

### Negative

- The system must keep track of both the company's SKU numbers and the supplier's SKU numbers.
- The system must maintain the relationship between the company's SKU and the corresponding supplier SKU.

# ADR-003: Routes Inside Customer

**Status:** Accepted  
**Date:** 2026-11-29

## Context

Should routes be their own feature or be included within the Customer feature?

## Decision

The implementation of routes will be included in the Customer feature.

## Alternatives Considered

- Create a separate feature for Routes.

## Rationale

I chose to include routes in the Customer feature for simplicity and to group related data and functionality together.

## Consequences

### Positive

- Simpler feature organization.
- One less feature file to manage.
- Customer and route information can be managed together.

### Negative

- Route-related functionality must be managed through the Customer feature.
- Separating route functionality later may require additional changes if route requirements become more complex.