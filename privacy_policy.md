# PRIVACY POLICY – Discord Bot Network

**Document Version:** 1.0  
**Effective Date:** 5/22/2026  
**Last Reviewed:** 5/22/2026  
**Data Controller:** w1-c951

---

## PREAMBLE

This Privacy Policy ("Policy") describes how the Discord Bot Network ("Network", "we", "us", "our", "Data Controller") collects, processes, stores, shares, and protects Personal Data when you ("User", "you", "your") interact with any Bot or Service within our Network.

We are committed to transparency, data minimisation, and lawful processing in accordance with applicable data protection regulations, including but not limited to:

| Regulation | Jurisdiction |
|------------|--------------|
| **GDPR** | European Union and European Economic Area |
| **UK GDPR** | United Kingdom |
| **CCPA / CPRA** | California, United States |
| **PIPEDA** | Canada |
| **LGPD** | Brazil |
| **POPIA** | South Africa |
| **APPs** | Australia |

**Contact:** All privacy-related inquiries and data subject requests must be submitted through a ticket in our Discord Support Server. A dedicated automated deletion tool is currently under development.

---

## ARTICLE 1: DEFINITIONS

| Term | Definition |
|------|------------|
| **Personal Data** | Any information relating to an identified or identifiable natural person. |
| **Processing** | Any operation performed on Personal Data, including collection, storage, use, disclosure, and deletion. |
| **Data Subject** | The natural person to whom Personal Data relates. |
| **Data Controller** | The entity that determines the purposes and means of Processing. |
| **Data Processor** | An entity that Processes Personal Data on behalf of the Data Controller. |
| **Discord** | Discord Inc., the platform on which our Services operate. |
| **Ticket** | A support request submitted through our designated Discord Support Server. |

---

## ARTICLE 2: DATA CONTROLLER INFORMATION

| Field | Information |
|-------|-------------|
| **Controller Name** | w1-c951 |
| **Primary Contact** | Discord Support Server (ticket system) |
| **Secondary Contact** | w1jzw1.q9@atomicmail.io |
| **Data Protection Officer** | w1-c951 (contact via ticket or email) |
| **GitHub Repository** | https://github.com/w1-c951/R6-Legal |

---

## ARTICLE 3: CATEGORIES OF PERSONAL DATA COLLECTED

### 3.1 Automatically Collected Data (Required for Service Operation)

The following data is collected automatically through Discord's API and our logging systems:

#### A. User Identifiers

| Data Element | Description | Processing Purpose | Legal Basis |
|--------------|-------------|--------------------|-------------|
| Discord User ID | Unique 18-19 digit numerical identifier | User identification, verification status, command authorisation | Contract performance |
| Username | Current Discord username | Display in logs, audit trails | Legitimate interest |
| Global Display Name | User's chosen display name | Feature personalisation | Legitimate interest |
| Server Nickname | Guild-specific display name | Server-specific features | Legitimate interest |
| Avatar URL | Link to user's profile picture | Visual identification in embeds | Legitimate interest |
| Discriminator | Legacy #0000 identifier | Backward compatibility | Legitimate interest |

#### B. Guild (Server) Information

| Data Element | Description | Processing Purpose | Legal Basis |
|--------------|-------------|--------------------|-------------|
| Guild ID | Unique server identifier | Configuration storage, feature targeting | Contract performance |
| Guild Name | Server name | Logging, identification | Legitimate interest |
| Member Count | Number of members in guild | Analytics, capacity planning | Legitimate interest |
| Channel IDs | Identifiers for configured channels | Feature operation (e.g., verification channels) | Contract performance |

#### C. Command and Interaction Data

| Data Element | Description | Processing Purpose | Retention |
|--------------|-------------|--------------------|-----------|
| Command Name | Identifier of executed command | Usage analytics, feature prioritisation | 90 days |
| Timestamp | Date and time of command | Performance monitoring, audit trails | 90 days |
| Interaction Type | Slash command, button, modal, menu | Feature optimisation | 90 days |
| Response Time | Latency of command execution | Performance monitoring (aggregated) | 30 days |

#### D. Verification Data

| Data Element | Description | Processing Purpose | Retention |
|--------------|-------------|--------------------|-----------|
| Verification Status | Whether user is verified | Access control | Indefinite (while active) |
| Verification Timestamp | When verification occurred | Audit trail | Indefinite (while active) |
| Verification Method | CAPTCHA, manual, etc. | Security analysis | Indefinite (while active) |
| Session Data | Temporary verification tokens | Security, abuse prevention | 5 minutes (auto-deleted) |

