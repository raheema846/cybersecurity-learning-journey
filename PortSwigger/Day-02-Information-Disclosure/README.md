# Day 02 – Information Disclosure

**Date:** 03 December 2026  
**Platform:** PortSwigger Web Security Academy  
**Lab:** Information disclosure on debug page  
**Difficulty:** Apprentice  
**Status:** Completed

## Objective

Identify sensitive information exposed through a publicly accessible debug page.

## Tools Used

- Kali Linux
- Burp Suite
- Burp Suite Repeater
- Web Browser

## Vulnerability Description

Information disclosure occurs when an application unintentionally exposes sensitive information to unauthorized users.

In this lab, a PHP debug page exposed server configuration details and sensitive environment variables, including SECRET_KEY.

## Practical Steps

1. Accessed the PortSwigger lab environment.
2. Identified the exposed PHP debug page.
3. Examined the HTTP response using Burp Suite.
4. Used Burp Suite Repeater to inspect the response.
5. Searched for the SECRET_KEY environment variable.
6. Identified and submitted the required secret key.
7. Successfully completed the lab.

## Security Impact

- Exposure of sensitive environment variables.
- Leakage of server configuration information.
- Potential compromise of application security.
- Disclosure of confidential application secrets.

## Mitigation

- Disable debug pages in production environments.
- Restrict access to administrative and diagnostic pages.
- Store and manage sensitive secrets securely.
- Regularly audit application configurations.
- Rotate exposed secret keys.

## Learning Outcomes

- Understanding information disclosure vulnerabilities.
- Identifying exposed debug pages.
- Analyzing HTTP responses using Burp Suite.
- Understanding sensitive environment variables.
- Improving web application security testing skills.

## Lab Completion Evidence

![Lab Solved](information-disclosure-debug-solved.png)

## Disclaimer

This practical exercise was performed in an authorized
PortSwigger Web Security Academy lab for educational purposes.
