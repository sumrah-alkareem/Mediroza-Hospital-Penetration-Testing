# Mediroza General Hospital — Black-Box Security Assessment

A NetworkWalks Week 4 cybersecurity training project documenting reconnaissance, web-application security testing, PDF document password auditing, and review of an exposed database backup in an authorised training environment.

> **Portfolio-safe publication:** This repository intentionally excludes patient records, employee/shareholder information, recovered passwords, session tokens, raw database contents, and detailed exploit requests. The original evidence should remain private. Only sanitised, non-sensitive summaries belong in a public portfolio.

## Project overview

| Assessment item | Details |
|---|---|
| Project | Mediroza General Hospital — Black-Box Penetration Test |
| Programme | NetworkWalks Cybersecurity Training — Week 4 |
| Assessment type | Black-box penetration testing and vulnerability assessment |
| Target | Assigned training domain (details intentionally minimised in this public copy) |
| Assessment period | 23–26 November 2026 |
| Author | Sumrah |
| Status | Practical milestones completed; report prepared for portfolio documentation |

## Objectives

- Conduct domain, DNS, and web-technology reconnaissance.
- Review publicly observable web resources and directory configuration.
- Assess the patient-portal authentication behaviour in the authorised lab.
- Audit the password protection applied to three provided/retrieved PDF reports.
- Review the security impact of an exposed database backup.
- Document findings, limitations, risk, and remediation recommendations.

## Scope and authorisation

The supplied NetworkWalks project brief describes a five-day black-box assessment and states that written authorisation was granted for the assigned target domain only. It prohibits social engineering, denial-of-service testing, and testing outside the agreed scope.

This repository is a training write-up, not a statement that the target is a production hospital or that any real-world patient data should be accessed. Do not repeat these activities against any system without explicit written permission.

## Tools and techniques

| Tool / technique | Purpose |
|---|---|
| Kali Linux | Assessment environment |
| WHOIS | Domain registration and name-server reconnaissance |
| `nslookup` | DNS resolution |
| `cURL` | HTTP response/header inspection |
| WhatWeb | Web technology fingerprinting |
| WAFW00F | Web application firewall identification |
| Browser inspection | Review of public web pages and exposed directory indexes |
| John the Ripper (JtR) | PDF password-auditing workflow, as reported by the author |
| `JTR_default_password.txt` and `fasttrack.txt` | Wordlists reported as used during the PDF password audit |

## Assessment workflow and outcomes

### M1 — Initial access and portal assessment

The assessment included reconnaissance and inspection of the assigned patient portal. The author reports that an SQL-injection-related weakness allowed access to the portal and that three password-protected laboratory PDF reports were retrieved.

**Evidence qualification:** The supplied login screenshot visibly demonstrates a verbose database syntax error after a crafted username was submitted. That screenshot supports SQL error disclosure and unsafe error handling, but does not, by itself, prove a successful authentication bypass. The successful access is recorded here as an author-reported outcome.

### M2 — PDF password auditing

The author reports auditing the password protection on all three retrieved PDF files and recovering access to each file using John the Ripper with the two wordlists listed above.

Recovered passwords and patient/report details are deliberately omitted. The supplied evidence set includes three password-recovery screenshots; these should remain private or be redacted before any external sharing.

### M3 — Exposed data and backup review

The author reports locating and reviewing an exposed database backup and identifying staff and shareholder-related tables. The screenshots supplied include database output.

No employee names, salaries, contact details, shareholder identities, personal identifiers, raw SQL, backup filenames, or precise backup locations are reproduced in this public repository.

### M4 — Reporting

This report and README document the assessment at a portfolio-safe level. They distinguish author-reported outcomes from what the supplied screenshots independently demonstrate.

## Findings summary

| ID | Finding | Severity | Evidence qualification |
|---|---|---:|---|
| F-01 | SQL-injection-related authentication weakness | Critical — provisional | Successful access reported by author; supplied screenshot independently shows a verbose SQL syntax error, not the complete bypass proof |
| F-02 | Weak password protection on three PDF reports | High | Author reports all three were recovered; three result screenshots supplied; passwords and report contents withheld |
| F-03 | Exposed database backup containing staff/shareholder-related data | Critical — provisional | Author reports the backup was accessed and reviewed; screenshots show database output, but sensitive contents are intentionally not published |
| F-04 | Directory indexing on sensitive application directories | Medium | Directory-listing screenshots supplied |
| F-05 | Sensitive path disclosure through `robots.txt` | Informational / Low | `robots.txt` can disclose path names, but is not an access-control mechanism and should not be treated as a vulnerability by itself |
| F-06 | Web-server / technology information disclosure | Informational | Reconnaissance screenshots show technology-identification activity; disclosure alone does not establish exploitability |

Severity ratings are qualitative training-assessment ratings. They are not a production risk determination and should be revisited if the scope, evidence, or impact assumptions change.

## Recommendations

1. Use parameterised queries / prepared statements for all database access and validate authentication logic server-side.
2. Return generic application errors to users; keep detailed database diagnostics in access-controlled server logs.
3. Enforce server-side authorisation for every patient document and prevent users from accessing another user's records.
4. Prefer authenticated portal access over relying on PDF passwords as the primary confidentiality control.
5. If PDF passwords are required, use strong, unique, randomly generated credentials and a secure distribution channel.
6. Store database backups outside the public web root, restrict access, encrypt them, and apply a retention policy.
7. Disable directory indexing unless there is a documented business requirement.
8. Do not use `robots.txt` to protect confidential paths; use authentication and authorisation controls.
9. Review access logs for unexpected access to documents, backup locations, and restricted application routes.
10. Retest all findings after remediation within an explicitly authorised scope.

## Evidence handling

The original screenshots and source files are not embedded in this report or included in this public repository because some contain potentially sensitive patient, employee, shareholder, or database information. The Evidence section is an evidence register describing the available evidence, not a collection of attached images. Keep the originals in private storage. If adding evidence later, create redacted copies first and verify that no personal data, credentials, tokens, internal records, or sensitive URLs remain visible.

## What I learned

This project provided practical experience with domain and DNS reconnaissance, HTTP inspection, web-technology fingerprinting, directory exposure review, authentication-security assessment, PDF password auditing, and the importance of secure backup handling. It also reinforced the need to distinguish directly demonstrated evidence from reported outcomes and to redact sensitive information in public security reports.

## Disclaimer

This repository is for educational and portfolio documentation only. The supplied project brief describes an authorised training exercise limited to the assigned target. Do not use these techniques on systems without explicit written permission. No real patient, employee, or shareholder information is intentionally published here.

## Author

**Sumrah Al kareem**  
* Cybersecurity and Digital Forensics Student
* NetworkWalks | Batch B084
* LinkedIn: [Sumrah Al kareem](https://www.linkedin.com/in/sumrah-al-kareem-404978272/)
