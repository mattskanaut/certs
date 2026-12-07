# AZ-500 Learning Plan & Teaching Syllabus

**Philosophy:** Learn Azure security through interconnected, real-world scenarios where identity, networking, compute, and monitoring work together - not as isolated silos.

---

## Teaching Methodology

Each module will incorporate:

1. **Conversational Explanation** - Interactive discussion breaking down concepts
2. **Real-World Scenarios** - Practical situations you'll encounter as a security engineer
3. **Hands-On Examples** - Azure CLI, PowerShell, or Portal walkthroughs
4. **Identity Integration** - How identity & access controls apply to each topic
5. **Practice Questions** - Exam-style scenarios after each module
6. **Deep Dives** - Detailed exploration when concepts need clarification

---

## Module 1: Foundation - Understanding Azure Security Fundamentals

**Goal:** Build the mental framework for how Azure security works holistically

### Topics Covered
- Azure security architecture overview
- Shared responsibility model
- Defense in depth concept
- Zero Trust principles
- How identity is the security perimeter

### Identity Integration
- Introduction to Microsoft Entra ID (formerly Azure AD)
- Authentication vs. Authorization fundamentals
- RBAC basic concepts

### Learning Activities
- Conversational walkthrough of Azure security layers
- Real-world scenario: Designing security for a web application
- Hands-on: Explore Azure Portal security features
- Practice questions: Security concepts

**Estimated Time:** 1-2 sessions

---

## Module 2: Securing Public-Facing Resources

**Goal:** Understand how to protect resources exposed to the internet

### Topics Covered
- Azure Firewall and Firewall Manager
- Application Gateway with WAF
- Azure Front Door
- Azure DDoS Protection
- TLS/SSL implementation
- CDN security

### Identity Integration
- Service principals for automation
- Managed identities for Azure resources
- OAuth permission grants for applications
- Enterprise application access control

### Learning Activities
- Conversational explanation of traffic flow and filtering
- Real-world scenario: Securing a multi-tier web application
- Hands-on: Configure Application Gateway with WAF
- Deep dive: How WAF rules work
- Identity component: Configuring managed identity for App Gateway
- Practice questions: Public access security

**Estimated Time:** 2-3 sessions

---

## Module 3: Private Network Security Architecture

**Goal:** Master internal network segmentation and isolation

### Topics Covered
- Virtual Networks and subnets
- Network Security Groups (NSGs)
- Application Security Groups (ASGs)
- User-defined routes (UDRs)
- VNet peering and VPN gateways
- Azure Virtual Network Manager
- Network Watcher monitoring

### Identity Integration
- RBAC for network resources
- Conditional Access policies affecting network access
- Service Endpoints vs. Private Endpoints authentication
- Multi-factor authentication for VPN access

### Learning Activities
- Conversational explanation of network isolation strategies
- Real-world scenario: Designing hub-and-spoke network architecture
- Hands-on: Configure NSGs with ASGs
- Deep dive: NSG rule processing and priority
- Identity component: Implementing Conditional Access for VPN users
- Practice questions: Virtual network security

**Estimated Time:** 2-3 sessions

---

## Module 4: Private Access Patterns

**Goal:** Secure private connectivity to Azure PaaS services

### Topics Covered
- Service Endpoints
- Private Endpoints and Private Link
- App Service networking integration
- Azure Functions networking
- App Service Environment
- SQL Managed Instance networking

### Identity Integration
- Managed identities accessing PaaS services
- App registration and service principals
- Permission scopes configuration
- Key Vault integration for secrets

### Learning Activities
- Conversational explanation of private vs. service endpoints
- Real-world scenario: Migrating from public to private connectivity
- Hands-on: Configure Private Endpoint for Storage Account
- Deep dive: Private Link service architecture
- Identity component: Using managed identity to access SQL Database
- Practice questions: Private access patterns

**Estimated Time:** 2 sessions

---

## Module 5: Compute Security - Virtual Machines

**Goal:** Secure VM workloads and remote access

### Topics Covered
- Azure Bastion for remote access
- Just-in-time (JIT) VM access
- Azure Disk Encryption (ADE)
- Host-based encryption
- Confidential computing encryption
- VM security monitoring

### Identity Integration
- Privileged Identity Management (PIM) for admin access
- Built-in role assignments for VMs
- Custom Azure roles
- MFA enforcement for privileged access
- Conditional Access for management operations

