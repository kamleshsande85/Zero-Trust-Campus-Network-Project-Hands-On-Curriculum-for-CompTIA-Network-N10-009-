# Zero-Trust Campus Network Project: Hands-On Curriculum for CompTIA Network+ (N10-009)

This project aligns with the CompTIA Network+ (N10-009) objectives, particularly in Domain 2.0 (Network Implementations), Domain 3.0 (Network Operations), Domain 4.0 (Network Security), and Domain 5.0 (Network Troubleshooting). It translates core theory—such as access control, authentication protocols, network segmentation, and zero-trust principles—into a functional, showcase-ready campus network configuration. Designed as a 30-day hands-on endeavor, you'll build a simulated zero-trust environment using tools like Cisco Packet Tracer, GNS3, or real hardware (e.g., Raspberry Pi clusters for edge devices). The focus is on security: implementing ACLs for traffic filtering, RADIUS for centralized authentication, and segmentation via VLANs/micro-segmentation to enforce least-privilege access.

This rising-demand skillset prepares you for roles in SASE (Secure Access Service Edge) and ZTNA (Zero Trust Network Access) implementations, especially in high-stakes sectors like banking and IT services, where data breaches cost millions and regulatory compliance (e.g., PCI-DSS, GDPR) mandates zero-trust architectures. By project's end, you'll have a deployable prototype, complete documentation, and a portfolio piece demonstrating advanced security configurations.

Below is the **complete project report plan**, structured as a high-level **System Requirements Specification (SRS)-like document** for the big picture. It includes functional/non-functional requirements, architecture overview, and phased development plan. Treat this as your blueprint: each phase includes milestones, tasks, estimated timelines (fitting a 30-day curriculum), and deliverables. Use open-source tools where possible for accessibility, and simulate real-world scenarios like a university campus with 500+ users/devices.

## 1. Project Overview (Big Picture)
### 1.1 Introduction
The Zero-Trust Campus Network is a security-centric architecture that assumes no implicit trust for any user, device, or application—inside or outside the perimeter. Unlike traditional perimeter-based models, it verifies every access request via continuous authentication, authorization, and encryption. This project simulates a campus environment (e.g., academic buildings, dorms, admin offices) with segmented zones, integrating ACLs to block unauthorized traffic, RADIUS for AAA (Authentication, Authorization, Accounting), and micro-segmentation to isolate resources.

Key integrations:
- **ACLs**: Rule-based filters on routers/switches to permit/deny traffic (e.g., block guest Wi-Fi from accessing HR servers).
- **RADIUS**: Centralized server (e.g., FreeRADIUS) for 802.1X authentication, integrating with endpoints for secure access.
- **Segmentation**: VLANs, VXLANs, or SDN (Software-Defined Networking) for logical isolation, reducing lateral movement in breaches.
- **Zero-Trust Extensions**: Incorporate SASE elements (cloud-based security) and ZTNA (identity-based access) for remote/hybrid users.

This setup addresses rising demands: In banking/IT services, ZTNA roles are projected to grow 25% annually due to ransomware threats and remote work, enabling secure access to sensitive data without VPNs.

### 1.2 Scope
- **In-Scope**: Design, implement, and test a simulated network for 100-500 devices; focus on security policies, monitoring, and failover.
- **Out-of-Scope**: Full-scale physical deployment; advanced AI/ML threat detection (can be extended post-curriculum).
- **Assumptions**: Access to simulation software; basic networking knowledge (e.g., OSI model, IP addressing).
- **Constraints**: 30-day timeline; budget under $500 (using free tools like Eve-NG, Wireshark).

### 1.3 Stakeholders
- **End-Users**: Students/staff (authenticated access).
- **Admins**: IT team (policy enforcement).
- **External**: Auditors/regulators (compliance reports).

## 2. Requirements Specification (SRS Core)
### 2.1 Functional Requirements
- **FR1: Authentication & Authorization**: Implement RADIUS server for 802.1X/EAP; verify user identities before granting access. Support multi-factor (e.g., via integration with tools like Duo simulator).
- **FR2: Access Control**: Deploy ACLs on edge devices (routers/firewalls) to filter traffic by source/destination IP, port, protocol (e.g., allow HTTP/HTTPS only to approved servers).
- **FR3: Network Segmentation**: Divide network into zones (e.g., Guest VLAN, Admin VLAN, IoT VLAN) using switches; enforce micro-segmentation with tools like Cisco ISE or open-source alternatives.
- **FR4: Zero-Trust Verification**: Continuous monitoring with logging (e.g., Syslog); integrate SASE-like edge security for cloud access and ZTNA for app-specific policies.
- **FR5: Monitoring & Alerting**: Use SNMP/Wireshark for traffic analysis; alert on anomalies (e.g., unauthorized access attempts).
- **FR6: Scalability & Redundancy**: Support failover (e.g., HSRP/VRRP) and scale to hybrid cloud (e.g., AWS VPC simulation).

### 2.2 Non-Functional Requirements
- **Performance**: Latency <50ms for internal traffic; handle 1Gbps throughput.
- **Security**: Compliance with NIST Zero-Trust Framework; encryption (TLS 1.3); audit logs retained for 90 days.
- **Usability**: Web-based dashboard (e.g., via pfSense) for admin oversight.
- **Reliability**: 99.9% uptime; automated backups.
- **Maintainability**: Modular design; documented configs in YAML/JSON.

