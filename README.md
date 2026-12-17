# Cybersecurity Study Notes — Lordson Mboko Mavungu

Plain-language study guides and checklists written while completing the Google Cybersecurity Certificate at Southern Maine Community College (SMCC) in Portland, Maine.

## Lesson 1: The CIA Triad

The **CIA Triad** is a core security model used to protect data and systems across three pillars:

| Pillar | Core Goal | Everyday Example | Common Controls |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Keep data private so only authorized users can read it | Locking a payroll sheet so only HR can open it | Encryption, MFA, least-privilege permissions |
| **Integrity** | Keep data accurate and unchanged unless authorized | Making sure a bank transfer amount is not altered in transit | File hashing, digital signatures, version history |
| **Availability** | Keep systems and data reachable when authorized users need them | Keeping a clinic portal online during peak hours | Tested backups, redundant servers, DDoS filtering |

### Quick Scenario Check
- **Stolen password database:** Breaks **Confidentiality** because unauthorized people can view private credentials.
- **Edited grade record:** Breaks **Integrity** because stored data was changed without permission.
- **Ransomware locking hospital files:** Breaks **Availability** immediately (and often **Confidentiality** if files were copied before encryption).

### Risk Formula Connection
Security teams evaluate threats against the CIA Triad using:

`Risk = Threat x Vulnerability x Impact`

Strong controls shrink vulnerabilities or limit impact so one mistake does not compromise all three pillars at once.
