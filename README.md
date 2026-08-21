# 🛡️ Cisco Virtual Internship Program (VIP) 2026 — Cybersecurity
<img width="200" height="200" alt="logo-iilm-greater-noida" src="https://github.com/user-attachments/assets/b04fe909-52d0-4edb-a47e-dc0b9432c9ed" />

[![IILM University](https://img.shields.io/badge/Institution-IILM%20University%2C%20Greater%20Noida-003366?style=for-the-badge&logo=education)](https://iilm.edu/)
[![Cisco NetAcad](https://img.shields.io/badge/Program-Cisco%20Networking%20Academy-1BA0D7?style=for-the-badge&logo=cisco)](https://www.netacad.com/)
[![Academic Year](https://img.shields.io/badge/Academic%20Year-2026--27-orange?style=for-the-badge)](https://iilm.edu/)
[![Batch](https://img.shields.io/badge/Academic%20Year-2025--29-orange?style=for-the-badge)](https://iilm.edu/)
[![Status](https://img.shields.io/badge/Status-Ongoing%20%7C%20Submitted-brightgreen?style=for-the-badge)](https://github.com/)

> **Summer Internship Submission Repository — Academic Year 2026–27**  
> **School of Computer Science and Engineering, IILM University, Greater Noida**

---

## 📌 Executive Summary

This repository contains the official academic submission deliverables for the **Cisco Virtual Internship Program (VIP) 2026 in Cybersecurity**, completed as part of the **B.Tech CSE (3rd Semester)** curriculum at **IILM University, Greater Noida** in association with the **Cisco Networking Academy**.

The internship combines self-paced Cisco Networking Academy coursework with a comprehensive scenario-based technical design project. The project models a zero-trust, highly segmented **Hybrid Data Center & Multi-Cloud Security Architecture** for an enterprise university environment ("*Riverbend University*"), incorporating stateful security controls, cloud-native IAM, Transit Gateway route isolation, and Kubernetes microservice policy enforcement.

---

## 👨‍🎓 Student & Academic Profile

| Field | Student Details |
| :--- | :--- |
| **Student Name** | **Anand Kumar** |
| **Enrollment / Roll No.** | `25SCS1003001314` |
| **Program & Semester** | B.Tech Computer Science & Engineering (CSE), 3rd Semester |
| **Section** | `2CSE32` |
| **Academic Batch** | 2025 – 2029 |
| **Department / School** | School of Computer Science and Engineering (SCSE) |
| **University** | **IILM University, Greater Noida, Uttar Pradesh** |
| **Internship Domain** | Cybersecurity |
| **Mentors / Instructors** | Mr. Abhinav Raghav, Ms. Swati Vashisht |

---

## 📂 Repository Structure & Deliverables

```
├── 📄 Internship_Report_Anand_Kumar(1314).pdf                 # Comprehensive Report (Prescribed IILM Format, 2026-27)
├── 📊 Internship_PPT_Anand_Kumar(1314).pdf                    # Project & Internship Evaluation Slides
├── 📜 Internship_Completion_Certificate_Anand_Kumar(1314)     # Compiled Cisco Networking Academy Certificates
└── 🔗 README.md                                               # Repository Overview & Documentation
```

### 📄 File Descriptions

| Artifact Name | Description | Format / Status |
| :--- | :--- | :--- |
| [**`Internship_Report_Anand_Kumar(1314).pdf`**](./Internship_Report_Anand_Kumar(1314).pdf) | Full academic report adhering to the prescribed IILM 2026–27 format. Details the problem statement, hybrid topology design, routing isolation matrices, zero-trust framework, attack-scenario validations, and references. | PDF (Official IILM Format) |
| [**`Internship_PPT_Anand_Kumar(1314).pdf`**](./Internship_PPT_Anand_Kumar(1314).pdf) | Slide deck presented during academic evaluation covering program scope, completed modules, network topology, routing tables, and threat containment. | PDF (Presentation Slides) |
| [**`Internship_Completion_Certificate_Anand_Kumar(1314).pdf`**](./Internship_Completion_Certificate_Anand_Kumar(1314).pdf) | Official certificates awarded by Cisco Networking Academy and IILM University for completed core modules. | PDF (Verified Certificates) |

---

## 🏆 Cisco Networking Academy Certifications

As part of the prerequisite curriculum, the following official Cisco Networking Academy modular certifications were successfully completed:

| # | Certification Module Title | Instructor | Completion Date | Verification / Certificate ID |
| :-: | :--- | :--- | :-: | :--- |
| **1** | **Getting Started with Cisco Packet Tracer** | Mr. Abhinav Raghav | 16 June 2026 | `8e3d5400-e7c0-4e7a-9fad-244e34b2c034` |
| **2** | **Exploring Networking with Cisco Packet Tracer** | Mr. Abhinav Raghav | 17 June 2026 | `78827d82-1c55-46df-95a8-963cc06d92fa` |
| **3** | **Cybersecurity Essentials** | Ms. Swati Vashisht | 17 June 2026 | `3ff47d49-abf5-43c3-928b-21901775478b` |

> ℹ️ *Note: The full program completion certificate will be appended to this repository upon formal program conclusion by Cisco Networking Academy & IILM University.*

---

## 🌐 Project Architecture Overview: Riverbend University

The core technical work under this internship involves designing an enterprise-grade, zero-trust hybrid network architecture for a fictional institution, **Riverbend University**, bridging an on-premises data center with multi-cloud environments (AWS & GCP).

### 📐 High-Level Hybrid Topology

```mermaid
graph TD
    subgraph ON_PREM["🏢 On-Premises Data Center (10.10.0.0/16)"]
        OCP["OpenShift Cluster (ocp-onprem-01)"]
        WIFI["Faculty & Campus Wi-Fi (10.10.100.0/22)"]
        DXR["Core Router (ASN 65010)"]
    end

    subgraph AWS_HUB["☁️ AWS Network Hub & Landing Zone (10.20.0.0/14)"]
        TGW["AWS Transit Gateway (ASN 64513)"]
        INSP["Inspection VPC (Palo Alto / GWLB)"]
        WEB["prod-web VPC (10.21.0.0/16)<br/>External ALB + WAFv2"]
        APP["prod-app VPC (10.22.0.0/16)<br/>Amazon EKS (eks-prod-01)"]
        DB["prod-db VPC (10.23.0.0/16)<br/>Aurora PostgreSQL"]
        SHARED["shared-services VPC (10.24.0.0/16)<br/>GitLab / ZTNA Gateway"]
        MGMT["mgmt VPC (10.25.0.0/16)<br/>Identity Center / GuardDuty"]
    end

    subgraph GCP["☁️ GCP Research Environment (10.30.0.0/16)"]
        GKE["GKE Research Cluster (gke-research-01)"]
    end

    subgraph REMOTE["👥 Remote Users (~2,500 Faculty & Staff)"]
        ZTNA_CLIENT["ZTNA Client + CrowdStrike Falcon Check"]
    end

    DXR <== "10 Gbps Direct Connect (Primary) + IPsec VPN (Backup BGP/BFD)" ==> TGW
    TGW <--> WEB
    TGW <--> APP
    TGW <--> DB
    TGW <--> SHARED
    TGW <--> MGMT
    TGW <--> INSP
    TGW <== "IPsec Tunnel" ==> GKE
    REMOTE ==> SHARED
```

---

## 🔒 Key Architectural & Security Highlights

### 1. Network Segmentation & Subnetting Matrix
* **On-Premises Data Center (`10.10.0.0/16`)**: Hosts legacy infrastructure and OpenShift (`ocp-onprem-01`).
* **AWS Landing Zone Supernet (`10.20.0.0/14`)**: 6-account setup using dedicated VPCs for tier separation (`prod-web`, `prod-app`, `prod-db`, `shared-services`, `mgmt`, `inspection`).
* **GCP Research VPC (`10.30.0.0/16`)**: Dedicated environment for high-performance GKE workloads.

### 2. Transit Gateway Route Isolation
* Spoke VPCs attach individually to AWS Transit Gateway (**ASN 64513**).
* **Strict Blackhole Routing**: The `prod-web` route table has no route to `prod-db`. Network-level isolation prevents compromised web pods from reaching database interfaces.
* **Central Inspection**: All outbound internet traffic from internal application tiers is routed through a centralized Inspection VPC equipped with Palo Alto NGFWs behind AWS Gateway Load Balancer (GWLB).

### 3. Least-Privilege IAM & Microservice Security
* **IRSA (IAM Roles for Service Accounts)**: Scopes AWS IAM access strictly per pod/workload.
* **Kubernetes NetworkPolicy**: Enforces default-deny-all with explicit ingress rules (web $\rightarrow$ app $\rightarrow$ db).
* **Pod Security Standards (PSS)**: Enforces `Restricted` policy to prevent containers from executing as root or escalating privileges.
* **AWS IMDSv2 Enforcement**: Hop limit set to 1 to block SSRF credential extraction.

### 4. Zero-Trust Remote Access (ZTNA)
* Replaces legacy VPNs for ~2,500 faculty and staff.
* Features **Okta OIDC Single Sign-On (SSO)** paired with **CrowdStrike Falcon** device posture checks prior to granting contextual access.

### 5. High Availability & Sub-Second Failover
* Dual hybrid connectivity: **10 Gbps AWS Direct Connect** as primary and **IPsec VPN** as secondary.
* Uses **BGP + Bidirectional Forwarding Detection (BFD)** to achieve sub-second automated link failover.

---

## 🛡️ Threat Containment & Attack Scenario Validation

The architecture was rigorously validated against two simulated attack vectors to prove blast-radius containment:

```
+-----------------------------------------------------------------------------------+
|                           ATTACK VECTOR 1: COMPROMISED CONTAINER                  |
| 1. Attacker achieves RCE in Web Container                                         |
| 2. Attacker attempts subnet scanning      ==> 🚫 BLOCKED (Calico NetworkPolicy)    |
| 3. Attacker queries AWS IMDS (Metadata)   ==> 🚫 BLOCKED (IMDSv2 Egress Block)     |
| 4. Attacker attempts direct DB connection ==> 🚫 BLOCKED (TGW Route Isolation)   |
| 5. Attacker attempts DB port 5432 access  ==> 🚫 BLOCKED (SG Ingress Rules)      |
+-----------------------------------------------------------------------------------+
```

---

## 🔗 Technical Implementation Repository

The complete technical assets, including IaC templates, routing tables, security group matrices, Kubernetes manifests, and a 7-day build log are maintained in the dedicated technical repository:

👉 **[GitHub: Hybrid Data Center Security Architecture](https://github.com/anand-iilm/Hybrid-data-center-security-architecture)**

---

## 📅 Internship Timeline & Milestones

| Event / Milestone | Date | Status |
| :--- | :-: | :-: |
| **Internship Commencement** | 01 June 2026 | Completed |
| **Completion of Packet Tracer Modules** | 16 – 17 June 2026 | Completed |
| **Completion of Cybersecurity Essentials** | 17 June 2026 | Completed |
| **Industry Mentorship Session** | 17 August 2026 | Completed |
| **Report & Deliverable Submission** | 28 August 2026 | Submitted |
| **Final Certificate Issuance** | Post-Evaluation | Pending |

---

## 📜 Acknowledgements & References

I express my deepest gratitude to:
- **School of Computer Science & Engineering, IILM University** for facilitating this virtual internship opportunity.
- **Cisco Networking Academy** for the comprehensive curriculum, Packet Tracer labs, and certification path.
- Faculty mentors **Mr. Abhinav Raghav** and **Ms. Swati Vashisht** for their continuous guidance and feedback.

### Key References
1. *Cisco Networking Academy Courseware — Packet Tracer & Cybersecurity Essentials (2026).*
2. *Cisco Virtual Internship Program (VIP) 2026 Problem Statement — Cybersecurity, IILM University.*
3. *Amazon Web Services Documentation — AWS Transit Gateway, Security Groups, IAM IRSA & VPC Architecture.*
4. *Kubernetes Documentation — Pod Security Standards & Network Policies.*

---

<div align="center">
  <sub>Submitted by <b>Anand Kumar</b> (Roll No. <code>25SCS1003001314</code>) in partial fulfillment of the B.Tech CSE degree requirements at IILM University, Greater Noida.</sub>
</div>
