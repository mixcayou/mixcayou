# Marc-Arthur Samuel Dalus

**Founder · Senior Software Engineer · UX Architect at Cobinar**

I am Marc-Arthur Samuel Dalus, a software engineer and founder focused on building secure, scalable, and developer-oriented technology.

As the founder of **Cobinar**, I work across infrastructure engineering, security-first CDN architecture, identity and authentication systems, native desktop software, and digital product development. My work combines backend architecture, systems programming, interface engineering, and UX architecture, with an emphasis on building reliable technology that remains accessible to developers.

My primary focus is developing interconnected software infrastructure and tools that simplify how developers build, deploy, authenticate, communicate, and manage applications.

- **Location:** United States of America
- **Organization:** [Cobinar](https://cobinar.com)
- **Position:** Founder, Senior Software Engineer & UX Architect
- **GitHub:** [@mixcayou](https://github.com/mixcayou)

---

## About Cobinar

[Cobinar](https://cobinar.com) is the technology company I founded, focused on developing infrastructure, developer tools, authentication services, and software platforms.

The broader objective is to create an interconnected developer ecosystem where essential application infrastructure can be accessed through cohesive services, APIs, and native tools.

My work at Cobinar encompasses several engineering areas:

- **Infrastructure & CDN Architecture:** Edge computing, static hosting, object storage, document databases, tunnels, and secure infrastructure services.
- **Identity & Authentication:** Centralized identity, mobile account selection, cross-application authentication, and developer-facing authentication integration.
- **Developer Tooling:** Command-line utilities and deployment workflows designed to simplify interaction with infrastructure.
- **Native Software:** C++ desktop applications and Chromium-based browser development.
- **Communication Infrastructure:** Email delivery, webmail, developer APIs, and cloud-based email management.
- **UX Architecture:** Minimalist interface structures, interaction design, and consistent experiences across applications.

## Selected Projects

### 01. Dalus — Cobinar Developer CLI

[GitHub Repository](https://github.com/Cobinar/dalus) · [npm Package](https://www.npmjs.com/package/@cobinar/dalus)

[![npm version](https://img.shields.io/npm/v/@cobinar/dalus?style=flat-square)](https://www.npmjs.com/package/@cobinar/dalus)

**Dalus** is Cobinar's command-line deployment tool, designed as the developer-facing interface to its infrastructure platform.

Inspired by the workflow of Cloudflare Wrangler, Dalus aims to provide developers with a unified CLI for interacting with Cobinar's infrastructure services without leaving their terminal.

Instead of requiring developers to manage individual infrastructure services through disconnected interfaces, Dalus brings deployment and management workflows into a single command-line environment.

**Infrastructure targets**

| Service | Purpose |
|---|---|
| Edge Compute | Deploy and manage applications at the edge |
| Static Hosting | Publish and manage static applications |
| Object Storage | Work with application assets and stored objects |
| Document DB | Interact with document-oriented database services |
| Tunnels | Establish connectivity between environments |
| Vault | Access infrastructure secrets and secure storage capabilities |

**Installation**

```bash
npm install -g @cobinar/dalus
```

**Project objectives**

- Unified command-line access to Cobinar infrastructure.
- Developer-friendly deployment workflows.
- Consistent tooling across infrastructure services.
- Reduced dependence on separate web dashboards.
- Integration with Cobinar's broader developer ecosystem.

**Repository:** [Cobinar/dalus](https://github.com/Cobinar/dalus)

**Package:** [@cobinar/dalus](https://www.npmjs.com/package/@cobinar/dalus)

---

### 02. Cobinar Auth — Cross-Application Identity

[npm Package](https://www.npmjs.com/package/@cobinar/auth)

[![npm version](https://img.shields.io/npm/v/@cobinar/auth?style=flat-square)](https://www.npmjs.com/package/@cobinar/auth)

**Cobinar Auth** is Cobinar's authentication initiative, designed to provide reusable identity and sign-in experiences across applications.

Its goal is to make authentication more cohesive throughout the Cobinar ecosystem, particularly when users already have an authenticated account on another Cobinar application or device.

Rather than treating every application as an isolated login environment, Cobinar Auth aims to establish a shared account-selection and authentication experience.

#### Mobile Authentication

The mobile SDK focuses on a native account-picker experience similar to Google's native account selection.

The intended interaction is straightforward:

1. A user opens a Cobinar application.
2. The application requests available Cobinar accounts.
3. The native account picker displays accounts already signed in through other Cobinar applications.
4. The user selects an existing account.
5. Authentication proceeds without requiring another password entry or repeating the normal two-factor authentication flow.

**Platform implementation**

| Platform | Implementation status |
|---|---|
| iOS | End-to-end account-selection flow implemented |
| Android | Graceful placeholder implementation; native AccountManager integration pending |

The Android implementation currently returns an empty account list (`no accounts yet`) rather than crashing or presenting a nonfunctional account-selection interface.

Native Android account integration is scheduled for phase 3 of the implementation plan described in `cobinar-accounts-bridge-brief.md`, under section 12.

The objective is to integrate Android's AccountManager authenticator infrastructure for device-wide account availability.

#### Web Authentication

**Authentication platform:** [authentication.cobinar.com](https://authentication.cobinar.com)

**Developer dashboard:** [dash.cobinar.com](https://dash.cobinar.com)

Cobinar's web authentication platform is intended for developers who want to integrate Cobinar as an identity provider into their applications.

The objective is to offer a centralized authentication experience similar in concept to Sign in with Google, rather than limiting integration to a basic email-and-password login form.

The developer-facing environment provides the starting point for integrating Cobinar authentication into third-party applications.

**Core objectives**

- Shared identity across Cobinar applications.
- Native mobile account selection.
- Reusable authentication integration for web applications.
- Developer-facing application management.
- Consistent sign-in experiences across supported platforms.

**Package:** [@cobinar/auth](https://www.npmjs.com/package/@cobinar/auth)

**Authentication platform:** [authentication.cobinar.com](https://authentication.cobinar.com)

---

### 03. Gilmalesh — Native Chromium-Based Browser

[GitHub Repository](https://github.com/Cobinar/.cef)

**Gilmalesh** is a native desktop browser developed in C++ using the Chromium Embedded Framework (CEF).

The project focuses on providing a fast, native desktop browsing experience powered by Chromium, with an emphasis on low overhead, modern web standards, and a cohesive application interface.

Unlike a conventional browser built around a separate web application shell, Gilmalesh is developed as a native C++ desktop application.

**Technical foundation**

- Language: C++
- Browser engine: Chromium
- Embedding framework: Chromium Embedded Framework (CEF)
- Application focus: Native desktop browsing
- Design direction: Minimalist interface structure and low overhead

**Implemented functionality**

- Browser tab management.
- Application options menu through the three-dot interface.
- Initial browser interface and navigation structure.

**Current development priorities**

- Restyling and improving the developer tools interface.
- Implementing additional browser updates.
- Integrating Cobinar Auth natively.
- Improving the overall browser experience and consistency with the Cobinar ecosystem.

**Project identity**

| Property | Value |
|---|---|
| Original name | Gilmalesh |
| Repository | [Cobinar/.cef](https://github.com/Cobinar/.cef) |
| Implementation language | C++ |
| Framework | Chromium Embedded Framework |
| Application type | Native desktop browser |

---

### 04. Cobinar Mail — Full-Stack Email Infrastructure

**Platform:** [mail.cobinar.com](https://mail.cobinar.com)  
**Developer Console:** [console.mail.cobinar.com](https://console.mail.cobinar.com)  
**API:** [api.mail.cobinar.com](https://api.mail.cobinar.com)

Cobinar Mail is a full-stack email platform built around Firebase and Cloudflare infrastructure.

The platform combines a developer-facing email API, a webmail interface, application registration, outbound delivery, inbound email processing, and mailbox management.

The architecture separates the user-facing applications, developer portal, and backend processing into independent services.

#### Infrastructure Architecture

| Component | Technology | Responsibility |
|---|---|---|
| Developer Console | Cloudflare Pages | Application registration and developer management |
| Webmail | Cloudflare Pages | User-facing email interface |
| Mail API | Cloudflare Workers | API request processing and email operations |
| Database | Firebase Firestore | Application records, mailboxes, messages, and logs |
| Authentication | Firebase Authentication | Current webmail authentication |
| Email Delivery | MailChannels | Outbound email delivery |
| Inbound Routing | Cloudflare Email Routing | Inbound email processing |

#### Domain Architecture

```text
Cobinar Mail
│
├── console.mail.cobinar.com
│   └── Cloudflare Pages
│       └── Developer Console
│
├── mail.cobinar.com
│   └── Cloudflare Pages
│       └── Webmail Interface
│
└── api.mail.cobinar.com
    └── Cloudflare Worker
        └── Mail API
```

#### Outbound Email Processing

Developer applications communicate with the Cobinar Mail API using their registered client identifier.

The Worker validates the application and its permitted domains before processing requests.

```text
Developer Application
        │
        │ X-Client-ID
        │ Origin
        ▼
Cobinar Mail API Worker
        │
        ├── Validate Client ID
        │
        ├── Check Registered Domains
        │
        ├── Process Request
        │
        ├── MailChannels
        │       │
        │       ▼
        │   Recipient Inbox
        │
        └── Firestore
                └── email_logs
```

For browser applications, the Worker checks the request's `Origin` against the registered domains associated with the application.

Backend integrations use `X-App-Domain` to identify the registered application domain.

#### Inbound Email Processing

Inbound messages follow a separate delivery pipeline.

```text
Incoming Email
      │
      ▼
Cloudflare Email Routing
      │
      ▼
Cloudflare Worker
      │
      └── email() handler
              │
              ▼
          Firestore
              │
              └── /mail/{address}/messages
```

Messages are processed by the Worker and stored in the relevant mailbox collection.

#### Webmail Architecture

The webmail interface provides a Gmail-like inbox experience.

The current authentication and mailbox workflow is:

```text
User Sign-In
     │
     ▼
Firebase Google Authentication
     │
     ▼
Mailbox Provisioning
     │
     ▼
Firestore Realtime Listener
     │
     ▼
Inbox Rendering
```

Composing and sending messages follows a separate authenticated workflow:

```text
Webmail Composer
      │
      ▼
/internal/send-mail
      │
      ▼
Firebase ID Token Verification
      │
      ▼
MailChannels
      │
      ▼
Recipient
```

#### Public API Reference

**Base URL**

```text
https://api.mail.cobinar.com/v1
```

**Request identification**

```http
X-Client-ID: cob_...
```

Browser applications use their automatically supplied `Origin` header.

Backend applications additionally provide:

```http
X-App-Domain: yourdomain.com
```

**Developer API endpoints**

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/send` | Send an email |
| POST | `/v1/otp/send` | Generate and send an OTP |
| POST | `/v1/otp/verify` | Verify an OTP |
| GET | `/v1/status` | Check API status |

**Internal endpoints**

These endpoints require Firebase ID token verification.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/internal/test-send` | Test email delivery for an application |
| POST | `/internal/send-mail` | Send mail through the internal webmail workflow |

#### Firestore Data Model

The platform uses Firestore to manage identities, applications, delivery records, authentication codes, and mailbox data.

```text
/users/{uid}
    Google profile and last login

/applications/{appId}
    clientId
    domains[]
    status

/email_logs/{logId}
    Email delivery records

/otp_tokens/{tokenId}
    Pending and verified OTP records

/mailboxes/{uid}
    Email address
    Display name

/mail/{address}/messages/{msgId}
    Inbound and outbound messages
```

#### Deployment Architecture

The project is divided into independently deployable components.

```text
cobinar-mail/
│
├── console/
│   └── index.html
│
├── webmail/
│   └── index.html
│
├── worker/
│   ├── src/
│   │   └── index.js
│   ├── wrangler.toml
│   └── package.json
│
├── firestore.rules
├── firestore.indexes.json
└── README.md
```

Firebase handles the data infrastructure and authentication configuration, while Cloudflare Pages and Workers host the application interfaces and backend API.

The Worker also uses server-side service credentials for Firebase operations, with configuration managed through Cloudflare Worker secrets.

#### Development Roadmap

Planned improvements include:

- Automated TXT-record domain verification.
- Cobinar's own authentication system replacing Google Sign-In.
- A richer HTML email composer with formatting and drag-and-drop capabilities.
- Webhooks for inbound email delivery to registered developer applications.

**Primary technologies:** Firebase, Cloudflare Workers, Cloudflare Pages, Cloudflare Email Routing, Firestore, and MailChannels.

---

## Technical Interests & Areas of Focus

My engineering interests extend across multiple areas of software development.

### Security & Identity
- Application authentication architecture.
- Cross-application identity systems.
- Native authentication integrations.
- Secure application boundaries.
- Identity management and account provisioning.
- API access control and request validation.

### Infrastructure & Backend Engineering
- CDN and edge computing architecture.
- Cloud infrastructure.
- Distributed application services.
- Object storage and document databases.
- Serverless architecture.
- API design and integration.

### Systems & Desktop Software
- Native C++ application development.
- Chromium Embedded Framework.
- Browser architecture.
- Low-overhead desktop applications.
- Native authentication integration.

### Frontend & UX Architecture
- Minimalist interface design.
- Application structure and navigation.
- Developer experience.
- Responsive web applications.
- Consistent design systems.
- Interaction architecture.

### Data & Technology
- Data analysis.
- Database architecture.
- Application data modeling.
- Cloud-based data processing.
- Information technology.

---

## Technologies & Languages

The following represents the languages and technologies associated with my development interests and projects.

### Programming Languages

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

### Infrastructure & Platforms

![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Chromium](https://img.shields.io/badge/Chromium-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)

---

## Current Engineering Focus

My current development priorities are centered around expanding the Cobinar ecosystem and improving integration between its applications.

**Cobinar Infrastructure**
- Expanding the developer-facing infrastructure experience.
- Improving command-line deployment workflows through Dalus.
- Building more cohesive infrastructure integrations.

**Cobinar Identity**
- Expanding Cobinar's native mobile authentication capabilities.
- Implementing the Android AccountManager authenticator bridge.
- Advancing the web authentication platform and developer integration experience.

**Native Systems**
- Continuing Gilmalesh browser development.
- Restyling developer tools.
- Integrating Cobinar Auth directly into the browser.

**Cobinar Mail**
- Domain verification.
- Custom authentication integration.
- Rich HTML email composition.
- Inbound delivery webhooks.

---

## GitHub Activity

I prefer keeping profile statistics minimal and focusing on actual engineering work and repositories.

<!-- Dynamic language statistics -->
![Most Used Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=mixcayou&layout=compact&hide_border=true&theme=transparent)

<!-- Optional: Enable a contribution streak card only if it adds value. -->
<!--
![GitHub Streak](https://streak-stats.demolab.com?user=mixcayou&hide_border=true&theme=transparent)
-->

---

## Online Presence & Contact

For professional inquiries, collaboration, and project-related discussions:

- **Website:** [cobinar.com](https://cobinar.com)
- **GitHub:** [github.com/mixcayou](https://github.com/mixcayou)
- **Cobinar Organization:** [github.com/Cobinar](https://github.com/Cobinar)
- **npm — Dalus:** [@cobinar/dalus](https://www.npmjs.com/package/@cobinar/dalus)
- **npm — Auth:** [@cobinar/auth](https://www.npmjs.com/package/@cobinar/auth)
- **Gravatar:** [gravatar.com/marcarthursamueldalus](https://gravatar.com/marcarthursamueldalus)
- **Threads:** [@marcarthursamueldalus](https://threads.net/marcarthursamueldalus)
- **X:** [@marcarthurdalus](https://x.com/marcarthurdalus)
- **Contact:** [Gravatar Contact Form](https://gravatar.com/marcarthursamueldalus/contact)

---

*Building infrastructure, developing software, and designing systems that bring technology together.*

