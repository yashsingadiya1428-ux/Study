# IIS Traffic Management: Study Notes

> Formatting-only edition. Original explanations, examples and commands retained.

---

# Topic’s:

From Basics of IIS

- IIS features

- IIS advantages & disadvantages

full form of w3svc3

From RAM Monitoring

##.what is OOMKilled

- **PM(K)**

**From Nginx Section**

**\#. how to increase nginx buffer size**

**\#. how to increase nginx response speed**

**\#. there was an applicaton in gatepass. where the image is loading very slow and i want it to load it fast in linux coz in windows it used to load in 30sec now in linux its loading in 2mins**

#  Create an md file:

1.  please we have entire screen empty you can use that too

mostly i have to scroll down

whenever i am studying mostly i am studing in laptop 

you can draw diagrams which are not complex to horizontal rather than vertical.

also, i understand that when we write in vertical manner it looks clean

but, if u can write in horizontal manner whenever possible or in a style which still looks clean it would be a boon to me

2.  try to be expressive express as a human


3.  dont use examples such as, ths was chef and this was kitchen

relatable examples means, its applications where its used in simplest way possible

4.  dont use Q1. i may add many more questions in future. but, keep the question as seperatable so i can understand that its a question can do Q. but no numbering


5.  use header1 header2 format so i can see in outline of md file so, it seasy for me to navigate also each section wise split and easy for me ti scroll to that section particular question

what i know is from \# symbol in md we decide the size and header 1 and ## header2

ex:

##Logs in IIS

Stored in location

Example: command and its output

from my logs u can use output

### Output feilds in table: header | Example | Meaning

1 by 1 explain all the header and share whatever information u may want to share for each feild to increase my knowledge

Keep my current data and if u know more knowledge about any section or topic u can add it to increase my knowledge

This request if for adding knowledge and proper formatting

# IIS to Linux Migration Learning Notes (Q&A Format)

Save this. If you understand everything below, you'll be ahead of many people who perform application migrations.


---

## Section 1: IIS Logging Basics


---

### Q. What is IIS?

**IIS (Internet Information Services)** is Microsoft's web server.

Similar to:

`Windows → IIS`

`Linux → Nginx / Apache`

It receives requests from users and forwards them to applications.

Example:

`User → portal.maricoapps.biz → IIS → GatepassCore Application`


---

### Q. What is a Website in IIS?

A website is an entry configured inside IIS.

Example:

portal.maricoapps.biz may be one IIS website.

Each website gets a **Site ID**

Example:


```text
Site ID = 3
```


---

### Q. What is W3SVC3?

IIS stores logs by Website ID.

Example:


```text
Site ID = 3
```


Logs:


```text
C:\inetpub\logs\LogFiles\W3SVC3
```


Meaning:


```text
W3SVC3 = Logs for Website ID 3
```


---

### Q. Why were all portal applications mixed together?

Because:


```text
portal.maricoapps.biz
```


contains multiple applications:


```text
/GatepassCore
```


```text
/CopraRates
```


```text
/ASPMBL
```


```text
/Mendix
```


All belong to Site ID 3.

Therefore:

**W3SVC3** contains logs for ALL applications.


---

### Q. How did we separate GatepassCore?

Using:

cs-uri-stem

Example:


```text
/GatepassCore/Home
```


```text
/GatepassCore/api/GetData
```


Filter:

starts with /GatepassCore

Only those requests belong to Gatepass.


---

## Section 2: Understanding IIS Logs


---

### Q. What is a request?

Example:

User opens page

Browser sends:


```text
GET /GatepassCore/Home
```


That is one request.


---

### Q. What is GET?

GET means:

Give me information.

Example:


```text
GET /GatepassCore/Home
```


---

### Q. What is POST?

POST means:

I'm sending data.

Example:

Submit Form

Save Gate Pass

Upload Data

Usually heavier than GET.


---

### Q. What is cs-uri-stem?

The URL path called.

Example:


```text
/GatepassCore/api/Login
```


That tells us which page/API was accessed.


---

### Q. What is c-ip?

Client IP.

Example:


```text
10.200.5.132
```


Means:

Which machine sent the request.


---

### Q. What is sc-status?

HTTP status code returned.

Example:

200

404

500


---

## Section 3: Status Codes


---

### Q. What is 200?

200 OK

Success.

Application worked.


---

### Q. What is 302?

302 Redirect

Example:

User hits application

↓

Redirected to Login Page

Usually normal.


---

### Q. What is 304?

304 Not Modified

Browser already has file cached.

Good thing.

Not an error.


---

### Q. What is 404?

404 Not Found

Requested file absent.

Example:

/images/bg.png

missing.


---

### Q. What is 500?

500 Internal Server Error

Application crashed while processing.

Example:

Database Error

Null Reference

Unhandled Exception


---

### Q. What is 503?

503 Service Unavailable

Application unavailable.

Possible causes:

Application Pool stopped

Backend unavailable

Application restarting


---

## Section 4: Traffic Analysis


---

### Q. What is Requests/Day?

Number of requests received in a day.

You observed:

6292 Requests


---

### Q. Why is Requests/Day important?

Shows overall workload.


---

### Q. What is Requests/Hour?

Example:

05 AM = 689

11 AM = 676

Shows busiest periods.


---

### Q. What is Peak Requests/Minute?

Highest requests recorded in one minute.

Your result:

104


---

### Q. Why is Peak Minute useful?

Container sizing depends on peaks.

Not averages.


---

### Q. What is Peak Requests/Second?

Your result: 38

Meaning:

At one second: 38 requests arrived.

Important for load capacity.


---

## Section 5: Data Transfer


---

### Q. What is cs-bytes?

`Client → Server traffic.`

Request size.

Example:

Form Data

JSON Payload

Upload


---

### Q. What is sc-bytes?

`Server → Client traffic.`

Response size.

Example:

HTML

JSON

Images

PDF

Excel


---

### Q. Why do we care?

Network sizing.

Example:

1MB response

×

1000 requests

=

1GB network traffic


---

## Section 6: Response Times


---

### Q. What is time-taken?

Time taken by IIS.

Measured in: Milliseconds

Example: 2000

Means: 2 seconds


---

### Q. What is Average Response Time?

Average of all requests.

Your value: 727ms


---

### Q. What is P95?

95% requests are faster than this.

Your value:

2426ms

Meaning:

95% completed under 2.4 seconds.


---

### Q. Why is P95 more useful than Average?

Example:

999 requests = 100ms

1 request = 20s

Average lies.

P95 reveals user experience.


---

### Q. What is P99?

99% requests below this value.

Your value: 23 seconds.

Meaning some requests are very slow.


---

## Section 7: Top URLs


---

### Q. Why are Top URLs important?

They identify business-critical functionality.

Example:

GetCapturedImageWtByPlant

Most called endpoint.

Must work after migration.


---

### Q. Why inspect slow URLs?

Migration often exposes bottlenecks.

Slow IIS pages usually remain slow on Linux.


---

## Section 8: Application Pools


---

### Q. What is an Application Pool?

Think:

Application Pool ≈ Application Container in concept.

Each app runs inside a worker process.


---

### Q. What is w3wp.exe?

IIS worker process.

Actual application execution process.

Example:

GatepassCore -\> w3wp.exe


---

### Q. Why did Get-Process show many w3wp processes?

Each App Pool generally has its own worker process.


---

### Q. Why can't we trust PID alone?

PID changes.

Example:

Morning: PID 1000

App Pool Recycle

Afternoon: PID 2500

Same application. Different PID.


---

### Q. What is App Pool Recycle?

IIS restarts its worker process.

Common reasons:

Memory threshold

Scheduled recycle

Crash

Configuration change


---

## Section 9: CPU Monitoring


---

### Q. What is CPU?

Processor usage.

Example:

100% means one core fully utilized.


---

### Q. What happens when CPU reaches limit?

Container doesn't crash.

Linux throttles.

Application becomes slower.


---

### Q. Why collect CPU?

Needed for container CPU limits.


---

## Section 10: RAM Monitoring


---

### Q. What is RAM?

Working memory used by application.


---

### Q. Why is RAM important?

Memory limit is fatal.

Exceeding it causes: OOMKilled, Container restart.


---

### Q. What is PM(K) from Get-Process?

Private Memory.

Example: 277632, means: ≈ 271 MB


---

### Q. Why collect RAM for 7-14 days?

Current RAM only shows: present moment.

Need peak usage over time.


---

## Section 11: Containers


---

### Q. What is a Container?

Application packaged with:

Code

Runtime

Libraries

Runs independently.


---

### Q. Default Container CPU Limit?

Without setting:

Unlimited


---

### Q. Default Container Memory Limit?

Without setting:

Unlimited


---

### Q. What is memory request?

Guaranteed RAM.


---

### Q. What is memory limit?

Maximum RAM.


---

### Q. What happens if memory limit exceeded?

OOMKilled, Container killed.


---

### Q. What is CPU request?

Guaranteed CPU.


---

### Q. What is CPU limit?

Maximum CPU allowed.


---

### Q. What happens if CPU limit exceeded?

Not killed.

Only slowed down.


---

## Section 12: Nginx


---

### Q. What is Nginx?

Linux reverse proxy.

Equivalent role:

`User → Nginx → Application`


---

### Q. Does Nginx need lots of CPU?

Usually no.

Nginx is lightweight.


---

### Q. Can Nginx queue requests?

Partially.

It can buffer requests.


---

### Q. Can Nginx prevent overload forever?

No.

Eventually:

502

503

504

occur if backend cannot keep up.


---

## Section 13: Migration Sizing


---

### Q. Can request count alone determine container size?

No.

Need:

CPU

RAM

Traffic

Response times


---

### Q. What is the most important metric still missing?

For Gatepass:

Peak RAM usage of the GatepassCore App Pool.


---

### Q. What data should I collect before every migration?

**IIS Logs**

Requests/day

Peak requests/min

Peak requests/sec

P95

P99

Errors

Bandwidth

Top URLs

**Application Pool Metrics**

CPU %

RAM MB

Thread Count

Handle Count

Recycles

Crashes

**Infrastructure**

Server CPU

Server RAM

Disk Usage

Network Usage

### Final Rule

**IIS logs tell you "how much traffic the application receives."**

**App Pool monitoring tells you "how much hardware the application consumes."**

For a successful Windows → Linux migration, **you need both.** Traffic without resource data leads to guessing. Resource data without traffic leads to over-sizing. Together they allow you to create evidence-based CPU, RAM, and container limits.

#  Q1. 

You're now asking the **right migration questions**. Most people stop at requests/day. In reality, requests are only one piece.


---

### Q. What are the default container limits if I don't set anything?

Docker:

services:

  gatepass:

    image: gatepass:latest

No limits set.

Result:

CPU Limit      = Unlimited

Memory Limit   = Unlimited

The container can consume:

All 4 CPU cores

All available RAM

until the host becomes stressed.


---

### Q. What happens if memory limit is crossed?