### Learning Activities
- Conversational explanation of VM attack vectors
- Real-world scenario: Securing jump box architecture
- Hands-on: Configure JIT access and Azure Bastion
- Deep dive: Disk encryption options comparison
- Identity component: Implementing PIM for VM administrators
- Practice questions: VM security

**Estimated Time:** 2 sessions

---

## Module 6: Container Security

**Goal:** Secure containerized workloads across AKS, ACI, and ACR

### Topics Covered
- Azure Kubernetes Service (AKS) network isolation
- AKS authentication and authorization
- AKS security monitoring
- Azure Container Registry access control
- Azure Container Instances security
- Azure Container Apps security
- Azure API Management security

### Identity Integration
- AKS integration with Microsoft Entra ID
- AKS RBAC configuration
- Service principals for ACR access
- Managed identities for containers
- App registrations for API access

### Learning Activities
- Conversational explanation of container security challenges
- Real-world scenario: Securing microservices in AKS
- Hands-on: Configure AKS with Entra ID integration
- Deep dive: Kubernetes RBAC vs. Azure RBAC
- Identity component: Using managed identity in AKS pods
- Practice questions: Container security

**Estimated Time:** 2-3 sessions

---

## Module 7: Storage Security

**Goal:** Protect data at rest and control storage access

### Topics Covered
- Storage account access control
- Access key management
- Azure Files access methods
- Blob Storage access methods
- Soft delete, backups, versioning
- Immutable storage
- BYOK encryption
- Infrastructure-level double encryption

### Identity Integration
- Storage account RBAC assignments
- Microsoft Entra authentication for storage
- Shared Access Signatures (SAS) vs. managed identity
- Service principals for automated access
- Conditional Access for storage operations

### Learning Activities
- Conversational explanation of storage security layers
- Real-world scenario: Securing sensitive compliance data
- Hands-on: Configure storage with Entra ID authentication
- Deep dive: SAS tokens - when and why
- Identity component: Removing access keys in favor of managed identity
- Practice questions: Storage security

**Estimated Time:** 2 sessions

---

## Module 8: Database Security

**Goal:** Secure Azure SQL and implement data protection features

### Topics Covered
- Microsoft Entra database authentication
- Database auditing
- Dynamic data masking
- Transparent Data Encryption (TDE)
- Always Encrypted

### Identity Integration
- Entra ID authentication for databases
- Conditional Access for database access
- Managed identities connecting to databases
- PIM for DBA roles
- Custom roles for database operations

### Learning Activities
- Conversational explanation of database security layers
- Real-world scenario: Protecting PII in production databases
- Hands-on: Configure Entra ID authentication for SQL
- Deep dive: Always Encrypted vs. TDE comparison
- Identity component: Implementing least-privilege database access
- Practice questions: Database security

**Estimated Time:** 2 sessions

---

## Module 9: Governance and Key Management

**Goal:** Implement policy enforcement and secrets management

### Topics Covered
- Azure Policy creation and assignment
- Policy initiatives
- Azure Key Vault architecture
- Key Vault networking
- Vault access policies vs. RBAC
- Managing certificates, secrets, keys
- Key rotation
- Backup and recovery
- Asset management controls

### Identity Integration
- RBAC for Key Vault
- Managed identities accessing Key Vault
- Service principals with Key Vault
- PIM for Key Vault administration
- Conditional Access for Key Vault operations

### Learning Activities
- Conversational explanation of governance vs. security controls
- Real-world scenario: Enforcing encryption policies across subscriptions
- Hands-on: Create Azure Policy and configure Key Vault
- Deep dive: When to use vault policies vs. RBAC
- Identity component: Securing application secrets with managed identity
- Practice questions: Governance and Key Vault

**Estimated Time:** 2-3 sessions

---

## Module 10: Microsoft Defender for Cloud - Security Posture

**Goal:** Assess and improve security posture continuously

### Topics Covered
- Secure Score and Inventory
- Compliance assessments
- Security frameworks
- Custom compliance standards
- Hybrid and multi-cloud connections (AWS, GCP)
- External Attack Surface Management
- Agentless scanning

### Identity Integration
- RBAC for Defender for Cloud
- Service principals for multi-cloud connectors
- Managed identities for monitoring agents
- Conditional Access for cloud management

