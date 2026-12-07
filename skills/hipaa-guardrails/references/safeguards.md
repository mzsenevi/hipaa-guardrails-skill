# HIPAA safeguards for developers

Last reviewed: 2026-12-03. Applies to the HIPAA Security Rule currently in force (45 CFR Part 164, Subpart C) and the parts of the Privacy and Breach Notification Rules that developers touch. This is a practical summary, not legal advice. Check the sources at the end for exact wording.

## Contents

1. Who this applies to
2. What counts as PHI
3. Required vs addressable
4. Technical safeguards as developer checks
5. Administrative items developers touch
6. Minimum necessary
7. Audit trails
8. Encryption and breaches
9. Documentation and retention
10. Sources

## 1. Who this applies to

- **Covered entities**: health plans, healthcare clearinghouses, and healthcare providers that do certain electronic transactions.
- **Business associates**: anyone who creates, receives, maintains or transmits PHI on behalf of a covered entity. A software company building or running a system that holds a provider's patient data is usually a business associate, and so are its subcontractors (hosting, database, email provider and so on) when PHI reaches them.
- Every business associate relationship needs a Business Associate Agreement (BAA). In code terms: every vendor that PHI reaches needs a BAA, including logging, error tracking, email and AI services.
- **Conduit exception**: services that only transport information and do not store it beyond what transmission needs (the postal service, couriers, and internet or phone carriers) are generally not business associates. Couriers such as FedEx or UPS often fall here and usually do not sign BAAs. It is less clear-cut when PHI is sent to a courier's API and stored in their systems (for example names and addresses on shipping labels). Record these vendors in vendors.md with BAA status "Conduit? Confirm with compliance lead", keep the data sent to the minimum needed for delivery, and never send health details to them.
- Consumer health apps that are not working for a covered entity may fall outside HIPAA but under other laws (for example the FTC Health Breach Notification Rule or state laws). Flag this to the user rather than deciding it.

## 2. What counts as PHI

PHI is health information that identifies a person, or could reasonably be used to identify them, and is held by a covered entity or business associate. ePHI is PHI in electronic form. Health data becomes PHI when it is linked to an identifier. For example, glucose data on its own is not PHI, but glucose data linked to a patient ID, name, date or email is.

The 18 Safe Harbor identifiers (45 CFR 164.514(b)(2)):

1. Names
2. Geographic units smaller than a state (street, city, county, most ZIP codes)
3. Dates (except year) directly related to a person: birth, admission, discharge, death, test dates. Also ages over 89
4. Phone numbers
5. Fax numbers
6. Email addresses
7. Social Security numbers
8. Medical record numbers
9. Health plan beneficiary numbers
10. Account numbers
11. Certificate or license numbers
12. Vehicle identifiers and serial numbers, including license plates
13. Device identifiers and serial numbers
14. Web URLs
15. IP addresses
16. Biometric identifiers (fingerprints, voice prints)
17. Full-face photos and comparable images
18. Any other unique identifying number, characteristic or code (this can include internal patient IDs if they can be linked back)

Developer notes:

- Internal UUIDs are still identifiers if anyone with access can map them to a person. Treat "pseudonymized" data as PHI unless it has been properly de-identified.
- Device IDs, IP addresses and test dates are easy to miss. So are free-text notes, chat messages, file uploads and memo fields, which can contain anything.
- De-identification has two routes: remove all 18 identifiers with no actual knowledge that the rest could identify someone (Safe Harbor), or get a documented expert determination. Removing names alone is not de-identification.

## 3. Required vs addressable

Each implementation specification is either required or addressable. Addressable does not mean optional. It means you either implement it, document an equivalent alternative, or document why it is not reasonable and appropriate. When a project skips an addressable item, record the reason in docs/hipaa/safeguards.md.

## 4. Technical safeguards as developer checks (45 CFR 164.312)

**Access control, 164.312(a)**

- Unique user identification (required): every person has their own account. No shared logins, shared admin accounts, or API keys shared between people.
- Emergency access procedure (required): a documented way to reach PHI in an emergency, for example a logged break-glass admin process.
- Automatic logoff (addressable): sessions expire after inactivity. Check session and token lifetimes.
- Encryption and decryption (addressable): PHI at rest is encrypted. In practice, managed databases and storage with encryption enabled, plus field-level encryption for especially sensitive fields when justified.
- Developer checks: authorization is enforced on the server for every read and write of PHI; users can only reach records in their scope; privileged keys and service accounts never reach the browser or mobile app.

