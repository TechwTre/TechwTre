# Hi, I'm Tre 👋 
### Senior Security Engineer | Identity and Access Management

I focus on **Okta engineering**, authentication, application access, platform operations, and troubleshooting. My projects explore secure access, dependable federation, phishing resistance, and application session security.

## 📂 Featured IAM projects

- **[Okta SSO & MFA](https://github.com/TechwTre/Okta-MFA-SSO)**  
  Consistent application access with practical sign-in controls. Centralize SSO, scope assignments, validate MFA policies, and test provisioning/deprovisioning separately.  
  *Focus: onboarding · policy evaluation · lifecycle controls · rollback planning*

- **[Identity Federation & SSO](https://github.com/TechwTre/ID-Federation-SSO)**  
  Diagnose access outages through explicit trust configuration: issuer, audience, endpoints, certificates, attributes, and request correlation. Separate SAML federation, OIDC sign-in, and service authorization.  
  *Focus: SAML trust · OIDC flows · certificate dependencies · troubleshooting*

- **[Passwordless Authentication](https://github.com/TechwTre/Passwordless-Auth)**  
  Reduce credential-phishing exposure while preserving usable enrollment and recovery. Evaluate FIDO2/WebAuthn, user verification, lost-device recovery, and enrollment controls against application assurance needs.  
  *Focus: WebAuthn · recovery paths · authentication assurance · passwordless vs. phishing resistance*

- **[OAuth 2.0 & OpenID Connect](https://github.com/TechwTre/OAuth2-OpenID-Connect)**  
  Protect sign-in and token handling across client, identity provider, and API boundaries. Use Authorization Code with PKCE through maintained libraries; test invalid redirects, expired tokens, and incorrect audiences.  
  *Focus: OAuth 2.0 · OIDC · PKCE · token validation · negative testing*

<details>
<summary><strong>Project evidence and validation</strong></summary>

These repositories currently contain solution designs and lab plans. Production deployments and measured business outcomes are not claimed.

| Project | Available | Evidence to add |
|---|---|---|
| Okta SSO & MFA | Engineering approach and validation criteria | Implementation scripts and observed results |
| Federation & SSO | Protocol notes and failure scenarios | Reproducible configuration and captured results |
| Passwordless | Design approach and acceptance criteria | Tenant configuration and enrollment/recovery tests |
| OAuth 2.0 & OIDC | Security design and test cases | Runnable application and execution results |

Each implemented lab should include reproducible configuration, positive and negative test results, troubleshooting notes, and rollback or cleanup steps. Business benefits remain objectives until results support them.

</details>

<details>
<summary><strong>How the projects connect</strong></summary>

```mermaid
flowchart LR
    U[Workforce user] --> A[Authentication and MFA]
    A --> F[Federation and application sign-in]
    F --> B[Business application]
    B --> T[API authorization and token validation]
    R[Enrollment and recovery controls] --> A
```

*Conceptual relationship between project topics, not a deployed architecture.*

</details>

## 📲 Connect

[LinkedIn](https://www.linkedin.com/in/trevisdean/) · Open to relevant IAM engineering roles and project conversations
