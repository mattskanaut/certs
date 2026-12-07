# Matts notes as I work

## Principles

### Security layers

  1. Physical Security

  - What: Datacenters, biometrics, guards
  - Who handles it: Microsoft (not your problem!)

  2. Identity & Access

  - What: Authentication, MFA, Conditional Access, RBAC
  - Who handles it: YOU
  - Why it's first for you: Because attackers don't hack in, they log in

  3. Perimeter

  - What: DDoS protection, Azure Firewall, WAF
  - Who handles it: YOU configure it
  - Purpose: Filter malicious traffic before it reaches your resources

  4. Network

  - What: Network segmentation, NSGs, Private Endpoints
  - Who handles it: YOU
  - Purpose: Isolate workloads, restrict communication

  5. Compute

  - What: VM security, patching, endpoint protection, JIT access
  - Who handles it: Varies by service type (remember shared responsibility)
  - Purpose: Secure the actual workloads

  6. Application

  - What: Secure coding, API security, secrets management
  - Who handles it: YOU (your code)
  - Purpose: No vulnerabilities in your apps

  7. Data

  - What: Encryption at rest, in transit, access controls
  - Who handles it: YOU
  - Purpose: The ultimate target - protect the crown jewels

### Zero Trust Principles

  1. Verify explicitly
  2. Use least privilege access
  3. Assume breach