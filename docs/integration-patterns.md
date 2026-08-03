# Public Integration Patterns

## Scope

This document describes public, conceptual integration patterns for Siberson Verikor DLP.

It does not define a production API contract and does not disclose proprietary schemas, credentials, internal endpoints or customer-specific implementation details.

## Pattern 1: Veriket Classification to Verikor DLP

**Objective:** Use persistent classification labels as authoritative policy context.

Conceptual flow:

1. Siberson Veriket Data Classification applies a persistent label.
2. Verikor reads supported classification metadata.
3. The DLP policy combines the label with user, device, channel and destination.
4. Verikor applies the appropriate action.
5. The decision is recorded as an event or incident.

This approach can reduce reliance on content inference alone.

## Pattern 2: SIEM and Syslog

**Objective:** Forward DLP events and incidents to central monitoring.

Potential event categories include:

- Detection event
- Policy action
- Blocked transfer
- User justification
- Incident created
- Incident status change
- Endpoint status
- Administrative policy change

Supported destinations may include enterprise SIEM or external log-management platforms according to deployment scope.

## Pattern 3: Active Directory and LDAP

**Objective:** Use organizational identity context in DLP policy decisions.

Potential uses include:

- Department-based policy
- Group-based policy
- Role-based administration
- User lifecycle synchronization
- Exception management
- Investigation enrichment

## Pattern 4: SOAR, Ticketing and Approval

**Objective:** Connect DLP incidents with operational workflows.

A conceptual flow may include:

1. High-severity incident is created.
2. Incident is forwarded or a ticket is opened.
3. Ownership is assigned.
4. Business, legal or compliance review is requested.
5. Containment or remediation is completed.
6. Outcome is written back or documented.

## Pattern 5: Endpoint Deployment Systems

Endpoint agents may be distributed through supported enterprise software-management methods such as:

- Group Policy
- SCCM
- MDM
- Manual installation
- Approved software-distribution tooling

Deployment planning should include version control, staged rollout, rollback and health monitoring.

## Pattern 6: Data Discovery to DLP

**Objective:** Use sensitive-data discovery findings to prioritize DLP coverage.

Conceptual flow:

1. Veriket Data Discovery identifies sensitive-data locations and types.
2. Security teams validate business ownership and permitted movement.
3. Verikor policies are configured for the highest-risk channels and users.
4. Incident trends are compared with discovery risk.
5. Policies are tuned according to observed behavior.

## Pattern 7: Web Service Integration

Integration planning should define:

- Business objective
- Authentication and authorization
- Approved operations
- Data minimization
- Error handling
- Logging and monitoring
- Credential lifecycle
- Environment separation
- Version and change management

## Official References

- Product: https://www.siberson.com/verikor.html
- Documentation: https://www.siberson.com/docs/verikor-dlp/
- Marketplace: https://marketplace.microsoft.com/en-us/product/siberson.verikor-data-loss-prevention?tab=Overview
- DLP Test Tool: https://www.siberson.com/dlp-test.html
- Contact: https://www.siberson.com/contact.html
