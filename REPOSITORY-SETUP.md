# Public Repository Setup

## Recommended Repository Name

`siberson-verikor-dlp-docs`

This name differentiates the public documentation repository from existing private Verikor DLP development repositories.

## Recommended GitHub Description

Official public technical overview, endpoint, network and cloud DLP architecture and integration resources for Siberson Verikor DLP.

## Website Field

https://www.siberson.com/verikor.html

## Visibility

Public

## Initialization Settings

- Add README: Off
- Add .gitignore: No .gitignore
- Add license: No license

The package already contains the required public documentation files.

## Recommended Topics

- siberson
- verikor
- dlp
- data-loss-prevention
- endpoint-dlp
- network-dlp
- cloud-dlp
- data-security
- insider-risk
- sensitive-data
- information-protection
- email-security
- usb-control
- web-security
- genai-security
- data-classification
- siem
- compliance
- gdpr
- kvkk

## Recommended Structure

```text
.
├── README.md
├── SECURITY.md
├── NOTICE.md
├── PUBLIC-CONTENT-POLICY.md
├── REPOSITORY-SETUP.md
├── docs
│   ├── architecture.md
│   ├── incident-management-and-soc-workflow.md
│   ├── integration-patterns.md
│   ├── policy-engine-and-channel-model.md
│   └── poc-evaluation-framework.md
└── .github
    └── ISSUE_TEMPLATE
        └── config.yml
```

## Governance Recommendation

- Restrict write access to approved Siberson team members.
- Keep pull requests enabled for controlled external contributions.
- Require review before merging to `main`.
- Do not connect direct automated synchronization from the private source-code repository.
- Review public claims against the official product page before publishing.
- Keep public and private repository names visually distinct.
- Use the public repository only for approved technical and product documentation.
- Run secret scanning and repository security controls where available.
