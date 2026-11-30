# NetworkWalks-B084-Week4-PenetrationTesting-Project

# PENETRATION TEST REPORT

## Mediroza General Hospital

### Prepared By
Garcia Forrest

### Assessment Type
Black-Box Web Application Assessment

### Assessment Period
Nov.24-29.2026

---

# Executive Summary

A security assessment was performed against the Mediroza General Hospital web application environment to evaluate the effectiveness of implemented security controls.

The assessment identified multiple vulnerabilities related to access control, sensitive information exposure, and document protection. Successful testing demonstrated that sensitive information could potentially be accessed by unauthorized users.

Overall Risk Rating: Critical

---

# Scope

Target:
- Mediroza Hospital Web Application

Assessment Objectives:
- Evaluate access controls
- Review protection of sensitive documents
- Identify exposure of business information
- Determine overall security posture

---

# Methodology

The assessment followed standard penetration testing phases:

1. Reconnaissance
2. Enumeration
3. Vulnerability Analysis
4. Validation
5. Evidence Collection
6. Reporting

Testing was conducted from a black-box perspective with no prior knowledge of the application architecture.

---

# Finding 1 – Unauthorized Access to Patient Reports

### Severity
Critical

### Description

The assessment identified weaknesses in authorization controls that permitted access to sensitive patient report data.

### Impact

Unauthorized disclosure of patient information may result in privacy violations, regulatory concerns, and reputational damage.

### Evidence

<img width="1916" height="886" alt="Initial Access" src="https://github.com/user-attachments/assets/8912ecc4-99cb-4abf-8480-5c52163e8a0d" />



### Recommendation



---

# Finding 2 – Insufficient Document Protection

### Severity
High

### Description

Recovered documents were protected using insufficient security controls.

### Impact

Confidential information contained within documents may be exposed to unauthorized individuals.

### Evidence

<img width="1916" height="882" alt="Exfiltration" src="https://github.com/user-attachments/assets/81d1ab0d-32b1-4aa1-9bf3-490f88e41152" />

<img width="1916" height="892" alt="patient_report_1" src="https://github.com/user-attachments/assets/32ad2ff9-dfd9-40bd-a077-8bc9fd1fc734" />

<img width="1915" height="887" alt="patient_report_2" src="https://github.com/user-attachments/assets/d7195894-8d03-4ebd-98e4-623e88cad40f" />




### Recommendation

Implement stronger cryptographic protections and secure document management controls.

---

# Finding 3 – Sensitive Business Information Exposure

### Severity
Critical

### Description

Confidential organizational information was identified during the assessment.

### Impact

Exposure of internal business information may facilitate further attacks and create compliance concerns.

### Evidence

<img width="1912" height="878" alt="confidential information" src="https://github.com/user-attachments/assets/aaff18fc-4a44-4f4e-bd71-0552f5f3161e" />

<img width="1915" height="890" alt="confidential information-db" src="https://github.com/user-attachments/assets/e2970b26-acb1-4638-9a95-12f6d17b468f" />

<img width="1912" height="888" alt="confidential information-db-cntd" src="https://github.com/user-attachments/assets/35feb1ea-8397-4546-b1db-dc39bf8b9114" />


### Recommendation

Restrict access to sensitive business records and implement appropriate data classification controls.

---

# Risk Matrix

| Vulnerability | Severity | Likelihood | Risk |
|--------------|----------|------------|------|
| Unauthorized Patient Record Access | Critical | High | Critical |
| Weak Document Protection | High | High | High |
| Business Information Exposure | Critical | High | Critical |

---

# Conclusion

The assessment revealed significant weaknesses affecting confidentiality and access control. Immediate remediation efforts should focus on strengthening authorization mechanisms, improving protection of sensitive files, and reducing exposure of confidential organizational information.

Correcting these issues will significantly improve the hospital's security posture and reduce the likelihood of unauthorized data disclosure.
