🔐 XSS & Session Hijacking Lab

MWR Cybersecurity Internship – Week 5

Disclaimer: This lab was completed in an authorized training environment as part of a cybersecurity internship. All activities were performed with explicit permission for educational purposes only.

📌 Overview

This lab focused on identifying and exploiting Cross-Site Scripting (XSS) vulnerabilities in a web application and understanding how client-side attacks can lead to session hijacking.

The exercise simulated a real-world scenario where an attacker injects malicious JavaScript into a web application to compromise user sessions and gain unauthorized access.

🧠 Key Concepts Covered

Cross-Site Scripting (XSS)
Reflected vs Stored XSS
JavaScript payload crafting
Session hijacking using cookies
Same-Origin Policy (SOP)
Cross-Origin Resource Sharing (CORS)

⚙️ Tools & Technologies

Kali Linux (Virtual Machine)
Python HTTP Server (python3 -m http.server)
Web Browser Developer Tools (Chrome/Firefox)
JavaScript (for payload creation)
Custom vulnerable web application (lab environment)

🧪 Practical Approach

During the lab, I:

Identified user input fields vulnerable to Stored XSS
Injected JavaScript payloads into the application
Set up a local listener to capture HTTP requests
Used JavaScript to exfiltrate session cookies
Analysed how session tokens are transmitted and used by the application
Performed session hijacking by reusing captured cookies to gain elevated access

🛡️ Defensive Takeaways for DevSecOps


To prevent XSS and session hijacking in production environments:

Set HttpOnly and Secure flags on session cookies to prevent client-side access
Implement Content Security Policy (CSP) headers to restrict script execution
Apply proper output encoding (HTML, JavaScript, URL encoding)
Enforce server-side input validation (never rely on client-side validation)
Use secure session management practices (short session lifetime, regeneration)
Integrate security testing into CI/CD pipelines (SAST/DAST tools)

💡 Key Learnings

XSS executes in the victim’s browser, allowing attackers to bypass the Same-Origin Policy
Improper input validation and lack of output encoding are major causes of XSS vulnerabilities
Session cookies are highly sensitive and must be properly secured
Even simple payloads can lead to serious impacts such as account takeover
Browser security mechanisms like SOP and CORS can be bypassed through client-side vulnerabilities

🚧 Challenges Faced

Debugging incorrect JavaScript payload syntax
Understanding why some captured sessions did not grant elevated access
Working with browser storage and cookie handling across different domains
Ensuring correct payload execution within different HTML contexts

🚀 Future Improvements

Explore DOM-based XSS in more depth
Practice advanced exploitation using:
PortSwigger Web Security Academy
DVWA (Damn Vulnerable Web Application)
Automate testing of XSS payloads
Study secure coding practices to prevent web vulnerabilities

🎯 Conclusion

This lab provided hands-on experience with realistic web application vulnerabilities, reinforcing both offensive and defensive security concepts. 
It strengthened my understanding of how client-side attacks work and how critical proper input validation and session protection are in modern web applications.
