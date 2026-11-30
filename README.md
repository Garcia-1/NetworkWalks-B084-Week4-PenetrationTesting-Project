# NetworkWalks-B084-Week4-PenetrationTesting-Project

# PENETRATION TEST REPORT

## Mediroza General Hospital

### Prepared By
Garcia Forrest

### Assessment Type
Black-Box Web Application Assessment

### Assessment Period
Nov.24-29.2026

### Testing environment: 
Kali Linux virtual machine running in Oracle VirtualBox

---

# Executive Summary

A black-box penetration test and vulnerability assessment was undertaken against the Mediroza General Hospital website as part of the Networkwalks Batch B083, Week 4 project. The assessment objectives were to identify weaknesses in the in-scope web application, demonstrate their impact within the authorisation, and document the results in a professional report.

The engagement was organised around three technical milestones:

- **M1 — Initial Access:** Identify an application weakness, obtain access to the patient portal as permitted by the exercise, and retrieve three designated encrypted patient PDF laboratory reports.
- **M2 — Data Extraction:** Assess the protection applied to the three PDFs, generate the relevant hashes for the recovery workflow, and recover access to all three files using appropriate tools.
- **M3 — Further Data Exposure:** Examine the information revealed during the assessment and investigate the additional server-side exposure involving hospital shareholder and staff personal data.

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

# Finding 1: Initial Access - Unauthorized Access to Patient Reports

### Severity
Critical

### Description

An SQL injection was submitted through the patient portal authentication process and resulted in access to the patient portal. This is consistent with an authentication query that improperly incorporates untrusted user input, allowing the input to alter the intended SQL logic.

### Impact

- An unauthorised user may bypass the patient portal's login control.
- Patient documents available through the portal may be exposed to users who have not been authenticated or authorised.
- The three extracted laboratory reports demonstrate a direct confidentiality impact if their retrieval is supported by the assessment evidence.
- Depending on database permissions and the vulnerable query's reach, SQL injection may expose or affect additional application data. This broader impact must not be assumed unless separately verified.
- Exposure of patient health information can create privacy, legal, regulatory, reputational, and operational consequences.


### Evidence

<img width="1916" height="886" alt="Initial Access" src="https://github.com/user-attachments/assets/8912ecc4-99cb-4abf-8480-5c52163e8a0d" />


### Recommendation

- Replace dynamically constructed SQL statements with parameterised queries or prepared statements throughout the application.
- Do not concatenate or directly interpolate user-supplied values into SQL commands.
- Enforce authentication and record-level authorisation on the server for every patient-document request; do not rely on the login page or client-side controls alone.
- Configure the application's database account with least privilege and restrict access to only the tables and operations required by the application.
- Return generic authentication errors and avoid disclosing database or query details to users.
- Review application code and database logs for related injection paths and suspicious access; preserve logs for incident investigation.
- After remediation, perform a controlled retest using an approved test account and synthetic records.


---

# Finding 2: Data Extraction - Weak/Recoverable Password Protection

### Severity
High

### Description

Hashes were generated for the three encrypted PDF files as part of the password-recovery process. 

### Impact

- A person who obtains a copy of one of the encrypted PDFs may be able to recover its password offline and read its contents.
- Password-protected PDFs may provide a false sense of confidentiality if passwords are weak, predictable, reused, or otherwise recoverable.
- The confidentiality of the three designated patient laboratory reports is compromised if the recovered files contain sensitive health information.
- If the same password practices are used for other documents, additional files may also be at risk; this possibility requires separate validation.

### Evidence

<img width="1916" height="882" alt="Exfiltration" src="https://github.com/user-attachments/assets/81d1ab0d-32b1-4aa1-9bf3-490f88e41152" />

<img width="1916" height="892" alt="patient_report_1" src="https://github.com/user-attachments/assets/32ad2ff9-dfd9-40bd-a077-8bc9fd1fc734" />

<img width="1915" height="887" alt="patient_report_2" src="https://github.com/user-attachments/assets/d7195894-8d03-4ebd-98e4-623e88cad40f" />


### Recommendation

- Do not rely on PDF password protection as the primary access-control mechanism for patient records.
- Store patient documents in private, access-controlled storage and enforce server-side authorisation before download.
- Where document encryption is required, use a current, appropriately configured encryption method and long, unique, randomly generated passwords or managed encryption keys.
- Do not reuse passwords across documents, users, or systems, and do not send a document and its password through the same channel.
- Review the process used to generate and distribute protected PDFs; remove predictable password patterns.
- Maintain integrity hashes for original evidence files and store password-recovery artefacts separately in a restricted location.


---

# Finding 3: Further Data Exposure – Exposed SQL Database Backup

### Severity
Critical

### Description

The publicly accessible robots.txt file disclosed a link to a SQL database backup. Clicking the link provided access to the database resource without appropriate authentication or authorisation. The backup contained shareholder and staff personal-data records.

### Impact

Potential exposure of multiple personal records, identity fraud, targeted phishing, financial fraud, privacy violations and reputational damage.

### Evidence

<img width="1912" height="878" alt="confidential information" src="https://github.com/user-attachments/assets/aaff18fc-4a44-4f4e-bd71-0552f5f3161e" />

<img width="1915" height="890" alt="confidential information-db" src="https://github.com/user-attachments/assets/e2970b26-acb1-4638-9a95-12f6d17b468f" />

<img width="1912" height="888" alt="confidential information-db-cntd" src="https://github.com/user-attachments/assets/35feb1ea-8397-4546-b1db-dc39bf8b9114" />


### Recommendation

- Remove the database backup from public web access.
- Store backups outside the web root.
- Enforce authentication, authorisation and encryption.
- Review access logs for possible unauthorised access.
- Rotate any credentials or secrets contained in the backup.
- Implement appropriate incident-response procedures.

---

# Risk Matrix

| Vulnerability | Severity | Likelihood | Risk |
|--------------|----------|------------|------|
| Unauthorized Patient Record Access | Critical | High | Critical |
| Weak/Recoverable Password Protection | High | High | High |
| Exposed SQL Database Backup | Critical | High | Critical |

---

# Conclusion

The penetration testing assessment identified significant security weaknesses within Mediroza General Hospital's web infrastructure, resulting in unauthorised access to confidential patient information and sensitive organisational data. The findings highlighted critical deficiencies in application-level input validation and access controls, inadequate password protection for encrypted PDF documents, and the unauthorised public accessibility of a SQL database backup containing staff personal information and shareholder records.

Immediate remediation should prioritise eliminating the SQL injection vulnerability through secure input handling and parameterised queries, strengthening authentication and authorisation controls, improving password security, and removing database backups from publicly accessible locations. 

Addressing these vulnerabilities is essential to protecting the confidentiality and integrity of patient and organisational information, reducing the risk of data breaches, and maintaining the trust of patients, employees and stakeholders.

---
## Author

**Garcia Forrest**

Cybersecurity Student (CC) B084

LinkedIn: www.linkedin.com/in/garcia-forrest