**Audit controls, 164.312(b)** (required)

- Mechanisms that record and examine activity in systems containing PHI. See section 7.

**Integrity, 164.312(c)**

- PHI is protected from improper change or deletion. Mechanism to authenticate ePHI (addressable): a way to detect that data was altered, for example change audit trails, file checksums, database constraints.
- Developer checks: deletes of PHI are deliberate, confirmed and logged; bulk updates are restricted to the right roles; backups exist and restore has been tested.

**Person or entity authentication, 164.312(d)** (required)

- The system verifies that a user is who they claim to be. Strong passwords at minimum; multi-factor authentication is strongly recommended (and is in the proposed rule).
- Developer checks: password reset flows cannot be abused for account takeover; service-to-service calls are authenticated, not protected only by an unlisted URL.

**Transmission security, 164.312(e)**

- Integrity controls and encryption in transit (both addressable, but expected in practice): TLS everywhere, including internal service calls and database connections. HSTS on web apps.
- Developer checks: no PHI over plain HTTP, and none in email or SMS bodies unless the vendor is covered and the content is deliberately minimal.

## 5. Administrative items developers touch (45 CFR 164.308)

- **Risk analysis and risk management** (required): an accurate, current assessment of risks to ePHI. docs/hipaa is input to this, not a replacement.
- **Information system activity review** (required): someone actually reviews audit logs and access reports. Logs nobody reads do not meet this.
- **Workforce security and access management**: access is granted by role and removed promptly when someone leaves or changes role. Check that deactivating a user really cuts off access (sessions, API keys, tokens).
- **Security incident procedures** (required): a way to detect, respond to and document incidents.
- **Contingency plan**: data backup, disaster recovery and emergency mode operation plans are required; testing and criticality analysis are addressable.
- **Business associate contracts, 164.308(b)**: BAAs with every vendor that handles PHI.
- **Evaluation** (required): periodic technical and non-technical evaluation, including after major changes.

Physical safeguards (164.310) mostly sit with cloud providers under their BAA, but workstation and device rules still apply to the team's own laptops and phones.

## 6. Minimum necessary (45 CFR 164.502(b), 164.514(d))

Use, disclose and request only the PHI needed for the purpose. In code:

- Select only the columns a role needs. Do not send whole records to the client "just in case".
- Admin, support and analytics roles often need counts, IDs or de-identified data, not names and contact details.
- Scope exports and reports by role and purpose, and record the purpose.

## 7. Audit trails

A useful audit trail records who did what to which record, when, and from where: user ID, role, action (view, create, update, delete, export, download), record or resource ID, timestamp, and request metadata such as IP and user agent.

- Log reads of sensitive PHI, not only writes, at least for exports, downloads and bulk views.
- Protect audit logs from editing or deletion by ordinary users, including app admins.
- Avoid copying full PHI values into audit logs where IDs are enough. If before and after values are stored, the audit log itself is PHI and needs the same protection.
- HIPAA does not set one log retention period, but the 6 year documentation rule is a common anchor. Record the chosen period in docs/hipaa/safeguards.md.

## 8. Encryption and breaches (45 CFR 164.400 to 414)

- A breach of unsecured PHI generally requires notifying affected individuals without unreasonable delay and no later than 60 days after discovery, plus HHS and, for large breaches, the media.
- PHI encrypted in line with HHS guidance (which points to NIST standards), with keys kept separate, is not "unsecured", so losing encrypted data may not be a reportable breach. This is the strongest practical argument for encryption at rest and in transit.

## 9. Documentation and retention (45 CFR 164.316)

Policies, procedures and required records (including risk analyses) must be kept for 6 years from creation or last effective date, whichever is later. docs/hipaa and its review notes are useful evidence, so keep them in version control.

## 10. Sources

Verify links and wording before relying on them.

- HHS, Summary of the HIPAA Security Rule: https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html
- 45 CFR Part 164 (eCFR): https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164
- HHS, De-identification guidance: https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html
- HHS, Breach Notification Rule: https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html
- HHS, Guidance on cloud computing: https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html
- HHS, Guidance on online tracking technologies: https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/hipaa-online-tracking/index.html
- HHS, Security Rule guidance (including NIST SP 800-66): https://www.hhs.gov/hipaa/for-professionals/security/guidance/index.html
