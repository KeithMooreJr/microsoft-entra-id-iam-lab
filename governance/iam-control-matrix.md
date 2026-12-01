# Microsoft Entra ID — IAM Security Control Matrix

## Executive Summary

This security control matrix documents identity and access management controls evaluated within a simulated financial services organization using Microsoft Entra ID.

The objective is to establish traceability between identified IAM risks, security control objectives, technical configurations, validation activities, supporting evidence, and recommended remediation actions.

The matrix distinguishes between controls demonstrated within the lab environment, partially validated controls, and controls that were not tested.

## Control Assessment Objectives

- Evaluate foundational identity and access management controls.
- Establish traceability between identified risks and security controls.
- Document technical configurations and supporting evidence.
- Assess control implementation and validation status.
- Identify control gaps and recommended remediation actions.
- Demonstrate alignment with recognized cybersecurity frameworks.
- Support audit readiness and identity governance activities.

## Assessment Scope

The assessment includes:

- Identity provisioning
- Role-based access control (RBAC)
- Least privilege
- Enterprise application access management
- Administrative role management
- Audit logging and investigation
- Application access revocation
- Identity lifecycle management
- Authentication controls
- Privileged access management
- Periodic access reviews

All technical activities were conducted within a controlled, non-production Microsoft Entra ID lab environment.

## Control Classification

| Control Type | Description |
|---|---|
| Preventive | Designed to prevent unauthorized activities or security incidents. |
| Detective | Designed to identify unauthorized activities or security events. |
| Corrective | Designed to remediate identified security issues or restore an appropriate security state. |

## Control Validation Status

| Status | Definition |
|---|---|
| Demonstrated | The specified control activity was demonstrated within the lab scope. |
| Partially Validated | Selected control components were demonstrated, but complete effectiveness was not established. |
| Not Tested | The control was identified but was not technically evaluated. |

## IAM Security Control Matrix

| Control ID | Control Name | Control Type | Related Risk | Framework Alignment | Validation Status |
|---|---|---|---|---|---|
| CTRL-001 | Identity Provisioning | Preventive | IAM-001, IAM-003 | NIST AC-2, CIS 5 | Demonstrated |
| CTRL-002 | Role-Based Access Control | Preventive | IAM-002 | NIST AC-3, AC-6 | Demonstrated |
| CTRL-003 | Least Privilege Enforcement | Preventive | IAM-002, IAM-007 | NIST AC-6, CIS 6 | Partially Validated |
| CTRL-004 | Enterprise Application Access Restrictions | Preventive | IAM-001, IAM-005 | NIST AC-3, CIS 6 | Partially Validated |
| CTRL-005 | Authorized Application Assignment | Preventive | IAM-001, IAM-005 | NIST AC-2, AC-3 | Demonstrated |
| CTRL-006 | Administrative Role Management | Preventive / Corrective | IAM-002, IAM-007 | NIST AC-2, AC-6 | Demonstrated |
| CTRL-007 | Identity Audit Logging | Detective | IAM-004 | NIST AU-2, CIS 8 | Demonstrated |
| CTRL-008 | Audit Log Investigation | Detective | IAM-004, IAM-007 | NIST AU-6, CIS 8 | Demonstrated |
| CTRL-009 | Application Access Revocation | Corrective | IAM-003 | NIST AC-2, AC-3 | Partially Validated |
| CTRL-010 | Privileged Role Removal | Corrective | IAM-002, IAM-003 | NIST AC-2, AC-6 | Demonstrated |
| CTRL-011 | Employee Offboarding | Preventive / Corrective | IAM-003 | NIST AC-2, CIS 5 | Partially Validated |
| CTRL-012 | Periodic Access Reviews | Detective / Corrective | IAM-006 | NIST AC-2, CIS 6 | Not Tested |
| CTRL-013 | Multifactor Authentication | Preventive | IAM-008 | NIST IA-2, CIS 6 | Not Tested |
| CTRL-014 | Conditional Access | Preventive | IAM-008 | NIST AC-3, IA-2 | Not Tested |
| CTRL-015 | Privileged Identity Management | Preventive / Detective | IAM-002, IAM-007 | NIST AC-6, CIS 6 | Not Tested |
| CTRL-016 | Continuous Privileged Activity Monitoring | Detective | IAM-007 | NIST AU-6, CIS 8 | Not Tested |

## Detailed Control Assessment

### CTRL-001 — Identity Provisioning

**Control Objective**

Ensure identities are established and managed within an authorized identity management platform.

**Implementation**

Simulated user identities were provisioned within Microsoft Entra ID.

**Validation Activity**

Reviewed created identities and associated account properties.

**Supporting Evidence**

- User account creation
- Microsoft Entra ID user inventory
- User account properties

**Validation Status:** Demonstrated

**Proposed Control Owner:** IAM Operations

**Recommended Enhancement**

Integrate identity provisioning with authoritative HR systems and documented approval workflows.

