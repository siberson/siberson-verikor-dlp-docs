# Policy Engine and Channel Model

## Purpose

A DLP policy should translate business and regulatory requirements into practical, proportionate controls.

This document provides a public, conceptual model for structuring Siberson Verikor DLP policies.

It does not disclose proprietary detection logic or internal policy schemas.

## Policy Building Blocks

A policy can conceptually combine:

### Data Identity

- Persistent classification label
- Content category
- Sensitive-data type
- Document fingerprint
- File type
- Metadata

### User and Organizational Context

- User
- Group
- Department
- Role
- Location
- Business unit

### Device and Application Context

- Managed endpoint
- Device group
- Application
- Browser
- Endpoint state
- Operational scenario

### Channel

- Email
- USB
- Printing
- Web upload
- Cloud service
- Network share
- Supported collaboration or messaging flow

### Destination

- Internal
- External
- Approved domain
- Personal service
- Trusted device
- Restricted destination

### Action

- Allow
- Audit
- Notify
- Warn
- Require justification
- Encrypt
- Block
- Generate an incident

## Conceptual Policy Example

```text
IF classification = "Confidential"
AND channel = "Email"
AND recipient = "External"
THEN require justification
AND notify security
AND create an audit event
```

A higher-risk policy could apply:

```text
IF sensitive-data-type = "Payment Card Data"
AND channel IN ["Web Upload", "USB", "Personal Email"]
AND destination NOT IN approved-destinations
THEN block
AND create high-severity incident
```

These examples are illustrative and do not represent production policy syntax.

## Channel-Specific Design

### Email

Consider:

- Internal versus external recipients
- Personal email domains
- Sensitive attachments
- Message body content
- Classification
- Recipient count
- Justification workflows

### USB and Removable Media

Consider:

- Device authorization
- User and department
- File classification
- Encryption requirement
- Read/write permissions
- Business exceptions

### Printing

Consider:

- Classification
- Printer location
- User role
- Document type
- Audit-only versus blocking
- Business-process dependency

### Web and Cloud

Consider:

- Destination domain
- SaaS category
- Web form or file upload
- Generative AI service
- Classification and content
- Approved business application
- Personal versus corporate tenant

### Network Shares

Consider:

- Source and destination
- Access scope
- Classification
- User and device
- Approved repository
- Transfer direction

## Policy Maturity Lifecycle

```mermaid
flowchart LR
    A[Business requirement] --> B[Monitor policy]
    B --> C[Validate events]
    C --> D[Tune detection and scope]
    D --> E[Warn or justify]
    E --> F[Selective block]
    F --> G[Measure effectiveness]
    G --> D
```

## Policy Quality Questions

Before enforcement, confirm:

- Is the sensitive-data definition precise?
- Is the channel in scope?
- Are approved destinations defined?
- Are user and group exceptions documented?
- Is the action proportionate?
- Is the user message understandable?
- Can the SOC investigate the resulting incident?
- Is there a rollback or emergency exception?
- Has the policy been tested with synthetic data?
- Are success metrics defined?

## Important Notice

Policies should be validated in a controlled environment before broad blocking is enabled.
