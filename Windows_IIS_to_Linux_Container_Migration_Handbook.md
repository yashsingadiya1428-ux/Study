# Windows IIS to Linux Container Migration Handbook

Author: Yash's Learning Notes

---

# 1. IIS Fundamentals

## What is IIS?

IIS (Internet Information Services) is Microsoft's web server.

```text
Client
  |
  v
IIS
  |
  v
Application
```

Linux equivalent:

```text
IIS -> Nginx / Apache
```

---

# 2. IIS Website, Site ID and Logs

Example:

```text
portal.maricoapps.biz
Site ID = 3
```

Logs:

```text
C:\inetpub\logs\LogFiles\W3SVC3
```

Meaning:

```text
W3SVC3 = Logs for IIS Site ID 3
```

Useful command:

```powershell
Get-ChildItem C:\inetpub\logs\LogFiles
```

---

# 3. Multiple Applications Under One Site

Example:

```text
portal.maricoapps.biz/GatepassCore
portal.maricoapps.biz/CopraRates
portal.maricoapps.biz/ASPMBL
```

All applications may share the same IIS site.

Therefore logs get mixed together.

Filter by URL path:

```text
/GatepassCore
```

---

# 4. IIS Log Fields Explained

Example:

```text
2026-12-05 00:00:02 POST /GatepassCore/api/Login ... 200 ... 756 867 41
```

| Field | Meaning |
|---------|---------|
| cs-method | GET/POST |
| cs-uri-stem | URL called |
| c-ip | Client IP |
| sc-status | HTTP status |
| cs-bytes | Request size |
| sc-bytes | Response size |
| time-taken | Response time |

---

# 5. HTTP Status Codes

## 200

Success.

## 302

Redirect.

Typically login or SSO.

## 304

Browser cache used.

Not an error.

## 404

Resource not found.

Example:

```text
/images/logo.png
```

## 500

Application error.

Possible causes:

```text
Unhandled exception
Database issue
Application bug
```

## 503

Application unavailable.

---

# 6. Understanding Traffic Metrics

## Requests per Day

Measures application workload.

## Requests per Hour

Shows busiest business periods.

## Peak Requests per Minute

Important for capacity planning.

## Peak Requests per Second

Important for burst traffic handling.

---

# 7. Response Time Concepts

## Average Response Time

General application speed.

## P95

95% requests are faster than this value.

## P99

99% requests are faster than this value.

Useful for identifying hidden bottlenecks.

---

# 8. Top URLs Analysis

Find heavily used pages/APIs.

Example:

```text
/GatepassCore/api/MaterialGP/GetCapturedImageWtByPlant
```

Migration priority should focus on heavily used endpoints.

---

# 9. Bandwidth Calculations

## Request Bytes

```text
Client -> Server
```

## Response Bytes

```text
Server -> Client
```

Useful for:

```text
Network sizing
VPN sizing
Reverse proxy planning
```

---

# 10. Application Pools

Application Pool isolates web applications.

Think:

```text
App Pool ≈ Future Container
```

---

# 11. Worker Processes (w3wp)

The IIS worker process is:

```text
w3wp.exe
```

View running worker processes:

```powershell
Get-Process w3wp
```

---

# 12. Mapping App Pool to PID

Important command:

```cmd
%windir%\system32\inetsrv\appcmd list wp
```

Example:

```text
WP "10148" (applicationPool:GatepassCore)
```

Now we know:

```text
GatepassCore -> PID 10148
```

---

# 13. RAM Monitoring

View process memory:

```powershell
Get-Process w3wp
```

Important columns:

```text
PM(K) = Private Memory
WS(K) = Working Set
```

Example:

```text
277632 KB
≈ 271 MB
```

---

# 14. CPU Monitoring

CPU usage alone cannot be inferred from logs.

Useful counters:

```powershell
Get-Counter "\Process(w3wp*)\% Processor Time"
```

Need collection over multiple days.

---

# 15. What IIS Logs Cannot Tell You

IIS logs do NOT provide:

```text
CPU usage
RAM usage
Thread count
Garbage collection
Database load
```

Need Windows performance counters.

---

# 16. Container Basics

A container packages:

```text
Application
Runtime
Libraries
Configuration
```

---

# 17. Container CPU Limits

Example:

```yaml
limits:
  cpus: '2'
```

Meaning:

```text
Maximum 2 CPU cores
```

If exceeded:

```text
Container slows
Not killed
```

---

# 18. Container Memory Limits

Example:

```yaml
limits:
  memory: 2G
```

If exceeded:

```text
OOMKilled
Container restarted
```

---

# 19. Container Requests vs Limits

```yaml
resources:
  requests:
    cpu: '500m'
    memory: '1Gi'

  limits:
    cpu: '2'
    memory: '4Gi'
```

Requests = Guaranteed

Limits = Maximum Allowed

---

# 20. Docker Compose Limits

Example:

```yaml
services:
  gatepass:
    image: gatepass:latest
```

No limits defined:

```text
CPU = Unlimited
Memory = Unlimited
```

---

# 21. Nginx Reverse Proxy

Request flow:

```text
User
 |
 v
Nginx
 |
 v
Application Container
```

Nginx typically requires small resources.

Typical starting point:

```yaml
cpu: 100m
memory: 128Mi
```

---

# 22. Can Nginx Queue Requests?

Partially yes.

Nginx can buffer requests temporarily.

But eventually if backend is overloaded:

```text
502 Bad Gateway
503 Service Unavailable
504 Gateway Timeout
```

---

# 23. Migration Data Checklist

Collect from IIS Logs:

```text
Requests/day
Requests/hour
Peak req/min
Peak req/sec
Top URLs
Top APIs
P95
P99
Status codes
Traffic volume
```

Collect from Server:

```text
CPU
RAM
Thread Count
Handle Count
App Pool Recycles
Application Crashes
```

---

# 24. Recommended Migration Workflow

Step 1

```text
Identify Application
```

Step 2

```text
Extract IIS Logs
```

Step 3

```text
Analyze Traffic
```

Step 4

```text
Monitor RAM and CPU for 7-14 days
```

Step 5

```text
Calculate Container Limits
```

Step 6

```text
Deploy to Linux
```

---

# 25. Golden Rule

Traffic tells you:

```text
How much load application receives
```

CPU and RAM tell you:

```text
How much hardware application consumes
```

Successful migration requires BOTH.
