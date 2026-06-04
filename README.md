# holbertonschool-system_engineering-devops

Web infrastructure design project — Holberton School (June 2026).

## Project: Web Infrastructure Design

Design and explain progressively more complex web infrastructures by
whiteboarding diagrams. Each task builds on the previous one, adding
redundancy, security, and scalability.

## Tasks

### Task 0 — Simple web stack
One-server LAMP infrastructure hosting `www.foobar.com`.

**Components:** 1 server, Nginx, application server, codebase, MySQL.

**Key concepts:** server, domain name, DNS A record, web server role,
application server role, database role, HTTP/HTTPS communication.

**Issues:** SPOF, downtime on maintenance, cannot scale.

**Diagram:** https://imgur.com/a/CcjY4yv

---

### Task 1 — Distributed web infrastructure
Three-server infrastructure with load balancing and database replication.

**Components:** HAProxy load balancer, 2 servers (each with Nginx + app
server + codebase), MySQL Primary-Replica cluster.

**Key concepts:** Round Robin algorithm, Active-Active vs Active-Passive,
Primary-Replica replication, horizontal scaling.

**Issues:** LB as SPOF, no firewall, no HTTPS, no monitoring.

**Diagram:** https://imgur.com/a/5Hnga7s

---

### Task 2 — Secured and monitored web infrastructure
Secured version of Task 1 with firewalls, HTTPS, and monitoring.

**Components:** 3 firewalls, 1 SSL certificate on the load balancer,
3 Sumo Logic monitoring agents.

**Key concepts:** firewall rules, HTTPS/TLS encryption, monitoring agents,
QPS monitoring via Nginx stub_status.

**Issues:** SSL termination at LB (unencrypted internal traffic), single
MySQL write node, all components on same servers.

**Diagram:** https://imgur.com/a/V8pNcEw

---

### Task 3 — Scale up
Component separation and HA load balancer cluster.

**Components:** 2 HAProxy in cluster (Keepalived VIP), dedicated web server
(Nginx), dedicated application server (Gunicorn), dedicated database server
(MySQL).

**Key concepts:** web server vs application server, HAProxy cluster with
Virtual IP, independent component scaling.

**Diagram:** https://imgur.com/a/8DqZ9oi

---

## Directory structure

```
web_infrastructure_design/
    0-simple_web_stack                        Task 0 answer file
    1-distributed_web_infrastructure          Task 1 answer file
    2-secured_and_monitored_web_infrastructure Task 2 answer file
    3-scale_up                                Task 3 answer file
    web_infrastructure_design.md             Personal study notes (ES)
    quiz_web_infrastructure_design.md        Quiz corrections (EN)
```

## Author

Julian Gonzalez — Holberton School cohort FR, June 2026.