Example:

limits:

  memory: 1G

Application uses:

1.2 GB

Result:

OOMKilled

Container terminated

Container restarted

Memory limit is hard.


---

### Q. What happens if CPU limit is crossed?

Example:

limits:

  cpus: 1

Application wants: 2 CPU

Result: Container does not crash.

Instead: Linux throttles CPU.

Requests become slower.

Users complain.

Container remains running.


---

### Q. Can I prevent the container from breaking?

Yes.

Typical production strategy:

deploy:

  resources:

    reservations:

      cpus: '0.5'

      memory: 512M

    limits:

      cpus: '2'

      memory: 2G

Meaning:

**<u>Guaranteed:</u>**

0.5 CPU

512 MB

**<u>Maximum:</u>**

2 CPU

2 GB

This does NOT prevent OOM.

It only delays it.


---

### Q. Can container automatically take more RAM?

No.

Container memory limit is fixed.

Example:

memory: 2G

Application suddenly needs:

3 GB

Result:

OOMKilled

Linux won't magically give more.


---

### Q. Can it automatically create another container?

Docker Compose: No

Kubernetes: Yes, using: Horizontal Pod Autoscaler


---

### Q. Can nginx queue requests instead of failing?

Yes, partially.

Nginx can buffer and queue.

Example:

upstream gatepass {

    server gatepass1:8080;

}

