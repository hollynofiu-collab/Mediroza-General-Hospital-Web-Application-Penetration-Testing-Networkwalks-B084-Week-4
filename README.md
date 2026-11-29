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

3.1 Reconnaissance

Initial information gathering focused on the target's IP address, domain configuration, DNS records, and externally exposed services.

3.2 Service Enumeration

Nmap was used to identify open ports and determine the services operating on the target.

3.3 Web Application Enumeration

The website was inspected using HTTP requests, source-code examination, directory discovery, and manual inspection of accessible pages.

3.4 File and Directory Discovery

FFUF was used to identify publicly accessible directories and files.

3.5 Information Disclosure Analysis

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
