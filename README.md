# THE SYN PROTOCOL

**Reference Document v1.0**
**Subtitle:** *The Infrastructure of European Digital Sovereignty*
**Domains:** `syn.network` (Protocol), `syn.id` (Identity), `we-syn.eu` (Public Interface)

---

## PART I: THE MANIFESTO

### From Digital Serfdom to Sovereign Citizenship

For twenty years, Europe was a digital colony. We exported our most valuable resource—human attention, behavioral data, and creative labour to American and Chinese monopolies. In return, we received "free" services that eroded our mental health, polarized our democracies, and extracted value from our local economies.

When the "Big Three" (Twitter, Facebook, TikTok) were effectively exiled from the EU, the world expected a void. Instead, we built a foundation.

**SYN** is not a social network. It is a **Societal Operating System.**

* **The Old Model (The Casino):** You are a user. The platform is the landlord. The goal is addiction. The product is you.
* **The Syn Model (The Metropolis):** You are a citizen. The protocol is public infrastructure. The goal is utility. The product is what you create.

We reject the **Attention Economy** (optimizing for time-on-device).
We build the **Agency Economy** (optimizing for value-per-interaction).

---

## PART II: THE ARCHITECTURE

### Global Reach, Local Trust

Syn is built on a hybrid architecture that allows for global connectivity while enforcing strict European data sovereignty and trust.

#### 1. The Transport Layer: AT Protocol (Global)

Syn uses the **AT Protocol** (atproto) as its communication backbone.

* **Federation:** Just as email works between Gmail and Outlook, Syn works between any Personal Data Server (PDS).
* **Portability:** A user can move their profile, graph, and content from a commercial provider (e.g., `pds.orange.fr`) to a private server (e.g., `pds.home-server.eu`) without losing their identity.

#### 2. The Storage Layer: Data Residency (Local)

* **GDPR by Design:** Syn clients default to storing data on PDS instances physically located within the EU (Frankfurt, Paris, Dublin).
* **The "Glass Box" Algorithm:** Unlike the "Black Box" of TikTok, Syn’s feed algorithms are pluggable and open-source.
* *Example:* A user subscribes to `alg:eu-lingual-focus`. The code is visible: `Show posts WHERE lang IN ['FR', 'DE', 'ES'] AND sentiment != 'toxic'`.

#### 3. The Identity Layer: Hybrid Sovereignty

This is the core innovation. Syn decouples **Authentication** (Access) from **Verification** (Power).

* **Global Auth:** Anyone in the world can create an account (`@user.syn.network`).
* **Sovereign Verification:** Only users who prove their status via **eIDAS 2.0** receive the **Verified EU Shield**.

---

## PART III: IDENTITY & TRUST SPECIFICATION

### The "Zero-Knowledge" Checkmark

We do not build a database of 450 million citizens. We build a **Verification Bridge** that asks the state a question and receives a cryptographic "Yes" without ever seeing the data.

#### 1. The User Flow

1. **Login:** User logs in normally via atproto.
2. **Request:** User goes to Settings -> "Get Verified."
3. **Challenge:** Syn displays a QR Code (Standard **OpenID4VP**).
4. **Wallet Action:** User scans the code with their **EUDI Wallet** (France Identité, BundID, IT Wallet).
5. **Proof:** The wallet sends a **Zero-Knowledge Proof (ZKP)** confirming citizenship *without* revealing name or ID number.
6. **Labeling:** Syn applies the `verified-eu` label to the user’s DID.

#### 2. The Technical Schema (JSON)

This is the exact payload Syn sends to the user's wallet. It requests proof of citizenship from *any* EU member state, utilizing the "Single Registration" principle of eIDAS.

```json
{
  "presentation_definition": {
    "id": "syn_sovereign_verification",
    "input_descriptors": [
      {
        "id": "eu_citizenship_credential",
        "name": "Sovereign EU Proof",
        "purpose": "To grant the 'Verified EU' shield and enable civic actions.",
        "constraints": {
          "fields": [
            {
              "path": ["$.type"],
              "filter": {
                "type": "string",
                "pattern": "EuCitizenCredential"
              }
            },
            {
              "path": ["$.credentialSubject.nationality"],
              "purpose": "We verify you are a citizen of an EU Member State. No name is collected.",
              "filter": {
                "type": "string",
                "pattern": "^(AT|BE|BG|CY|CZ|DE|DK|EE|ES|FI|FR|GR|HR|HU|IE|IT|LT|LU|LV|MT|NL|PL|PT|RO|SE|SI|SK)$"
              }
            }
          ],
          "limit_disclosure": "required"
        }
      }
    ]
  }
}

```

