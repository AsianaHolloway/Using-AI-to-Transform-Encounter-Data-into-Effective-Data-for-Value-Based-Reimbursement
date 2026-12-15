# Using AI to Transform Encounter Data into Effective Data for Value Based Reimbursement

### Enhancing Care Coordination, Reducing Readmissions, and Improving Financial Performance

### Collaborative graduate health informatics research exploring AI-driven clinical data analysis, predictive risk modeling, care coordination, and value-based reimbursement.

![Health Informatics](https://img.shields.io/badge/Health-Informatics-0077B6)
![Artificial Intelligence](https://img.shields.io/badge/Artificial-Intelligence-6C63FF)
![Healthcare Analytics](https://img.shields.io/badge/Healthcare-Analytics-00897B)
![HL7](https://img.shields.io/badge/HL7-C--CDA-1565C0)
![Research](https://img.shields.io/badge/Graduate-Research-555555)
![Year](https://img.shields.io/badge/Year-2026-blue)

**Michigan Technological University**  
Master of Science in Health Informatics  
SAT5131 | Graduate Research Project  
Faculty: Professor Boyle  
Spring 2026

---

## 📌 Project Overview

Healthcare organizations generate substantial volumes of clinical and administrative data throughout the patient encounter. However, much of this information is utilized retrospectively rather than proactively to support clinical decision-making, care coordination, and financial performance.

This graduate research project explores how artificial intelligence (AI), natural language processing (NLP), and predictive analytics could transform Consolidated Clinical Document Architecture (C-CDA) discharge summaries and complementary claims data into actionable insights that support value-based reimbursement.

The proposed framework focuses on identifying patient risks earlier, improving transitions of care, reducing avoidable healthcare utilization, and supporting healthcare organizations in achieving quality and financial performance objectives.

> **Research Objective:** Transform existing healthcare data into actionable intelligence that supports safer patient transitions, improved outcomes, and reduced healthcare costs.

---

## 🏥 Business and Clinical Problem

The transition from hospital discharge to post-acute or community-based care represents a vulnerable stage in the patient journey.

Despite the availability of clinical documentation, claims data, and healthcare information exchange infrastructure, healthcare organizations continue to face challenges including:

- Manual review of discharge summaries
- Delayed identification of high-risk patients
- Medication reconciliation discrepancies
- Fragmented communication across healthcare providers
- Delayed follow-up appointments
- Limited integration of social determinants of health
- Retrospective reporting and performance analysis
- Avoidable emergency department visits and hospital readmissions

### Current Patient Transition Journey

<p align="center">
  <img src="patient-transition.png" alt="Current patient transition journey" width="100%">
</p>

The central challenge identified in this research is not simply the availability of healthcare data, but the gap between data collection, interpretation, and timely intervention.

---

## 📊 Value-Based Reimbursement Framework

The project examined federal and state-level reimbursement initiatives that connect healthcare quality, utilization, and financial performance.

| Program | Primary Focus | Reimbursement Approach |
|---|---|---|
| Hospital Readmissions Reduction Program (HRRP) | 30-day readmissions | Payment reductions for excess readmissions |
| Medicare Shared Savings Program (MSSP) | Quality and total cost of care | Shared savings and applicable financial risk |
| Hospital Value-Based Purchasing (HVBP) | Quality, safety, and patient experience | Performance-based payment adjustments |
| Michigan BCBS PGIP / PCMH | Care coordination and chronic disease management | Performance-based incentives |

These frameworks demonstrate the importance of using healthcare data to support measurable improvements in patient outcomes and cost management.

---

## 🔄 From Reactive to Proactive Healthcare

Traditional workflows frequently rely on manual documentation review and retrospective performance reporting.

The proposed AI-enabled approach shifts the emphasis toward earlier risk identification and timely clinical intervention.

<p align="center">
  <img src="reactive-vs-proactive.png" alt="Reactive versus proactive healthcare workflow" width="90%">
</p>

| Current-State Workflow | Proposed Future-State Workflow |
|---|---|
| Manual chart review | Automated clinical data extraction |
| Retrospective reporting | Timely predictive insights |
| Manual medication reconciliation | AI-assisted discrepancy detection |
| Delayed risk identification | Predictive risk stratification |
| Fragmented follow-up | Coordinated intervention alerts |
| Reactive care management | Proactive care coordination |

---

## 🤖 Proposed AI-Driven Framework

The research proposes integrating AI into existing electronic health record (EHR) systems and healthcare information exchange workflows.

The framework is designed to support clinical teams rather than replace professional clinical judgment.

<p align="center">
  <img src="proposed-ai-workflow.png" alt="Proposed AI-driven transition of care workflow across healthcare settings" width="100%">
</p>

### Proposed System Workflow

1. Generate a C-CDA discharge summary following a patient encounter.
2. Extract structured clinical data using XML parsing.
3. Apply natural language processing to narrative documentation.
4. Identify relevant clinical, utilization, and social risk factors.
5. Generate predictive risk scores and potential care-gap alerts.
6. Route findings to interdisciplinary care teams for review.
7. Support appropriate follow-up and care coordination pathways.
8. Monitor outcomes through quality reporting and continuous evaluation.

---

## 🧠 Technical Methodology

### Healthcare Data Sources

The proposed framework considers the following data sources:

- C-CDA discharge summaries
- Healthcare claims and encounter data
- Electronic health records
- Patient demographics
- Diagnosis and procedure codes
- Medication history
- Laboratory results and clinical observations
- Historical healthcare utilization
- Social determinants of health documentation

### Data Extraction and Processing

| Methodology | Proposed Application |
|---|---|
| XML Parsing | Extract structured clinical data from C-CDA documents |
| Natural Language Processing | Identify relevant information within narrative clinical documentation |
| Named Entity Recognition | Extract diagnoses, medications, procedures, and clinical observations |
| Clinical Concept Mapping | Standardize extracted information using healthcare terminologies |
| Feature Engineering | Transform extracted clinical information into analytical variables |
| Predictive Modeling | Estimate patient risk and potential readmission probability |
| Risk Stratification | Support prioritization of patients requiring additional follow-up |
| Clinical Decision Support | Generate actionable alerts for clinical review |

### Candidate Predictive Modeling Approaches

- Logistic Regression
- Random Forest
- Deep Learning
- Longitudinal Risk Analysis

These techniques were explored as potential components of the proposed architecture, rather than trained or deployed production models.

---

## 🔗 Healthcare Interoperability and Data Standards

The project examined the role of Michigan's healthcare information exchange infrastructure, including the Michigan Health Information Network Shared Services (MiHIN).

| Standard | Application |
|---|---|
| HL7 C-CDA | Clinical document exchange |
| XML | Structured clinical document processing |
| ICD-10-CM | Diagnosis classification |
| SNOMED CT | Clinical terminology |
| RxNorm | Medication standardization |
| LOINC | Laboratory and clinical observations |
| CPT / HCPCS | Healthcare procedures and services |
| ICD-10 Z-Codes | Social determinants of health documentation |

Standardized clinical information supports interoperability, data quality, and downstream healthcare analytics.

---

## 📈 Risk Adjustment and Predictive Analytics

The research explored existing approaches to healthcare risk assessment and their potential relationship to AI-assisted clinical decision support.

### Risk Assessment Frameworks

- CMS risk-adjusted readmission measures
- Hierarchical Condition Categories (HCCs) in applicable reimbursement models
- LACE Index
- Charlson Comorbidity Index
- Historical healthcare utilization
- Social determinants of health

### Potential Predictive Variables

| Clinical Variables | Social and Operational Variables |
|---|---|
| Age and demographics | Transportation barriers |
| Chronic conditions | Housing instability |
| Comorbidity burden | Food insecurity |
| Medication history | Caregiver availability |
| Length of stay | Access to follow-up care |
| Prior hospital utilization | Health literacy |

The proposed framework considers both single-encounter and longitudinal patient data to support a more comprehensive understanding of patient risk.

---

## 🩺 Clinical Use Cases

### Use Case 1: High-Risk Patient Identification

AI-assisted analysis could identify combinations of clinical risk factors within discharge documentation and flag patients who may benefit from additional clinical review or earlier intervention.

**Potential impact:**

- Earlier identification of complications
- Improved patient monitoring
- Reduced avoidable readmissions

### Use Case 2: Medication Reconciliation

AI could compare discharge medication information with available medication history to identify potential discrepancies, duplications, or interactions for pharmacist and provider review.

**Potential impact:**

- Improved medication safety
- Reduced adverse drug events
- Improved interdisciplinary communication

### Use Case 3: Chronic Disease and Comorbidity Management

AI-assisted analysis could identify patients with multiple chronic conditions and potential gaps in post-discharge care.

**Potential impact:**

- Earlier follow-up
- Improved chronic disease management
- Targeted care coordination
- Reduced avoidable healthcare utilization

These use cases are illustrative scenarios, not observed clinical outcomes.

---

## 💰 Projected Financial Impact

The research examined the potential economic value of reducing avoidable hospital readmissions through improved transitions of care.

### Illustrative Hospital Cost Analysis

| Financial Metric | Illustrative Value |
|---|---:|
| Annual hospital readmissions | 1,000 |
| Assumed average cost per readmission | $16,000 |
| Estimated annual readmission costs | $16,000,000 |
| Potential savings with a 5% reduction | $800,000 |
| Potential savings with a 10% reduction | $1,600,000 |

### Potential Annual Gross Cost Savings

| Readmission Reduction | Avoided Readmissions | Projected Savings |
|---|---:|---:|
| 5% | 50 | $800,000 |
| 10% | 100 | $1,600,000 |

**Projected annual savings: $800,000–$1.6 million**

Calculation:

Annual Readmissions × Reduction Percentage × Average Cost per Readmission

These figures represent illustrative gross cost-avoidance scenarios developed during the research project. They do not represent actual realized savings, validated model performance, or net return on investment. Implementation and operating costs would need to be considered in a formal ROI analysis.

---

## 🎯 Proposed Performance Indicators

The effectiveness of a future implementation could be evaluated using the following key performance indicators:

| KPI | Desired Outcome |
|---|---|
| 30-day readmission rate | Reduction |
| Emergency department utilization | Reduction |
| Medication discrepancy rate | Reduction |
| Post-discharge follow-up adherence | Improvement |
| Time to clinical intervention | Reduction |
| Care coordination efficiency | Improvement |
| Manual documentation review time | Reduction |
| Total cost of care | Reduction |

Future evaluation would require baseline measurements, validated patient-level data, and post-implementation outcome monitoring.

---

## 👩🏽‍💻 My Individual Contributions

**Asiana Holloway — Graduate Research Contributor**

My individual contributions focused on evaluating the current healthcare environment, identifying operational and analytical gaps, and examining the relationship between healthcare data utilization and value-based reimbursement.

Key areas of contribution included:

- Researching federal and state value-based reimbursement frameworks.
- Examining CMS risk adjustment and readmission performance measures.
- Evaluating the current patient transition and discharge workflow.
- Identifying limitations in retrospective reporting and manual clinical documentation review.
- Examining the relationship between clinical risk factors and social determinants of health.
- Analyzing gaps between available healthcare data and actionable clinical insights.
- Researching opportunities for predictive analytics and AI-assisted care coordination.
- Developing and presenting the foundational business and clinical problem analysis.
- Collaborating with graduate research team members on the proposed AI-enabled framework.

This project strengthened my understanding of healthcare analytics, clinical informatics, healthcare reimbursement, data interoperability, and the application of analytical methodologies to complex healthcare business problems.

---

## 🛠️ Core Competencies Demonstrated

- Healthcare Data Analytics
- Business and Clinical Problem Analysis
- Health Informatics
- Value-Based Reimbursement
- Healthcare Cost Analysis
- Claims and Encounter Data Research
- Predictive Analytics Research
- Clinical Data Interoperability
- Risk Adjustment and Stratification
- Healthcare Performance Metrics
- Clinical Workflow Analysis
- Business Process Improvement
- Research and Technical Communication
- Cross-Functional Collaboration

---

## 🔒 Research Limitations and Responsible AI

This project represents a graduate-level research and conceptual system design initiative.

The proposed AI framework was not deployed in a production healthcare environment, and its predictive performance and clinical outcomes were not empirically validated.

Future implementation would require:

- Authorized access to appropriate clinical datasets
- Data privacy and HIPAA compliance safeguards
- Clinical validation and model performance testing
- Evaluation of bias and health equity
- Explainable AI and transparent decision support
- Human oversight and clinical governance
- Integration testing with existing healthcare systems
- Ongoing monitoring of clinical and financial outcomes

AI is intended to augment, not replace, clinical expertise and professional decision-making.

---

## 📄 Research Documentation

A comprehensive portfolio research report will accompany this repository, documenting the research background, proposed technical methodology, implementation considerations, financial projections, and conclusions.

---

## 🎬 Watch the Full Project Presentation

Explore our complete graduate research presentation covering healthcare analytics, value-based reimbursement, clinical data interoperability, AI-driven predictive modeling, and potential cost-of-care improvements.

<p align="center">
  <a href="https://youtu.be/IIScjs8C5IM">
    <img src="https://img.youtube.com/vi/IIScjs8C5IM/hqdefault.jpg" alt="Watch the Full Graduate Research Presentation" width="480">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/IIScjs8C5IM">
    <strong>▶ Watch the Full Project Presentation on YouTube</strong>
  </a>
</p>

<p align="center">
  <em>Michigan Technological University | SAT5131 | Graduate Research | 2026</em>
</p>

---

## 👥 Research Team and Acknowledgments

This project was completed collaboratively as part of the Master of Science in Health Informatics program at Michigan Technological University.

**Research Team**

- Asiana Holloway
- Frederick Damptey
- Bindu Mamillapalli
- Lusubilo Nyondo

**Faculty Guidance:** Professor Boyle

Special acknowledgment to Professor Boyle and all research team members for their contributions, guidance, and collaboration throughout the development of this project.

---

## 📚 Selected Research Resources

- [CMS — Hospital Readmissions Reduction Program](https://www.cms.gov/medicare/quality/value-based-programs/hospital-readmissions)
- [CMS — Medicare Shared Savings Program](https://www.cms.gov/medicare/payment/fee-for-service-providers/shared-savings-program-ssp-acos)
- [CMS — Risk Adjustment](https://www.cms.gov/medicare/payment/medicare-advantage-rates-statistics/risk-adjustment)
- [HL7 — C-CDA Implementation Guide](https://build.fhir.org/ig/HL7/CDA-ccda-2.2/)
- [Michigan Health Information Network](https://mihin.org/)
- [Michigan Value Collaborative](https://michiganvalue.org/)
- [Blue Cross Blue Shield of Michigan](https://www.bcbsm.com/)
- [LACE Index — Derivation and Validation](https://doi.org/10.1503/cmaj.091117)
- [Charlson Comorbidity Index](https://doi.org/10.1016/0021-9681(87)90171-8)

---

## 📬 Connect With Me

**Asiana Holloway, MS Health Informatics**

[Professional Portfolio](https://asianaholloway.github.io/) | [GitHub](https://github.com/AsianaHolloway)

---

*Graduate Health Informatics Research | Michigan Technological University | 2026*
