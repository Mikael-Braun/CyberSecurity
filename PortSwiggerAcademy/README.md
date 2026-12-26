# PortSwigger Web Security Academy - Web Security Practice

**Website:** https://portswigger.net/web-security

PortSwigger Web Security Academy is a free online platform offering interactive labs, learning materials, and practical exercises for learning and practicing web application security, ethical hacking, and penetration testing.

> ⚠️ **Legal & Ethical Notice**  
> PortSwigger Web Security Academy provides authorized environments for educational purposes. Only test the labs and systems you are explicitly authorized to assess. Follow responsible disclosure practices when identifying vulnerabilities in real-world applications.

---

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Lab Difficulty Levels](#lab-difficulty-levels)
- [Web Vulnerability Categories](#web-vulnerability-categories)
- [Learning Resources & Tools](#learning-resources--tools)
- [How to Practice](#how-to-practice)
- [Security & Responsible Use](#security--responsible-use)
- [Useful Pages](#useful-pages)
- [Credits & References](#credits--references)

---

## Overview

PortSwigger Web Security Academy provides a comprehensive collection of free, interactive web security labs designed to teach web application vulnerabilities and exploitation techniques.

The platform covers a wide range of web security topics, from fundamental vulnerabilities to advanced exploitation techniques. Each topic includes learning materials and practical labs that simulate real-world web application security scenarios.

It is suitable for beginners as well as experienced penetration testers looking to improve their web application security skills.

---

## Getting Started

1. Visit [PortSwigger Web Security Academy](https://portswigger.net/web-security) and explore the available topics.
2. Create a free account to track your learning progress and completed labs.
3. Download and install [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload).
4. Configure your browser to proxy traffic through Burp Suite.
5. Select a vulnerability category and read its learning materials.
6. Launch a lab and investigate the application using Burp Suite and other web security tools.
7. Analyze requests and responses, identify vulnerabilities, exploit them, and document your findings.

---

## Lab Difficulty Levels

- **Apprentice:** Beginner-friendly labs covering fundamental web security concepts and basic exploitation techniques.
- **Practitioner:** Intermediate labs requiring a deeper understanding of web technologies, vulnerability mechanics, and exploitation methods.
- **Expert:** Advanced labs involving complex vulnerabilities, sophisticated exploitation techniques, and multi-step attack scenarios.

---

## Web Vulnerability Categories

- **SQL Injection (SQLi):** Exploiting database queries through unsanitized user input.
- **Cross-Site Scripting (XSS):** Injecting malicious scripts into web applications.
- **Cross-Site Request Forgery (CSRF):** Tricking authenticated users into performing unwanted actions.
- **Server-Side Request Forgery (SSRF):** Manipulating server-side requests to access unintended resources.
- **XML External Entity (XXE):** Exploiting insecure XML parsers.
- **Authentication:** Identifying weaknesses in authentication mechanisms and login systems.
- **Access Control:** Exploiting improper authorization and privilege management.
- **Path Traversal:** Accessing files and directories outside intended locations.
- **File Upload Vulnerabilities:** Exploiting insecure file upload functionality.
- **Business Logic Vulnerabilities:** Abusing application workflows and business rules.
- **Server-Side Template Injection (SSTI):** Injecting expressions into server-side template engines.
- **Web Cache Poisoning:** Manipulating caching mechanisms to deliver unintended content.
- **HTTP Request Smuggling:** Exploiting inconsistencies in HTTP request parsing.
- **Insecure Deserialization:** Exploiting unsafe deserialization of untrusted data.
- **WebSockets:** Identifying and exploiting vulnerabilities in WebSocket communications.
- **API Testing:** Discovering and exploiting vulnerabilities in web APIs.

---

## Learning Resources & Tools

- **Primary Tool:** Burp Suite Community Edition for intercepting, analyzing, and modifying HTTP requests and responses.
- **Browser:** Firefox or Chromium configured to use Burp Suite as a proxy.
- **Additional Tools:** `curl`, `ffuf`, `nmap`, `sqlmap`, `Python3`, and browser developer tools.
- **Methodologies:** OWASP Top 10, OWASP Web Security Testing Guide (WSTG), and penetration testing methodologies.
- **Documentation:** Keep track of payloads, HTTP requests, responses, exploitation techniques, and lab solutions.

---

## How to Practice

- **Learn:** Read the theoretical explanations before attempting each lab.
- **Experiment:** Use Burp Suite to intercept and manipulate HTTP traffic.
- **Enumerate:** Identify application functionality, input parameters, endpoints, and potential attack surfaces.
- **Exploit:** Apply different techniques to identify and exploit vulnerabilities within the authorized lab environment.
- **Document:** Record findings, payloads, screenshots, and exploitation steps.
- **Progress:** Start with Apprentice labs and gradually move towards Practitioner and Expert challenges.
- **Research:** Consult official documentation and external resources when necessary.

---

## Security & Responsible Use

- Only interact with PortSwigger-provided labs or systems for which you have explicit authorization.
- Never use techniques learned through the Academy to attack real-world applications without permission.
- Avoid testing third-party systems outside authorized environments.
- Follow responsible disclosure practices when discovering vulnerabilities.
- Keep your tools updated and maintain a controlled testing environment.

---

## Useful Pages

- Main website: https://portswigger.net
- Web Security Academy: https://portswigger.net/web-security
- All Labs: https://portswigger.net/web-security/all-labs
- Learning Paths: https://portswigger.net/web-security/learning-paths
- Burp Suite: https://portswigger.net/burp
- Burp Suite Documentation: https://portswigger.net/burp/documentation
- Research & Articles: https://portswigger.net/research

---

## Credits & References

- PortSwigger (Web Security Academy and Burp Suite).
- OWASP (Web Application Security resources and methodologies).
- External educational resources, research papers, and community contributions. Credit original authors when using external material.