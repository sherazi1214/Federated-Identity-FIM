
# Federated Identity Management (FIM)

**English:**

FIM allows a user’s digital identity to be shared across multiple organizations or systems.

Instead of creating multiple usernames/passwords for each system, the user’s identity is federated (trusted).

**Example:** A university student logs in with university credentials to access library system, cloud apps, and email.

**Urdu:**
FIM ka matlab hai ek hi identity se multiple systems/orgs ko access karna → bar bar alag accounts banane ki zarurat nahi.

## Single Sign-On (SSO)

**English:**

SSO is a feature of IAM/FIM where a user logs in once and gains access to multiple applications without logging in again.

**Example:** Logging into Gmail → auto access to YouTube, Google Drive, Google Docs.

**Urdu:**
**SSO** = ek dafa login, sari apps access.

## SAML (Security Assertion Markup Language)

**English:**

XML-based standard for exchanging authentication and authorization data between Identity Provider (IdP) and Service Provider (SP).

Mainly used for enterprise SSO.

**Flow:**

User tries to access app (SP).

SP redirects to IdP (e.g., Okta, AD FS).

IdP authenticates user.

SAML Assertion (XML token) sent back → grants access.

**Urdu:**
SAML ek standard protocol hai jo IdP aur SP ke darmiyan authentication ka data bhejta hai, zyadatar corporate apps me use hota hai.

## OAuth 2.1 (Open Authorization)

**English:**

OAuth is an authorization framework (not authentication).

It allows third-party applications to access user data without sharing passwords.

**Example:** “Login with Google / Facebook” → The app gets a token, not your password.

OAuth 2.1 is the latest version that simplifies OAuth 2.0 by removing insecure flows.

## Key Components:

**Resource Owner** → User

**Client** → App requesting access (e.g., Spotify)

**Authorization Server** → Issues tokens (Google, Facebook, etc.)

**Resource Server** → API (user data, emails, contacts, etc.)

**Urdu:**
OAuth 2.1 user ko allow karta hai ke wo apps ko limited access de, bina apna password share kiye. Sirf token issue hota hai.

## Quick Comparison (Easy Roman Urdu Table)

### Concept -------------------------	English------------ -------------	Example

FIM	---------------Identity shared across systems/orgs	------------------ University login → Library + Email

SSO	----------------------One login, access to many apps--------------------------	Gmail → Drive, YouTube

SAML-------------------	XML-based authentication protocol	-------------------	Okta + Salesforce

OAuth ---------------2.1	Authorization via tokens	--------------------	“Login with Google” in Spotify
