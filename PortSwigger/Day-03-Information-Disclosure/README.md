# Day 03 – Information Disclosure

**Date:** 06 December 2026  
**Platform:** PortSwigger Web Security Academy  
**Lab:** Source code disclosure via backup files  
**Difficulty:** Apprentice  
**Status:** Completed

## Objective

Identify sensitive information exposed through publicly accessible backup files and understand the risks of hardcoded credentials.

## Tools Used

- Kali Linux
- Burp Suite
- Burp Suite Browser
- PortSwigger Web Security Academy

## Vulnerability Description

Source code disclosure occurs when an application unintentionally exposes its source code to unauthorized users.

In this lab, a publicly accessible Java backup file exposed sensitive database configuration details and hardcoded credentials.

## Methodology

1. Accessed the authorized PortSwigger lab environment.
2. Examined the robots.txt file.
3. Identified an exposed backup directory.
4. Observed directory listing and an accessible Java backup file.
5. Reviewed the exposed Java source code.
6. Identified insecure credential storage.
7. Completed the lab successfully.

## Findings

- Sensitive directory information exposed through robots.txt.
- Directory listing enabled.
- Publicly accessible source code backup.
- Hardcoded database credentials.
- Exposure of internal database configuration.

## Security Impact

- Exposure of confidential application information.
- Potential unauthorized database access.
- Disclosure of internal application logic.
- Increased risk of further security vulnerabilities.

## Mitigation

- Remove backup files from public web directories.
- Disable unnecessary directory listing.
- Avoid hardcoding credentials in source code.
- Use secure secret management systems.
- Restrict access to sensitive files and directories.
- Rotate exposed credentials.
- Perform regular security audits.

## Learning Outcomes

- Understanding robots.txt and its security implications.
- Identifying exposed backup directories.
- Understanding directory listing vulnerabilities.
- Recognizing source code disclosure.
- Identifying insecure credential storage.
- Understanding secure configuration practices.

## Lab Completion Evidence

![Lab Solved](source-code-disclosure-backup-solved.png)

## Disclaimer

This practical exercise was performed in an authorized PortSwigger Web Security Academy lab for educational purposes.