#### 3. The Bureaucratic "Passport"

To operate this, Syn registers **once** as a "Relying Party" in its country of HQ (e.g., France via DINUM).

* **Mechanism:** Syn receives an **Access Certificate**.
* **Scale:** This certificate is synchronized with the **EU Trust Backbone**. A German wallet recognizes the French certificate and permits the handshake.
* **Privacy Defense:** Because we use `limit_disclosure: required`, we classify as a "Low Risk" entity under GDPR, as we never process PII (Personally Identifiable Information).

---

## PART IV: THE "ACTIVE OBJECT" ECONOMY

### Replacing "Posts" with "Actions"

To make the old web obsolete, we move beyond text. Syn uses **Custom Lexicons** to turn the feed into a stream of secure, interactive mini-apps.

#### 1. The Economic Layer (Micropayments)

Integrated with **Wero** (The European Instant Payment Initiative) or SEPA Instant.

* **Lexicon:** `com.syn.economy.tribute`
* **The Action:** A user taps "Tribute" on a post.
* **The Flow:** The protocol initiates a €0.10 to €5.00 transfer directly from User Bank -> Creator Bank.
* **Use Cases:**
* **The Insight Tip:** Rewarding deep-dive threads.
* **The Bounty:** "I will pay €5 to the first verified local who finds my lost cat."
* **The Paywall Unlock:** "Pay €0.20 to read the full article."

#### 2. The Civic Layer (Governance)

* **Lexicon:** `com.syn.gov.vote`
* **The Action:** A binding vote on local issues.
* **Restriction:** The smart contract accepts signatures *only* from DIDs with the `verified-eu` label.
* **Use Case:** A municipality asks: "Shall we pedestrianize Rue de la République?" The result is not a poll; it is a mandate.

#### 3. The Utility Layer (Mini-Apps)

These are "Live Records" that update in real-time.

| Action Name | Description | The "Hook" |
| --- | --- | --- |
| **The Energy Share** | User posts solar surplus. Neighbors click to buy credits. | Decentralized Grid |
| **The Circular Swap** | Post an item (drill/ladder). Neighbor pays escrow deposit to borrow. | Trustless Sharing |
| **The Whistleblower** | Anonymous (ZK-Verified) employee posts data. Community stakes funds to unlock. | Secure Transparency |
| **The Unionize** | "If 500 verified riders sign this, we send a legal demand." | Collective Bargaining |
| **The Time Bank** | "I offer 1hr Math tutoring for 1hr Gardening." | Non-Monetary Capital |

---

## PART V: IMPLEMENTATION PLAN

### The Roadmap to Hegemony

#### Phase 0: The Foundation (Months 1-3)

* **Infrastructure:** Deploy `syn.network` relay and PDS clusters in Frankfurt (AWS/Deutscher Telekom) and Paris (Scaleway).
* **Legal:** File "Relying Party" registration with DINUM (France) for eIDAS access.
* **Dev:** Fork the Bluesky client, stripping US defaults and integrating the `OpenID4VP` wallet handshake.

#### Phase 1: The Migration (Months 4-9)

* **The Bridge Tool:** Launch a browser extension that scrapes a user's (dead) Twitter/Instagram archive and re-hosts it on their Syn PDS.
* **The Alpha:** Invite 50,000 EU developers, journalists, and civic leaders.
* **The Hook:** Launch **"The Commons"**—the first active governance polls for local European municipalities.

#### Phase 2: The Economy (Months 10-18)

* **Wero Integration:** Activate the `com.syn.economy` lexicon. Enable 1-tap micropayments.
* **Creator Fund:** Subsidize high-quality European content creators (educators, artists) to post exclusively on Syn.
* **The Checkmark Campaign:** "Don't be a bot. Be a Citizen." Gamify the acquisition of the `verified-eu` shield.

#### Phase 3: The Standard (Year 2+)

* **Institutional Shift:** EU Commission and National Governments begin using Syn for *official* announcements, replacing press releases.
* **The API:** Allow 3rd party apps (ride-sharing, food delivery) to use Syn Identity for login, solidifying Syn as the "Passport of the Internet."

---

## PART VI: SUMMARY

### Why We Win

We do not win by being "Facebook but European." We win by changing the physics of the web.

1. **Trust:** We verify the human, not the data.
2. **Value:** We move money and power, not just attention.
3. **Sovereignty:** We are not a company. We are a protocol.

**Status:** READY FOR DEPLOYMENT
**Next Command:** Initialize `syn.network` Genesis Block.
