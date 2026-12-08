# Tre Dean
### Senior Security Engineer | Identity and Access Management

My current work focuses on **Okta engineering and Passwordstate administration**, including authentication, application access, platform operations, and troubleshooting.

This GitHub portfolio organizes my IAM projects around business problems: secure application access, dependable federation, phishing-resistant authentication, and protecting application sessions.

## Featured IAM projects

### 01 · Okta SSO and MFA
**Business problem:** Applications need consistent access controls without making everyday sign-in unnecessarily difficult.

**Solution design:** Centralize application sign-in through Okta, scope access through assignments, and validate authentication policies before rollout. Treat provisioning and deprovisioning as separate controls with their own tests.

**Engineering focus:** Application onboarding · MFA policy evaluation · lifecycle controls · rollback planning

**Evidence available:** Documented engineering approach and validation criteria. Implementation scripts and observed test results are pending.

[Explore the Okta SSO and MFA project →](https://github.com/TechwTre/Okta-MFA-SSO)

### 02 · Identity Federation and SSO
**Business problem:** Broken trust configuration can prevent employees from accessing business applications and create difficult-to-diagnose outages.

**Solution design:** Make the trust relationship explicit: issuer, audience, endpoints, certificates, attributes, and request correlation. Separate SAML federation, OIDC user sign-in, and service authorization.

**Engineering focus:** SAML trust · OIDC flows · certificate dependencies · sign-in troubleshooting

**Evidence available:** Protocol design notes and planned failure scenarios. Reproducible configuration and captured results are pending.

[Explore the Federation and SSO project →](https://github.com/TechwTre/ID-Federation-SSO)

### 03 · Passwordless Authentication
**Business problem:** Organizations need to reduce exposure to credential phishing while preserving usable enrollment and recovery.

**Solution design:** Evaluate FIDO2/WebAuthn against application assurance requirements, including user verification, lost-device recovery, and enrollment controls. Distinguish passwordless convenience from phishing resistance.

**Engineering focus:** WebAuthn · authenticator enrollment · recovery paths · authentication assurance

**Evidence available:** Design approach and acceptance criteria. Tenant configuration and enrollment/recovery test evidence are pending.

[Explore the Passwordless Authentication project →](https://github.com/TechwTre/Passwordless-Auth)

### 04 · OAuth 2.0 and OpenID Connect
**Business problem:** Application integrations need secure sign-in and token handling across client, identity provider, and API boundaries.

**Solution design:** Use Authorization Code with PKCE through a maintained library, validate tokens, and test rejection paths for invalid redirects, expired tokens, and incorrect audiences.

**Engineering focus:** OAuth 2.0 · OIDC · PKCE · token validation · negative testing

**Evidence available:** Security design and planned test cases. Runnable application code and execution results are pending.

[Explore the OAuth 2.0 and OIDC project →](https://github.com/TechwTre/OAuth2-OpenID-Connect)

## How the projects connect

```mermaid
flowchart LR
    U[Workforce user] --> A[Authentication and MFA]
    A --> F[Federation and application sign-in]
    F --> B[Business application]
    B --> T[API authorization and token validation]
    R[Enrollment and recovery controls] --> A
```

*Conceptual relationship between project topics, not a deployed architecture.*

## Professional focus

My day-to-day specialization is Okta and Passwordstate. The public repositories above currently document solution designs and lab plans; they do not claim production deployments or measured business outcomes.

For each implemented lab, the evidence target is a reproducible configuration, positive and negative test results, troubleshooting notes, and a rollback or cleanup procedure. Business benefits remain objectives until results support them.

[LinkedIn](https://www.linkedin.com/in/trevisdean/) · Open to relevant IAM engineering roles and project conversations
