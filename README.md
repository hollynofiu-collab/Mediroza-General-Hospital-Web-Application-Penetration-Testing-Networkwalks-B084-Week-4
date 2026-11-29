
# Mediroza-General-Hospital-Web-Application-Penetration-Testing-Networkwalks-B084-Week-4

### Project Overview

| Category | Details |
|---|---|
| **Target** | https://medirozahospital.com |
| **Client** | Mediroza General Hospital |
| **Testing Environment** | Kali Linux (VirtualBox) |
| **Assessment Type** | Black-Box Web Application Penetration Test |
| **Duration** | 5 Days |
| **Approach** | Reconnaissance, enumeration, vulnerability assessment, exploitation and evidence collection |
| **prepared by** |Nofiu Olamide |

An authorized security assessment was conducted to identify potential vulnerabilities in the hospital's web application, with particular attention to its patient login portal and authentication mechanisms.

# 1. Executive Summary

An external security assessment was conducted against the Mediroza General Hospital website, focusing on identifying exposed services, publicly accessible resources, potential information disclosure vulnerabilities, and weaknesses in the website's publicly accessible infrastructure.

The assessment began with network reconnaissance and service enumeration, followed by DNS analysis, web application inspection, directory discovery, and examination of publicly accessible website resources.

A significant security issue was identified during directory enumeration: the /old/ directory was publicly accessible and permitted directory listing. The listing revealed a database backup named:

mediroza_db_backup_2019.sql

Further investigation confirmed that the backup could be accessed without authentication. An HTTP HEAD request returned 200 OK, with a content type of text/x-sql and a content length of 6,346 bytes.

The backup was subsequently examined as synthetic challenge data. It contained two database tables:

staff

shareholders

The staff table contained information about 30 hospital employees, including their job titles, departments, and monthly salaries.

The shareholders table contained 10 shareholder records, including ownership percentages, share quantities, and share classes.

The extracted employee salaries totalled ZAR 2,027,000 per month, while the shareholder ownership percentages totalled 100%, representing 1,000,000 shares.

The exposed backup represents a significant information disclosure vulnerability. If comparable data from a real hospital environment were exposed, it could disclose confidential employee, financial, and potentially other organisational information.

The engagement also identified a Critical SQL Injection vulnerability in the patient portal login that allowed complete authentication bypass without valid credentials. This initial foothold led to the retrieval of 3 confidential patient pathology reports, which were found to be encrypted with weak, easily-guessable passwords.


### 2.1 Target Information