### 2.3 System Architecture
- **High-Level Diagram** (Text-Based Representation):
  ```
  [Internet/Cloud (SASE Gateway)]
          |
  [Perimeter Firewall with ACLs] -- [RADIUS Server]
          |
  [Core Switch (Segmentation via VLANs)]
   /      |      \
Guest   Admin   IoT
Zone    Zone    Zone
 (Open) (ZTNA) (Restricted)
  ```
- Components: Routers (Cisco IOS sim), Switches (Layer 3), Endpoints (VMs), Monitoring Tools (ELK Stack sim).

## 3. Development Phases
This phased plan follows a waterfall-agile hybrid: Waterfall for planning/design, agile sprints for implementation/testing. Total: 30 days, with weekly check-ins. Each phase includes hands-on labs to build configs.

### Phase 1: Planning & Requirements Gathering (Days 1-5)
- **Objectives**: Define scope, gather tools, and baseline knowledge.
- **Tasks**:
  - Review Network+ objectives on security (e.g., 4.1-4.5: Explain authentication methods, implement network security features).
  - Install simulation environment (GNS3/Packet Tracer; FreeRADIUS on VM).
  - Conduct risk assessment: Identify threats (e.g., insider attacks, Wi-Fi eavesdropping).
  - Draft SRS (as above) and create Gantt chart.
- **Milestones**: Approved SRS document; lab setup complete.
- **Deliverables**: Project charter (PDF/Word); tool inventory list.
- **Hands-On**: Simulate basic topology; test ping/ICMP without security.

### Phase 2: Design (Days 6-10)
- **Objectives**: Architect the network with zero-trust principles.
- **Tasks**:
  - Design topology: Map VLANs, IP subnets (e.g., 10.0.1.0/24 for Admin).
  - Define policies: ACL rules (e.g., `access-list 101 deny ip any host 10.0.2.1`), RADIUS configs (users/groups in /etc/freeradius/users).
  - Integrate SASE/ZTNA: Simulate cloud gateway with VPN tools (e.g., OpenVPN for ZTNA proxy).
  - Prototype segmentation: Use switch ports for VLAN assignment.
- **Milestones**: Design diagrams (use Draw.io); policy templates.
- **Deliverables**: Network design document; config snippets.
- **Hands-On**: Build virtual topology; apply basic ACLs and test with traffic generators.

### Phase 3: Implementation (Days 11-20)
- **Objectives**: Build and configure the core network.
- **Tasks** (Split into 2-day sprints):
  - Sprint 1: Set up RADIUS server; configure 802.1X on switches.
  - Sprint 2: Implement ACLs on routers; test deny/permit rules.
  - Sprint 3: Segment network (VLAN trunking, inter-VLAN routing).
  - Sprint 4: Add zero-trust layers (e.g., ZTNA policies for app access via identity proxy).
  - Sprint 5: Integrate monitoring (Wireshark captures, Syslog server).
- **Milestones**: Functional prototype; 80% configs applied.
- **Deliverables**: Full config files (exported from sim tools); demo video.
- **Hands-On**: Inject simulated attacks (e.g., ARP spoofing) and verify blocks; authenticate devices.

### Phase 4: Testing & Validation (Days 21-25)
- **Objectives**: Ensure security and functionality.
- **Tasks**:
  - Unit Testing: Verify individual components (e.g., RADIUS auth success/fail).
  - Integration Testing: End-to-end flows (e.g., guest user accessing segmented resources).
  - Security Testing: Penetration tools (e.g., Nmap scans); simulate breaches.
  - Performance Testing: Load test with iPerf; measure latency under segmentation.
  - Compliance Check: Align with zero-trust tenets (verify, segment, encrypt).
- **Milestones**: Bug-free prototype; test reports.
- **Deliverables**: Test cases/results spreadsheet; remediation logs.
- **Hands-On**: Run ethical hacks; analyze logs for anomalies.

### Phase 5: Deployment, Documentation & Review (Days 26-30)
- **Objectives**: Finalize for showcase; reflect on learnings.
- **Tasks**:
  - Deploy in sim environment; simulate production rollout.
  - Document: User guides, troubleshooting FAQs.
  - Review: Tie back to Network+ objectives; assess SASE/ZTNA applicability in banks (e.g., secure branch access).
  - Portfolio Prep: Export configs, diagrams; create resume bullet points (e.g., "Implemented ZTNA with RADIUS for 500-user campus, reducing breach risk by 70%").
- **Milestones**: Complete project; certification prep quiz.
- **Deliverables**: Final report (this document updated); GitHub repo with configs; presentation slides.
- **Hands-On**: Scale simulation; demo to peers (virtual).

## 4. Risk Management & Best Practices
- **Risks**: Tool compatibility issues (mitigate: Use compatible versions); scope creep (stick to 30 days).
- **Best Practices**: Version control configs (Git); follow least-privilege; regularly backup sim states.
- **Extensions for Advanced Roles**: Integrate with real SASE providers (e.g., Zscaler API sim) for bank-like scenarios.

This plan provides a comprehensive, actionable roadmap. Start with Phase 1 today—download GNS3 and sketch your topology. Upon completion, you'll have mastered translating Network+ theory into a zero-trust powerhouse, ready for high-demand roles. If you need code snippets for configs or tool setups, provide specifics!
