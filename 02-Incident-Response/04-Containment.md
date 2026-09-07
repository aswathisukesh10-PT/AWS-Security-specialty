# Incident Containment

```mermaid
mindmap
  root((Containment))
    IAM
      Disable Access Key
      Remove Permissions
      Revoke Sessions
    EC2
      Isolate Instance
      Security Group
      Snapshot
    Network
      Block Traffic
      NACL
      Network Firewall
      WAF
    S3
      Block Public Access
      Restrict Bucket Policy
      Disable Access
    Automation
      EventBridge
      Lambda
      Systems Manager
```
