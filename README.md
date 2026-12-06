# NIST CSF 2.0 Gap Analysis — Healthcare Sector (Spain)

## 1. Scope & Target Profile

* **Organization:** Tertiary Public University Hospital & Biomedical Research Center (Spain - Essential Entity under EU NIS2)
* **Technical Scope:** Core corporate IT infrastructure, clinical information systems (Electronic Health Records, laboratory and diagnostic imaging), Active Directory domain services, and external remote access gateways (VPNs and web portals).
* **Target Profile - NIST CSF 2.0 Tier 3 (Repeatable):** Selected to establish formalized, organization-wide cybersecurity policies, standardized technical enforcement and tested incident response capabilities. Reaching Tier 3 is required to achieve regulatory compliance with Spain's *Esquema Nacional de Seguridad* (ENS - High Category) and the EU NIS2 Directive for critical healthcare operators.

---

## 2. Assessment Methodology

* **Evaluation Standard:** In order to conduct this Gap Analysis we evaluate this case based on the 6 main NIST CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover), auditing the existence of documented policies as well as their application on real workflow.
* **Scoring Scale:** We implemented the NIST Implementation Tiers (1-4) as an evaluation scoring method.
  * **Tier 1 (Partial):** Ad-hoc practices with no formal policies or existing coverage.
  * **Tier 2 (Risk-Informed):** There are policies or external, partial controls but its deployment is insufficient between clinical and administrative areas.
  * **Tier 3 (Repeatable):** Established policies across the organization, automated, technical controls and tested procedures (our Target Profile)
  * **Tier 4 (Adaptive):** Continuous and automated adaptation based on real-time threat intelligence.
* **Gap Calculation & Severity Criteria:** Calculation of priorities based on Maturity Gap between Current Profile and Target Profile (Gap = Current Tier - Target Tier).
  * **Gap -2 (Critical Priority):** Lack of technical control or governance against a Tier 3 target, direct exposure to a system compromise.
  * **Gap -1 (Moderate Priority):** Existence of control but insufficient, manual or inconsistent, it requires standardization or automation
  * **Gap 0 (Compliant):** Control reaches the defined Target Profile
* **Evidence Baseline:** The Current Profile was reconstructed from publicly documented post-incident technical reports and architectural documentation previous to the March 2023 attack.

---

## 3. Current vs. Target Profile Matrix

> **Full Deliverable:** [Download the complete Gap Analysis & Remediation Matrix (.xlsx)](./03_Gap_Analysis_Matrix.xlsx)

| Category | Subcategory | Analyst Justification | Current Tier | Target Tier | Gap |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Govern (GV)** | `GV.RM-01` | Security controls are overridden ad-hoc by clinical availability demands without a formal executive risk-acceptance workflow. | 1 (Partial) | 3 (Repeatable) | -2 |
| **Identify (ID)** | `ID.AM-01` & `ID.AM-02` | While an inventory process exists for modern corporate workstations, inconsistent discovery leaves legacy Windows servers and biomedical endpoints unmanaged on the primary domain. | 2 (Risk-Informed) | 3 (Repeatable) | -1 |
| **Protect (PR)** | `PR.AA-03` | External remote access gateways (VPN/portals) do not enforce universal Multi-Factor Authentication (MFA), exposing the perimeter trust boundary to credential-based compromise. | 1 (Partial) | 3 (Repeatable) | -2 |
| **Protect (PR)** | `PR.IR-01` | Flat internal network routing without segmentation enables unrestricted east-west lateral movement between administrative workstations, laboratory systems, and clinical servers. | 1 (Partial) | 3 (Repeatable) | -2 |
| **Protect (PR)** | `PR.DS-11` | Primary online backup repositories are domain-joined and rely on shared Active Directory credentials, breaking isolation and allowing attackers to encrypt backups prior to ransomware deployment. | 1 (Partial) | 3 (Repeatable) | -2 |
| **Detect (DE)** | `DE.CM-01` & `DE.CM-09` | Passive perimeter firewall logging lacks 24/7 behavioral EDR telemetry and outbound anomaly alerting, enabling 4.5 TB of data staging and exfiltration to occur undetected. | 1 (Partial) | 3 (Repeatable) | -2 |
| **Respond (RS)** | `RS.MA-01` & `RS.MI-01` | An emergency contingency protocol was executed to preserve clinical operations, but containment relied on manual perimeter disconnection and pen-and-paper workflows rather than automated host/subnet quarantine. | 2 (Risk-Informed) | 3 (Repeatable) | -1 |
| **Recover (RC)** | `RC.RP-01`, `RC.RP-02` & `RC.RP-05` | Lack of an autonomous, pre-tested recovery plan and clean offline backups prolonged outpatient and laboratory restoration for several weeks, requiring external intervention from regional CSIRT (*Agència de Ciberseguretat de Catalunya.*) | 1 (Partial) | 3 (Repeatable) | -2 |

---

## 4. Root-Cause & Risk Prioritization

Technical Root Cause, Attack-Chain Enabler and Business & Regulatory Impact

### Governance & Risk-Acceptance Deficit (GV.RM-01 | Gap -2)
* **Root Cause and Attack Chain:** Security controls were routinely bypassed or deferred due to clinical availability being prioritized over system and data security, with no formal executive risk-acceptance sign-off to govern exceptions or legacy systems.
* **Business & Regulatory Impact:** Undermines executive accountability required by the EU NIS2 Directive (which classifies hospitals as Essential Entities) and violates risk-governance mandates under Spain's _Esquema Nacional de Seguridad (ENS)_, leaving critical patient care exposed to prolonged operational disruption.

