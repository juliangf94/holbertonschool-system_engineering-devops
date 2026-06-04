# Quiz — Web Infrastructure Design

---

## Web Infrastructure Design (FR - Houssem) — 06/04/2026
**Duration:** 10 min | **Score:** 100% | **Success:** 17/17

---

**Q0. Which of the following best describes a server's primary function?**

- [ ] Displaying graphics on a computer monitor
- [x] Responding to requests from client machines
- [ ] Printing documents to a printer
- [ ] Cooling down computer systems

> A server exists to serve clients. Its defining characteristic is the
> client-server model: it waits for requests and responds with data or
> services. A web server responds with HTML; a file server responds with
> files; a database server responds with query results.

---

**Q1. What is the main role of a web server?**

- [ ] To process graphics in a video game
- [ ] To store offline documents
- [x] To host and deliver web pages to users' browsers
- [ ] To optimize images for web use

> A web server (e.g. Nginx, Apache) listens on port 80/443 and delivers
> web content over HTTP/HTTPS to browsers. It serves static files directly
> and proxies dynamic requests to an application server.

---

**Q2. Which of the following is the primary function of a firewall?**

- [ ] Accelerating website load times
- [ ] Repairing corrupted files
- [ ] Storing passwords securely
- [x] Regulating network traffic based on security rules

> A firewall inspects incoming and outgoing packets and allows or blocks
> them based on predefined rules (e.g. allow port 443, block port 3306
> from the internet). It does not speed up content or manage passwords.

---

**Q3. Why are backups primarily used in computing?**

- [ ] To increase the speed of the main server
- [x] To create copies of data for recovery purposes
- [ ] To optimize graphics display
- [ ] To regulate internet bandwidth

> Backups exist for disaster recovery: hardware failure, accidental
> deletion, ransomware, or corruption. Without backups, data loss is
> permanent. Performance and graphics are unrelated to backup purpose.

---

**Q4. What is the primary purpose of a load balancer in a network?**

- [x] To distribute incoming network traffic across multiple servers
- [ ] To backup data
- [ ] To encrypt data traffic
- [ ] To manage passwords

> A load balancer (e.g. HAProxy, Nginx) sits in front of a server pool
> and forwards each request to one of the available servers using an
> algorithm (Round Robin, Least Connections, etc.). This prevents any
> single server from being overwhelmed and eliminates the SPOF of a
> single backend.

---

**Q5. In the context of web development, what does LAMP stand for?**

- [ ] Linker, Assembler, Memory, Protocol
- [x] Linux, Apache, MySQL, PHP
- [ ] Logic, Array, Markup, Process
- [ ] Load Average, Monitor, Print

> LAMP is the classic open-source web stack:
> **L**inux (OS), **A**pache (web server), **M**ySQL (database),
> **P**HP (scripting language). Today Nginx often replaces Apache and
> Python/Ruby replace PHP, but the acronym remains standard.

---

**Q6. What does SPOF mean in the context of systems and networks?**

- [x] Single Point Of Failure
- [ ] Single Print Output Form
- [ ] System Process Operating Frequency
- [ ] Secure Protocol Over FTP

> SPOF = Single Point Of Failure. Any component whose failure brings
> down the entire system is a SPOF. Example: a single server with no
> redundancy — if it crashes, the website goes offline completely.

---

**Q7. In performance metrics, what does QPS stand for?**

- [ ] Quick Protocol Sync
- [ ] Quality Process Standard
- [ ] Queue Performance Sequence
- [x] Queries Per Second

> QPS = Queries Per Second. It measures how many requests (queries) a
> system processes in one second. It is used to assess capacity and
> decide when to scale. Example: an API handling 500 QPS is at its limit
> if each server can handle 500 requests/sec.

---

**Q8. Why is system redundancy important in critical systems?**

- [ ] To speed up query response times
- [ ] To optimize storage space
- [x] To provide a backup in case of primary system failures
- [ ] To reduce electricity usage

> Redundancy means duplicating critical components so that if one fails,
> another takes over without downtime. Example: two load balancers in
> Active-Passive mode — if the active one crashes, the passive one
> immediately starts serving traffic.

---

**Q9. What does DNS stand for in the context of the internet?**

- [x] Domain Name System
- [ ] Data Network Storage
- [ ] Direct Network Switch
- [ ] Data Naming System

> DNS = Domain Name System. It is the internet's phone book: it
> translates human-readable domain names (www.google.com) into machine-
> readable IP addresses (142.250.x.x) so browsers know where to connect.

