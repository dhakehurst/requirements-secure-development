# 05 Applications and Services

Part of the Secure Development Requirements for Applications, version 0.13 (draft), 2026-12-18. Read
the [README](README.md) first: it gives the wording rules, the working model, the terms and the
sources.

## Scope

Applies, with documents 01 to 03, to every repository in this set: it delivers software that people
run: a desktop or mobile application, a command-line tool, a server or a web service.

## Requirements

- **APP-01 (MUST) ASVS level chosen and checked.** The application has a chosen verification level
  of the OWASP Application Security Verification Standard (ASVS) 5.0: Level 1 at least, Level 2 for
  software that handles sensitive data or is reachable over a network by more than one user. For a
  desktop or command-line application without a web interface, the chapters that normally apply are
  Encoding and Sanitisation, Validation and Business Logic, File Handling, Cryptography, Secure
  Communication, Configuration, Data Protection, Secure Coding and Architecture, and Security
  Logging and Error Handling; the others are recorded as n/a with a reason. The applicable chapters
  are checked before each major release and the result is recorded. *Sources:* ASVS 5.0; ISO 27001
  A.8.26, A.8.29; ISO/IEC 27034.
- **APP-02 (MUST) Authentication.** Users are authenticated with the organisation's identity system
  where one exists, rather than with passwords stored by the application. Where the application
  stores passwords, they are stored with a current password hashing function (for example Argon2id,
  scrypt or PBKDF2 with a high work factor). *Sources:* ASVS 5.0 (Authentication); ISO 27001 A.5.17,
  A.8.5.
- **APP-03 (MUST) Authorisation, source rights kept.** Every access to data or functions is
  authorised on the server side (or in the trusted part of the software), by default denying access.
  Where the application shows data from other systems, it does not give users access to data they
  could not see in the source system, unless this is a documented and approved design decision.
  *Sources:* ASVS 5.0 (Authorisation); OWASP Top 10 A01; ISO 27001 A.5.15, A.8.3.
- **APP-04 (MUST) TLS and listening interfaces.** Network connections use TLS 1.2 or later with
  certificate validation; certificate validation is never turned off, including in tests against
  production-like systems. Services listen only on the interfaces they need (local services only on
  the loopback interface). Server certificates are issued by a certificate authority that the
  clients trust (an organisation's own certificate authority is enough); self-signed certificates
  are used only in development and test. *Sources:* ASVS 5.0 (Secure Communication); ISO 27001
  A.8.20, A.8.21, A.8.24.
- **APP-05 (MUST) Secrets at run time only.** The application obtains secrets at run time from a
  secret manager or an operating-system key store, keeps them in memory no longer than needed, and
  never writes them into its configuration, project files, exports or logs. *Sources:* SRC-07; ASVS
  5.0 (Configuration, Data Protection); ISO 27001 A.5.17.
- **APP-06 (MUST) Sensitive data protected at rest.** Sensitive data stored by the application is
  protected at rest (encryption or operating-system file protection, as the classification requires)
  and is stored only where the design says (DES-05). *Sources:* ASVS 5.0 (Data Protection); ISO
  27001 A.8.24, A.8.12.
- **APP-07 (MUST) Security event logging.** Where the application has user accounts, sign-in or
  rights, security-relevant events are logged: sign-in and sign-in failures, access denied, changes
  to configuration and rights, and errors in security functions, with time, user and outcome. Logs
  are protected from change and kept for a defined period. A single-user application without sign-in
  logs errors in security functions and changes to its security configuration. *Sources:* ASVS 5.0
  (Security Logging and Error Handling); ISO 27001 A.8.15; OWASP Top 10 A09.
- **APP-08 (MUST) Code signing.** Installers and executables are code-signed with a certificate
  trusted by the target platforms. *Sources:* SSDF PS.2; EU CRA Annex I Part I.
- **APP-09 (MUST) External programs, connections and writes stated.** The application states every
  external program it starts, every network connection it makes and every location it writes to
  (PRD-02), and does none of these with input that has not been validated. *Sources:* ISO 27001
  A.8.26; COD-03, COD-04.
- **APP-10 (MUST) Hardened containers and deployments.** Container images and server deployments run
  as a non-root user, with a read-only file system where possible, and only the ports they need.
  Images are built from pinned, maintained base images and scanned (DEP-05). *Sources:* ISO 27001
  A.8.9; SSDF PW.9.
- **APP-11 (SHOULD) Penetration test.** A penetration test or an independent security review is done
  before the first release to a wider group of users and after major changes to the architecture.
  *Sources:* ISO 27001 A.8.29; SAMM Verification.
- **APP-12 (MUST) Web security headers.** Web interfaces use the browser security headers that apply
  (content security policy, frame protection, strict transport security), protect against cross-site
  request forgery, and allow cross-origin requests (CORS) only from a fixed list of trusted origins,
  never from any origin. *Sources:* ASVS 5.0 (Web Frontend Security); OWASP Top 10.
- **APP-13 (MUST) Users told their rights and obligations.** Where users sign in, the application
  tells them, at their first sign-in and whenever the terms change, what they are allowed to do and
  what is expected of them (for example terms of use, and how to handle the data they can see).
  *Evidence:* the text and when it is shown. *Sources:* ISO 27001 A.5.10, A.8.26.
- **APP-14 (MUST) Autocomplete off for sensitive fields.** In web interfaces, input fields that take
  sensitive data other than credentials turn off the browser's autocomplete. Password fields keep
  pasting, browser password helpers and password managers allowed, because blocking them leads to
  weaker passwords. An application that turns autocomplete off on password fields, for example to
  follow an organisation's policy, records an exception (GOV-05). *Sources:* ISO 27001 A.8.26; ASVS
  5.0 (Authentication, 6.2.7).
- **APP-15 (MUST) Transactions complete once, with their status shown.** Where a user action changes
  something that must happen exactly once (for example an order, an approval, a booking or a
  transfer), the action is carried out at most once, also when a request is repeated after an
  interruption or a retry, and the user can see whether it is pending, succeeded or failed.
  *Evidence:* the design of these actions in the security documentation; tests that repeat a
  request. *Sources:* ISO 27001 A.8.26; ASVS 5.0 (Validation and Business Logic).

## Checklist

Status: **met**, **partly**, **not met**, **n/a**. Every "not met" MUST and every "n/a" needs a
short reason; a "not met" MUST also needs an exception (GOV-05). In a public repository, the
evidence column follows GOV-09: status, public links and target dates only.

| Id | Level | Requirement | Status | Evidence or reason |
|----|-------|-------------|--------|--------------------|
| APP-01 | MUST | ASVS level chosen and checked | | |
| APP-02 | MUST | Authentication | | |
| APP-03 | MUST | Authorisation, source rights kept | | |
| APP-04 | MUST | TLS and listening interfaces | | |
| APP-05 | MUST | Secrets at run time only | | |
| APP-06 | MUST | Sensitive data protected at rest | | |
| APP-07 | MUST | Security event logging | | |
| APP-08 | MUST | Code signing | | |
| APP-09 | MUST | External programs, connections and writes stated | | |
| APP-10 | MUST | Hardened containers and deployments | | |
| APP-11 | SHOULD | Penetration test | | |
| APP-12 | MUST | Web security headers | | |
| APP-13 | MUST | Users told their rights and obligations | | |
| APP-14 | MUST | Autocomplete off for sensitive fields | | |
| APP-15 | MUST | Transactions complete once, with their status shown | | |
