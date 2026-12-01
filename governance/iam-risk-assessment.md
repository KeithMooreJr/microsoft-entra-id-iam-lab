
# Microsoft Entra ID — IAM Risk Assessment

## Executive Summary

This risk assessment evaluates identity and access management
risks within a simulated financial services organization using
Microsoft Entra ID.

The assessment examines identity provisioning, administrative
privileges, enterprise application access, audit logging,
and access deprovisioning.

The objective is to identify security risks, evaluate demonstrated
controls, document remaining exposure, and recommend additional
security improvements.

## Assessment Scope

The assessment covers:

- Microsoft Entra ID identities
- Enterprise application access
- Role-based access control (RBAC)
- Administrative directory roles
- Identity lifecycle management
- Audit logging and investigation
- Application access revocation
- Privileged role removal

The assessment is limited to a controlled, non-production
lab environment.

## Risk Assessment Methodology

Risk is evaluated using a qualitative likelihood and impact
methodology.

### Likelihood

| Rating | Description | Score |
|---|---|---:|
| Low | Unlikely to occur | 1 |
| Medium | Could reasonably occur | 2 |
| High | Likely to occur | 3 |

### Impact

| Rating | Description | Score |
|---|---|---:|
| Low | Limited operational or security impact | 1 |
| Medium | Significant operational or security impact | 2 |
| High | Severe security, financial, or compliance impact | 3 |

Risk Score = Likelihood x Impact

| Score | Risk Classification |
|---|---|
| 1-2 | Low |
| 3-4 | Medium |
| 6-9 | High |

Inherent risk represents estimated exposure before controls.

Residual risk represents estimated exposure after considering
demonstrated controls and their limitations.

All ratings are illustrative professional judgments for the
simulated business scenario.

## Risk Register

| Risk ID | Risk Description | Likelihood | Impact | Inherent Risk | Estimated Residual Risk |
|---|---|---|---|---|---|
| IAM-001 | Unauthorized application access | High | High | High (9) | Medium (3) |
| IAM-002 | Excessive administrative privileges | High | High | High (9) | Medium (3) |
| IAM-003 | Failure to revoke employee access | High | High | High (9) | High (6) |
| IAM-004 | Insufficient audit logging | Medium | High | High (6) | Medium (3) |
| IAM-005 | Improper application access configuration | Medium | High | High (6) | Medium (3) |
| IAM-006 | Lack of periodic access reviews | Medium | Medium | Medium (4) | Medium (4) |
| IAM-007 | Lack of privileged access monitoring | High | High | High (9) | High (9) |
| IAM-008 | Inadequate authentication controls | High | High | High (9) | High (9) |

## Detailed Risk Analysis

### IAM-001 — Unauthorized Application Access

**Risk Description**

Unauthorized users may obtain access to sensitive financial
applications or information.

**Business Impact**

- Unauthorized disclosure of financial information
- Data confidentiality violations
- Regulatory and compliance exposure

**Demonstrated Controls**

- Enterprise application assignment restrictions
- Explicit user access assignments
- Application visibility validation

**Evidence**

- [Application Access Restrictions](../screenshots/08-Application-Access-Restrictions.png)
- [Application User Assignment](../screenshots/09-Application-User-Assignment.png)
- [Application Access Validation](../screenshots/10-Application-Access-Validation.png)

**Control Status:** Partially validated

**Estimated Residual Risk:** Medium

**Recommendation:** Perform periodic access reviews and
validate end-to-end application authentication.

---

### IAM-002 — Excessive Administrative Privileges

**Risk Description**

Users may receive administrative permissions beyond their
authorized business responsibilities.

**Business Impact**

- Unauthorized configuration changes
- Privilege misuse
- Increased security exposure

**Demonstrated Controls**

- Role-based administrative permissions
- Restricted administrative access
- Administrative role assignment and removal

**Evidence**

- [Restricted Application Permissions](../screenshots/04-Restricted-Application-Permissions.png)
- [Administrator Role Assignment](../screenshots/05-Application-Administrator-Role-Assignment.png)
- [Authorized Application Permissions](../screenshots/06-Authorized-Application-Permissions.png)
- [Privileged Role Removal](../screenshots/17-Privileged-Role-Removal.png)

**Control Status:** Demonstrated within lab scope

**Estimated Residual Risk:** Medium

**Recommendation:** Implement Microsoft Entra Privileged
Identity Management (PIM), approval workflows, and
time-limited administrative access.

---

### IAM-003 — Failure to Revoke Employee Access

**Risk Description**

Former employees or users with changed responsibilities
may retain unnecessary access.

**Business Impact**

- Unauthorized access after termination
- Insider threat exposure
- Potential data loss

**Demonstrated Controls**

- Manual application access revocation
- Administrative role removal
- Final application visibility validation

**Evidence**

- [Application Access Revocation](../screenshots/15-Application-Access-Revocation.png)
- [Access Revocation Audit Log](../screenshots/16-Application-Access-Revocation-Audit-Log.png)
- [Privileged Role Removal](../screenshots/17-Privileged-Role-Removal.png)
- [Final Access Validation](../screenshots/18-Final-Access-Validation.png)

**Control Status:** Partially validated

**Estimated Residual Risk:** High

**Recommendation:** Implement automated offboarding,
account disabling, session revocation, and termination
SLA monitoring.

---

### IAM-004 — Insufficient Audit Logging

**Risk Description**

Inadequate audit evidence may prevent identification
and investigation of unauthorized identity activities.

**Business Impact**

- Reduced incident investigation capability
- Insufficient audit evidence
- Delayed identification of unauthorized changes