---

### CTRL-002 — Role-Based Access Control

**Control Objective**

Restrict administrative permissions according to assigned roles and authorized responsibilities.

**Implementation**

Microsoft Entra administrative roles were assigned to simulated identities.

**Validation Activity**

Reviewed administrative role assignments and associated permission differences.

**Supporting Evidence**

- Restricted application permissions
- Administrator role assignment
- Authorized application permissions

**Validation Status:** Demonstrated

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Establish standardized role definitions, approval requirements, and periodic role reviews.

---

### CTRL-003 — Least Privilege Enforcement

**Control Objective**

Limit user and administrative permissions to the minimum access necessary for authorized responsibilities.

**Implementation**

Administrative permissions were restricted and privileged roles were assigned and removed during the lab.

**Validation Activity**

Reviewed differences between restricted and privileged administrative access.

**Supporting Evidence**

- Restricted application permissions
- Administrator role assignment
- Privileged role removal

**Validation Status:** Partially Validated

**Proposed Control Owner:** IAM Governance

**Recommended Enhancement**

Implement time-limited privileged access, entitlement reviews, and documented least privilege standards.

---

### CTRL-004 — Enterprise Application Access Restrictions

**Control Objective**

Restrict enterprise application access to explicitly authorized identities.

**Implementation**

Enterprise application assignment requirements were configured within Microsoft Entra ID.

**Validation Activity**

Reviewed application access settings, user assignments, and application visibility.

**Supporting Evidence**

- Enterprise application creation
- Application access restrictions
- Application access validation

**Validation Status:** Partially Validated

**Proposed Control Owner:** Application Security

**Recommended Enhancement**

Validate end-to-end application authentication and authorization, including direct application access attempts.

---

### CTRL-005 — Authorized Application Assignment

**Control Objective**

Ensure application entitlements are explicitly assigned to designated identities.

**Implementation**

A simulated identity was assigned access to an enterprise application.

**Validation Activity**

Reviewed the application user assignment and resulting application visibility.

**Supporting Evidence**

- Application user assignment
- Application access validation

**Validation Status:** Demonstrated

**Proposed Control Owner:** IAM Operations

**Recommended Enhancement**

Integrate application access requests with approval workflows and business owner authorization.

---

### CTRL-006 — Administrative Role Management

**Control Objective**

Ensure administrative role assignments can be established, reviewed, and removed.

**Implementation**

Administrative directory roles were assigned and subsequently removed within Microsoft Entra ID.

**Validation Activity**

Reviewed administrative role assignment and removal activities.

**Supporting Evidence**

- Administrator role assignment
- Authorized application permissions
- Privileged role removal

**Validation Status:** Demonstrated

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Implement Privileged Identity Management, approval workflows, and time-limited role activation.

---

### CTRL-007 — Identity Audit Logging

**Control Objective**

Maintain audit records of relevant identity and application management activities.

**Implementation**

Microsoft Entra audit logs were reviewed following administrative and application access activities.

**Validation Activity**

Identified relevant audit events and reviewed available event information.

**Supporting Evidence**

- Application audit logs
- Audit event details
- Access revocation audit log

**Validation Status:** Demonstrated

**Proposed Control Owner:** Security Operations

**Recommended Enhancement**

Define log retention requirements and integrate identity audit logs with centralized security monitoring.

---

### CTRL-008 — Audit Log Investigation

**Control Objective**

Support investigation and traceability of identity-related administrative changes.

**Implementation**

Microsoft Entra audit event details were examined.

**Validation Activity**

Reviewed initiating identities, target resources, and modified properties.

**Supporting Evidence**

- Audit event details
- Audit event target verification
- Audit event modified properties

**Validation Status:** Demonstrated

**Proposed Control Owner:** Security Operations

**Recommended Enhancement**

Establish formal investigation procedures, alerting requirements, and escalation workflows.

---

### CTRL-009 — Application Access Revocation

**Control Objective**

Remove application entitlements when access is no longer required.

**Implementation**

A previously assigned application entitlement was manually removed.

**Validation Activity**

Reviewed the access removal event and subsequent application visibility.

**Supporting Evidence**

- Application access revocation
- Access revocation audit log
- Final access validation

**Validation Status:** Partially Validated

**Proposed Control Owner:** IAM Operations

**Recommended Enhancement**

Validate direct application access denial, active session termination, and downstream entitlement removal.

---

### CTRL-010 — Privileged Role Removal

**Control Objective**

Remove administrative privileges when they are no longer required.

**Implementation**

An administrative directory role was removed from a simulated identity.

**Validation Activity**

Reviewed the post-remediation administrative role configuration.

**Supporting Evidence**

- Privileged role removal

**Validation Status:** Demonstrated

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Implement automated privilege expiration and periodic administrative entitlement certification.

---

### CTRL-011 — Employee Offboarding

**Control Objective**

