# Data Loss Prevention (DLP)

## 1. Purpose
DLP identifies sensitive information and applies policies to prevent unauthorized disclosure. It complements access control, encryption and incident response; it does not replace them.

## 2. Data states
| State | Example | Control |
|---|---|---|
| At rest | Documents in cloud storage | Discovery and classification |
| In motion | Email or web upload | Inspection and policy enforcement |
| In use | Copying a document to USB | Endpoint controls |

## 3. Architecture
```mermaid
flowchart LR
 A[Endpoint or SaaS] --> B[Inspection]
 B --> C[Classification and context]
 C --> D[Policy engine]
 D --> E[Allow or warn or block]
 D --> F[Incident queue]
 F --> G[Analyst review]
```
Endpoint agents inspect supported local actions; network controls inspect visible traffic; cloud API connectors inspect supported SaaS objects. Encrypted traffic and unsupported file formats can limit visibility.

## 4. Detection methods
- Regular expressions identify patterns; context and checksums improve precision.
- Exact Data Match compares against known structured records using product-specific protected matching mechanisms.
- Document fingerprinting detects content resembling reference documents.
- OCR extracts text from supported images.
- Labels and metadata provide classification context but may be missing or incorrect.

## 5. Policy design
Define sensitive data, users, destinations, exceptions, severity and response. Start in monitoring mode, review matches, pilot warnings and then enforce blocking after approval.

| Scenario | Condition | Response |
|---|---|---|
| Confidential file sent externally | Label and external recipient | Block or approved exception |
| Synthetic customer IDs uploaded to personal storage | Pattern plus destination | Alert and block |
| Internal approved collaboration | Managed destination | Allow and audit |

## 6. Classification and declassification
Public, Internal, Confidential and Restricted are illustrative levels. Define owners and permitted destinations for each. Require justification for downgrades where supported; review high-risk downgrades separately. A justification is not necessarily an approval workflow.

## 7. Incident response
Validate the match, determine the user and destination, assess exposure, preserve evidence under approved retention rules, contain the incident and document closure. Distinguish legitimate business activity from malicious or accidental disclosure.

## 8. KPIs
- Confirmed incident rate = confirmed incidents / reviewed alerts.
- False-positive rate among reviewed alerts = false positives / reviewed alerts.
- Mean time to triage = total time to triage / triaged incidents.
- Coverage = monitored eligible endpoints / eligible endpoints.
Report denominators, time windows and unreviewed alerts. Avoid treating every blocked action as a confirmed breach.

## 9. Lab
Create synthetic records such as LAB-CUST-123456 and a regex `LAB-CUST-[0-9]{6}`. Configure an alert-only rule for a test destination, upload a matching file and a nonmatching file, compare events, then test blocking in an isolated scope. Record expected and actual results. Never use real customer records.

## 10. Interview questions
**DLP vs CASB?** DLP protects sensitive data; CASB provides visibility and controls over cloud application use and may include DLP.

**How do you reduce false positives?** Combine patterns with context, thresholds and approved exceptions, then validate against representative samples.

**Does DLP prevent all leaks?** No. Coverage, encryption, unsupported channels and policy quality matter.

## References
- [Microsoft Purview DLP](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
