# Microsoft Entra ID – Identity & Access Management Security Lab

## Project Overview

This project is a hands-on Microsoft Entra ID lab created to practise cloud identity and access management (IAM) in a Microsoft cloud environment.

The lab uses a fictional company environment to demonstrate user lifecycle management, security groups, authentication methods, MFA registration, Temporary Access Pass (TAP), sign-in monitoring and audit logging.

## Environment

- Platform: Microsoft Entra ID
- Tenant: Default Directory (personal test tenant)
- Environment: Microsoft Entra ID Free
- Users: 5 fictional user accounts
- Security groups: 5 assigned security groups
- Authentication: Microsoft Authenticator registration and Temporary Access Pass
- Security Defaults: Enabled

## User Accounts

| User | Job Role |
|---|---|
| Anna Müller | HR Manager |
| Max Schneider | IT Administrator |
| Lukas Weber | Finance Analyst |
| Sophie Fischer | Operations Manager |
| Felix Wagner | IT Security Manager |

## Security Groups

| Group | Assigned Member |
|---|---|
| IT_Admins | Max Schneider |
| HR_Team | Anna Müller |
| Finance_Team | Lukas Weber |
| Operations_Team | Sophie Fischer |
| IT_Security | Felix Wagner |

## Authentication and MFA

- Enabled tenant Security Defaults.
- Registered Microsoft Authenticator for Anna Müller.
- Created a Temporary Access Pass (TAP) for Anna.
- Used TAP to complete a successful test sign-in.
- Reviewed authentication method registration activity.

## Sign-in Monitoring

Reviewed Entra sign-in logs and verified a successful sign-in for Anna Müller using a Temporary Access Pass.

## Audit Logging

Reviewed tenant audit logs and verified successful activities, including:

- User account creation
- Security group creation
- Group membership assignments
- Authentication method registration
- Temporary Access Pass registration

All five security group membership assignments were recorded successfully.

## Screenshots

### Entra ID User Accounts
![Entra ID Users](USERS.png)

### Security Groups
![Security Groups](GROUPS.png)

### Audit Logs
![Audit Logs](AUDIT%20LOGS.png)

## Skills Practised

- Microsoft Entra ID administration
- Identity and Access Management (IAM)
- User provisioning
- Security group management
- MFA and authentication methods
- Temporary Access Pass
- Sign-in log monitoring
- Audit log analysis

## Lab Limitations

- All user accounts represent fictional identities.
- This is a personal test tenant, not a production environment.
- Group membership does not automatically grant application permissions or Entra directory roles.
- Conditional Access and premium licensing features were not implemented.
- Microsoft Authenticator registration was verified; a separate normal-password-plus-Authenticator challenge was not documented.

## Learning Outcomes

This lab provided practical experience with cloud identity administration, authentication management, user provisioning, security group configuration and reviewing identity-related audit events in Microsoft Entra ID.

---

**Author:** Nandini Khatri  
**Focus:** Cybersecurity | IAM | Identity Security

*This project was performed in a personal test environment for educational and portfolio purposes.*
