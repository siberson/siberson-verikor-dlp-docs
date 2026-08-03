# Public Content Policy

## Purpose

This policy separates this public documentation repository from Siberson's private Verikor DLP development and engineering repositories.

## Content Allowed in This Repository

- Approved product descriptions
- Public feature summaries
- High-level DLP architecture concepts
- Public policy and channel models
- Public incident-management concepts
- Public integration patterns
- Evaluation and POC guidance
- Links to official Siberson resources
- Public diagrams that do not disclose internal implementation details
- Sanitized examples approved for external use

## Content Prohibited in This Repository

Do not commit:

- Proprietary source code
- Private repository files
- Internal detection logic
- Production policy schemas
- Real DLP incidents
- Customer names without explicit approval
- Customer-specific policies or reports
- Credentials, tokens, certificates or secrets
- Internal package, service or agent names not approved for publication
- Internal IP addresses, hostnames or network diagrams
- Detailed customer deployment topology
- Internal API schemas not approved for publication
- Build, release or CI/CD secrets
- Security vulnerabilities or exploit details
- Internal issue references
- Unreleased roadmap information
- Pricing or commercial documents not approved for public distribution
- Confidential partner or reseller material
- Unredacted logs, screenshots or incident evidence

## Publication Review

Before merging content into the public repository:

1. Confirm that the material is approved for public disclosure.
2. Remove customer and environment identifiers.
3. Remove credentials, tokens and operational details.
4. Confirm links point to official public Siberson resources.
5. Verify that product claims match current official documentation.
6. Use conceptual examples instead of proprietary implementation details.
7. Obtain internal review for architecture, security, detection or integration content.
8. Confirm that no real incident, policy or forensic data is present.

## Private Repository Boundary

The private Verikor DLP repository remains the authoritative location for:

- Product source code
- Internal architecture
- Detection engines
- Engineering documentation
- Build and release pipelines
- Customer-specific work
- Internal testing assets
- Development issue tracking

No automated process should copy private repository content into this public repository without an explicit review and approval gate.