#### E. Support and Request Data

| Data Element | Description | Processing Purpose | Retention |
|--------------|-------------|--------------------|-----------|
| Ticket Content | Messages submitted via support tickets | Issue resolution, user support | Duration of ticket + 30 days |
| Bug Reports | Descriptions of technical issues | Software improvement | Indefinite (anonymised after 1 year) |
| Feature Requests | User suggestions for new features | Development planning | Indefinite (anonymised after 1 year) |

#### F. Error and Performance Telemetry

| Data Element | Description | Processing Purpose | Retention |
|--------------|-------------|--------------------|-----------|
| Error Logs | Automated error reports | Bug detection, stability | 30 days |
| Command Context | Command that triggered error | Debugging | 30 days (redacted after) |
| Uptime Metrics | Service availability data | Infrastructure monitoring | 90 days (aggregated) |

### 3.2 Data Collected Through Your Voluntary Actions

| Action | Data Collected | Purpose |
|--------|----------------|---------|
| Submitting a bug report | Your Discord ID, report text, optional screenshots | Issue tracking |
| Creating a support ticket | Your Discord ID, conversation history | User support |
| Submitting feature requests | Your Discord ID, request description | Development planning |

### 3.3 Data We Explicitly DO NOT Collect

For the avoidance of doubt, the Network **does not collect, store, or process**:

| Category | Details |
|----------|---------|
| **Message Content** | Regular chat messages, DMs, or any content not explicitly directed as a command |
| **Voice Data** | Voice channel audio, transcripts, or participation metadata beyond basic presence |
| **Video Data** | Screen shares, video feeds, camera streams, or Go-Live content |
| **Financial Information** | Credit/debit card numbers, bank accounts, PayPal information, cryptocurrency addresses |
| **Government Identifiers** | Real names (unless voluntarily provided), addresses, passport numbers, SSNs, ID documents |
| **Authentication Credentials** | Passwords, API keys, tokens, or security questions |
| **Biometric Data** | Fingerprints, facial recognition data, voice prints |
| **Health Information** | Medical conditions, disabilities, health status |
| **Precise Location** | GPS coordinates, real-time location (Discord provides only coarse country data) |

---

## ARTICLE 4: PURPOSES AND LEGAL BASES FOR PROCESSING

### 4.1 Processing Purposes

| Purpose | Description | Categories of Data Used |
|---------|-------------|------------------------|
| **Service Delivery** | Executing commands, providing requested features | User IDs, Guild IDs, command data |
| **Verification** | Confirming user identity for access-controlled features | User IDs, verification status |
| **Security** | Detecting and preventing abuse, fraud, and policy violations | Command logs, timestamps, User IDs |
| **Analytics** | Understanding usage patterns to improve Services | Command names (anonymised), frequency |
| **Support** | Responding to tickets, troubleshooting issues | Ticket content, User IDs, error logs |
| **Development** | Fixing bugs, planning new features | Error reports, feature requests |
| **Compliance** | Meeting legal obligations, responding to lawful requests | All relevant categories |
| **Auditing** | Maintaining records of critical actions | Verification records, administrative actions |

### 4.2 Legal Bases for Processing (GDPR / UK GDPR)

| Legal Basis | Application |
|-------------|-------------|
| **Contract Performance (Article 6(1)(b))** | Processing necessary to provide requested Bot features |
| **Legitimate Interests (Article 6(1)(f))** | Security, analytics, support, development – balanced against user rights |
| **Legal Obligation (Article 6(1)(c))** | Compliance with laws, court orders, or regulatory requests |
| **Consent (Article 6(1)(a))** | For optional features (obtained separately, can be withdrawn) |

### 4.3 Legitimate Interests Assessment

Our legitimate interests include:
- Maintaining security and integrity of our Services
- Improving and developing new features
- Providing effective user support
- Preventing abuse and enforcing Terms of Service

We have balanced these interests against your rights and freedoms and determined that processing is not overridden by your interests, rights, or freedoms, particularly given:
- The minimal nature of data collected (primarily identifiers)
- The transparent disclosures in this Policy
- Your ability to request deletion
- The absence of sensitive data processing

---

## ARTICLE 5: DATA STORAGE AND SECURITY