---

**Q10. What is the primary use of HTTP in web browsing?**

- [x] It's a Protocol for transmitting web content
- [ ] It's a Protocol for storing data offline
- [ ] It's a Protocol for optimizing images
- [ ] It's a Protocol for encrypting email transmissions

> HTTP (HyperText Transfer Protocol) defines how clients and servers
> exchange web content. A browser sends an HTTP GET request; the server
> responds with HTML, CSS, JS, or JSON. It operates at the Application
> layer (Layer 7 of OSI).

---

**Q11. What major feature differentiates HTTPS from HTTP?**

- [ ] Speed of data transmission
- [ ] Ability to handle video streaming
- [ ] Dependency on a different set of DNS servers
- [x] Data encryption during transmission

> HTTPS = HTTP + TLS (Transport Layer Security). The key difference is
> encryption: all data between browser and server is encrypted so that
> third parties (ISPs, attackers on public Wi-Fi) cannot read or modify
> it. HTTPS does not use different DNS servers and is not inherently
> faster than HTTP.

---

**Q12. What is the primary function of DNS in the context of the internet?**

- [ ] To compress and decompress website content for faster load times.
- [ ] To encrypt data being sent between a client and a server.
- [x] To translate human-friendly domain names into IP addresses.
- [ ] To determine the optimal route for data packets traveling over the internet.

> DNS resolves names to IPs. Routing is handled by routers using BGP/OSPF
> protocols, not DNS. Encryption is handled by TLS. Compression is handled
> by the application layer (gzip, Brotli).

---

**Q13. In the context of systems and networks, what does the term SPOF refer to?**

- [ ] A specialized protocol for optimized file transfers.
- [ ] A unique sequence of processes that initiate when a system starts up.
- [x] A single component whose failure would cause the entire system to fail.
- [ ] A security protocol for filtering out spam and malware.

> A SPOF is any non-redundant component in a system. Example: a single
> database server — if it goes down, the entire application fails because
> no data can be read or written. Eliminating SPOFs requires redundancy
> at every critical layer.

---

**Q14. Which of the following is a primary strategy to avoid a SPOF in a system?**

- [ ] Decreasing the total number of components in a system.
- [x] Implementing redundancy for critical system components.
- [ ] Centralizing all data storage into one location.
- [ ] Regularly changing system passwords.

> Redundancy is the direct solution to SPOF: you duplicate the component
> so there is no single point of failure. Example: two HAProxy load
> balancers in cluster, Primary + Replica database, multiple app servers
> behind a load balancer. Centralizing storage does the opposite — it
> creates a SPOF.

---

**Q15. In system performance metrics, why is QPS important?**

- [x] To gauge (measure) the number of queries a system can handle in one second.
- [ ] To measure the size of data stored in a database.
- [ ] To evaluate the color resolution of a display screen.
- [ ] To determine the age of a system's hardware components.

> QPS directly measures throughput capacity. If your API handles 1000 QPS
> and you see traffic reaching 950 QPS, you know to scale before hitting
> the limit. Monitoring QPS over time reveals traffic patterns, spikes,
> and degradation.

---

**Q16. Which of the following are recommended best practices for cybersecurity?**
*(Select ALL correct answers)*

- [x] Regularly updating software and applications.
- [ ] Using the same password across multiple platforms.
- [x] Implementing two-factor authentication where available.
- [x] Encrypt your data between different components.
- [x] Use Firewalls to handle traffic permissions, restrictions and so on.
- [ ] Disable HTTPS for rapid testing.
- [x] Performing regular backups of critical data.
- [x] Monitor the incoming and the outcoming traffic.

> **Correct choices explained:**
> - **Updates**: patches fix known vulnerabilities exploited by attackers.
> - **2FA**: even if a password is stolen, the attacker still needs the
>   second factor (phone, hardware key).
> - **Encrypt between components**: internal traffic (LB → app server →
>   DB) should also be encrypted to prevent internal network sniffing.
> - **Firewalls**: control which ports and IPs can communicate, blocking
>   unauthorized access.
> - **Backups**: protect against ransomware, accidental deletion, and
>   hardware failure.
> - **Monitoring**: detect attacks (brute force, DDoS) and anomalies early.
>
> **Wrong choices explained:**
> - **Same password across platforms**: one breach exposes all accounts
>   (credential stuffing attack).
> - **Disable HTTPS for testing**: even in test environments, habits
>   matter — and test environments often have real or sensitive data.

---