### Learning Activities
- Conversational explanation of security posture management
- Real-world scenario: Improving Secure Score for compliance audit
- Hands-on: Connect AWS account to Defender for Cloud
- Deep dive: Understanding Secure Score calculations
- Identity component: Least-privilege access for security operations
- Practice questions: Security posture management

**Estimated Time:** 2 sessions

---

## Module 11: Microsoft Defender for Cloud - Threat Protection

**Goal:** Detect and respond to threats across workloads

### Topics Covered
- Defender for Servers
- Defender for Databases
- Defender for Storage
- Defender Vulnerability Management
- DevOps Security (GitHub, Azure DevOps, GitLab)
- Security alerts management
- Workflow automation

### Identity Integration
- PIM for security incident responders
- Managed identities for automated responses
- Service principals for SIEM integrations
- RBAC for security operations center (SOC)

### Learning Activities
- Conversational explanation of threat detection mechanisms
- Real-world scenario: Responding to a cryptomining alert
- Hands-on: Configure Defender for Servers with vulnerability management
- Deep dive: Understanding alert severity and MITRE ATT&CK mapping
- Identity component: Implementing automated response with Logic Apps
- Practice questions: Threat protection

**Estimated Time:** 2-3 sessions

---

## Module 12: Microsoft Sentinel

**Goal:** Build cloud-native SIEM capabilities

### Topics Covered
- Sentinel architecture
- Data connectors
- Analytics rules
- Workbooks and monitoring
- Automation and orchestration
- Network security event monitoring
- Data collection rules

### Identity Integration
- RBAC for Sentinel workspace
- Managed identities for connectors
- Service principals for API integration
- Watchlists for identity-based detection

### Learning Activities
- Conversational explanation of SIEM vs. SOAR
- Real-world scenario: Detecting lateral movement attacks
- Hands-on: Configure Sentinel connector and analytics rule
- Deep dive: KQL queries for security investigations
- Identity component: Creating identity-based detection rules
- Practice questions: Security monitoring

**Estimated Time:** 2-3 sessions

---

## Module 13: Advanced Identity Deep Dive

**Goal:** Master the complex identity topics after seeing them in context

### Topics Covered (Now with full context from other modules)
- Privileged Identity Management (PIM) - settings, assignments, workflows
- Custom role definitions (Azure and Entra)
- Conditional Access policies - conditions, controls, exclusions
- Multi-factor authentication enforcement
- Permission consent workflows
- OAuth permission grants
- App registrations and service principals (comprehensive)
- Managed identities patterns

### Learning Activities
- Conversational review of identity concepts encountered
- Real-world scenario: Designing complete identity security for enterprise
- Hands-on: Build complex Conditional Access policy set
- Deep dive: PIM activation workflows and approval processes
- Deep dive: Custom role JSON structure and permissions
- Practice questions: Advanced identity scenarios

**Estimated Time:** 2-3 sessions

---

## Module 14: Integration and Real-World Design

**Goal:** Synthesize all concepts into comprehensive security architectures

### Topics Covered
- End-to-end security design patterns
- Landing zones and security baselines
- Security operations workflows
- Incident response procedures
- Compliance mapping (NIST, ISO, CIS)

### Learning Activities
- Conversational case studies of enterprise architectures
- Real-world scenario: Design complete security for fictional company
- Hands-on: Build comprehensive security environment
- Practice questions: Complex cross-domain scenarios

**Estimated Time:** 2-3 sessions

---

## Module 15: Exam Preparation Sprint

**Goal:** Final review and exam readiness

### Activities
- Review practice exam weak areas
- Rapid-fire concept review
- Exam strategy discussion
- Time management practice
- Last-minute clarifications

**Estimated Time:** 1-2 sessions

---

## Progress Tracking

After each session:
1. Update `az500-progress-tracker.md` checkboxes
2. Record any practice exam results
3. Note topics requiring additional review
4. Plan next session focus areas

---

## Adaptive Learning

This plan is flexible:
- **Speed up:** Skip or condense modules where you have experience
- **Slow down:** Add deep dive sessions where needed
- **Adjust:** Based on practice exam results, revisit weak domains
- **Real-world focus:** Bring in your own scenarios for discussion

---

## Ready to Begin?

We'll start with **Module 1: Foundation** to build your mental framework for Azure security. From there, we'll work through each module conversationally, integrating hands-on examples and practice questions.

After you complete your first practice exam, we'll use those results to adjust our focus on weak areas.