location / {

    proxy_pass [http://gatepass](http://gatepass/);

}

Nginx can:

Accept 100 requests

Backend processes 20

80 wait

for a period. But queue is finite.

Eventually:

504 Gateway Timeout

or

502 Bad Gateway

or

503 Service Unavailable


---

### Q. Which limits should be monitored?

Not just CPU and RAM.

For migrations I normally track:

**CPU**

%

Peak CPU

Average CPU

**RAM**

Working Set

Private Memory

Peak Memory

**Disk**

Disk Reads/sec

Disk Writes/sec

Especially if:

PDF

Excel

File uploads

exist.

**Network**

Bytes Sent

Bytes Received

Your IIS logs partly provide this.

**Request Latency**

Already obtained:

P95

P99

**Restart Count**

Very important.

Example:

Application Pool recycled

10 times/day

Huge red flag.

**Thread Count**

Useful for:

Deadlocks

Connection pool exhaustion

Blocking calls


---

### Q. Why app pool matters?

Because:

App Pool = Container equivalent

Sort of.

You are migrating:

Gatepass **AppPool** into: Gatepass **Container**

Therefore,

App Pool resource consumption is gold.


---

### Q. Will PID change?

YES.

Very important.

Today:

GatepassCore

PID 10148

App pool recycle:

PID 88764

tomorrow.

Never track only PID.

Track:

Application Pool Name

then map to PID every collection.


---

### Q. Best architecture for collecting Gatepass metrics

Every 30 seconds:

Timestamp

AppPool

PID

CPU %

RAM MB

Thread Count

Handle Count

Store:

Timestamp,AppPool,PID,CPU,RAM

Example:


```text
2026-12-07 10:00:00,GatepassCore,10148,12,288
```


```text
2026-12-07 10:00:30,GatepassCore,10148,8,290
```


If PID changes:


```text
2026-12-07 15:00:00,GatepassCore,88764,10,302
```


still valid.


---

### Q. How do we get AppPool → PID mapping?

Best source:

```powershell
%windir%\system32\inetsrv\appcmd list wp
```

Example:


```text
WP "10148" (applicationPool:GatepassCore)
```


That is exactly what we need.


---

### Q. Are we missing anything besides Requests, CPU, RAM?

For a migration assessment, I'd collect:

**Already Have ✅**

Requests/day

Requests/hour

Peak req/min

Peak req/sec

P95

P99

Top URLs

Top APIs

Traffic volume

Errors

**Still Need ✅**

Peak RAM

Average RAM

Peak CPU

Average CPU

Thread Count

Handle Count

App Pool Recycles

Application Pool Crashes

Worker Process Restarts


---

### Q. Most Important Metric You Don't Have Yet

Honestly, for your Gatepass migration:

Peak RAM used by GatepassCore App Pool

That's the \#1 missing metric.

If logs tell me:

6292 requests/day

I still cannot size memory.

But if monitoring tells me:

GatepassCore

Average RAM = 350 MB

Peak RAM = 1.1 GB

then I can confidently recommend:

requests:

  memory: 1Gi

  cpu: 500m

limits:

  memory: 2Gi

  cpu: 2

with real evidence instead of guessing.

My next step would be to identify the **GatepassCore App Pool PID using appcmd list wp**, then create a lightweight PowerShell collector that records CPU, RAM, threads, and recycles every 30 seconds for 7-14 days. That will give you the actual container limits rather than estimates.

### Does Traffic Logs are enough to decide container limits?

You're now at the point where IIS logs alone are **not enough**. The biggest mistake people make in migrations is:

"I have 6,292 requests/day, so I'll give the container 1 CPU and 1 GB RAM."

That is guessing.

The **request count does not determine CPU or RAM**.

### Example: Same 1,000 requests, completely different sizing

Application A:

1000 requests/day

Simple CRUD

Small JSON responses

May need:

cpu: 250m

memory: 512Mi

Application B:

1000 requests/day

Generates PDF

Processes images

Calls SAP

May need:

cpu: 2

memory: 4Gi

Same request count.

Totally different hardware requirement.

### What IIS Logs Tell Us

From Gatepass:

We know:

6292 requests/day

Peak 104 req/min

Peak 38 req/sec

Traffic 0.59 GB/day

Good.

But these logs do NOT tell us:

How much RAM was consumed

How much CPU was consumed

How many threads were used

### What Containers Actually Need

For Kubernetes/Docker the main limits are:

For Example:

resources:

  requests:

    cpu: "500m"

    memory: "1Gi"

  limits:

    cpu: "2"

    memory: "4Gi"

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th><p><strong>CPU Request</strong></p>
<p>Minimum guaranteed CPU.</p>
<p>cpu: 500m</p>
<p>means:</p>
<p>0.5 CPU reserved</p></th>
<th><p><strong>CPU Limit</strong></p>
<p>Maximum CPU container may consume.</p>
<p>cpu: 2</p>
<p>means:</p>
<p>Can use up to 2 cores</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Memory Request</strong></p>
<p>Minimum RAM guaranteed.</p>
<p>memory: 1Gi</p></td>
<td><p><strong>Memory Limit</strong></p>
<p>Maximum RAM.</p>
<p>memory: 4Gi</p>
<p>If exceeded:</p>
<p>OOMKilled</p>
<p>Container Restart</p></td>
</tr>
</tbody>
</table>

### For Gatepass What Can We Infer?

From logs:

Most expensive endpoint:

/MaterialGP/GetCapturedImageWtByPlant

returns:

~1 MB responses

and takes:

3-6 sec

This is image processing work.

Meaning: CPU \> traffic volume matters

### Your Current Server

You said:

Windows Server

4 CPU

Applications:

20 applications

Now migrating:

5 applications to Linux.

**Can 4 CPU handle 10 containers?**

Absolutely YES.

Container count means nothing.

Resource usage matters.

Example:

10 containers

Each:

100m CPU

512 MB RAM

Total:

1 CPU

5 GB RAM

Very easy.

Example:

10 containers

Each:

2 CPU

4 GB RAM

Need:

20 CPU

40 GB RAM

Impossible.

### Real Question

Need:

How much CPU and RAM does Gatepass consume today?

That's where:

```powershell
Get-Process w3wp
```

comes in.

### Your Output

PM(K)

means:

Private Memory

Example:

277632

means:

277 MB

Example:

132956

means:

133 MB

So one worker process currently uses around:

100-300 MB RAM

But we don't know which application pool it belongs to.

That's the problem.

### Why Get-Process Is Not Enough

You have:

PID 10148

277 MB

But:

Which App Pool?

Unknown.

Could be:

Gatepass

ASPMBL

CopraRates

We don't know.

### What We Need

Map:

PID

`→ App Pool`

`→ Memory`

`→ CPU`

### Best Command

Run on Windows Server:

```powershell
%windir%\system32\inetsrv\appcmd list wp
```

Example output:


```text
WP "1234" (applicationPool:GatepassCore)
```


```text
WP "5678" (applicationPool:ASPMBL)
```


```text
WP "7890" (applicationPool:CopraRates)
```


This is gold.

Now we know:

PID 1234 = GatepassCore

Then:

```powershell
Get-Process -Id 1234
```

and you'll see:

RAM

CPU

Handles

for Gatepass only.

### What Else We Need?

Even better:

```powershell
Get-Counter "\Process(w3wp\*)\Private Bytes"
```

and

```powershell
Get-Counter "\Process(w3wp\*)% Processor Time"
```

These show live usage.

### Important Limitation

These commands show:

CURRENT usage

Not historical.

Example:

Right now

RAM = 300 MB

CPU = 2%

does NOT mean:

Peak RAM yesterday = 300 MB

Could have been:

2 GB yesterday

and now idle.

### What You Really Want

For migration:

Collect every 30 sec:

Timestamp

AppPool

PID

CPU %

RAM MB

for:

7-14 days

Then determine:

Peak CPU

Peak RAM

Average CPU

Average RAM

### My Migration Formula

For each application:

Peak RAM observed × 1.5 safety factor = Container Memory Limit

Example:

Peak RAM = 700 MB

Container:

memory:

  request: 1Gi

  limit: 2Gi

CPU:

Peak CPU = 80%

of one core

Container:

cpu:

  request: 500m

  limit: 2

### For Nginx

Nginx does NOT usually need much.

For your Gatepass scenario:

requests:

  cpu: 100m

  memory: 128Mi

limits:

  cpu: 500m

  memory: 512Mi

would already be generous.

Nginx is unlikely to be your bottleneck.

### Next Most Valuable Command

Run:

```powershell
%windir%\system32\inetsrv\appcmd list wp
```

and paste the output.

If GatepassCore appears there, we can immediately map its PID to the correct w3wp.exe process and calculate a much more realistic container CPU/RAM starting point than IIS logs alone can provide.

#  IIS Logs

For your case, don't start by copying random IIS log folders.

First identify **which IIS Site ID belongs to portal.maricoapps.biz/gatepasscore**, because IIS logs are stored by **Site ID (W3SVCxxx)**, not by URL.

## Step 1: Find Site ID for GatepassCore

On the Windows IIS server:

```powershell
Import-Module WebAdministration

Get-Website | Select Name,ID,State
```

You may get something like:

Name                ID

GatepassCore        12

Portal              4

ASPMBL              8

...

or

```powershell
Get-Website | Where-Object {\$\_.Name -like "*Gatepass*"} | Format-List \*
```

If you are not sure of the site name:

```powershell
Get-WebBinding
```

Look for: portal.maricoapps.biz

and note the Site Name and Site ID.

## Step 2: Locate IIS Logs

IIS logs live here:


```text
C:\inetpub\logs\LogFiles\\
```


If Site ID = 12 then:


```text
C:\inetpub\logs\LogFiles\W3SVC12
```


That folder contains only requests for that IIS website.

Example:


```text
u_ex261126.log
```


```text
u_ex261127.log
```


```text
u_ex261128.log
```


...

One file per day.

## Step 3: Get Last 10 Days Logs

PowerShell:

\$LogFolder = "C:\inetpub\logs\LogFiles\W3SVC12"

```powershell
Get-ChildItem \$LogFolder -File |

Where-Object {\$\_.LastWriteTime -ge (Get-Date).AddDays(-10)} |
```

Select Name,Length,LastWriteTime

Check total size:

```powershell
Get-ChildItem \$LogFolder -File |

Where-Object {\$\_.LastWriteTime -ge (Get-Date).AddDays(-10)} |

Measure-Object Length -Sum
```

Size in GB:

"{0:N2} GB" -f (

(

```powershell
Get-ChildItem \$LogFolder -File |

Where-Object {\$\_.LastWriteTime -ge (Get-Date).AddDays(-10)} |

Measure-Object Length -Sum
```

).Sum /1GB

)

## Step 4: Copy Last 10 Days Logs

Create folder:

```powershell
mkdir C:\Temp\GatepassCoreLogs
```

Copy:

```powershell
Get-ChildItem "C:\inetpub\logs\LogFiles\W3SVC12" -File |

Where-Object {\$\_.LastWriteTime -ge (Get-Date).AddDays(-10)} |

Copy-Item -Destination "C:\Temp\GatepassCoreLogs"
```

Zip them:


```powershell
Compress-Archive \</span\>\</div\>\<div\>\<span attribution="{&quot;id&quot;:&quot;E64C3D4F-5E12-4514-AD9B-893A6FAFD00C&quot;,&quot;name&quot;:&quot;Copilot&quot;,&quot;oid&quot;:&quot;E64C3D4F-5E12-4514-AD9B-893A6FAFD00C&quot;,&quot;timestamp&quot;:1797146100000,&quot;dataSource&quot;:0}"\>-Path "C:\Temp\GatepassCoreLogs\\"
```


-DestinationPath "C:\Temp\GatepassCoreLogs.zip" \`

-Force

Now download:


```text
C:\Temp\GatepassCoreLogs.zip
```


# What Information IIS Logs Give You

Open first few lines:

```powershell
Get-Content u_ex\*.log -First 20
```

You will see:

##Fields:

date

time

c-ip

cs-method

cs-uri-stem

cs-uri-query

sc-status

time-taken

cs-bytes

sc-bytes

cs(User-Agent)

Useful information for Linux sizing:

| **Field**   | **Meaning**        |
|-------------|--------------------|
| c-ip        | Client IP          |
| cs-method   | GET/POST           |
| cs-uri-stem | URL called         |
| sc-status   | 200/404/500        |
| time-taken  | Response time (ms) |
| cs-bytes    | Request size       |
| sc-bytes    | Response size      |
| date/time   | Request timestamp  |
| user-agent  | Browser/app        |

# What You Can Calculate From IIS Logs

After extracting 10 days logs we can calculate:

✅ Requests/day

✅ Requests/hour

✅ Peak requests/minute

✅ Peak requests/second

✅ Top URLs

✅ Top APIs

✅ Average response time

✅ P95 response time

✅ P99 response time

✅ Error rate (4xx/5xx)

✅ Data transferred (GB/day)

✅ Concurrent traffic estimate

These are extremely valuable for Linux migration sizing.

# What IIS Logs CANNOT Tell You

IIS logs do **not** contain:

❌ RAM used by GatepassCore

❌ CPU used by GatepassCore

❌ Worker process memory

❌ Application Pool CPU %

❌ SQL Server CPU

❌ .NET GC memory

For that you need Performance Counters or Process sampling.

# My recommendation

Start with collecting:

W3SVC\<GatepassCore Site ID\>

Last 10 days logs

Then upload a few log files (or the ZIP if size is reasonable).

I can then help you generate:

- Peak Requests/sec

- Peak Requests/min

- Daily traffic

- Response time analysis

- Estimated Linux container sizing

Before copying logs, run:

```powershell
Get-WebBinding | findstr /i "portal.maricoapps.biz"
```

or

```powershell
Get-Website | Select Name,ID,State
```

and tell me the **Site ID**. Once you have that ID, I can give you the exact commands for your GatepassCore website only.

#  If Admin rights, not possible: Use below:

That error tells us two important things:

1.  You are **not running PowerShell as Administrator**.

2.  The **WebAdministration module isn't loaded/accessibile**, so Get-Website won't work.

Since this is production and you may not have admin rights, let's use methods that don't require IIS PowerShell.

### Option 1: Read IIS Log Folders Directly (Easiest)

Check which W3SVC folders exist:

```powershell
dir C:\inetpub\logs\LogFiles
```

You might see:


```text
W3SVC1
```


```text
W3SVC2
```


```text
W3SVC5
```


```text
W3SVC8
```


```text
W3SVC12
```


...

For each folder, check the newest log:

```powershell
type C:\inetpub\logs\LogFiles\W3SVC1\u_ex\*.log | findstr /i "gatepasscore"
```

or

```powershell
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC\*\*.log" -Pattern "/gatepasscore" -SimpleMatch
```

If your application URL contains /gatepasscore, the matching W3SVC folder is likely your Site ID.

### Option 2: Check IIS Configuration File

Read-only access is enough.

Open:


```text
C:\Windows\System32\inetsrv\config\applicationHost.config
```


Search for:

gatepasscore

or


```text
portal.maricoapps.biz
```


You'll find something like:

\<site name="GatepassCore" id="12"\>

Then:


```text
Site ID = 12
```


Logs = C:\inetpub\logs\LogFiles\W3SVC12

You can search from command line:

```powershell
findstr /i "gatepasscore portal.maricoapps.biz" C:\Windows\System32\inetsrv\config\applicationHost.config
```

### Option 3: If You Have IIS Manager Access

Open IIS Manager and check:

Sites

 └─ GatepassCore

The right-hand pane often shows:

Site ID: 12

No PowerShell required.

### Fastest Method for Your Situation

Run:

```powershell
findstr /i "portal.maricoapps.biz gatepasscore" C:\Windows\System32\inetsrv\config\applicationHost.config
```

and paste the output.

Or if you can access the file directly:


```text
C:\Windows\System32\inetsrv\config\applicationHost.config
```


search for:

GatepassCore

Once we get the \<site ... id="X"\>, I'll give you the exact commands to extract only the last 10 days of logs from:


```text
C:\inetpub\logs\LogFiles\W3SVCX
```


for that portal and nothing else.

#  IIS Config file \[Optional\]: 

That error tells us two important things:

1.  You are **not running PowerShell as Administrator**.

2.  The **WebAdministration module isn't loaded/accessibile**, so Get-Website won't work.

Since this is production and you may not have admin rights, let's use methods that don't require IIS PowerShell.

### Option 1: Read IIS Log Folders Directly (Easiest)

Check which W3SVC folders exist:

```powershell
dir C:\inetpub\logs\LogFiles
```

You might see:


```text
W3SVC1
```


```text
W3SVC2
```


```text
W3SVC5
```


```text
W3SVC8
```


```text
W3SVC12
```


...

For each folder, check the newest log:

```powershell
type C:\inetpub\logs\LogFiles\W3SVC1\u_ex\*.log | findstr /i "gatepasscore"
```

or

```powershell
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC\*\*.log" -Pattern "/gatepasscore" -SimpleMatch
```

If your application URL contains /gatepasscore, the matching W3SVC folder is likely your Site ID.

### Option 2: Check IIS Configuration File

Read-only access is enough.

Open:


```text
C:\Windows\System32\inetsrv\config\applicationHost.config
```


Search for:

gatepasscore

or


```text
portal.maricoapps.biz
```


You'll find something like:

\<site name="GatepassCore" id="12"\>

Then:


```text
Site ID = 12
```


Logs = C:\inetpub\logs\LogFiles\W3SVC12

You can search from command line:

```powershell
findstr /i "gatepasscore portal.maricoapps.biz" C:\Windows\System32\inetsrv\config\applicationHost.config
```

### Option 3: If You Have IIS Manager Access

Open IIS Manager and check:

Sites

 └─ GatepassCore

The right-hand pane often shows:

Site ID: 12

No PowerShell required.

### Fastest Method for Your Situation

Run:

```powershell
findstr /i "portal.maricoapps.biz gatepasscore" C:\Windows\System32\inetsrv\config\applicationHost.config
```

and paste the output.

Or if you can access the file directly:


```text
C:\Windows\System32\inetsrv\config\applicationHost.config
```


search for:

GatepassCore

Once we get the \<site ... id="X"\>, I'll give you the exact commands to extract only the last 10 days of logs from:


```text
C:\inetpub\logs\LogFiles\W3SVCX
```


for that portal and nothing else.

#  Script: 

Love the approach. Let's build **Ultron.ps1** as a **read-only IIS log analyzer**.

### What Ultron v1 will do

For a single IIS log file you specify:


```text
u_ex261203.log
```


It will analyze **only GatepassCore**:

/ GatepassCore

and generate:

Date:

03-12-2026

Total Requests

Requests Per Hour

Peak Requests Per Minute

Peak Requests Per Second

Average Response Time

P95 Response Time

P99 Response Time

Top 20 URLs

Top 20 APIs

Status Code Breakdown

Top Client IPs

Total Request Bytes

Total Response Bytes

Total Traffic GB

Slow Requests (\>2000ms)

500 Errors

404 Errors

CSV Exports

No deletion. No IIS changes. No production modifications. Read-only.

# Ultron.ps1

Save as:

Ultron.ps1

Run:

```powershell
.\Ultron.ps1 -LogFile "C:\inetpub\logs\LogFiles\W3SVC3\u_ex261203.log"
```

Script:


```powershell
param(
```


    \[Parameter(Mandatory)\]

    \[string\]\$LogFile

)

\$GatepassRows = @()

```powershell
Write-Host "Reading IIS Log..."

Get-Content \$LogFile | ForEach-Object {
```

    if (\$\_ -match "^#") { return }

    if (\$\_ -notmatch "/GatepassCore") { return }

    \$cols = \$\_ -split '\s+'

    if (\$cols.Count -lt 17) { return }

    \$date = \$cols\[0\]

    \$time = \$cols\[1\]

    \$method = \$cols\[3\]

    \$uri = \$cols\[4\]

    \$status = \[int\]\$cols\[11\]

    \$responseBytes = \[int64\]\$cols\[14\]

    \$requestBytes = \[int64\]\$cols\[15\]

    \$timeTaken = \[int64\]\$cols\[16\]

    \$clientIP = \$cols\[8\]

    \$dt = Get-Date "\$date \$time"

    \$GatepassRows += \[PSCustomObject\]@{

        DateTime      = \$dt

        Method        = \$method

        URI           = \$uri

        Status        = \$status

        RequestBytes  = \$requestBytes

        ResponseBytes = \$responseBytes

        TimeTaken     = \$timeTaken

        ClientIP      = \$clientIP

    }

}

```powershell
Write-Host ""

Write-Host "Gatepass Requests Found:" \$GatepassRows.Count
```

if (\$GatepassRows.Count -eq 0)

{


```powershell
    Write-Host "No GatepassCore Requests Found."
```


    exit

}

## Request Count

\$totalRequests = \$GatepassRows.Count

## Bytes

\$totalRequestBytes =

(\$GatepassRows | Measure-Object RequestBytes -Sum).Sum

\$totalResponseBytes =

(\$GatepassRows | Measure-Object ResponseBytes -Sum).Sum

\$totalTrafficGB =

(\$totalRequestBytes + \$totalResponseBytes) / 1GB

## Response Times

\$times =

\$GatepassRows.TimeTaken |

Sort-Object

\$avg =

(\$times | Measure-Object -Average).Average

\$p95 =

\$times\[\[math\]::Floor(\$times.Count*0.95)\]*

*\$p99 =*

*\$times\[\[math\]::Floor(\$times.Count*0.99)\]

## Status Breakdown

\$statusSummary =

\$GatepassRows |

Group-Object Status |

Sort-Object Count -Descending

## URLs

\$topUrls =

\$GatepassRows |

Group-Object URI |

Sort-Object Count -Descending |

Select-Object -First 20

## IPs

\$topIPs =

\$GatepassRows |

Group-Object ClientIP |

Sort-Object Count -Descending |

Select-Object -First 20

## Hourly

\$hourly =

\$GatepassRows |

Group-Object {

    \$*.DateTime.ToString("yyyy-MM-dd HH")*

*} |*

*Sort-Object Name*

*\# Per Minute*

*\$perMinute =*

*\$GatepassRows |*

*Group-Object {*

*    \$*.DateTime.ToString("yyyy-MM-dd HH:mm")

}

\$peakMinute =

(\$perMinute | Sort-Object Count -Descending |

Select-Object -First 1)

## Per Second

\$perSecond =

\$GatepassRows |

Group-Object {

    \$*.DateTime.ToString("yyyy-MM-dd HH:mm:ss")*

*}*

*\$peakSecond =*

*(\$perSecond | Sort-Object Count -Descending |*

*Select-Object -First 1)*

*\# Slow Requests*

*\$slow =*

*\$GatepassRows |*

*Where-Object { \$*.TimeTaken -gt 2000 }

## 500

\$err500 =

\$GatepassRows |


```powershell
Where-Object { \$*.Status -eq 500 }*
```


*\# 404*

*\$err404 =*

*\$GatepassRows |*

*Where-Object { \$*.Status -eq 404 }

```powershell
Write-Host ""

Write-Host "===== GATEPASS SUMMARY ====="

Write-Host ""

Write-Host "Total Requests :" \$totalRequests

Write-Host "Average Response(ms) :" (\[math\]::Round(\$avg,2))

Write-Host "P95(ms) :" \$p95

Write-Host "P99(ms) :" \$p99

Write-Host "Peak Req/Minute :" \$peakMinute.Count

Write-Host "Peak Req/Second :" \$peakSecond.Count

Write-Host ""

Write-Host "Traffic GB :" (\[math\]::Round(\$totalTrafficGB,2))

Write-Host ""

Write-Host "Status Codes:"
```

\$statusSummary |


```powershell
Format-Table Name,Count
```


## Export Reports

\$base =

\[System.IO.Path\]::GetFileNameWithoutExtension(\$LogFile)

\$topUrls |

Select Name,Count |


```powershell
Export-Csv "\$base-TopUrls.csv" -NoTypeInformation
```


\$topIPs |

Select Name,Count |


```powershell
Export-Csv "\$base-TopIPs.csv" -NoTypeInformation
```


\$hourly |

Select Name,Count |


```powershell
Export-Csv "\$base-Hourly.csv" -NoTypeInformation
```


\$err500 |


```powershell
Export-Csv "\$base-500Errors.csv" -NoTypeInformation
```


\$err404 |


```powershell
Export-Csv "\$base-404Errors.csv" -NoTypeInformation
```


\$slow |

```powershell
Export-Csv "\$base-SlowRequests.csv" -NoTypeInformation

Write-Host ""

Write-Host "Reports Generated."
```

# Why this is useful for migration

Suppose 03-Dec gives:

Total Requests = 26,000

Peak Req/Minute = 210

Peak Req/Second = 12

Traffic = 8.4 GB

P95 = 850ms

P99 = 2500ms

Now we know:

- How busy GatepassCore actually is.

- How much bandwidth it consumes.

- Whether a 1-core or 2-core Linux container makes sense.

- Whether 512 MB RAM is impossible or 2 GB is enough.

- Which APIs receive most load.

- Which endpoints are slow.

This is the exact type of evidence I would use before migrating GatepassCore from IIS to Linux. Start with one file (u_ex261203.log), validate the output, then we'll create **Ultron v2** that automatically processes the last 10 days and generates a consolidated Excel/CSV summary per day.

# Script’s Output:

This is actually **excellent migration data**. You've already extracted around **80% of what IIS logs can tell you**.

Let me analyze it like I would for a production Linux container sizing exercise.

# 1. Traffic Analysis

## Total Requests

6292 requests/day

This is quite low.

Average requests per hour:

6292 / 24

≈ 262 requests/hour

Average requests per minute:

≈ 4.3 requests/min

Average requests per second:

≈ 0.07 requests/sec

So this is **not a high-volume application**.

# 2. Peak Traffic

You found:

Peak Req/Minute = 104

Peak Req/Second = 38

This is very important.

Container sizing is based on peaks.

For a short burst:

38 requests in same second

That's the maximum observed.

For Linux migration this tells us:

1 replica is probably enough

unless load testing reveals otherwise.

# 3. Hourly Behaviour

Your busy hours:

05 AM = 689

11 AM = 676

10 AM = 652

Quiet hours:

17 PM = 32

21 PM = 24

23 PM = 10

Observations:

- Mostly used during working hours.

- No sustained heavy overnight traffic.

- No indication that horizontal scaling is required.

# 4. Top Consumers

Most hit API:

/MaterialGP/GetCapturedImageWtByPlant

568 calls

This endpoint alone is:

568 / 6292

≈ 9%

of total traffic.

That makes it one of the first APIs I would performance test after migration.

## Most Used Screens

/MaterialGatePass/InwardOutwardGatePass

393 hits

/GetInOutGatePassReport

243 hits

This shows actual user journeys.

# 5. Error Analysis

Many people think:

non-200 = issue

Not always.

Let's analyze.

## 302

184 counts

302 means redirect.

Example:

Login redirect

OIDC redirect

SSO redirect

Usually normal.

Not concerning.

## 304

286 counts

304 = Not Modified

Browser cache used.

Very good.

No issue.

## 404

314 counts

This deserves investigation.

Example:

/imageslogin-bg.png

/images/shadow-right.png

/images/shadow-left.png

These are static assets missing.

Not application failures but:

- Broken UI

- Extra network requests

- Poor user experience

## 500

3 occurrences only

Actually excellent.

Let's inspect.

### Error 1

/MaterialGP/NRGPReportData

Internal Server Error

### Error 2

/MaterialGP/RGPOut

Internal Server Error

### Error 3

/signin-oidc

OIDC Authentication

Internal Server Error

Observation:

3 failures out of 6292 requests

Failure rate:

0.047%

Very low.

# 6. Response Time Analysis

This is one of the most valuable sections.

## Average

727 ms

Looks decent.

## P95

2426 ms

Meaning:

95% requests

\< 2.4 seconds

## P99

23861 ms

≈ 24 seconds

This is the interesting finding.

Meaning:

1% of requests are extremely slow.

Not every request.

Some specific APIs.

# 7. Slow Requests Report

Example:


```text
GET /GatepassCore
```


22359 ms

22 seconds.

Very slow.

Would investigate.

## Image Endpoint

/GetCapturedImageWtByPlant

Many calls:

2989 ms

2951 ms

3200 ms

2997 ms

5820 ms

5731 ms

This tells us a story.

### What's happening?

Responses:

969028 bytes

964732 bytes

960548 bytes

1040496 bytes

1318412 bytes

1315560 bytes

That's roughly:

1 MB image

per call.

You're repeatedly serving image data.

Likely:

Camera images

Truck photos

Gate pass photos

Weighbridge images

This will matter in Linux.

# 8. Top IP Analysis


```text
10.200.5.133
```


3514 requests


```text
10.200.5.132
```


2673 requests

Combined:

6187 requests

Total:

6292 requests

That means:

98% traffic comes from only 2 clients

Very interesting.

Possible:

- Plant terminals

- Kiosk PCs

- Specific operator machines

Architecture insight.

# 9. Traffic Volume

Script calculated:

0.59 GB/day

Approximately:

600 MB/day

Monthly:

18 GB/month

Not huge.

Network is not a concern.

# 10. What We Successfully Found

✅ Daily Requests

✅ Hourly Requests

✅ Peak Minute

✅ Peak Second

✅ Top URLs

✅ Top APIs

✅ P95

✅ P99

✅ Error Breakdown

✅ Top Clients

✅ Data Transfer

✅ Slow Requests

✅ Failed Requests

✅ Authentication Traffic

✅ Redirect Behavior

✅ Cache Behaviour

# 11. What We Still DON'T Know

This is the most important migration gap.

IIS logs cannot tell us:

## RAM Usage

Need:

```powershell
Get-Process w3wp
```

or

Performance Counters

## CPU Usage

Need:

Process(w3wp)% Processor Time

## Application Pool Memory

Need:

w3wp private bytes

## SQL Load

Need SQL monitoring.

## Thread Count

Need performance counters.

## Concurrent Users

We estimated from logs.

But actual:

active sessions

cannot be determined.

# 12. Linux Container Recommendation (Based Only on Logs)

If I were forced to size today using only this log:

I would start with:

resources:

  requests:

    cpu: "500m"

    memory: "1Gi"

  limits:

    cpu: "2"

    memory: "4Gi"

Reason:

- Only ~6K requests/day.

- Peak 38 req/sec.

- Several 1 MB image responses.

- P99 of 24 seconds suggests some heavy operations.

- No evidence yet that memory requirements are massive.

# What I would build next (Ultron v2)

Add these extra outputs:

Top 20 Slowest URLs

Top URLs by Data Transfer

Top URLs by Average Time

Top URLs by P95 Time

Traffic by Client IP

Traffic by HTTP Method

Image Responses (\>500KB)

Error Summary grouped by URL

Requests per 5 Minute Window

Peak Traffic Window

Estimated Concurrent Requests

These metrics will give you nearly everything IIS logs can provide before you move GatepassCore to Linux. The only major missing pieces after that are **CPU and RAM per w3wp process**, which must come from Windows performance counters rather than IIS logs.
