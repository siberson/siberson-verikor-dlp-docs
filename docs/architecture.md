# Public Architecture Overview

## Purpose

This document provides a high-level, non-confidential overview of Siberson Verikor DLP.

It is intended for:

- Security architects
- SOC and incident-response teams
- Infrastructure teams
- Compliance stakeholders
- Solution partners
- Technical evaluators
- Data-security administrators

It does not contain proprietary implementation details, private source-code structure, internal detection logic, customer-specific topology or confidential sizing information.

## Logical Capability Areas

### 1. Endpoint and Channel Control

Supported architecture may include:

- Windows endpoint agents
- Email controls
- USB and removable-media controls
- Printing controls
- Web and browser controls
- Cloud and SaaS controls
- Supported network-share controls
- Offline enforcement

### 2. Content and Context Inspection

- Classification labels
- Keywords and dictionaries
- Regular expressions
- Functional validation
- OCR
- Fingerprinting
- File and metadata context
- User and group context
- Device and application context
- Destination and operational context

### 3. Policy Decision Layer

- Centralized policy definition
- Scope by user, group, role or department
- Channel-specific conditions
- Severity and action mapping
- Exceptions and approved destinations
- Justification workflows
- Policy lifecycle and tuning

### 4. Enforcement Layer

- Allow
- Audit
- Notify
- Warn
- Require justification
- Encrypt
- Block
- Create an incident

### 5. Incident and Evidence Layer

- Incident records
- User and device context
- Channel and destination
- Detection and classification context
- Action outcome
- Analyst workflow
- Audit evidence
- Reporting

### 6. Integration Layer

- Active Directory and LDAP
- SIEM and syslog
- Classification platforms
- SOAR and ticketing
- Supported APIs
- Endpoint deployment systems
- Governance workflows

## Conceptual Data Flow

```mermaid
sequenceDiagram
    participant U as User or Application
    participant E as Verikor Endpoint or Control Point
    participant P as Policy Engine
    participant I as Incident Layer
    participant S as SOC and Security Systems

    U->>E: Move, send, upload, print or copy data
    E->>P: Submit content, classification and context
    P-->>E: Return policy action
    E-->>U: Allow, warn, justify, encrypt or block
    E->>I: Record event and incident context
    I->>S: Forward approved events and evidence
```

This flow is conceptual and intentionally excludes proprietary product internals.

## Architecture Principles

- Inspect data at relevant control points
- Use classification and context to improve precision
- Apply proportionate, channel-specific controls
- Continue endpoint protection when offline
- Protect incident and audit data
- Maintain centralized governance
- Integrate with the existing security stack
- Support on-premises and SaaS deployment
- Separate policy design from incident investigation
- Preserve the boundary between public and private technical information

## Deployment Design Considerations

A production design should evaluate:

- Endpoint count
- User and group structure
- Required data channels
- Existing classification systems
- Sensitive-data types
- Remote and offline usage
- Network segmentation
- Authentication and authorization
- Endpoint deployment method
- Incident volume
- SIEM and SOC integration
- Availability and disaster recovery
- Data residency
- Audit retention
- Administrative segregation of duties
- Policy-tuning and change-management processes

For customer-specific architecture, sizing and security review, contact Siberson:

https://www.siberson.com/contact.html