### 5.1 Storage Location

| Infrastructure | Primary Location | Backup Location |
|----------------|------------------|-----------------|
| Main Database | **Germany** | Same jurisdiction |
| Logs and Telemetry | **Germany** | Same jurisdiction |
| Backups | **Germany** | Alternative facility within same region |

### 5.2 Hosting and Infrastructure Providers

| Provider | Service | Data Processed | Location |
|----------|---------|----------------|----------|
| **mjadventurehost.de** | Database hosting | All stored data | Germany |
| **mjadventurehost.de** | Application hosting | Server logs, runtime data | Germany |
| Discord Inc. | API integration | User identifiers, Guild info (passed, not stored by us) | USA (Global) |

### 5.3 Technical Security Measures

| Measure | Implementation |
|---------|----------------|
| **Encryption at Rest** | AES-256 encryption for database storage |
| **Encryption in Transit** | TLS 1.2 / TLS 1.3 for all external communications |
| **Access Control** | Role-based access control (RBAC), least privilege principle |
| **Authentication** | Bot tokens, API keys, Discord OAuth2 |
| **Audit Logging** | Comprehensive logs of administrative actions |
| **Network Security** | Firewalls, rate limiting, DDoS mitigation |
| **Monitoring** | Automated intrusion detection, anomaly alerting |
| **Backup Security** | Encrypted backups with restricted access |

### 3.4 Organizational Security Measures

- **Staff Training:** All personnel receive data protection and security awareness training
- **Incident Response:** Written breach response plan with defined procedures
- **Regular Reviews:** Quarterly security assessments, annual penetration testing
- **Data Minimisation:** Default to collecting only necessary data
- **Access Reviews:** Monthly review of personnel access privileges
- **Vendor Management:** Data Processing Agreements with all third-party processors

### 5.5 Data Retention Periods

| Data Category | Retention Period | Post-Retention Action |
|---------------|------------------|----------------------|
| Verification status | Duration of active user relationship + 30 days | Deletion or anonymisation |
| Command usage logs | 90 days | Anonymisation (removing User ID linkage) |
| Error logs | 30 days | Complete deletion |
| Guild configuration | While Bot remains in Guild + 30 days | Deletion |
| Support tickets | Duration of ticket + 30 days | Anonymised archival (User ID removed) |
| Feature requests | Indefinite (reference purposes) | User ID removed after 1 year |
| Audit logs | 1 year | Secure archival |
| Backup archives | 30 days (rotating) | Automatic overwrite |
| Session/temporary data | Variable (5 minutes to 24 hours) | Automatic deletion |

---

## ARTICLE 6: DATA DELETION – YOUR RIGHTS AND PROCESS

### 6.1 How to Request Data Deletion

**IMPORTANT:** All data deletion requests must be submitted through our **Discord Support Server** via the ticketing system. This ensures proper identity verification and provides you with a record of your request.

#### Step-by-Step Process:

| Step | Action |
|------|--------|
| **1** | Join our Discord Support Server: https://discord.gg/UNdA2PCeDY |
| **2** | Navigate to the support channel and open a new ticket |
| **3** | In the ticket subject, write: `DATA DELETION REQUEST` |
| **4** | Provide your Discord User ID (right-click your name → Copy ID) |
| **5** | Specify which data you want deleted (see options below) |
| **6** | Await verification – we will confirm your identity |
| **7** | Deletion will be processed within 7-14 days after verification |

### 6.2 Deletion Request Options

| Request Type | Data Affected | Processing Time |
|--------------|---------------|-----------------|
| **Full Deletion** | All Personal Data associated with your User ID | 7-14 days |
| **Command History Only** | Command logs, interaction data | 3-5 days |
| **Verification Only** | Verification status and timestamps | 3-5 days |
| **Support History Only** | Ticket contents, bug reports, feature requests | 5-7 days |

### 6.3 Deletion Tool Development Status

**Notice:** A dedicated automated deletion command (e.g., `/deletedata`) is currently **under active development**. Until its official release, the ticketing system described above is the **only authorised channel** for submitting data deletion requests.

Once released, the automated deletion tool will provide:
- Instant self-service deletion requests
- Automated identity verification
- Confirmation receipts
- Reduced processing times

Announcements regarding the tool's release will be made in our Discord Support Server.

### 6.4 Identity Verification Requirements