Ensure access associated with terminated employees or changed responsibilities is removed appropriately.

**Implementation**

Manual application entitlement removal and administrative role removal were demonstrated.

**Validation Activity**

Reviewed access revocation, role removal, audit evidence, and final application visibility.

**Supporting Evidence**

- Application access revocation
- Access revocation audit log
- Privileged role removal
- Final access validation

**Validation Status:** Partially Validated

**Proposed Control Owner:** IAM Operations

**Recommended Enhancement**

Implement HR-driven offboarding workflows, account disabling, session revocation, downstream deprovisioning, and termination SLA monitoring.

---

### CTRL-012 — Periodic Access Reviews

**Control Objective**

Periodically verify that existing access remains appropriate and necessary.

**Validation Status:** Not Tested

**Proposed Control Owner:** Identity Governance

**Recommended Enhancement**

Implement Microsoft Entra access reviews, business owner certification, and documented remediation of inappropriate entitlements.

---

### CTRL-013 — Multifactor Authentication

**Control Objective**

Reduce the risk of unauthorized access resulting from compromised credentials.

**Validation Status:** Not Tested

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Implement multifactor authentication and phishing-resistant authentication methods according to organizational security requirements.

---

### CTRL-014 — Conditional Access

**Control Objective**

Enforce authentication and access requirements based on applicable identity, device, application, and risk conditions.

**Validation Status:** Not Tested

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Implement and test Conditional Access policies using controlled deployment procedures, appropriate exclusions, and documented access scenarios.

---

### CTRL-015 — Privileged Identity Management

**Control Objective**

Reduce standing administrative privileges through controlled and time-limited role activation.

**Validation Status:** Not Tested

**Proposed Control Owner:** IAM Engineering

**Recommended Enhancement**

Implement Microsoft Entra Privileged Identity Management with eligible role assignments, approval workflows, activation requirements, and expiration controls.

---

### CTRL-016 — Continuous Privileged Activity Monitoring

**Control Objective**

Identify potentially unauthorized privileged activities through ongoing monitoring and independent review.

**Validation Status:** Not Tested

**Proposed Control Owner:** Security Operations

**Recommended Enhancement**

Implement centralized privileged activity monitoring, automated security alerts, and documented incident escalation procedures.

---

## Control Assessment Summary

| Metric | Count |
|---|---:|
| Total controls identified | 16 |
| Controls demonstrated | 7 |
| Controls partially validated | 4 |
| Controls not tested | 5 |
| Controls with demonstrated or partially validated activities | 11 |

Control validation status reflects the limited technical activities performed within the lab and does not establish production control effectiveness.

## Recommended Control Enhancement Roadmap

| Priority | Recommended Enhancement | Proposed Owner | Target |
|---|---|---|---|
| High | Implement multifactor authentication | IAM Engineering | 30 days |
| High | Implement Conditional Access policies | IAM Engineering | 30 days |
| High | Establish privileged activity monitoring | Security Operations | 30 days |
| High | Automate employee offboarding | IAM Operations | 60 days |
| High | Implement Privileged Identity Management | IAM Engineering | 60 days |
| Medium | Establish periodic access reviews | Identity Governance | 90 days |
| Medium | Implement centralized audit monitoring | Security Operations | 90 days |
| Medium | Standardize application onboarding controls | Application Security | 90 days |
| Medium | Establish formal access approval workflows | IAM Governance | 90 days |

Proposed owners and target dates are illustrative recommendations for the simulated organization.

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

### CIS Controls

| Control Reference | Control Description |
|---|---|
| Control 5 | Account Management |
| Control 6 | Access Control Management |
| Control 8 | Audit Log Management |

Framework references represent illustrative alignment with relevant security control objectives and do not establish formal compliance.

## Assessment Limitations

- Testing was conducted within a non-production environment.
- Testing involved a limited number of simulated identities and applications.
- Application visibility does not establish end-to-end authentication or authorization.
- Automated identity lifecycle workflows were not tested.
- Multifactor authentication and Conditional Access were not evaluated.
- Privileged Identity Management was not evaluated.
- Periodic access certification campaigns were not performed.
- Continuous privileged activity monitoring was not established.
- Production control design and operating effectiveness were not independently assessed.

## Conclusion

The Microsoft Entra ID lab demonstrates foundational identity and access management capabilities across identity provisioning, role-based access control, enterprise application management, administrative role management, audit logging, and access revocation.

The control matrix establishes traceability between identified IAM risks, security control objectives, technical evidence, validation activities, and recommended remediation actions.

Additional authentication, privileged access management, automated identity lifecycle management, and continuous monitoring controls are recommended to strengthen the simulated organization's identity security posture.

## Related Documentation

- [Project Overview](../README.md)
- [IAM Risk Assessment](iam-risk-assessment.md)
- [Architecture Diagrams](../diagrams/)
- [Technical Evidence](../screenshots/)