### Perimeter & Identity Exposure (PR.AA-03 | Gap -2)
* **Root Cause and Attack Chain:** The absence of universal Multi-Factor Authentication (MFA) on external VPNs and web gateways allowed threat actors to breach the perimeter using compromised credentials and escalate privileges across Active Directory.
* **Business & Regulatory Impact:** Direct breach of access-control requirements under Spain's _Esquema Nacional de Seguridad (ENS)_ and the European Union's _NIS2_, exposing the entire internal domain to unauthorized access.

### Unsegmented Network & Lateral Movement (PR.IR-01 & RC.RP-01/02/05 | Gap -2)
* **Root Cause and Attack Chain:** The lack of internal network segmentation allowed adversaries to move laterally (east-west) across administrative workstations, laboratory systems and clinical servers. This architectural flat-routing exposed a critical lack of system resilience, forcing IT teams to completely sever external connections to contain the spread.
* **Business & Regulatory Impact:** Violates network compartmentalization requirements under Spain's _Esquema Nacional de Seguridad (ENS)_ and exposes Electronic Health Records (EHR), classified as special category data under the EU's GDPR and Spain's _Ley Orgánica de Protección de Datos y Garantía de Derechos Digitales (LOPDGDD)_, which mandate strict technical and organizational safeguards against unauthorized access and exfiltration.

### Detection & Egress Blind Spots (DE.CM-01 & DE.CM-09 | Gap -2)
* **Root Cause and Attack Chain:** The absence of 24/7 behavioral Endpoint Detection and Response (EDR) and outbound Data Loss Prevention (DLP) alerting allowed threat actors to stage and exfiltrate approx. 4.5 TB of sensitive data undetected prior to the March 5, 2023 ransomware detonation. Because egress traffic was unmonitored, defenders lacked visibility into the scope of the data theft until the attackers began publishing the stolen records online nearly two months later (late April 2023).
* **Business & Regulatory Impact:** Blindness to data exfiltration directly undermines timely regulatory reporting under EU GDPR Art. 33 (which mandates supervisory notification within 72 hours of becoming aware of a personal data breach) and the EU NIS2 Directive (which requires a 24-hour early warning to the competent CSIRT), exposing the organization to severe regulatory scrutiny and loss of patient trust.

### Backup Trust-Boundary & Recovery Failure (PR.DS-11 & RC.RP-01 | Gap -2)
* **Root Cause and Attack Chain:** The backups were joined to the same Active Directory domain and used shared credentials. This allowed the attackers to encrypt the backups before ransomware detonation. This resulted in a multi-week restoration process, requiring the action of third parties, in this case the local CSIRT _(Agència de Ciberseguretat de Catalunya)_.
* **Business & Regulatory Impact:** Severe breach of Recovery Time Objectives (RTO) and business continuity mandates under Spain's _Esquema Nacional de Seguridad (ENS)_ and the EU NIS2 Directive, forcing the postponement of thousands of outpatient consultations, non-urgent surgeries, and diagnostic laboratory tests.

---

## 5. Phased Remediation Roadmap

| Phase | Remediation Initiative | Subcategories Closed | Target Tier | Deliverable / Audit Verification |
| :--- | :--- | :---: | :---: | :--- |
| **Phase 1 (0-3 months)** | Enforce Universal Phishing-Resistant MFA across all VPNs, external portals, and privileged accounts. | `PR.AA-03` | Tier 3 | 100% MFA enforcement verified via identity provider logs with zero legacy bypass exceptions. |
| **Phase 1 (0-3 months)** | Deploy Air-Gapped, Immutable Backups (WORM) isolated from Active Directory with dedicated non-domain credentials. | `PR.DS-11` | Tier 3 | Verified immutable backup architecture diagram and successful isolated restore test. |
| **Phase 2 (3-6 months)** | Implement network microsegmentation between clinical, laboratory and administrative operations, alongside a comprehensive update of the IT/biomedical Asset Inventory and IP Addressing Plan (including legacy systems.) | `PR.IR-01` & `ID.AM-01/02` | Tier 3 | Updated network architecture diagram, complete IT Asset Inventory and IP Addressing Plan, and verified firewall ACL rulesets blocking unauthorized east-west traffic. |
| **Phase 2 (3-6 months)** | Deploy 24/7 behavioral EDR and outbound DLP / egress anomaly alerting, integrated with the regional SOC | `DE.CM-01/09` | Tier 3 | Asset & Agent Coverage Report (>=98% endpoints), Agent Health & Policy Status report, Egress & DLP Use Cases Matrix, Exfiltration Test Report, and documented Alert Triage Evidence. |
| **Phase 3 (6-12 months)** | Establish a joint Clinical-IT Risk Committee with a formal executive risk-acceptance workflow, and conduct periodic recovery drills as mandated by Spain's Esquema Nacional de Seguridad (ENS) and the European NIS2 Directive. | `GV.RM-01`, `RS.MA-01` & `RC.RP-01/02/05` | Tier 3 | Risk Committee Charter (Terms of Reference), updated Risk Management Policy, Governance RACI Matrix, Committee Meeting Minutes demonstrating formal establishment, signed-off Risk Register, and Tabletop Exercise (TTX) / Technical Restoration Drill After-Action Reports (AAR) validating RTO compliance. |

---

## 👤 Autor

**Toni Martínez** — *Junior Cybersecurity & Data Analyst | SQL • Power BI • DAX • Power Query*  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tonimartinezmartinez/) [![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/tmartinezm11)
