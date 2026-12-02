# Microsoft Entra ID — IAM Security Findings and Remediation Report

## Executive Summary

This report documents identity and access management security observations, remediation activities, control validation gaps, and recommended corrective actions identified within a simulated financial services organization using Microsoft Entra ID.

The assessment focused on identity provisioning, role-based access control, least privilege, enterprise application access management, administrative privileges, audit logging, and identity lifecycle management.

The objective is to demonstrate a structured approach to security findings management, risk-based remediation prioritization, control validation, and audit readiness.

All technical activities were conducted within a controlled, non-production lab environment.

---

## Assessment Objectives

- Identify identity and access management security weaknesses.
- Document observed security conditions and associated risks.
- Evaluate existing control configurations.
- Perform selected corrective actions within the lab.
- Establish traceability between risks, controls, findings, and remediation activities.
- Define remediation ownership and target completion timelines.
- Establish validation and closure criteria.
- Support security governance and audit readiness.

---

## Assessment Methodology

The assessment followed a structured security findings management lifecycle:

1. Identify the security observation.
2. Evaluate the associated risk.
3. Determine the relevant security controls.
4. Assign a proposed severity classification.
5. Identify corrective actions.
6. Perform remediation where supported by the lab.
7. Review available supporting evidence.
8. Document residual risks and validation limitations.
9. Establish closure criteria.
10. Recommend ongoing monitoring.

---

## Severity Classification

| Severity | Description |
|---|---|
| Critical | Exposure that could result in severe organizational compromise and requires immediate action. |
| High | Significant security exposure requiring prioritized remediation. |
| Medium | Security weakness requiring corrective action within an established timeframe. |
| Low | Limited security exposure or an opportunity to strengthen existing controls. |

Severity classifications represent illustrative risk-based assessments for the simulated organization and do not represent independently verified production risk ratings.

---

## Finding Status Definitions

| Status | Description |
|---|---|
| Open | Corrective action has not been completed or the identified condition has not been evaluated. |
| Partially Remediated | Selected corrective actions were completed, but additional implementation or validation is required. |
| Remediated — Lab Scope | The specified corrective action was demonstrated within the limited lab scope. |
| Closed | Remediation has been completed, independently validated, and formally approved for closure. |

No findings are classified as formally closed because independent production control validation was outside the scope of this project.

---

## Security Findings Register

| Finding ID | Security Observation | Related Risk | Related Control | Proposed Severity | Status |
|---|---|---|---|---|---|
| FND-001 | Enterprise application access restrictions require additional validation | IAM-001, IAM-005 | CTRL-004, CTRL-005 | High | Partially Remediated |
| FND-002 | Administrative privileges require least privilege governance | IAM-002, IAM-007 | CTRL-003, CTRL-006, CTRL-010 | High | Partially Remediated |
| FND-003 | Application access revocation requires end-to-end validation | IAM-003 | CTRL-009 | High | Partially Remediated |
| FND-004 | Employee offboarding controls require lifecycle automation and validation | IAM-003 | CTRL-011 | High | Partially Remediated |
| FND-005 | Identity audit monitoring requires additional governance | IAM-004, IAM-007 | CTRL-007, CTRL-008, CTRL-016 | Medium | Open |
| FND-006 | Periodic access certification was not evaluated | IAM-006 | CTRL-012 | Medium | Open |
| FND-007 | Multifactor authentication was not evaluated | IAM-008 | CTRL-013 | High | Open |
| FND-008 | Conditional Access policies were not evaluated | IAM-008 | CTRL-014 | High | Open |
| FND-009 | Privileged Identity Management was not evaluated | IAM-002, IAM-007 | CTRL-015 | High | Open |
| FND-010 | Selected administrative role removal was performed | IAM-002, IAM-003 | CTRL-010 | High | Remediated — Lab Scope |

Findings include observed control conditions, demonstrated remediation activities, and untested control areas.

An untested control does not establish that the control is absent or ineffective.

---

## Detailed Security Findings

### FND-001 — Enterprise Application Access Restrictions

**Proposed Severity:** High

**Status:** Partially Remediated

**Related Controls:** CTRL-004, CTRL-005

#### Security Observation

Enterprise application assignment requirements and authorized user assignments were configured within Microsoft Entra ID.

Application visibility was reviewed; however, complete end-to-end authentication and authorization testing was not performed.

#### Potential Business Impact