| Item | Details |
|---|---|
| **Application** | Mediroza General Hospital |
| **Primary URL** | [https://medirozahospital.com](https://medirozahospital.com) |
| **IP Address** | 199.188.201.16 |
| **Web Server Identified** | LiteSpeed |
| **Application Technology** | PHP 8.2.36 |
| **Declared CMS** | Mediroza CMS 1.4.2 |

The assessment followed a structured external penetration testing methodology.

### 3.1 Reconnaissance

Initial information gathering focused on the target's IP address, domain configuration, DNS records, and externally exposed services.

### 3.2 Service Enumeration

Nmap was used to identify open ports and determine the services operating on the target.

### 3.3 Web Application Enumeration

The website was inspected using HTTP requests, source-code examination, directory discovery, and manual inspection of accessible pages.

### 3.4 File and Directory Discovery

FFUF was used to identify publicly accessible directories and files.

### 3.5 Information Disclosure Analysis

The publicly exposed SQL backup was examined after its synthetic challenge-data status was confirmed.

### Tools Used

| Tool | Purpose |
|---|---|
| wafw00f | Stack and WAF fingerprinting |
| FFUF | Web directory and file discovery |
| Burp Suite | Request interception and manipulation |
| NW passwd cracker| PDF password cracking |
| Python 3 | Local analysis of SQL backup|
| Netcat | Service banner inspection |
| curl | HTTP requests, response headers, and resource inspection |

## Findings and Proof of Exploitation

# Finding 01: SQL Injection - Authentication Bypass.

**Affected Endpoint:** `https://medirozahospital.com/patient/login.php`  
**Affected Parameter:** `username`  
**Severity:** High  
**Vulnerability Type:** SQL Injection (CWE-89)

### 1. Description

Testing of the patient login functionality revealed an SQL injection vulnerability in the username parameter. The application improperly handled user-supplied input when processing authentication requests, allowing SQL syntax to interfere with the underlying database query.

Initial testing with malformed SQL input produced visible MySQL syntax errors, confirming that database errors were exposed to the application response.

### 2. Exploitation

The following tests were performed:

Entering admin with a random password returned Incorrect password.

Supplying malformed SQL input (admin'__) triggered a MySQL syntax error.

Further testing identified the following authentication bypass payload:

Username:

admin'--

Password:

A

The payload successfully bypassed the login authentication process despite the use of an incorrect password.

The -- comment syntax caused the remaining portion of the SQL query to be ignored, effectively interfering with the password verification condition.

### 3. Impact and Evidence

Successful exploitation granted access to the patient portal without valid password authentication.

The portal displayed a My Lab Reports section containing three pathology report entries, each with a downloadable, password-protected PDF.

This demonstrated that an unauthenticated user could gain access to a patient's report listing through SQL injection.

[View Evidence](./evidence/)

### 5. Recommendations

Use parameterised SQL queries and prepared statements.

Implement strict server-side input handling.

Avoid exposing raw database errors to users.

Enforce proper authentication checks before granting access to patient records.

Review and audit access to sensitive patient reports.

Conduct further testing to identify similar SQL injection vulnerabilities across other application endpoints.

Conclusion: The patient login endpoint was vulnerable to SQL injection, and exploitation using admin'-- successfully bypassed authentication and exposed the patient's laboratory report listing.


## Finding 2: Exposed Directory Listing and Database Backup Disclosure.

**Affected URL:** `https://medirozahospital.com/old/`  
**Exposed File:** `/old/mediroza_db_backup_2019.sql`  
**Severity:** High  
**Vulnerability Type:** Sensitive Information Disclosure / Directory Listing.

### 1. Description

During reconnaissance, the /old/ directory was discovered on the web server. Accessing the directory returned an HTTP 200 response and displayed an automatically generated directory listing (Index of /old/).

The listing exposed a downloadable SQL database backup named mediroza_db_backup_2019.sql, which was publicly accessible without authentication.

The website's robots.txt also contained a disallow rule for /old/, but this did not prevent direct access to the directory.


### 2. Exploitation

The following steps were performed:

Navigated to https://medirozahospital.com/old/.

Confirmed that directory listing was enabled and accessible.

Identified the exposed mediroza_db_backup_2019.sql file.

Downloaded the backup directly from the web server.

Inspected the SQL file locally using command-line tools to identify its database structure and contents.

**Filename:** `mediroza_db_backup_2019.sql`  
**File Size:** 6,346 bytes  
**Database Name:** `mediroza_hr`  
**Backup Date:** 2019-08-27  
**SHA-256:** `15d8b49ae104b073d5b0a7289189bdc3940bbab96168e9bdac882ac59feed257`

### 3. Database Inspection Findings

| Table | Records |
|---|---:|
| `staff` | 30 |
| `shareholders` | 10 |
The database contained sensitive organizational information, including:

Staff names, job titles and departments.

Email addresses and phone numbers.

National identification numbers.

Salary information and employment dates.

Shareholder names, share quantities and ownership percentages.


### 4. Security Impact

An unauthenticated external user could access and download the exposed database backup without requiring application credentials.

This could result in:

Exposure of confidential employee and shareholder information.

Privacy violations and potential identity theft.

Disclosure of internal organizational and financial information.

Further attacks using exposed organizational information.

### 5. Recommendations

Disable directory listing on the web server.

Remove database backups and sensitive files from publicly accessible web directories.

Store backups outside the web root with restricted access.

Implement appropriate access controls for sensitive resources.

Review the server for other exposed backup files and outdated directories.

Treat any previously exposed sensitive information as potentially compromised.

Conclusion: The /old/ directory exposed a downloadable SQL database backup containing staff and shareholder information. The backup was successfully retrieved and inspected, confirming unauthorized exposure of sensitive organizational data.

[View Evidence](./evidence/)
