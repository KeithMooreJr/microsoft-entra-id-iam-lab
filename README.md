
# Microsoft Entra ID — Identity and Access Management Lab

## Project Overview

This hands-on cybersecurity project demonstrates the implementation, administration, monitoring, and removal of identity and access management (IAM) controls within a Microsoft Entra ID lab environment.

The project simulates an enterprise financial application environment where employee access must be controlled, monitored, and revoked in accordance with security and governance requirements.

## Business Scenario

A simulated financial services organization requires controlled access to an internal Finance Portal. Employees must receive appropriate permissions based on their responsibilities while administrative privileges must be restricted and monitored.

The organization must maintain audit evidence of access assignments, administrative activities, and access removal to support security investigations and compliance requirements.

## Project Objectives

- Implement identity lifecycle management.
- Configure role-based access control (RBAC).
- Apply the principle of least privilege.
- Configure enterprise application access restrictions.
- Administer privileged directory roles.
- Validate application assignments.
- Investigate identity-related audit events.
- Perform access deprovisioning.
- Document security control evidence.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Microsoft Entra Admin Center | Identity administration |
| Enterprise Applications | Application access management |
| Directory Roles | Administrative privilege management |
| Microsoft My Apps | User-facing application visibility |
| Microsoft Entra Audit Logs | Security monitoring and investigation |
| GitHub | Technical documentation and evidence |

## IAM Lifecycle

The project follows a simulated enterprise identity lifecycle:

1. User provisioning
2. Permission restriction
3. Administrative role assignment
4. Enterprise application configuration
5. Application access assignment
6. Access validation
7. Audit log investigation
8. Application access revocation
9. Privileged role removal
10. Final access validation

## Implementation and Evidence

### Phase 1 — Identity Provisioning

Created and configured a test identity within Microsoft Entra ID to simulate employee onboarding.

**Evidence:**

- [Microsoft Entra ID Environment](screenshots/01-Entra-ID-Environment.png)
- [User Provisioning Success](screenshots/02-User-Provisioning-Success.png)
- [User Profile](screenshots/03-Entra-ID-User-Profile.png)

### Phase 2 — Role-Based Access Control

Examined restricted administrative permissions and assigned the Application Administrator directory role to demonstrate role-based administrative access.

**Evidence:**

- [Restricted Application Permissions](screenshots/04-Restricted-Application-Permissions.png)
- [Application Administrator Role Assignment](screenshots/05-Application-Administrator-Role-Assignment.png)
- [Authorized Application Permissions](screenshots/06-Authorized-Application-Permissions.png)

### Phase 3 — Enterprise Application Security

Configured a simulated enterprise application named Finance Portal - IAM Lab and implemented application access restrictions and user assignments.

**Evidence:**

- [Enterprise Application Creation](screenshots/07-Enterprise-Application-Creation.png)
- [Application Access Restrictions](screenshots/08-Application-Access-Restrictions.png)
- [Application User Assignment](screenshots/09-Application-User-Assignment.png)
- [Application Access Validation](screenshots/10-Application-Access-Validation.png)

### Phase 4 — Audit Logging and Investigation

Reviewed Microsoft Entra ID audit logs to investigate application access assignments and identify relevant security event information.

The investigation examined:

- Activity type
- Initiating identity
- Target resources
- Event status
- Event timestamps
- Modified properties
- Application role assignments

**Evidence:**

- [Application Audit Logs](screenshots/11-Application-Audit-Logs.png)
- [Application Audit Event Details](screenshots/12-Application-Audit-Event-Details.png)
- [Audit Event Target Verification](screenshots/13-Audit-Event-Target-Verification.png)
- [Audit Event Modified Properties](screenshots/14-Audit-Event-Modified-Properties.png)

### Phase 5 — Access Deprovisioning

Simulated employee access removal by revoking the enterprise application assignment and removing administrative privileges.

Validated the removal through administrative configuration, audit logs, and the user-facing My Apps dashboard.

**Evidence:**

- [Application Access Revocation](screenshots/15-Application-Access-Revocation.png)
- [Application Access Revocation Audit Log](screenshots/16-Application-Access-Revocation-Audit-Log.png)
- [Privileged Role Removal](screenshots/17-Privileged-Role-Removal.png)
- [Final Access Validation](screenshots/18-Final-Access-Validation.png)

## Security Controls Demonstrated

| Security Control | Security Objective |
|---|---|
| Identity provisioning | Establish managed user identities |
| Role-based access control | Restrict administrative capabilities |
| Least privilege | Limit unnecessary permissions |
| Application access restrictions | Restrict application assignments |
| Audit logging | Maintain accountability and traceability |
| Access deprovisioning | Remove unnecessary access |
| Privileged role removal | Reduce standing administrative privileges |
| Access validation | Verify changes to access assignments |

## Business Risks Addressed

- Unauthorized application access
- Excessive administrative privileges
- Privilege accumulation
- Inadequate access monitoring
- Insufficient audit evidence
- Failure to remove employee access
- Weak identity lifecycle management

## Security Framework Alignment

The lab demonstrates concepts relevant to:

- NIST SP 800-53 AC-2: Account Management
- NIST SP 800-53 AC-3: Access Enforcement
- NIST SP 800-53 AC-6: Least Privilege
- NIST SP 800-53 AU-2: Event Logging
- NIST SP 800-53 AU-6: Audit Record Review, Analysis, and Reporting
- CIS Control 5: Account Management
- CIS Control 6: Access Control Management
- CIS Control 8: Audit Log Management

This alignment is illustrative and does not constitute a formal compliance assessment.

## Project Results

- Created a managed test identity.
- Demonstrated restricted and authorized administrative permissions.
- Configured an enterprise application.
- Assigned application access to a test user.
- Verified application visibility through My Apps.
- Investigated successful application access assignment events.
- Revoked application access.
- Verified successful access removal audit events.
- Removed assigned administrative privileges.
- Confirmed the application was no longer visible in My Apps.

## Skills Demonstrated

- Identity and Access Management (IAM)
- Microsoft Entra ID Administration
- Role-Based Access Control (RBAC)
- Privileged Access Administration
- Identity Lifecycle Management
- Enterprise Application Security
- Security Controls Testing
- Audit Log Analysis
- Access Governance
- Access Deprovisioning
- Technical Documentation
- Cybersecurity Risk Management

## Lab Scope and Limitations

This project was conducted in a controlled, non-production lab environment using simulated identities and an enterprise application.

Application access validation focused on Entra ID assignments and My Apps visibility rather than end-to-end authentication to a production financial application.

## Security and Privacy

Screenshots are intended to be sanitized before public release to protect tenant identifiers, account information, IP addresses, and other environment-specific information.

## Author

Keith Moore

Former Information Security Engineer and Assistant Vice President at Bank of America with professional experience in enterprise identity and access management, information security controls, operational risk, and technology project management.

## IAM Architecture and Identity Lifecycle

The architecture documentation illustrates the logical design of the Microsoft Entra ID environment, including identity administration, privileged role management, enterprise application access controls, audit monitoring, and access revocation.

[View IAM Architecture and Identity Lifecycle Diagrams](diagrams/iam-architecture.md)