- Unauthorized access to sensitive business applications.
- Exposure of confidential financial information.
- Inappropriate application entitlements.
- Increased regulatory and operational risk.

#### Lab Remediation Activities

- Configured enterprise application assignment requirements.
- Assigned application access to an authorized simulated identity.
- Reviewed application visibility and user assignments.

#### Supporting Evidence

- Enterprise application creation.
- Application access restrictions.
- Application user assignment.
- Application access validation.

#### Recommended Corrective Actions

- Establish documented application access approval workflows.
- Require business owner authorization.
- Perform authorized and unauthorized application access testing.
- Validate direct application access restrictions.
- Establish periodic application entitlement reviews.

**Proposed Owner:** Application Security

**Proposed Target:** 30 days

#### Closure Criteria

- Authorized users successfully authenticate to the application.
- Unauthorized users are denied access.
- Direct application access restrictions are validated.
- Supporting test evidence is documented and reviewed.

---

### FND-002 — Least Privilege and Administrative Access

**Proposed Severity:** High

**Status:** Partially Remediated

**Related Controls:** CTRL-003, CTRL-006, CTRL-010

#### Security Observation

Administrative role assignments and permission differences were reviewed within the lab.

Selected administrative privileges were assigned and subsequently removed. Enterprise-wide least privilege enforcement was not established.

#### Potential Business Impact

- Excessive administrative privileges.
- Unauthorized configuration changes.
- Increased insider threat exposure.
- Potential compromise of sensitive identity resources.

#### Lab Remediation Activities

- Reviewed restricted administrative permissions.
- Assigned a selected administrative directory role.
- Reviewed permission differences.
- Removed the selected administrative role.

#### Supporting Evidence

- Restricted application permissions.
- Administrator role assignment.
- Authorized application permissions.
- Privileged role removal.

#### Recommended Corrective Actions

- Establish standardized administrative role definitions.
- Implement documented privileged access approval requirements.
- Conduct periodic administrative entitlement reviews.
- Implement time-limited privileged access.
- Evaluate segregation of duties requirements.

**Proposed Owner:** IAM Governance

**Proposed Target:** 60 days

#### Closure Criteria

- Administrative privileges are aligned with authorized responsibilities.
- Excessive privileges are identified and removed.
- Privileged access approvals are documented.
- Periodic entitlement reviews are established.

---

### FND-003 — Application Access Revocation

**Proposed Severity:** High

**Status:** Partially Remediated

**Related Control:** CTRL-009

#### Security Observation

A previously assigned enterprise application entitlement was manually removed.

The access removal event and subsequent application visibility were reviewed. Direct application access denial and active session termination were not fully validated.

#### Potential Business Impact

- Retained access following entitlement removal.
- Unauthorized access to sensitive applications.
- Continued access through existing application sessions.
- Increased exposure to data leakage.

#### Lab Remediation Activities

- Removed the application entitlement.
- Reviewed the access revocation audit event.
- Reviewed subsequent application visibility.

#### Supporting Evidence

- Application access revocation.
- Access revocation audit log.
- Final access validation.

#### Recommended Corrective Actions

- Validate direct application access denial.
- Evaluate active session termination.
- Confirm downstream entitlement removal.
- Establish access revocation service-level requirements.

**Proposed Owner:** IAM Operations

**Proposed Target:** 30 days

#### Closure Criteria

- Application access is removed from the identity.
- Direct application access attempts are denied.
- Applicable active sessions are terminated.
- Downstream access removal is verified.
- Revocation evidence is retained.

---

### FND-004 — Employee Offboarding

**Proposed Severity:** High

**Status:** Partially Remediated

**Related Control:** CTRL-011

#### Security Observation

Selected employee offboarding activities were simulated through application entitlement removal and administrative role removal.

Complete employee termination workflows, account disabling, session revocation, and automated downstream deprovisioning were not evaluated.

#### Potential Business Impact

- Retained access following employee termination.
- Unauthorized access by former employees.
- Orphaned accounts and entitlements.
- Failure to meet termination service-level requirements.

#### Lab Remediation Activities

- Removed selected application access.
- Removed selected administrative privileges.
- Reviewed supporting audit evidence.
- Reviewed final application visibility.

#### Supporting Evidence

- Application access revocation.
- Access revocation audit log.
- Privileged role removal.
- Final access validation.

#### Recommended Corrective Actions

