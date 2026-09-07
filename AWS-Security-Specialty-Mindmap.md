# AWS Security Specialty – SCS-C03

```mermaid
mindmap
  root((AWS Security Specialty))
    IAM & Access Control
      IAM Users
      IAM Roles
      IAM Policies
      MFA
      IAM Identity Center
      STS
      Cross Account Access
      Federation
      Organizations
      SCP
      Cognito
      Access Analyzer

    Data Protection
      KMS
        Key Policies
        Key Rotation
        Grants
        Envelope Encryption
      S3 Security
        Bucket Policies
        Block Public Access
        SSE-S3
        SSE-KMS
        SSE-C
      Secrets Manager
      Parameter Store
      CloudHSM
      ACM
      Macie
      AWS Backup

    Network Security
      VPC
        Public Subnet
        Private Subnet
        Route Tables
        Internet Gateway
        NAT Gateway
      Security Groups
      Network ACL
      VPC Endpoints
      PrivateLink
      Transit Gateway
      WAF
      Shield
      Network Firewall
      Firewall Manager
      Route 53 DNSSEC

    Detection & Monitoring
      CloudTrail
        Management Events
        Data Events
        Insights
      CloudWatch
        Logs
        Metrics
        Alarms
      VPC Flow Logs
      AWS Config
      GuardDuty
      Security Hub
      Detective
      Inspector
      Macie

    Incident Response
      Preparation
      Detection
      Investigation
      Containment
      Eradication
      Recovery
      Automation
        EventBridge
        Lambda
        Systems Manager
        Step Functions

    Application Security
      WAF
        SQL Injection
        XSS
        Rate Limiting
        Bot Control
      API Gateway
      Cognito
      Lambda Security
      EC2 Security
      ECS
      EKS
      ECR
      Inspector
      Secure SDLC
      CI/CD Security

    Security Operations
      Security Hub
      GuardDuty
      Detective
      Inspector
      Macie
      Config
      CloudTrail
      CloudWatch
      Systems Manager
      EventBridge
      Lambda
      Centralized Logging
      Multi Account Security

    Compliance & Governance
      Organizations
      SCP
      Control Tower
      Config
      Security Hub
      Audit Manager
      Artifact
      Trusted Advisor
      PCI DSS
      HIPAA
      GDPR
      SOC
      ISO
      Preventive Controls
      Detective Controls

    Resilience & Disaster Recovery
      AWS Backup
      Backup Vault
      Cross Account Backup
      Cross Region Backup
      RTO
      RPO
      Multi AZ
      Multi Region
      S3 Versioning
      S3 Object Lock
      EBS Snapshots
      RDS Backup
      DynamoDB PITR
      Backup & Restore
      Pilot Light
      Warm Standby
      Multi Site Active Active

    Security Architecture
      Shared Responsibility Model
      Defense in Depth
      Zero Trust
      Least Privilege
      Secure By Design
      Network Segmentation
      Encryption Everywhere
      Centralized Logging
      Identity Federation
      Continuous Monitoring
      Automated Response
      Multi Account Architecture

    Exam Comparisons
      IAM Policy vs SCP
      Security Group vs NACL
      CloudTrail vs CloudWatch
      GuardDuty vs Inspector
      GuardDuty vs Detective
      WAF vs Shield
      KMS vs CloudHSM
      Secrets Manager vs Parameter Store
      NAT Gateway vs Internet Gateway
      Gateway Endpoint vs Interface Endpoint
      RTO vs RPO
