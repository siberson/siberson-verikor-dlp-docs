# Siberson Verikor DLP

**Official public technical overview and resource center for Siberson Verikor Data Loss Prevention.**

[Product Overview](https://www.siberson.com/verikor.html) ·
[Technical Documentation](https://www.siberson.com/docs/verikor-dlp/) ·
[Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/siberson.verikor-data-loss-prevention?tab=Overview) ·
[DLP Test Tool](https://www.siberson.com/dlp-test.html) ·
[Request a Demo](https://www.siberson.com/contact.html)

---

## Repository Scope

This is the **public documentation repository** for Siberson Verikor DLP.

It is intended to provide:

- A public Data Loss Prevention overview
- High-level endpoint, network and cloud architecture
- DLP channel and policy concepts
- Incident-management and SOC workflow guidance
- Integration patterns
- Evaluation and proof-of-concept guidance
- Links to official Siberson resources
- Searchable technical content for customers, partners and security teams

This repository does **not** contain:

- Proprietary Verikor source code
- Private product-development repositories
- Internal detection engines or rule implementations
- Customer-specific policies, incidents or configurations
- Production credentials, secrets or certificates
- Confidential deployment topology or sizing documents
- Unreleased roadmap information
- Internal support tickets or vulnerability details

> Siberson maintains separate private repositories for proprietary development and internal engineering workflows. This public repository is intentionally limited to approved, non-confidential content.

## Overview

**Siberson Verikor DLP** is an enterprise Data Loss Prevention platform designed to detect, monitor, control and block sensitive data movement across endpoints, email, web, cloud services, removable media, printing and network channels.

Verikor combines:

- Content inspection
- Classification-driven enforcement
- Context-aware policy decisions
- Multi-channel controls
- Endpoint-side OCR
- Document fingerprinting
- Incident management
- SIEM and syslog integration
- Centralized administration
- On-premises and SaaS deployment options

The platform is designed to protect sensitive information without applying unnecessary blanket restrictions to legitimate business workflows.

## Why Data Loss Prevention Matters

Sensitive data leaves through more than email and USB.

Modern data-exfiltration paths include:

- Web uploads
- Cloud storage and synchronization
- Browser-based applications
- Generative AI services
- Messaging platforms
- Removable media
- Printing
- Network shares
- Personal email and external recipients

A structured DLP program helps organizations:

- Detect accidental and intentional data leakage
- Apply policy according to sensitivity and business context
- Reduce false positives and user friction
- Control established and emerging data channels
- Support insider-risk management
- Produce audit-ready evidence
- Improve incident-response workflows
- Protect regulated data and intellectual property
- Operate consistently across office and remote environments

## Core Capabilities

| Capability | Description |
|---|---|
| Multi-channel DLP | Monitor and control email, USB, printing, web uploads, cloud activity and supported network channels. |
| Context-aware policy engine | Evaluate classification, content, user, device, application, destination, time and operational context. |
| Classification-driven enforcement | Consume persistent labels from Siberson Veriket or supported third-party classification systems. |
| Content inspection | Detect sensitive data through keywords, dictionaries, regular expressions and validation logic. |
| Endpoint-side OCR | Inspect text embedded in images and supported file formats directly on the endpoint. |
| Document fingerprinting | Identify exact or partial matches of known sensitive documents and intellectual property. |
| Channel-specific actions | Apply allow, audit, warn, require justification, encrypt, block or incident actions according to channel and risk. |
| Incident management | Consolidate policy violations into workflow-ready incidents with user, device, channel and destination context. |
| Offline enforcement | Continue policy enforcement when endpoints operate outside the corporate network. |
| SIEM and syslog integration | Forward incidents and events to central security-monitoring platforms. |
| Directory integration | Use Active Directory or LDAP context for user-, role- and group-based policy decisions. |
| Central administration | Manage policies, endpoints, incidents, resources and reporting through a centralized console. |

> Capabilities vary by edition, platform, licensed module and deployment model. Refer to the [official Verikor DLP product page](https://www.siberson.com/verikor.html) and [documentation](https://www.siberson.com/docs/verikor-dlp/) for current information.

## Conceptual DLP Workflow

```mermaid
flowchart LR
    A[User or application moves data] --> B[Verikor DLP control point]
    B --> C[Content and classification inspection]
    C --> D[Context-aware policy decision]
    D --> E[Allow or audit]
    D --> F[Warn or require justification]
    D --> G[Encrypt or block]
    E --> H[Event and audit record]
    F --> H
    G --> H
    H --> I[Incident management]
    I --> J[SIEM, SOC and compliance workflows]
```

This diagram is conceptual and does not disclose Siberson's proprietary implementation architecture.

## Protected Data Channels

A Verikor DLP deployment may cover supported channels such as:

### Email

- Outlook and supported email workflows
- External-recipient controls
- Sensitive attachment inspection
- Policy-based send decisions
- User notification and justification workflows

### Endpoint

- USB and removable media
- Printing
- Local file operations
- Offline policy enforcement
- Tamper-resistant endpoint protection

### Web and Cloud

- HTTP and HTTPS uploads
- Browser form submissions
- Cloud services
- SaaS applications
- Generative AI and browser-based tools
- Supported messaging and collaboration scenarios

### Network

- Supported SMB and network-share activity
- Network data movement
- Policy and event context for supported integrations

Channel availability depends on edition, deployment architecture and licensed capabilities.

## Detection Methods

Verikor DLP can use a combination of approved detection methods:

- Keywords and dictionaries
- Regular expressions
- Functional validation and checksum-aware detection
- Classification labels
- Document fingerprinting
- Contextual analysis
- OCR
- File and metadata context
- User and directory context
- Device, application and destination context
- Custom organizational rules

Detection policies should be tuned against representative business data and validated before broad enforcement.

## Context-Aware Enforcement

A conceptual policy decision can be represented as:

```text
Policy Decision =
    Data Sensitivity
  + Content Match
  + User and Group Context
  + Device Context
  + Application or Channel
  + Destination
  + Time and Business Scenario
```

This expression is illustrative and does not represent a production scoring formula.

See [Policy Engine and Channel Model](docs/policy-engine-and-channel-model.md) for additional public guidance.

## Policy Actions

Depending on channel, severity and organizational policy, actions may include:

- Allow
- Audit
- Notify
- Warn
- Require justification
- Encrypt
- Block
- Generate an incident
- Escalate to security or compliance teams

The objective is proportionate enforcement: strict control where required, and lower-friction monitoring where business context permits.

## Endpoint-Side OCR and Fingerprinting

Verikor DLP supports advanced detection scenarios that may include:

- Sensitive text in images
- Scanned documents
- Screenshot-based leakage
- Image-based attachments
- Known confidential documents
- Exact and partial fingerprint matches
- Intellectual-property protection
- Offline endpoint inspection

Endpoint-side processing can reduce dependency on a separate OCR server and support data-sovereignty requirements.

## Incident Management

A DLP detection becomes operationally useful when it is converted into an actionable incident.

An incident can provide context such as:

- Policy and rule
- Severity
- User and group
- Endpoint and device
- Channel
- Source
- Destination
- Classification
- Detection context
- Action taken
- Timestamp
- Analyst notes and status

See [Incident Management and SOC Workflow](docs/incident-management-and-soc-workflow.md).

## Key Use Cases

### Prevent Accidental Email Leakage

Detect confidential attachments or sensitive content sent to personal, incorrect or external recipients.

### Control USB and Printing

Apply targeted controls based on content, classification, user and business need rather than disabling the entire channel.

### Protect Web and Generative AI Workflows

Inspect sensitive text and files submitted to web applications and AI services, then allow, warn or block according to policy.

### Protect Intellectual Property

Use content inspection, classification and document fingerprinting to control movement of engineering documents, source code and proprietary information.

### Support Insider-Risk Programs

Identify unusual or prohibited data movement while maintaining traceable enforcement and review workflows.

### Reduce DLP False Positives

Combine authoritative classification labels and contextual signals instead of relying on isolated pattern matches.

### Support Audit and Compliance

Produce traceable policy decisions, incidents and evidence for security and regulatory assessment.

### Operate Beyond the Corporate Network

Continue endpoint policy enforcement and retain events while devices are remote or temporarily disconnected.

## Compliance Alignment

Verikor DLP can support data-protection, monitoring, enforcement and audit programs associated with:

- KVKK
- GDPR
- ISO/IEC 27001
- PCI DSS
- SOX
- HIPAA
- NIS2
- Sector-specific security and privacy requirements

Technology alone does not establish compliance. Organizations should map product controls to applicable laws, standards, risk models and operating procedures.

## Security and Data Sovereignty

A DLP platform processes sensitive context and should itself be governed as a security-critical system.

Enterprise design considerations may include:

- On-premises deployment
- SaaS deployment
- Role-based administration
- Active Directory and LDAP integration
- Encryption in transit and at rest
- Endpoint policy caching
- Buffered event logging
- Segregation of duties
- Tamper resistance
- Data-residency planning
- Multi-tenant operation in supported editions
- Controlled incident access
- Audit retention

Detailed security architecture should be validated through official Siberson channels.

## Integration Model

Verikor DLP can integrate with:

- Siberson Veriket Data Classification
- Supported third-party classification systems
- Active Directory and LDAP
- SIEM platforms
- Syslog
- SOAR and incident workflows
- Ticketing and approval processes
- Endpoint deployment tools
- Supported web-service interfaces
- Data discovery and governance workflows

See [Public Integration Patterns](docs/integration-patterns.md) for a non-confidential overview.

## Deployment Models

Verikor DLP supports enterprise scenarios that may include:

- On-premises deployment
- SaaS delivery
- MSSP and multi-tenant delivery in supported editions
- Centralized management
- Windows endpoint enforcement
- Remote and offline endpoint operation
- GPO, SCCM, MDM or manual endpoint deployment
- Central incident and policy management

Detailed topology, sizing, ports, prerequisites and security configuration are provided through the official documentation and technical-assessment process.

## Evaluation and Proof of Concept

A structured Verikor DLP evaluation can include:

1. Priority business risks and data types
2. Representative endpoint and department scope
3. Baseline data-movement visibility
4. Three to five priority DLP policies
5. Email, USB, web or cloud-channel validation
6. Detection and classification testing
7. False-positive review
8. User-notification and justification workflows
9. Incident triage and SIEM integration
10. Endpoint performance assessment
11. Success metrics
12. Production rollout plan

See [POC Evaluation Framework](docs/poc-evaluation-framework.md).

To arrange a technical assessment, demonstration or proof of concept, use the [Siberson contact page](https://www.siberson.com/contact.html).

## Official Resources

- [Siberson Verikor DLP Product Page](https://www.siberson.com/verikor.html)
- [Official Verikor DLP Documentation](https://www.siberson.com/docs/verikor-dlp/)
- [Getting Started Guide](https://www.siberson.com/docs/verikor-dlp/getting-started-guide.html)
- [Microsoft Marketplace Listing](https://marketplace.microsoft.com/en-us/product/siberson.verikor-data-loss-prevention?tab=Overview)
- [DLP Test Tool](https://www.siberson.com/dlp-test.html)
- [Siberson Data Security Platform](https://www.siberson.com/)
- [Contact and Demo Request](https://www.siberson.com/contact.html)

## Public Content Governance

Before publishing a change, review [PUBLIC-CONTENT-POLICY.md](PUBLIC-CONTENT-POLICY.md).

Do not commit private repository content, proprietary source code, customer policies, real incidents, internal detection rules, credentials, detailed deployment diagrams or non-public product information.

## Security

Do not disclose suspected vulnerabilities through public GitHub issues.

Follow [SECURITY.md](SECURITY.md) and use Siberson's official support or contact channels.

## Intellectual Property

Siberson, Verikor, Veriket, Verifim and associated product names, logos and marks are proprietary assets of Siberson.

This repository is provided for public technical information and product evaluation. It does not grant access to, or licensing rights for, Siberson's proprietary software, private source-code repositories, detection engines, policy implementations or internal engineering assets.

---

## About Siberson

[Siberson](https://www.siberson.com/) develops enterprise data security technologies for discovering, classifying, protecting and monitoring sensitive information across endpoints, business applications and data infrastructure.

**Discover. Classify. Prevent. Prove.**