- Integrate identity lifecycle management with authoritative HR systems.
- Establish automated termination workflows.
- Disable terminated employee accounts.
- Revoke applicable active sessions.
- Remove downstream application entitlements.
- Monitor termination SLA compliance.

**Proposed Owner:** IAM Operations

**Proposed Target:** 60 days

#### Closure Criteria

- Employee termination events trigger documented offboarding workflows.
- Accounts are disabled within approved SLA requirements.
- Application and administrative access are removed.
- Applicable active sessions are revoked.
- Downstream deprovisioning is verified.
- Supporting audit evidence is retained.

---

### FND-005 — Identity Audit Monitoring

**Proposed Severity:** Medium

**Status:** Open

**Related Controls:** CTRL-007, CTRL-008, CTRL-016

#### Security Observation

Microsoft Entra audit logs and selected administrative event details were reviewed.

Continuous monitoring, automated alerting, centralized log integration, and formal escalation procedures were not established within the lab.

#### Potential Business Impact

- Delayed detection of unauthorized administrative activities.
- Reduced visibility into identity security incidents.
- Incomplete investigation evidence.
- Increased incident response time.

#### Existing Lab Activities

- Reviewed application audit logs.
- Examined selected audit event details.
- Reviewed initiating identities and target resources.
- Examined modified properties.
- Reviewed access revocation events.

#### Supporting Evidence

- Application audit logs.
- Audit event details.
- Audit event target verification.
- Audit event modified properties.
- Access revocation audit log.

#### Recommended Corrective Actions

- Establish centralized identity audit monitoring.
- Define security log retention requirements.
- Implement automated alerts for privileged activities.
- Establish investigation and escalation procedures.
- Conduct periodic independent audit log reviews.

**Proposed Owner:** Security Operations

**Proposed Target:** 30 days

#### Closure Criteria

- Relevant identity audit events are centrally collected.
- Security alerts are configured and tested.
- Log retention requirements are documented.
- Investigation and escalation procedures are established.
- Monitoring effectiveness is validated.

---

### FND-006 — Periodic Access Certification

**Proposed Severity:** Medium

**Status:** Open

**Related Control:** CTRL-012

#### Security Observation

Periodic access certification campaigns were not performed within the lab.

The existence and effectiveness of enterprise access review controls were not established.

#### Potential Business Impact

- Accumulation of unnecessary access.
- Inappropriate application entitlements.
- Excessive administrative privileges.
- Reduced access governance accountability.

#### Recommended Corrective Actions

- Implement Microsoft Entra access reviews.
- Establish periodic certification schedules.
- Assign business and application owners as reviewers.
- Document reviewer decisions.
- Remediate inappropriate entitlements.
- Monitor certification completion rates.

**Proposed Owner:** Identity Governance

**Proposed Target:** 90 days

#### Closure Criteria

- Access review campaigns are configured.
- Appropriate reviewers are assigned.
- Review decisions are documented.
- Inappropriate access is removed.
- Certification completion and remediation are validated.

---

### FND-007 — Multifactor Authentication

**Proposed Severity:** High

**Status:** Open

**Related Control:** CTRL-013

#### Security Observation

Multifactor authentication configuration and enforcement were not evaluated within the lab.

Authentication control effectiveness could not be established.

#### Potential Business Impact

- Account compromise resulting from stolen credentials.
- Unauthorized access to sensitive resources.
- Increased phishing-related exposure.
- Compromise of privileged identities.

#### Recommended Corrective Actions

- Establish organizational MFA requirements.
- Prioritize privileged and high-risk identities.
- Implement phishing-resistant authentication methods where appropriate.
- Establish documented authentication exception procedures.
- Validate MFA enforcement through controlled sign-in testing.

**Proposed Owner:** IAM Engineering

**Proposed Target:** 30 days

#### Closure Criteria

- Applicable identities are subject to approved MFA requirements.
- Authentication methods are appropriately configured.
- MFA enforcement is demonstrated through sign-in testing.
- Exceptions are documented and approved.
- Supporting authentication evidence is retained.

---

### FND-008 — Conditional Access

**Proposed Severity:** High

**Status:** Open

**Related Control:** CTRL-014

#### Security Observation

Microsoft Entra Conditional Access policies were not configured or evaluated within the documented lab activities.

Context-based access enforcement was not established.

#### Potential Business Impact

- Unauthorized access from unmanaged devices.
- Inappropriate access under elevated-risk conditions.
- Inconsistent authentication enforcement.
- Increased exposure to compromised identities.