To prevent unauthorised deletion requests, we require verification that you are the legitimate owner of the Discord account associated with the data. Verification may include:

| Verification Method | Description |
|---------------------|-------------|
| **Discord Confirmation** | Responding from the same Discord account in the ticket |
| **User ID Confirmation** | Providing your User ID (matched against our records) |
| **Additional Evidence** | Screenshots, timestamps, or other proof (if necessary) |

### 6.5 Exceptions to Deletion

The following data may be retained even after a deletion request:

| Excepted Data | Retention Period | Justification |
|---------------|------------------|---------------|
| Anonymised statistics | Indefinite | Cannot identify individual; legitimate interest |
| Audit logs (redacted) | 1 year | Legal compliance, security |
| Backup archives | 30 days (until rotation) | Technical limitation, not actively accessible |
| Legal hold data | As required by law | Compliance with legal obligations |

### 6.6 Data Subject Rights (By Jurisdiction)

#### GDPR (EU/EEA/UK)

| Right | Description | Availability |
|-------|-------------|--------------|
| Right to Access | Obtain confirmation of processing and copy of data | ✅ Full |
| Right to Rectification | Correct inaccurate or incomplete data | ✅ Full |
| Right to Erasure ("Right to be Forgotten") | Request deletion of data | ✅ Full (via ticket) |
| Right to Restrict Processing | Limit how we use your data | ✅ Full |
| Right to Data Portability | Receive data in machine-readable format | ✅ Full |
| Right to Object | Object to processing based on legitimate interests | ✅ Full |
| Right to Withdraw Consent | Withdraw previously given consent | ✅ Full |
| Right to Lodge Complaint | Complain to supervisory authority | ✅ Advised |

#### CCPA/CPRA (California)

| Right | Description | Availability |
|-------|-------------|--------------|
| Right to Know | Categories and specific pieces of Personal Data collected | ✅ Full |
| Right to Delete | Request deletion of Personal Data | ✅ Full (via ticket) |
| Right to Opt-Out | Opt out of sale of Personal Data (we do not sell) | N/A (no sale) |
| Right to Correct | Correct inaccurate Personal Data | ✅ Full |
| Right to Limit | Limit use of sensitive Personal Data | ✅ Full |
| Non-Discrimination | Equal service regardless of rights exercise | ✅ Guaranteed |

#### Other Jurisdictions

| Jurisdiction | Key Rights | Compliance Status |
|--------------|------------|-------------------|
| Canada (PIPEDA) | Access, correction, challenge compliance | ✅ Compliant |
| Brazil (LGPD) | Access, deletion, portability, objection | ✅ Compliant |
| Australia (Privacy Act) | Access, correction, anonymity where possible | ✅ Compliant |

---

## ARTICLE 7: DATA SHARING AND DISCLOSURES

### 7.1 Third-Party Processors

| Processor | Data Shared | Purpose | Location | Safeguards |
|-----------|-------------|---------|----------|------------|
| **Discord Inc.** | User IDs, Guild IDs, usernames, command names (transient) | API communication, core functionality | USA | Data Processing Agreement, EU-U.S. Data Privacy Framework |
| **mjadventurehost.de** | All stored data (encrypted) | Database and application hosting | Germany | Data Processing Agreement, EU SCCs |

### 7.2 Disclosures Required by Law

We may disclose your Personal Data without your consent when required by:

| Authority | Circumstances |
|-----------|---------------|
| **Law Enforcement** | Valid court order, subpoena, warrant, or legal process |
| **Regulatory Authorities** | Data protection authorities, FTC, equivalent bodies |
| **Emergency Services** | Imminent risk of death or serious physical harm |
| **Child Protection** | Suspected child exploitation material (immediate reporting) |

### 7.3 What We Do NOT Share

We will **never**:

| Prohibition | Explanation |
|-------------|-------------|
| **Sell your data** | No transfer for monetary or other valuable consideration |
| **Share for advertising** | No marketing, retargeting, or ad tech use |
| **Cross-context behavioural advertising** | No tracking across services |
| **Data brokers** | No sharing with data aggregators or brokers |
| **Unauthorised research** | No academic or commercial research without consent |

---

## ARTICLE 8: INTERNATIONAL DATA TRANSFERS

### 8.1 Transfer Mechanisms

Data may be transferred outside your jurisdiction as necessary for Service operation. For transfers from the European Economic Area (EEA) to non-EEA countries, we rely on:

| Mechanism | Applicability |
|-----------|---------------|
| **Standard Contractual Clauses (SCCs)** | Adopted by EU Commission, included in Data Processing Agreements |
| **EU-U.S. Data Privacy Framework** | For transfers to certified U.S. entities (including Discord) |
| **Adequacy Decisions** | For countries deemed adequate by EU Commission |
| **Derogations** | For specific situations (e.g., your explicit consent) |

### 8.2 Discord Integration Note

Our Bots integrate with Discord's API. When you use our Services, certain data (User ID, command name) is transmitted to Discord Inc. in the United States. Discord's data practices are governed by:
- [Discord Privacy Policy](https://discord.com/privacy)
- [Discord Terms of Service](https://discord.com/terms)
- [Discord Data Processing Agreement](https://discord.com/dpa) (for EU users)

---

## ARTICLE 9: DATA BREACH RESPONSE

### 9.1 Breach Response Procedures

In the event of a Personal Data breach, we will:

| Phase | Actions |
|-------|---------|
| **Immediate (0-4 hours)** | Contain breach, preserve forensic evidence, assess scope |
| **Assessment (4-24 hours)** | Determine affected data categories, number of Users, risk level |
| **Notification (72 hours)** | Notify affected Users, supervisory authorities (where required), and partners |
| **Remediation (1-7 days)** | Patch vulnerabilities, implement additional safeguards |
| **Documentation (ongoing)** | Record all actions, conduct post-mortem, update procedures |

### 9.2 How You Will Be Notified

Affected Users will be notified via:
- Direct message from the Portfolio Manager Bot
- Announcement in our Discord Support Server
- Update to this Privacy Policy (with breach addendum)

### 9.3 Reporting a Suspected Breach

If you suspect a data breach involving our Services, please:
1. Open an **urgent ticket** in our Discord Support Server
2. Mark the ticket as `SECURITY - DATA BREACH`
3. Provide all available information

---

## ARTICLE 10: CHILDREN'S PRIVACY

### 10.1 Age Limitation

Our Services are **not directed to children under 13 years of age** (or under the age of digital consent in your jurisdiction, which may be up to 16 in some EU countries).

### 10.2 No Knowing Collection

We do **not knowingly collect Personal Data from children under 13**. If we become aware that a child under 13 has provided us with Personal Data:

1. We will delete that data as soon as practicable
2. We will take reasonable steps to ensure the child stops using our Services
3. We will notify the parent or guardian if contact information is available

### 10.3 Parental Rights

If you are a parent or guardian and believe your child under 13 has provided Personal Data to us:
- Open a ticket in our Discord Support Server
- Provide verification of your parental relationship
- Request deletion of your child's data
- We will respond within 72 hours

### 10.4 COPPA Compliance (United States)

We comply with the Children's Online Privacy Protection Act (COPPA). Our COPPA compliance measures include:
- Age gating where technically feasible
- Prohibition of targeted advertising to children
- No collection of persistent identifiers beyond what Discord inherently provides
- Prompt deletion upon discovery

---

## ARTICLE 11: YOUR ADDITIONAL RIGHTS AND CHOICES

### 11.1 Right to Opt-Out of Non-Essential Processing

While most processing is essential for Service operation, you may opt out of:
- **Analytics collection** (command usage statistics)
- **Error reporting** (automated crash reports)

To opt out, open a ticket with your request.

### 11.2 Right to Access Portable Data

You may request an export of your Personal Data in a machine-readable format (JSON). Submit a ticket with `DATA EXPORT REQUEST` in the subject.

### 11.3 Right to Rectification

If any data we hold about you is inaccurate or incomplete, open a ticket with `DATA CORRECTION REQUEST` and specify the correct information.

### 11.4 Right to Lodge a Complaint

If you believe we have violated applicable data protection laws, you have the right to lodge a complaint with your local supervisory authority. For EU Users, a list of Data Protection Authorities is available at [https://edpb.europa.eu/about-edpb/about-edpb/members_en](https://edpb.europa.eu/about-edpb/about-edpb/members_en).

We encourage you to contact us first so we may attempt to resolve your concern informally.

---

## ARTICLE 12: COOKIES AND TRACKING TECHNOLOGIES

Our Bots operate within Discord's environment and do **not** use:
- HTTP cookies
- Web beacons or pixel tags
- Local storage (browser)
- Fingerprinting techniques

However, Discord's client applications (web, desktop, mobile) may use cookies and local storage. These are governed by Discord's Privacy Policy, not this document.

---

## ARTICLE 13: THIRD-PARTY LINKS AND SERVICES

Our Bots or associated communications may contain links to:
- Discord invite links
- GitHub repositories
- External documentation sites
- Support resources

We are **not responsible** for the privacy practices of any third-party services. We encourage you to read the privacy policies of any external sites you visit.

---

## ARTICLE 14: CHANGES TO THIS PRIVACY POLICY

### 14.1 Policy Updates

We may update this Privacy Policy from time to time to reflect changes in our practices, legal requirements, or Service features.

### 14.2 Notification of Material Changes

For material changes, we will provide reasonable notice through:

| Channel | Timing |
|---------|--------|
| Discord Support Server announcement | At least 7 days before effective date |
| Portfolio Manager Bot status message | At least 7 days before effective date |
| Update to "Last Updated" date | Immediately upon change |

### 14.3 Your Continued Use

Your continued use of our Services after the effective date of any changes constitutes your acceptance of the updated Privacy Policy. If you do not agree to the changes, you must:
1. Stop using all Network Bots
2. Remove our Bots from your Guilds
3. Submit a data deletion request via ticket

### 14.4 Change Log

| Version | Effective Date | Summary of Changes |
|---------|----------------|---------------------|
| 1.0 | 5/22/2026 | Initial publication |

---

## ARTICLE 15: SPECIFIC PROVISIONS FOR THE PORTFOLIO MANAGER BOT

The Portfolio Manager Bot serves as the central coordination point for the Network and processes:

| Data Category | Specifics |
|---------------|-----------|
| **Bot Registrations** | Information about Bots registered in the Network |
| **Verification Status** | User verification across all Network Bots |
| **User-Bot Relationships** | Which users have interacted with which Bots |

These additional data points are processed under the same retention policies and deletion procedures described elsewhere in this Policy.

---

## ARTICLE 16: COMPLIANCE CERTIFICATIONS

While we are not currently formally certified, we maintain compliance with:

- **GDPR (EU)** – Article 30 record of processing activities maintained
- **CCPA/CPRA (California)** – Data inventory and mapping completed
- **ISO/IEC 27001** – Best practices followed (full certification planned)

---

## ARTICLE 17: CONTACT AND DATA SUBJECT REQUEST SUMMARY

| Request Type | Submission Channel | Required Information | Expected Response |
|--------------|-------------------|---------------------|-------------------|
| **Data Deletion** | Ticket in Discord Support Server | User ID, deletion scope | 7-14 days |
| **Data Access/Export** | Ticket in Discord Support Server | User ID, export request | 14 days |
| **Data Correction** | Ticket in Discord Support Server | User ID, correction details | 7 days |
| **Privacy Question** | Ticket in Discord Support Server | Your question | 48 hours |
| **Data Breach Report** | Urgent ticket (marked SECURITY) | All available information | 4 hours |
| **DPO Contact** | Ticket or email | Purpose of contact | 72 hours |

### Primary Contact Channel

**Discord Support Server:** https://discord.gg/UNdA2PCeDY  
**Method:** Open a ticket in the designated support channel  
**Availability:** 24/7 for ticket submission; responses within 48-72 hours

### Secondary Contact (Discord Unavailable)

**Email:** w1jzw1.q9@atomicmail.io  
**Please note:** Tickets submitted via Discord receive priority handling. Only use email if you cannot access Discord.

---

## ARTICLE 18: ACKNOWLEDGEMENT

**BY USING ANY BOT WITHIN THE DISCORD BOT NETWORK, YOU ACKNOWLEDGE THAT YOU HAVE READ, UNDERSTOOD, AND AGREE TO THIS PRIVACY POLICY.**

You specifically acknowledge and agree that:

1. Data deletion requests must be submitted through the ticketing system in our Discord Support Server;
2. A dedicated automated deletion tool is currently under development;
3. Your data may be processed as described in Article 4;
4. You have the rights described in Article 6;
5. Our Services are provided "AS IS" as further described in the Terms of Service.

---

**Issued by authority of the Discord Bot Network**

**w1-c951**  
*Data Controller*

---

*Document Version 1.0 | Effective 5/22/2026*

*This Privacy Policy applies to all current and future Bots within the Portfolio Management System.*

*Questions? Open a ticket in our Discord Support Server.*
