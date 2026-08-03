# POC Evaluation Framework

## Purpose

A proof of concept should validate operational value, not only prove that a pattern can be detected.

This public framework provides a structured approach to evaluating Siberson Verikor DLP.

## Recommended Scope

A representative POC may include:

- Duration: approximately 2–4 weeks
- Endpoint scope: 25–150 representative endpoints
- Departments: 2–3 business areas
- Policies: 3–5 priority use cases
- Weekly review and tuning cadence
- Agreed success criteria
- Final findings and rollout report

Actual scope should be adapted to the organization and agreed with Siberson or an authorized partner.

## Example Priority Policies

- USB and removable-media control
- Outbound email PII detection
- External cloud-upload monitoring
- Web and generative-AI data submission
- Printing of restricted documents
- Intellectual-property fingerprinting
- Classification-driven external-sharing controls

## POC Phases

### 1. Planning

Define:

- Business objectives
- Data types
- Channels
- Endpoint groups
- Stakeholders
- Success criteria
- Privacy and legal requirements

### 2. Baseline

Measure:

- Existing visibility
- Current incident awareness
- Typical data movement
- Endpoint performance
- Existing security controls

### 3. Monitor Mode

Deploy initial policies in audit or monitor mode.

Review:

- Valid detections
- False positives
- Missing context
- User and group scope
- Destination exceptions

### 4. Policy Tuning

Adjust:

- Detection rules
- Context conditions
- Severity
- Notification
- Justification
- Approved destinations
- Exceptions

### 5. Controlled Enforcement

Enable selected actions:

- Warn
- Require justification
- Encrypt
- Block
- Create high-severity incidents

### 6. Operational Validation

Validate:

- User experience
- Endpoint impact
- Incident workflow
- SIEM integration
- Reporting
- Offline operation
- Support process

### 7. Exit Report

A useful final report can document:

- Incidents detected
- Previously invisible data movement
- Channel coverage
- False-positive rate
- Policy effectiveness
- Analyst effort
- Endpoint impact
- Risks reduced
- Recommended production scope
- Estimated operational and financial value

## Suggested Success Metrics

- Time to deployment
- Number of active endpoints
- Channels validated
- Valid incidents detected
- False-positive rate
- Policy-tuning cycles
- Time per incident
- Block or justification success
- Previously unknown risks identified
- Endpoint resource impact
- User disruption
- SIEM and reporting readiness

## Synthetic Testing

Use synthetic or approved test data rather than production personal data.

The public [Siberson DLP Test Tool](https://www.siberson.com/dlp-test.html) can support controlled web-channel and detector validation.

## Governance Notice

POC activity should be authorized, documented and aligned with organizational privacy, employment, legal and security policies.