#### Recommended Corrective Actions

- Establish risk-based Conditional Access requirements.
- Define appropriate user and application scope.
- Configure emergency access exclusions.
- Evaluate policies in report-only mode before enforcement.
- Conduct controlled access testing.
- Document policy exceptions and approval requirements.

**Proposed Owner:** IAM Engineering

**Proposed Target:** 30 days

#### Closure Criteria

- Conditional Access policies are configured and approved.
- Applicable exclusions are documented.
- Authorized and unauthorized access scenarios are tested.
- Policy enforcement results are reviewed.
- Supporting sign-in evidence is retained.

---

### FND-009 — Privileged Identity Management

**Proposed Severity:** High

**Status:** Open

**Related Control:** CTRL-015

#### Security Observation

Microsoft Entra Privileged Identity Management was not evaluated within the lab.

Time-limited administrative role activation, approval workflows, and automated privilege expiration were not demonstrated.

#### Potential Business Impact

- Persistent administrative privileges.
- Increased impact of compromised privileged accounts.
- Unauthorized administrative activities.
- Reduced privileged access accountability.

#### Recommended Corrective Actions

- Implement Privileged Identity Management.
- Establish eligible administrative role assignments.
- Require activation justification.
- Configure approval requirements where appropriate.
- Establish time-limited role activation.
- Review privileged activation audit records.

**Proposed Owner:** IAM Engineering

**Proposed Target:** 60 days

#### Closure Criteria

- Applicable privileged roles use approved eligible assignments.
- Activation requirements are configured.
- Time-limited activation is demonstrated.
- Privileges expire according to configured requirements.
- Supporting activation and audit evidence is reviewed.

---

### FND-010 — Administrative Role Removal

**Proposed Severity:** High

**Status:** Remediated — Lab Scope

**Related Control:** CTRL-010

#### Security Observation

A simulated identity was assigned an administrative directory role as part of the controlled lab activities.

The role was subsequently removed to demonstrate corrective privileged access management.

#### Potential Business Impact

If unnecessary administrative privileges were retained, the identity could maintain access beyond its authorized responsibilities.

#### Completed Lab Remediation

- Identified the selected administrative role assignment.
- Removed the administrative role from the simulated identity.
- Reviewed the post-remediation role configuration.

#### Supporting Evidence

- Administrator role assignment.
- Privileged role removal.

#### Validation Result

The selected administrative role removal was demonstrated through review of the post-remediation configuration.

#### Residual Risk

Enterprise-wide privilege expiration, periodic certification, session behavior, and independent production validation were outside the lab scope.

#### Recommended Enhancements

- Implement automated privilege expiration.
- Establish periodic privileged entitlement reviews.
- Implement Privileged Identity Management.
- Validate effective permissions following role removal.

**Proposed Owner:** IAM Engineering

**Lab Remediation Status:** Completed within documented scope.

Formal production closure has not been established.

---

## Findings Assessment Summary

| Metric | Count |
|---|---:|
| Total security findings and observations | 10 |
| High severity | 8 |
| Medium severity | 2 |
| Low severity | 0 |
| Critical severity | 0 |
| Open | 5 |
| Partially remediated | 4 |
| Remediated within lab scope | 1 |
| Formally closed | 0 |

The findings register includes overlapping control observations and untested control areas. The findings count should not be interpreted as the number of independently verified production vulnerabilities.

---

## Proposed Remediation Roadmap

### Phase 1 — Immediate Priorities (0–30 Days)

| Finding ID | Remediation Activity | Proposed Owner |
|---|---|---|
| FND-001 | Validate enterprise application access restrictions | Application Security |
| FND-003 | Validate end-to-end access revocation | IAM Operations |
| FND-005 | Establish identity monitoring and alerting | Security Operations |
| FND-007 | Implement and validate MFA requirements | IAM Engineering |
| FND-008 | Implement and validate Conditional Access | IAM Engineering |

### Phase 2 — Control Enhancement (31–60 Days)

| Finding ID | Remediation Activity | Proposed Owner |
|---|---|---|
| FND-002 | Strengthen least privilege governance | IAM Governance |
| FND-004 | Establish automated offboarding workflows | IAM Operations |
| FND-009 | Implement Privileged Identity Management | IAM Engineering |

### Phase 3 — Governance Maturity (61–90 Days)