**Demonstrated Controls**

- Microsoft Entra audit log review
- Initiating identity identification
- Target resource verification
- Modified property investigation

**Evidence**

- [Application Audit Logs](../screenshots/11-Application-Audit-Logs.png)
- [Audit Event Details](../screenshots/12-Application-Audit-Event-Details.png)
- [Audit Event Target Verification](../screenshots/13-Audit-Event-Target-Verification.png)
- [Audit Event Modified Properties](../screenshots/14-Audit-Event-Modified-Properties.png)

**Control Status:** Demonstrated within lab scope

**Estimated Residual Risk:** Medium

**Recommendation:** Integrate centralized security
monitoring, define log retention requirements, and
configure automated security alerts.

---

### IAM-005 — Improper Application Access Configuration

**Risk Description**

Enterprise applications may be configured with inappropriate
access requirements or overly permissive assignments.

**Business Impact**

- Unauthorized application visibility or access
- Exposure of sensitive business resources
- Security policy violations

**Demonstrated Controls**

- Enterprise application configuration
- Application assignment requirements
- Explicit user assignments

**Evidence**

- [Enterprise Application Creation](../screenshots/07-Enterprise-Application-Creation.png)
- [Application Access Restrictions](../screenshots/08-Application-Access-Restrictions.png)
- [Application User Assignment](../screenshots/09-Application-User-Assignment.png)

**Control Status:** Partially validated

**Estimated Residual Risk:** Medium

**Recommendation:** Establish application onboarding
standards, configuration reviews, and formal change
approval procedures.

---

### IAM-006 — Lack of Periodic Access Reviews

**Risk Description**

User permissions may accumulate over time without
periodic verification of business necessity.

**Business Impact**

- Privilege accumulation
- Unauthorized access
- Access governance deficiencies

**Control Status:** Not tested

**Estimated Residual Risk:** Medium

**Recommendation:** Implement Microsoft Entra access
reviews and periodic access certification campaigns.

---

### IAM-007 — Lack of Privileged Access Monitoring

**Risk Description**

Privileged administrative activities may occur without
timely detection or independent review.

**Business Impact**

- Unauthorized administrative changes
- Privileged account misuse
- Delayed incident detection

**Control Status:** Continuous privileged access
monitoring was not tested.

**Estimated Residual Risk:** High

**Recommendation:** Implement PIM, privileged activity
alerting, centralized monitoring, and periodic
administrative access reviews.

---

### IAM-008 — Inadequate Authentication Controls

**Risk Description**

Weak authentication controls may increase exposure
to compromised credentials and unauthorized access.

**Business Impact**

- Account compromise
- Unauthorized access to business resources
- Potential data breaches

**Control Status:** Not tested

**Estimated Residual Risk:** High

**Recommendation:** Implement multifactor authentication,
Conditional Access policies, phishing-resistant
authentication, and risk-based authentication controls.

## Risk Assessment Summary

| Metric | Count |
|---|---:|
| Total risks identified | 8 |
| High inherent risks | 7 |
| Medium inherent risks | 1 |
| Estimated high residual risks | 3 |
| Estimated medium residual risks | 5 |
| Risks with demonstrated or partially validated controls | 5 |
| Risks without dedicated control testing | 3 |

## Recommended Remediation Roadmap

| Priority | Recommended Action | Proposed Owner | Target |
|---|---|---|---|
| High | Implement MFA and Conditional Access | IAM Engineering | 30 days |
| High | Implement privileged access monitoring | Security Operations | 30 days |
| High | Automate employee offboarding | IAM Operations | 60 days |
| High | Implement Privileged Identity Management | IAM Engineering | 60 days |
| Medium | Establish periodic access reviews | Identity Governance | 90 days |
| Medium | Establish centralized audit monitoring | Security Operations | 90 days |
| Medium | Standardize application onboarding controls | Application Security | 90 days |

Owners and target dates are illustrative recommendations
for the simulated organization.

## Security Framework Alignment

The assessment addresses concepts relevant to:

| Framework | Control | Description |
|---|---|---|
| NIST SP 800-53 | AC-2 | Account Management |
| NIST SP 800-53 | AC-3 | Access Enforcement |
| NIST SP 800-53 | AC-6 | Least Privilege |
| NIST SP 800-53 | IA-2 | Identification and Authentication |
| NIST SP 800-53 | AU-2 | Event Logging |
| NIST SP 800-53 | AU-6 | Audit Record Review, Analysis, and Reporting |
| CIS Controls | Control 5 | Account Management |
| CIS Controls | Control 6 | Access Control Management |
| CIS Controls | Control 8 | Audit Log Management |

This mapping is illustrative and does not establish
formal regulatory or framework compliance.

## Assessment Limitations

- Testing was performed in a non-production environment.
- Testing involved a limited number of simulated identities.
- Application visibility does not establish end-to-end
  application authentication or authorization.
- Automated identity lifecycle workflows were not tested.
- Conditional Access, MFA, and PIM were not evaluated.
- Continuous control effectiveness was not established.
- Residual risk ratings are qualitative estimates.

## Conclusion

The Microsoft Entra ID lab demonstrates foundational
identity and access management controls supporting
enterprise application security, administrative access
management, auditability, and access deprovisioning.

Additional authentication, privileged access monitoring,
and automated identity governance controls are recommended
to strengthen the simulated organization's security posture.

## Related Documentation

- [Project Overview](../README.md)
- [IAM Architecture](../diagrams/iam-architecture.md)
- [Technical Evidence](../screenshots)
