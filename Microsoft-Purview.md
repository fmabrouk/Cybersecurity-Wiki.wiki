# Microsoft Purview — Information Protection and DLP

## 1. Architecture
Purview provides data security, governance and compliance capabilities. This guide focuses on Microsoft 365 information protection and DLP. AIP is a historical Azure Information Protection product name; MIP refers to Microsoft Information Protection technologies.
```mermaid
flowchart LR
 A[Office or Exchange or SharePoint] --> B[Labels and sensitive information types]
 B --> C[DLP policy evaluation]
 C --> D[Policy tip or restriction]
 C --> E[Alerts and audit]
```

## 2. Sensitivity labels
Labels classify content and can apply markings or encryption where supported. Publishing a label makes it available to scoped users; it does not automatically label every document. Configure label priority and publishing policies separately.

| Label | Example handling |
|---|---|
| Public | Approved public content |
| Internal | Internal collaboration |
| Confidential | Restricted sharing |
| Secret | Strong restrictions and approved access |

These are example labels, not Microsoft defaults.

## 3. Sensitive information types
SITs detect patterns using primary elements, supporting evidence, proximity and confidence. Custom SITs can identify organization-specific identifiers. EDM is useful for known structured records. Test against positive and negative synthetic examples.

## 4. DLP policy configuration
In the Purview portal, locate Data Loss Prevention and create a custom policy. Select supported locations, scope test users, define conditions such as SIT or sensitivity label, configure actions and notifications, and run in simulation before enforcement. Review matches and refine exceptions. Exact menus and actions vary by workload and licensing.

## 5. Downgrade and external sharing
Configure label policy settings for downgrade justification where supported. For a Secret document, test external email and sharing restrictions separately: label encryption and DLP restrictions are distinct controls. Verify behavior in supported Office clients and workloads. Do not assume a downgrade justification requires manager approval.

## 6. PowerShell and audit
Use an authorized administrative account with appropriate roles. The following commands are read-only examples; audit operations and available records vary by workload.
```powershell
Connect-IPPSSession
Get-Label | Select-Object DisplayName, Name, Guid
Get-LabelPolicy
$end = Get-Date
$start = $end.AddDays(-7)
Search-UnifiedAuditLog -StartDate $start -EndDate $end -ResultSize 1000 |
  Select-Object CreationDate, Operations, UserIds, AuditData |
  Export-Csv ./audit-sample.csv -NoTypeInformation -Encoding UTF8
```
This is a sample, not a complete audit export. For production reporting implement supported pagination, deduplication, time slicing and error handling. Inspect AuditData JSON to identify relevant label events and identifiers before mapping them to display names. Protect exported audit data.

## 7. Multilingual rollout
Define localized label names and descriptions, publish to a pilot group, test Office clients in each target language, and allow for policy propagation. Validate supported client versions rather than assuming legacy Office behaves like current Microsoft 365 Apps.

## 8. KPIs
Track label adoption, reviewed downgrade events, DLP alerts by severity and confirmed incidents. Separate eligible licensed users from active users. Licensing differs by feature; consult current service descriptions before rollout.

## 9. Practical lab
Create a test label and a custom SIT for LAB-CUST identifiers. Publish to a pilot account. Create a DLP policy in simulation, test an external email with synthetic content, inspect the event and then enable enforcement only for the test scope. Document the expected result, observed result and rollback.

## 10. Interview questions
**Label vs SIT?** A label represents classification; a SIT detects sensitive content.

**DLP vs encryption?** DLP controls actions; encryption protects content access according to rights and supported clients.

**Why simulation first?** To measure impact and tune conditions before disrupting business workflows.

## References
- [Microsoft Purview documentation](https://learn.microsoft.com/en-us/purview/)
- [Sensitivity labels](https://learn.microsoft.com/en-us/purview/sensitivity-labels)