| Finding ID | Remediation Activity | Proposed Owner |
|---|---|---|
| FND-006 | Establish periodic access certification | Identity Governance |
| FND-010 | Establish ongoing privileged access review and expiration controls | IAM Engineering |

Proposed timelines and ownership assignments are illustrative recommendations for the simulated organization.

---

## Proposed Remediation Governance Process

```mermaid
flowchart TD
    A[Identify Security Observation] --> B[Assess Risk and Severity]
    B --> C[Document Finding]
    C --> D[Assign Proposed Owner]
    D --> E[Develop Remediation Plan]
    E --> F[Implement Corrective Action]
    F --> G[Collect Supporting Evidence]
    G --> H[Validate Remediation]
    H --> I{Closure Criteria Met?}
    I -->|No| E
    I -->|Yes| J[Independent Review and Approval]
    J --> K[Close Finding]
    K --> L[Ongoing Control Monitoring]
```

The workflow represents a proposed enterprise findings management process. Independent review and formal closure were not performed within this lab.

---

## Proposed Security Governance Metrics

| Metric | Measurement | Illustrative Target |
|---|---|---|
| High-severity remediation compliance | High-severity findings remediated within SLA / High-severity findings due | 100% |
| Overall remediation SLA compliance | Findings remediated within SLA / Total findings due | 95% or greater |
| Overdue findings | Number of findings past approved target dates | 0 high-severity findings |
| Access revocation SLA compliance | Access removals completed within SLA / Total access removals due | 100% |
| Privileged access review completion | Completed privileged access reviews / Scheduled reviews | 100% |
| Access certification completion | Completed certifications / Required certifications | 100% |
| Remediation evidence completeness | Remediated findings with required evidence / Total remediated findings | 100% |
| Finding recurrence rate | Reopened or recurring findings / Previously closed findings reviewed | Downward trend |

These metrics represent proposed enterprise governance measurements. Production performance data was not collected or evaluated.

---

## Finding Closure Requirements

Before a security finding is formally closed, the following requirements should be satisfied:

- Corrective actions are completed.
- Supporting technical evidence is collected.
- Relevant control configurations are reviewed.
- Remediation effectiveness is validated.
- Residual risks are documented.
- Applicable exceptions are formally approved.
- Independent review is performed.
- Closure approval is documented.
- Ongoing monitoring requirements are established.

Completion of a technical configuration change alone does not establish formal finding closure.

---

## Security Framework Alignment

### NIST SP 800-53

| Control Reference | Control Description |
|---|---|
| AC-2 | Account Management |
| AC-3 | Access Enforcement |
| AC-6 | Least Privilege |
| IA-2 | Identification and Authentication |
| AU-2 | Event Logging |
| AU-6 | Audit Record Review, Analysis, and Reporting |
| CA-5 | Plan of Action and Milestones |

### CIS Controls

| Control Reference | Control Description |
|---|---|
| Control 5 | Account Management |
| Control 6 | Access Control Management |
| Control 8 | Audit Log Management |

Framework references represent illustrative alignment with relevant security objectives and do not establish formal compliance.

---

## Assessment Limitations

- Assessment activities were conducted within a non-production environment.
- Testing involved a limited number of simulated identities and applications.
- Complete end-to-end application authentication and authorization were not established.
- Automated employee lifecycle workflows were not evaluated.
- MFA and Conditional Access were not evaluated.
- Privileged Identity Management was not evaluated.
- Periodic access certification campaigns were not performed.
- Continuous privileged activity monitoring was not established.
- Proposed remediation timelines and ownership assignments were not operational commitments.
- Independent production control validation was not performed.
- Formal finding closure was outside the scope of the project.

---

## Conclusion

The Microsoft Entra ID lab demonstrates a structured approach to identity security findings management, risk assessment, corrective action, evidence collection, and remediation planning.

Selected technical remediation activities were demonstrated across enterprise application access management, administrative role management, access revocation, and employee offboarding scenarios.

The assessment also identified opportunities to strengthen authentication controls, privileged access governance, automated identity lifecycle management, access certification, and continuous security monitoring.

The findings register, remediation roadmap, proposed governance metrics, and closure requirements establish a foundation for enterprise identity security governance and audit readiness.

---

## Related Documentation

- [Project Overview](../README.md)
- [IAM Risk Assessment](iam-risk-assessment.md)
- [IAM Security Control Matrix](iam-control-matrix.md)
- [Architecture Diagrams](../diagrams/)
- [Technical Evidence](../screenshots/)
