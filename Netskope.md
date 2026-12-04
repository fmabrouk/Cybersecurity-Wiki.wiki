# Netskope — SSE and Cloud DLP

## 1. Concepts
SSE combines cloud-delivered security capabilities such as CASB, SWG and ZTNA. SASE combines security with wide-area networking capabilities. CASB controls cloud application usage; SWG protects web access; ZTNA grants application-specific access based on policy.

## 2. Architecture
```mermaid
flowchart LR
 A[Managed endpoint] --> B[Netskope Client or steering]
 B --> C[Netskope cloud inspection]
 C --> D[SaaS or web destination]
 C --> E[Policy and DLP events]
 F[SaaS API connector] --> G[Stored content inspection]
 G --> E
```
Inline controls evaluate supported traffic in transit; API-based controls inspect supported cloud data and activities using granted API permissions. They are complementary, not interchangeable.

## 3. Traffic steering
Plan which users, devices and traffic are in scope. Deploy the client to a pilot group using approved device management. Validate identity, connectivity, steering status and application compatibility. TLS inspection requires managed trust configuration and approved exclusions. Never disable certificate validation to resolve a deployment issue.

## 4. Policy objects
Typical administration areas include steering configuration, application visibility, real-time protection, DLP rules and profiles, API-enabled protection and event investigation. Menu names vary by tenant release and entitlements.

A DLP rule defines detection criteria; a profile groups relevant detection logic for use in policy. A real-time policy combines identity, application, activity, destination and inspection conditions with an action.

## 5. Example policy matrix
| Context | Detection | Action |
|---|---|---|
| Personal cloud storage upload | Synthetic customer identifier | Block and alert |
| Corporate storage upload | Same identifier | Allow or audit according to policy |
| External sharing of restricted content | Supported classification signal | Restrict or alert |

Distinguish corporate and personal application instances where supported. Verify supported activities, label inspection and actions for each application.

## 6. API connectors
Use an authorized SaaS test tenant, grant the documented least-privilege permissions, configure scope and inspect supported objects. API inspection may be asynchronous. Remediation actions depend on the connector and permissions. Review and revoke access when the lab ends.

## 7. Lab: cloud DLP
1. Prepare a synthetic file containing LAB-CUST-123456.
2. Define a custom pattern and test it against positive and negative files.
3. Create a DLP profile and an alert-only real-time policy for a test group and supported upload activity.
4. Verify that traffic is steered and the destination is correctly identified.
5. Upload the test file and inspect the resulting event.
6. Enable blocking only in the pilot scope; repeat the test and document rollback.

## 8. Investigation and troubleshooting
Check client connectivity, identity mapping, policy scope and order, application instance, activity support, inspection exclusions and detection confidence. Review timestamps, matched policy and action. Limit access to captured sensitive evidence.

## 9. KPI and operations
Track steered endpoint coverage, policy matches, confirmed incidents, false positives and triage time. Distinguish API discoveries from inline blocked actions. Use approved event exports or integrations for SIEM reporting.

## 10. Interview questions
**Inline vs API?** Inline evaluates supported traffic during access; API evaluates supported SaaS data and events through the provider API.

**CASB vs SWG?** CASB focuses on cloud application use and data controls; SWG focuses on web traffic security.

**Why is a rule not triggering?** Check steering, scope, policy ordering, supported activity and detection criteria.

## References
- [Netskope documentation](https://docs.netskope.com/)
- [Netskope](https://www.netskope.com/)
