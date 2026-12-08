# Windows IIS to Linux Container Migration Handbook - Version 2

## Purpose
A practical handbook for migrating IIS-hosted .NET applications from Windows to Linux containers.

---

# Chapter 1: IIS Architecture

## Request Flow

Client -> DNS -> Load Balancer -> IIS -> App Pool -> w3wp.exe -> .NET Application -> Database

Key components:
- Website
- Binding
- Application
- Application Pool
- Worker Process (w3wp.exe)

---

# Chapter 2: IIS Logs Deep Dive

Location:

C:\inetpub\logs\LogFiles\W3SVC<SiteID>

Useful Metrics:
- Requests/day
- Requests/hour
- Peak requests/minute
- Peak requests/second
- Top URLs
- Top APIs
- Traffic transferred
- Error rates
- User agents
- Client IPs

Questions logs answer:
- How much traffic exists?
- Which features are frequently used?
- How large are responses?
- Which pages fail most?

Questions logs cannot answer:
- RAM usage
- CPU usage
- Thread starvation
- SQL bottlenecks

---

# Chapter 3: Application Pools

Think:

Application Pool ~= Future Container

Important topics:
- Recycling
- Rapid fail protection
- Idle timeout
- Queue length
- Worker process count

Useful commands:

appcmd list apppool
appcmd list wp

---

# Chapter 4: Worker Processes

Useful command:

Get-Process w3wp

Metrics:
- CPU
- Working Set
- Private Memory
- Handles
- Threads

Mapping:

appcmd list wp

Example:

WP "10148" (applicationPool:GatepassCore)

---

# Chapter 5: Performance Counters

Collect every 30 seconds:

Processor(_Total)\% Processor Time
Memory\Available MBytes
Process(w3wp*)\Private Bytes
Process(w3wp*)\Working Set - Private
Process(w3wp*)\Thread Count
Process(w3wp*)\Handle Count

Goal:
Determine peak RAM and CPU.

---

# Chapter 6: Capacity Planning

Traffic tells demand.
CPU/RAM tells resource consumption.

Never size containers using request count alone.

Example:

1000 requests/day PDF generation != 1000 requests/day CRUD app

---

# Chapter 7: Docker Fundamentals

Container consists of:
- Application
- Runtime
- Libraries
- Configuration

Important commands:

docker ps

docker logs <container>

docker exec -it <container> sh

docker stats

---

# Chapter 8: Docker Networking

Types:

- bridge
- host
- overlay

Useful commands:

docker network ls

docker network inspect <network>

Common migration issue:

Container A cannot resolve Container B.

---

# Chapter 9: Docker Compose

Useful concepts:
- service
- image
- volume
- network
- environment variables

Example sizing:

services:
  gatepass:
    image: gatepass

---

# Chapter 10: Container Resource Limits

Example:

cpus: '2'
memory: 2G

CPU exceeded:
- throttled
- slower

Memory exceeded:
- OOMKilled
- restarted

---

# Chapter 11: Nginx Reverse Proxy

Request Flow:

User -> Nginx -> Container

Benefits:
- SSL termination
- Routing
- Load balancing
- Compression

Useful commands:

nginx -t

docker logs nginx

---

# Chapter 12: SSL/TLS

Must verify:
- Certificate CN
- SAN entries
- Expiry date
- Full certificate chain

Useful commands:

openssl s_client -connect hostname:443

curl -Iv https://hostname

---

# Chapter 13: Linux Commands

CPU:

top
htop

Memory:

free -h

Disk:

df -h

Processes:

ps -ef

Ports:

ss -tulpn

---

# Chapter 14: Observability

Monitor:
- CPU
- Memory
- Requests/sec
- Error rates
- Restart counts
- Disk usage

Common tools:
- Grafana
- Prometheus
- Site24x7
- Azure Monitor

---

# Chapter 15: Migration Checklist

Before Migration:
- IIS logs collected
- CPU collected
- RAM collected
- SSL identified
- Dependencies identified

After Migration:
- Compare P95
- Compare error rates
- Compare traffic
- Validate functionality

---

# Chapter 16: Troubleshooting Playbook

502 Bad Gateway
- backend down
- wrong upstream

503 Service Unavailable
- application unavailable
- app startup failed

504 Gateway Timeout
- backend too slow

OOMKilled
- memory limit too low

CrashLoopBackOff
- application startup failure

---

# Chapter 17: Real GatepassCore Lessons

What IIS logs told us:
- 6292 requests/day
- Peak minute traffic
- P95 latency
- P99 latency
- Top APIs
- Traffic volume

What logs did NOT tell us:
- Peak RAM
- Peak CPU
- Thread usage

Those require performance counters.

---

# Chapter 18: Golden Migration Formula

Collect:
1. Traffic
2. RAM
3. CPU
4. Errors
5. Response Times

Then size containers.

Do not guess.
Use measurements.
