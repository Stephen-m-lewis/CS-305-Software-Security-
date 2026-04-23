**Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
**
Artemis Financial is a financial services company that needed help improving the security of their application. The main issue was their system lacked proper encryption and secure communication, so I focused on strengthening data protection and identifying vulnerabilities.

**What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
**
I did well identifying vulnerabilities in a structured way and applying fixes like hashing and HTTPS instead of just guessing. Coding securely is important because it protects sensitive data and prevents attacks, which helps a company maintain trust and avoid financial or reputational damage.

**Which part of the vulnerability assessment was challenging or helpful to you?
**
The most challenging part was interpreting the OWASP dependency-check results and figuring out which vulnerabilities mattered. The most helpful part was learning a step-by-step process for identifying and fixing security issues.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
**
I added layers of security by implementing SHA-256 hashing, enabling HTTPS with a certificate, and running dependency-check scans. In the future, I would continue using OWASP tools and follow standards.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
**
I tested the application after each change to make sure everything still worked as expected. I also reran the dependency-check tool and verified HTTPS in the browser to confirm no new vulnerabilities were introduced. 

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
**
I used OWASP dependency-check, Java Keytool, and secure coding practices like strong hashing and encryption. The tools and approaches will be useful in future projects for identifying vulnerabilities and improving security.

**Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
**
I would show this project as an example of identifying vulnerabilities, refactoring code, and implementing secure communication. It demonstrates real world skills like using security tools, applying encryption, and improving an existing codebase.
