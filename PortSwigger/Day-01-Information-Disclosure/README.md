# Day 01 - Information Disclosure in Error Messages

## Lab Overview

| Details | Information |
|---------|-------------|
| Date | 02 December 2026 |
| Platform | PortSwigger Web Security Academy |
| Difficulty | Apprentice |
| Category | Information Disclosure |
| CWE | CWE-209 |
| Status | Completed |

## Objective

Identify sensitive technical information exposed by a web
application through improper error handling.

## Tools Used

- Kali Linux
- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Burp Built-in Browser

## Vulnerability Overview

Information disclosure occurs when an application
unintentionally exposes sensitive information to users.

Detailed error messages may reveal internal application
logic, software versions, framework details and stack traces.

## Methodology

1. Launched Burp Suite Community Edition.
2. Accessed the authorized PortSwigger lab.
3. Examined the application's product page.
4. Captured the HTTP request using Burp Proxy.
5. Sent the request to Burp Repeater.
6. Tested the application's handling of unexpected input.
7. Analyzed the server error response.
8. Identified exposed framework information.
9. Submitted the required answer and completed the lab.

## Findings

- The application returned HTTP 500 Internal Server Error.
- The response exposed a Java exception.
- Internal stack traces were visible.
- Third-party framework information was disclosed.
- Improper error handling was confirmed.

## Security Impact

Information disclosure can help attackers understand
the application's internal architecture and identify
potential security weaknesses.

## Mitigation Recommendations

- Implement proper server-side input validation.
- Display generic error messages to users.
- Prevent exposure of internal stack traces.
- Store detailed error logs securely on the server.
- Keep application frameworks and dependencies updated.

## Skills Developed

- HTTP request and response analysis
- Burp Suite Proxy
- Burp Suite Repeater
- Input validation testing
- Error response analysis
- Vulnerability identification
- Security documentation

## Result

Successfully identified the information disclosure
vulnerability and completed the lab.

## Key Takeaway

Applications should never expose unnecessary internal
technical information through error messages.

## Reference

[PortSwigger - Information Disclosure](https://portswigger.net/web-security/information-disclosure)

## Ethical Disclaimer

This practical was performed in an authorized training
environment for educational purposes only.

## Evidence of Lab Completion

![Lab Successfully Solved](screenshots/03-lab-solved.png)

Successfully completed the Information Disclosure in Error Messages lab on PortSwigger Web Security Academy.

