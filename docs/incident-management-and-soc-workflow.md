# Incident Management and SOC Workflow

## Purpose

DLP alerts become valuable when they are converted into consistent, reviewable and measurable incidents.

This document provides a public framework for incident operations.

It does not expose proprietary schemas, customer incidents or internal workflows.

## Incident Context

A useful incident record may include:

- Policy
- Detection rule
- Severity
- Data type
- Classification
- User
- Department
- Endpoint
- Device
- Channel
- Application
- Source
- Destination
- Timestamp
- Action taken
- User justification
- Event history
- Analyst notes
- Assignment and status

## Conceptual Workflow

```mermaid
flowchart LR
    A[Policy event] --> B[Incident created]
    B --> C[Initial triage]
    C --> D{Valid risk?}
    D -->|No| E[Close or tune policy]
    D -->|Yes| F[Assign and investigate]
    F --> G[Contain or remediate]
    G --> H[Document outcome]
    H --> I[Report and improve policy]
```

## Triage Questions

An analyst can evaluate:

- Was sensitive data genuinely present?
- Was the user authorized?
- Was the destination approved?
- Was the action accidental or intentional?
- Was the transfer blocked?
- Is additional containment required?
- Does the incident involve regulated information?
- Is legal, HR, compliance or management review required?
- Is the policy too broad or too narrow?
- Is this event part of a larger pattern?

## Suggested Status Model

- New
- Under review
- Assigned
- Waiting for business owner
- Contained
- Remediated
- Closed as confirmed
- Closed as false positive
- Accepted risk
- Escalated

## Severity Considerations

### Critical

- High-sensitivity data
- Confirmed external exposure
- Large volume
- Privileged user
- Repeated or deliberate activity
- Restricted destination

### High

- Sensitive data movement
- Blocked but intentional behavior suspected
- Repeated policy violations
- Intellectual-property risk

### Medium

- Valid detection with limited exposure
- User mistake
- Controlled destination
- Review required

### Low

- Informational event
- Policy-tuning candidate
- Low-confidence match
- Approved business scenario

## SOC and SIEM Integration

Potential integration outcomes include:

- Event forwarding
- Incident enrichment
- Correlation with endpoint, identity or network telemetry
- Ticket creation
- Automated assignment
- Escalation
- Reporting
- Audit evidence retention

Exact fields and transport methods depend on product version and supported integration scope.

## Metrics

Useful operational metrics may include:

- Incidents by channel
- Incidents by data type
- Blocked versus allowed events
- False-positive rate
- Time to triage
- Time to resolution
- Repeat users or destinations
- Policy effectiveness
- User-justification outcomes
- Incident volume before and after tuning

## Governance Notice

DLP incident handling should align with privacy, employment, legal and security policies. Access to incident content should be limited to authorized personnel.
