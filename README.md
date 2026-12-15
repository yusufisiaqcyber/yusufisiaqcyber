# Hello, I'm YUSUF ISIAQ

**IAM Engineer | Identity & Access Management**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/cybernuggetz)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@cybernuggetz-iam)
[![Website](https://img.shields.io/badge/Website-0a0a0a?style=for-the-badge&logo=vercel&logoColor=white)](https://cybernuggetz.name.ng)


## Objective

Identity & Access Management in action — a hands-on showcase of SSO, OIDC, LDAP directory management, role-based access control, and self-hosted IAM infrastructure, featuring real-world lab projects built with Keycloak, OpenLDAP, Jenkins, and Docker.

---


## Certifications


| Certification | Issuer | Status | Relevance |
| --- | --- | --- | --- |
| Microsoft Certified: Identity and Access Administrator Associate (SC-300) | Microsoft | 🔄 In progress. | Entra ID, Conditional Access, identity governance, hybrid identity |
| [Google Cybersecurity Professional Certificate](https://www.coursera.org/account/accomplishments/professional-cert/CLE3QXSBCJAW) | Google / Coursera | [✅ Completed May 2024] | Security fundamentals, risk, SIEM, automation, network security, assets, threats, vulnerabilities, and incident basics |

**Applied in my labs:** the SC-300 domains map directly to my [Entra ID OIDC federation](https://github.com/yusufisiaqcyber/Federating-Jenkins-With-Entra-ID-Over-Https) and [Hybrid Cloud Identity](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation) projects, so the study and the lab work reinforce each other.

---

## Skills

| Skill | Associated Project |
|---|---|
| Identity Governance, SoD & Access Certification| [Enterprise Identity Management Platform](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform) |
| Hybrid Cloud Identity, AD Sync & AWS IAM Identity Center | [Hybrid Cloud Identity Security Implementation](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation) |
| Enterprise OIDC Federation & PKI/HTTPS | [Federating Jenkins With Entra ID Over HTTPS](https://github.com/yusufisiaqcyber/Federating-Jenkins-With-Entra-ID-Over-Https) |
| SAML 2.0 Federation, Reverse Proxy & Private CA | [SAML-Based Single Sign-On: Keycloak and Jenkins](https://github.com/yusufisiaqcyber/SAML-Based-Single-Sign-On-Keycloak-and-Jenkins) |
| Workflow Identity Federation | [Github Actions To AWS Federation with OIDC)](https://github.com/yusufisiaqcyber/GitHub-Actions-to-AWS-Federation-with-OpenID-Connect-OIDC-) |
| Multi-IdP Identity Brokerage (Entra ID, Okta & Jenkins) | [Identity Brokerage (Entra ID, Okta & Jenkins)](https://github.com/yusufisiaqcyber/Identity-Brokerage-EntraID-Okta-Jenkins) |
| OIDC Federation, RBAC & API Token Validation | [Keycloak–Jenkins OIDC Federation & Protected API](https://github.com/yusufisiaqcyber/Keycloak-Jenkins-OIDC-Federation-and-Protected-API) |
| Joiner–Mover–Leaver (JML) Lifecycle & SCIM 2.0 | [Joiner–Mover–Leaver Simulation Lab](https://github.com/yusufisiaqcyber/Joiner-Mover-Leaver-Simulation-Lab) |
| Full-Stack Portfolio Deployment | [IAM Portfolio Website](https://cybernuggetz.name.ng) |

---

## Projects

### 🏛️ Enterprise Identity Management Platform

An enterprise-grade IGA simulation that connects **HR-CSV** as the HR source of truth to **midPoint** for identity governance, provisioning into **Keycloak** and federated to downstreams; **Jenkins** over OIDC and **Nextcloud** over SAML. Covers automated role assignment by department, separation-of-duties (SoD) policy enforcement, access certification, and an AD CS-based PKI supporting secure connectivity.

**Tech:** midPoint · Keycloak · Jenkins · Nextcloud · OIDC · SAML · Nginx · Docker

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/Enterprise-Identity-Management-Platform)

---

### ☁️ Hybrid Cloud Identity Security Implementation

A hybrid identity architecture that bridges on-premises **Active Directory** with the cloud, using directory synchronization and **AWS IAM Identity Center** to deliver centralized, least-privilege access to cloud resources from a single corporate identity.

**Tech:** Active Directory · EntraID · AWS IAM Identity Center · AWS IAM · Directory Sync · Hybrid Identity

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation)

---

### 🔑 Federating Jenkins With Entra ID Over HTTPS

Direct **OIDC federation** between a Dockerized **Jenkins** instance and **Microsoft Entra ID**, secured end to end with HTTPS and a private PKI. Uses PKCE, Entra App Roles, and Jenkins' Role-Based Authorization Strategy to turn cloud identity claims into application permissions.

**Tech:** Microsoft Entra ID · Jenkins · OIDC · PKCE · App Roles · PKI/HTTPS · Docker

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/Federating-Jenkins-With-Entra-ID-Over-Https)

---

### 🧾 SAML-Based Single Sign-On: Keycloak and Jenkins

A **SAML 2.0** SSO implementation with **Keycloak** as the Identity Provider and **Jenkins** as the Service Provider, placed behind a reverse proxy with certificates issued by a private CA. Includes capturing and inspecting SAML assertions to validate attribute and group mapping.

**Tech:** Keycloak · Jenkins · SAML 2.0 · Nginx Reverse Proxy · Private CA · Docker

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/SAML-Based-Single-Sign-On-Keycloak-and-Jenkins)

---

### 🔀 Identity Brokerage (Entra ID, Okta & Jenkins)

A multi-IdP brokerage design where **Okta** acts as the broker, with **Microsoft Entra ID** federated in as the upstream identity provider and **Jenkins** as the downstream application. Covers claim mapping (email, first and last name), user provisioning, and passing Entra App Roles through Okta to drive Jenkins authorization.

**Tech:** Okta · Microsoft Entra ID · Jenkins · OIDC · Identity Brokering · Claim Mapping

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/Identity-Brokerage-EntraID-Okta-Jenkins)

---

### 🛡️ Keycloak–Jenkins OIDC Federation & Protected API

**OIDC** federation between **Keycloak** and **Jenkins** with group-based RBAC, extended with a standalone resource-server API that validates Keycloak-issued access tokens. Users federated from Active Directory log in once and use the same identity to access both Jenkins and the protected API.

**Tech:** Keycloak · Jenkins · OIDC · OAuth 2.0 · JWT Validation · RBAC · Active Directory

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/SAML-Based-Single-Sign-On-Keycloak-and-Jenkins)

---

### 🔄 Joiner–Mover–Leaver Simulation Lab

A Docker-based simulation of the full identity lifecycle. **OrangeHRM** raises HR events that a custom **FastAPI** IGA engine turns into pending identities, then emails the manager for approval. Once approved, users are provisioned into **Keycloak** and a downstream app through a **SCIM 2.0** interface.

**Tech:** FastAPI · OrangeHRM · Keycloak · SCIM 2.0 · PostgreSQL · MailHog · Docker Compose

🔗 [GitHub Repo](https://github.com/yusufisiaqcyber/Joiner-Mover-Leaver-Simulation-Lab)

---

### 🌐 IAM Portfolio Website
A full-stack portfolio site built with Next.js (Vercel), Node.js/Express (Render), and PostgreSQL (Supabase) to document and display my IAM journey publicly.

**Tech:** Next.js · Node.js · PostgreSQL · Supabase · Vercel · Render

🔗 [cybernuggetz.name.ng](https://cybernuggetz.name.ng) · [GitHub Repo](https://github.com/yusufisiaqcyber/iam-portfolio)

---

## Tools & Technologies

**Identity Platforms & Providers**

![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat&logo=keycloak&logoColor=white)
![midPoint](https://img.shields.io/badge/midPoint-1F6FB2?style=flat)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat)
![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat&logo=okta&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat)
![OpenLDAP](https://img.shields.io/badge/OpenLDAP-003366?style=flat)
![AWS IAM Identity Center](https://img.shields.io/badge/AWS%20IAM%20Identity%20Center-232F3E?style=flat)
![AWS IAM](https://img.shields.io/badge/AWS%20IAM-DD344C?style=flat)

**Protocols & Standards**

![SAML 2.0](https://img.shields.io/badge/SAML%202.0-5C2D91?style=flat)
![OIDC](https://img.shields.io/badge/OIDC-F78C40?style=flat&logo=openid&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth%202.0-3C3C3C?style=flat)
![SCIM 2.0](https://img.shields.io/badge/SCIM%202.0-2E7D32?style=flat)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

**Applications & Integrations**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?style=flat&logo=nextcloud&logoColor=white)
![OrangeHRM](https://img.shields.io/badge/OrangeHRM-F28B20?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![MailHog](https://img.shields.io/badge/MailHog-6A1B9A?style=flat)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Web Stack & Hosting**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)
