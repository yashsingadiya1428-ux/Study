# Nginx Learning Notes --- Architecture, Configuration & Production

> **Purpose:** A structured Markdown version of the supplied Nginx
> learning document and companion text. The original questions,
> explanations, examples, configuration snippets, commands, URLs, and
> learning resources are retained. Code and architecture sketches are
> formatted for Markdown readers; the original companion text is
> preserved at the end as a source appendix.

## How to use these notes

-   Follow the main notes in order for the learning flow.
-   Use the headings to jump to a topic.
-   Code blocks show configuration, commands, HTTP examples, or ASCII
    diagrams as appropriate.
-   The final appendix preserves the companion text, including the
    original doubts and environment configuration, so no unique source
    material is lost.

## Contents

-   [1. What is Nginx?](#1-what-is-nginx)
-   [2. Why do we need Nginx?](#2-why-do-we-need-nginx)
-   [8. Why Your "Host Not Found Upstream" Error
    Happened](#8-why-your-host-not-found-upstream-error-happened)
-   [9. Most Important Commands](#9-most-important-commands)
-   [11. Example Closest to Your
    Environment](#11-example-closest-to-your-environment)
-   [12. Nginx Topics to Learn in
    Order](#12-nginx-topics-to-learn-in-order)
-   [Real-Life Rule](#real-life-rule)
-   [First, what problem did Nginx
    solve?](#first-what-problem-did-nginx-solve)
-   [What is a Web Server?](#what-is-a-web-server)
    -   [Nginx can work without any backend
        application](#nginx-can-work-without-any-backend-application)
    -   [Then applications became
        popular](#then-applications-became-popular)
    -   [Think of Nginx as a
        receptionist](#think-of-nginx-as-a-receptionist)
-   [Where is Nginx used besides
    containers?](#where-is-nginx-used-besides-containers)
    -   [1. Static Website Hosting](#1-static-website-hosting)
    -   [2. Reverse Proxy](#2-reverse-proxy)
    -   [3. Load Balancer](#3-load-balancer)
    -   [4. API Gateway](#4-api-gateway)
    -   [5. SSL Offloading](#5-ssl-offloading)
    -   [6. Security Layer](#6-security-layer)
    -   [7. Caching Layer](#7-caching-layer)
    -   [8. Media/File Serving](#8-mediafile-serving)
    -   [Why companies love Nginx](#why-companies-love-nginx)
-   [How it fits in an enterprise
    architecture](#how-it-fits-in-an-enterprise-architecture)
-   [Why Docker people encounter Nginx so
    much](#why-docker-people-encounter-nginx-so-much)
-   [If I had to define Nginx in one
    sentence](#if-i-had-to-define-nginx-in-one-sentence)
-   [1. Are 5000, 3000 default ports?](#1-are-5000-3000-default-ports)
-   [Without Nginx, how do users
    access?](#without-nginx-how-do-users-access)
-   [Can browsers only access 80 and
    443?](#can-browsers-only-access-80-and-443)
-   [2. What is a Proxy?](#2-what-is-a-proxy)
    -   [Proxy Communication](#proxy-communication)
    -   [Forward Proxy](#forward-proxy)
    -   [Why Reverse Proxy?](#why-reverse-proxy)
    -   [Reverse Proxy](#reverse-proxy)
    -   [Example](#example)
    -   [3. Multiple apps wanting 80 and
        443](#3-multiple-apps-wanting-80-and-443)
-   [So Nginx owns 443](#so-nginx-owns-443)
-   [Real Architecture](#real-architecture)
-   [4. Web Server vs Reverse Proxy](#4-web-server-vs-reverse-proxy)
-   [Web Server Role](#web-server-role)
-   [Reverse Proxy Role](#reverse-proxy-role)
-   [Why can't web server execute
    PHP?](#why-cant-web-server-execute-php)
-   [Static vs Dynamic Content](#static-vs-dynamic-content)
-   [Does client receive calculation
    logic?](#does-client-receive-calculation-logic)
-   [Frontend vs Backend](#frontend-vs-backend)
-   [Final Mental Model](#final-mental-model)
-   [Mental Picture Of Whole
    Architecture](#mental-picture-of-whole-architecture)
-   [1. If I type instagram.com, what does Chrome
    assume?](#1-if-i-type-instagramcom-what-does-chrome-assume)
-   [2. What actually is a Proxy?](#2-what-actually-is-a-proxy)
-   [3. Do applications still need ports when Nginx owns 80 and
    443?](#3-do-applications-still-need-ports-when-nginx-owns-80-and-443)
    -   [YES](#yes)
    -   [Docker Case](#docker-case)
-   [Non-Docker Case](#non-docker-case)
-   [4. How does request reach Nginx
    container?](#4-how-does-request-reach-nginx-container)
-   [5. A Record, CNAME, TXT?](#5-a-record-cname-txt)
    -   [A Record](#a-record)
    -   [CNAME](#cname)
    -   [TXT Record](#txt-record)
        -   [Domain verification](#domain-verification)
        -   [SPF](#spf)
        -   [DKIM](#dkim)
        -   [DMARC](#dmarc)
    -   [6. What is inside request
        header?](#6-what-is-inside-request-header)
    -   [7. What if application
        redirects?](#7-what-if-application-redirects)
    -   [8. If I type instagram.com:5000 does browser think
        ASP.NET?](#8-if-i-type-instagramcom5000-does-browser-think-aspnet)
-   [One Last Very Important
    Visualization](#one-last-very-important-visualization)
-   [What is left to learn in Nginx?](#what-is-left-to-learn-in-nginx)
    -   [Level 1 (You already know 70%)](#level-1-you-already-know-70)
    -   [Level 2 (Must Learn)](#level-2-must-learn)
        -   [Location Matching
            Priorities](#location-matching-priorities)
        -   [Timeouts](#timeouts)
        -   [Buffers](#buffers)
        -   [Upload Limits](#upload-limits)
        -   [Logging](#logging)
-   [What do big production systems usually
    use?](#what-do-big-production-systems-usually-use)
-   [Problem With Current Setup](#problem-with-current-setup)
-   [Production Approach #1 (Best)](#production-approach-1-best)
-   [Production Approach #2
    (Recommended)](#production-approach-2-recommended)
-   [Production Approach #3 (What I recommend for your
    PROD)](#production-approach-3-what-i-recommend-for-your-prod)
-   [Production Approach #4](#production-approach-4)
-   [Production Approach #5](#production-approach-5)
-   [Production Approach #6](#production-approach-6)
-   [Production Nginx Template I Use](#production-nginx-template-i-use)
-   [Why IIS Felt Easier](#why-iis-felt-easier)
-   [The Reality](#the-reality)
-   [If I were preparing your PROD server
    today](#if-i-were-preparing-your-prod-server-today)
-   [First important correction](#first-important-correction)
-   [VM Case (No Docker)](#vm-case-no-docker)
    -   [GatePass](#gatepass)
    -   [GatePassMBL](#gatepassmbl)
-   [Why can't both use 5000?](#why-cant-both-use-5000)
-   [What if somebody accesses port
    directly?](#what-if-somebody-accesses-port-directly)
-   [This is actually one of Nginx's biggest security
    benefits](#this-is-actually-one-of-nginxs-biggest-security-benefits)
-   [Now let's compare with Docker](#now-lets-compare-with-docker)
-   [This is why containers feel
    cleaner](#this-is-why-containers-feel-cleaner)
-   [Let's address your biggest
    confusion](#lets-address-your-biggest-confusion)
-   [How production teams usually configure
    it](#how-production-teams-usually-configure-it)

------------------------------------------------------------------------

## Main learning document

Since you're already working with Docker, reverse proxies, SSL,
Keycloak, ASP.NET, multiple applications on the same VM, and
appdev.maricoapps.biz, learning Nginx properly will solve 80% of the
deployment problems you've been facing.

## 1. What is Nginx?

Nginx (Engine-X) is a web server and reverse proxy.

Think of it as a traffic manager sitting in front of your applications.

Without Nginx:

``` text
Internet
|
|
ASP.NET App (Port 5000)
```

With Nginx:

``` text
Internet
|
|
Nginx (443/80)
|
+---- ASP.NET App (5000)
|
+---- Node App (3000)
|
+---- React App (8080)
```

Users never access your application directly.

They access Nginx.

Nginx decides where to send the request.

## 2. Why do we need Nginx?

Imagine your server hosts:

``` text
GatePass
CopraRates
Workflow
Keycloak
NotificationService
```

All applications want:

``` text
HTTPS Port 443
```

But only one process can listen on 443.

Nginx solves this.

``` text
https://appdev.maricoapps.biz/gatepass
https://appdev.maricoapps.biz/coprarates
https://appdev.maricoapps.biz/workflow
https://appdev.maricoapps.biz/auth
```

Nginx routes requests to the correct container.

3.  Main use cases

A. Reverse Proxy

Most common.

``` text
Client
|
```

v

``` text
Nginx
|
```

v

``` text
Application
```

``` text
Example:
location / {
proxy_pass http://localhost:5000;
}
```

When user visits:

``` text
https://site.com
```

Nginx forwards to:

``` text
http://localhost:5000
```

B. Load Balancer

Multiple backend servers.

``` text
+--> App1
Client --> Nginx
+--> App2
+--> App3
```

``` text
Config:
upstream backend {
server app1:5000;
server app2:5000;
server app3:5000;
}
server {
location / {
proxy_pass http://backend;
}
}
```

C. SSL Termination

Instead of configuring certificates in every application:

Internet HTTPS

``` text
|
```

v

``` text
Nginx
|
HTTP inside
|
```

v

``` text
Applications
```

Nginx handles SSL.

``` text
listen 443 ssl;
ssl_certificate /certs/fullchain.pem;
ssl_certificate_key /certs/privkey.pem;
```

D. Static Website Hosting

Serve HTML directly.

``` text
server {
root /var/www/html;
}
Files:
/var/www/html/index.html
```

Can be served without Node.js or .NET.

E. URL Routing

/gatepass

/coprarates

/workflow

to different containers.

``` text
Example:
location /gatepass {
proxy_pass http://gatepass:5000;
}
location /coprarates {
proxy_pass http://coprarates:5000;
}
```

This is exactly what you're doing today.

4.  Nginx Architecture

Request flow:

``` text
Browser
|
```

v

``` text
Nginx Master Process
|
+----- Worker Process
+----- Worker Process
+----- Worker Process
```

Master Process:

Reads configuration

Starts workers

Reloads configuration

``` text
Workers:
```

Handle traffic

Serve requests

``` text
Check:
```

``` text
ps aux | grep nginx
```

``` text
Example:
```

root nginx: master process

``` text
nginx   nginx: worker process
nginx   nginx: worker process
```

5.  Nginx Configuration Structure

Main file:

``` text
/etc/nginx/nginx.conf
```

Usually includes:

``` text
include /etc/nginx/conf.d/*.conf;
Meaning:
nginx.conf
```

``` text
|
+--> gatepass.conf
+--> coprarates.conf
+--> workflow.conf
```

This is what you have on your servers.

6.  Most Important Blocks

server

Represents a website.

``` text
server {
}
```

listen

Port Nginx will listen on.

``` text
listen 80;
```

or

``` text
listen 443 ssl;
```

server_name

Domain.

``` text
server_name appdev.maricoapps.biz;
```

location

URL path.

``` text
location /gatepass {
}
```

proxy_pass

Backend target.

``` text
proxy_pass http://gatepass:5000;
```

7.  Docker + Nginx Architecture

You use this daily.

``` text
nginx
```

gatepass

workflow

keycloak

coprarates

``` text
Example:
services:
nginx:
image: nginx
gatepass:
image: gatepass
workflow:
image: workflow
```

All containers on same network.

``` text
docker-network
```

Nginx can reach:

``` text
http://gatepass:5000
http://workflow:8080
```

using container names as DNS.

## 8. Why Your "Host Not Found Upstream" Error Happened

You saw:

host not found in upstream "coprarates-webapi"

``` text
Reason:
proxy_pass http://coprarates-webapi;
```

but Nginx container couldn't resolve:

coprarates-webapi

``` text
because:
```

container not running

wrong container name

different Docker network

Nginx resolves backend names through Docker DNS.

## 9. Most Important Commands

Check config:

``` text
nginx -t
```

Reload config:

``` text
nginx -s reload
```

or

``` text
docker exec nginx nginx -s reload
```

View config:

``` text
nginx -T

Logs:
tail -f /var/log/nginx/error.log
```

Inside container:

``` text
docker logs nginx -f
```

10. Practical Example

``` text
Suppose:
```

``` text
GatePass -> Port 5000
```

``` text
Docker:
docker run -d </span>
```

--name gatepass `</span>`{=html}

-p 5000:5000 gatepass

``` text
Nginx:
server {
listen 80;
location / {
proxy_pass http://localhost:5000;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
}
User:
```

``` text
http://server-ip
```

``` text
gets:
```

``` text
GatePass application
```

## 11. Example Closest to Your Environment

``` text
Internet
|
```

v

appdev.maricoapps.biz

``` text
|
```

v

``` text
Nginx
|
+---- /gatepass  -------> gatepass-web
|
+---- /coprarates -----> coprarates-webapi
|
+---- /workflow -------> workflow-api
|
+---- /auth -----------> keycloak
```

``` text
Config:
location /gatepass {
proxy_pass http://gatepass-web:5000;
}
location /coprarates {
proxy_pass http://coprarates-webapi:5000;
}
location /workflow {
proxy_pass http://workflow-api:5000;
}
location /auth {
proxy_pass http://keycloak:8080;
}
```

## 12. Nginx Topics to Learn in Order

Basic Web Server

Reverse Proxy

Server Blocks

Location Blocks

Proxy Pass

SSL Certificates

Docker Networking

Load Balancing

Caching

WebSockets

Security Headers

Rate Limiting

## Real-Life Rule

For your DevOps work at Marico, think of Nginx as:

"A receptionist standing at port 80/443. Every request enters through
Nginx, and Nginx decides which application/container should receive it."

Every issue you've recently debugged around:

host not found in upstream

SSL certificates

/gatepass URLs

``` text
Keycloak redirects
```

multiple apps behind one domain

Docker network communication

is fundamentally an Nginx reverse-proxy problem.

Once you master:

server

location

proxy_pass

Docker networks

SSL

you'll be able to manage most of your current environment confidently.

That's actually the right question.

Right now you know "how to use Nginx" in your current environment, but
you don't yet know "why Nginx exists as a product".

Let's forget Docker, containers, GatePass, CopraRates, Marico,
everything.

## First, what problem did Nginx solve?

Go back 20 years.

A company had:

Website

Running on:

Apache Web Server

Thousands of users started visiting.

``` text
Problem:
```

More users = More memory = More CPU = Server becomes slow

Old web servers created many processes/threads.

Nginx was designed differently.

Instead of:

``` text
1 Process -> 1 User
```

it used:

``` text
1 Worker -> Thousands of Users
```

This made it extremely fast.

``` text
Originally:
```

Nginx was built as a high-performance web server.

Not as a reverse proxy.

Not for Docker.

Docker didn't even exist.

## What is a Web Server?

Most beginners confuse this.

``` text
Imagine:
index.html
```

logo.png

style.css

stored on server.

User opens:

www.google.com

Browser requests:

``` text
GET /index.html
```

Something must:

receive request

find file

send file back

That "something" is a web server.

``` text
Examples:
```

Apache

``` text
Nginx
```

IIS

LiteSpeed

``` text
Example:
```

``` text
Browser
|
```

v

``` text
Nginx
|
```

v

``` text
index.html
```

No application involved.

No .NET.

No Java.

No Node.js.

### Nginx can work without any backend application

``` text
Example:
server {
listen 80;
root /var/www/html;
}
Files:
/var/www/html/index.html
User:
```

``` text
http://server-ip
```

Gets page directly.

Nginx itself serves content.

### Then applications became popular

People started writing:

PHP

Java

.NET

Python

Now Nginx couldn't process business logic.

For example:

Calculate salary

Generate invoice

Check login

That's application work.

So architecture became:

``` text
Browser
|
```

v

``` text
Nginx
|
```

v

``` text
Application
```

Now Nginx became a reverse proxy.

### Think of Nginx as a receptionist

Imagine a large office.

Receptionist doesn't do actual work.

But knows where everyone sits.

Visitor

``` text
|
```

Receptionist

``` text
|
+--> HR
|
+--> Finance
|
+--> IT
```

Nginx does the same.

``` text
Request
|
Nginx
|
+--> App1
|
+--> App2
|
+--> App3
```

## Where is Nginx used besides containers?

Many places.

### 1. Static Website Hosting

For example:

Company Website

Portfolio Website

Product Landing Page

Only HTML/CSS/JS.

No backend.

``` text
Internet
|
Nginx
|
```

Static Files

Very common.

### 2. Reverse Proxy

Most common usage today.

``` text
Internet
|
Nginx
|
Application
```

Application may be:

ASP.NET

Java

Node.js

Python

Go

Nginx doesn't care.

### 3. Load Balancer

One application on multiple servers.

``` text
App1
```

/

Client--Nginx

`</span>`{=html}

``` text
App2
```

Nginx distributes traffic.

Without this:

10000 Users

``` text
|
|
App1
```

Server crashes.

### 4. API Gateway

Very common in enterprises.

Mobile App

``` text
|
```

v

``` text
Nginx
|
+--- User API
|
+--- Billing API
|
+--- Product API
```

Single entry point.

### 5. SSL Offloading

Instead of every application handling certificates.

HTTPS

``` text
|
Nginx
|
```

HTTP

``` text
|
Applications
```

Nginx handles:

certificates

encryption

HTTPS

Applications remain simple.

### 6. Security Layer

Before request reaches app.

Nginx can:

block IPs

rate limit

restrict countries

restrict URLs

block attacks

``` text
Example:
deny 10.10.10.5;
```

User blocked before application sees request.

### 7. Caching Layer

Suppose API takes:

3 Seconds

Nginx can cache response.

``` text
User1 -> API -> 3 sec
User2 -> Nginx Cache -> 0.01 sec
User3 -> Nginx Cache -> 0.01 sec
```

Huge performance improvement.

### 8. Media/File Serving

Large files:

Images

Videos

PDFs

Downloads

Nginx is extremely efficient.

Better than many applications.

``` text
Example:
```

10000 users downloading PDF

Let Nginx serve it.

Not ASP.NET.

### Why companies love Nginx

One Nginx server can:

Serve Website

Serve Images

Handle HTTPS

Load Balance

Reverse Proxy

Cache Data

Protect Applications

All from one product.

## How it fits in an enterprise architecture

Let's take a real banking-style example.

``` text
Internet
|
```

Firewall

``` text
|
```

Load Balancer

``` text
|
Nginx
|
+--> Authentication Service
+--> Customer Service
+--> Loan Service
+--> Payment Service
+--> Notification Service
|
Database Servers
```

Nginx becomes the traffic controller.

## Why Docker people encounter Nginx so much

Because it solves a Docker limitation.

Containers usually run on:

5000

5001

8080

3000

7000

Users don't want:

``` text
https://company.com:5000
https://company.com:8080
https://company.com:7000
```

They want:

``` text
https://company.com/app1
https://company.com/app2
```

Nginx sits in front:

``` text
Internet
|
Nginx
|
+--> Container A
+--> Container B
+--> Container C
```

So Docker and Nginx became best friends.

## If I had to define Nginx in one sentence

Nginx is a high-performance web server and traffic management platform
that can serve websites, route requests, terminate SSL, balance load,
cache content, protect applications, and act as a gateway between users
and backend services.

The mistake many engineers make is thinking:

``` text
Nginx = Docker reverse proxy
```

That's only one of its uses.

Historically, Nginx was first a web server, then evolved into a
general-purpose traffic controller for web applications. Understanding
that broader role helps make sense of why it's used almost everywhere
from small websites to large enterprise platforms.

These are exactly the right doubts. Let's clear them one by one.

## 1. Are 5000, 3000 default ports?

Not exactly.

These are common defaults used by frameworks.

ASP.NET Core → 5000 (HTTP), 5001 (HTTPS)

Node.js → 3000

React Dev Server → 3000

Angular Dev → 4200

Vue Dev → 5173

But they can run on any port.

For example:

``` text
dotnet app.dll --urls=http://0.0.0.0:7000
```

Now ASP.NET runs on 7000.

## Without Nginx, how do users access?

Suppose your app listens on 5000.

Server IP = 10.10.10.10

App Port = 5000

Users access:

``` text
http://10.10.10.10:5000
```

Notice the port.

## Can browsers only access 80 and 443?

No.

Big misconception.

Browser can access ANY port.

``` text
Examples:
```

``` text
http://localhost:5000
http://localhost:8080
http://localhost:3000
http://localhost:9999
```

all valid.

The reason you mostly see:

80

443

is because they are default ports.

When you type:

``` text
https://google.com
```

browser automatically assumes:

``` text
https://google.com:443
```

When you type:

``` text
http://google.com
```

browser assumes:

``` text
http://google.com:80
```

## 2. What is a Proxy?

Let's understand proxy first.

Normal communication

``` text
You -------------> Google
```

Direct.

### Proxy Communication

You

``` text
|
```

Proxy

``` text
|
```

Google

You talk to proxy.

Proxy talks to Google.

Google replies to proxy.

Proxy replies to you.

### Forward Proxy

This is what most people mean by "proxy".

``` text
Example:
```

Employee

``` text
|
```

Proxy

``` text
|
Internet
```

Used in companies.

Employee

`</span>`{=html}

`</span>`{=html}

Corporate Proxy

/

/

``` text
Internet
```

``` text
Purpose:
```

monitor internet

block websites

logging

filtering

### Why Reverse Proxy?

Because direction is reversed.

### Forward Proxy

Proxy represents CLIENTS.

Users

``` text
|
```

Proxy

``` text
|
```

Google

Google doesn't know actual user.

Sees proxy.

### Reverse Proxy

Proxy represents SERVERS.

Users

``` text
|
Internet
|
```

Reverse Proxy

``` text
|
```

Servers

Users don't know real servers.

Users see proxy.

Servers are hidden.

That's why:

Proxy → client side

Reverse Proxy → server side

### Example

Without reverse proxy:

User

``` text
|
+--> server1:5000
|
+--> server2:5001
|
+--> server3:5002
```

With reverse proxy:

User

``` text
|
```

v

``` text
Nginx
|
+--> server1
|
+--> server2
|
+--> server3
```

User only knows Nginx.

### 3. Multiple apps wanting 80 and 443

Correct.

Let's say:

``` text
GatePass
Workflow
Keycloak
CopraRates
```

All want:

``` text
https://company.com
```

which means:

``` text
Port 443
```

But server says:

Sorry

``` text
Port 443 already occupied.
```

Only one process can bind to:

``` text
0.0.0.0:443
```

at a time.

## So Nginx owns 443

``` text
Internet
|
|
```

443

``` text
|
```

v

``` text
Nginx
```

Applications run internally.

``` text
GatePass   → 5000
Workflow   → 5001
Keycloak   → 8080
CopraRates → 5002
```

``` text
Flow:
```

User opens:

``` text
https://company.com/gatepass
|
```

v

``` text
Nginx :443
```

``` text
|
|
```

proxy_pass

``` text
|
```

v

``` text
GatePass :5000
|
```

v

``` text
Response
|
```

v

``` text
Nginx
|
```

v

User

Nginx acts like a middleman.

## Real Architecture

``` text
Browser
|
| HTTPS 443
|
```

v

``` text
+----------------+
|     Nginx      |
+----------------+
|
+---- /gatepass -----> 5000
|
+---- /workflow -----> 5001
|
+---- /auth ---------> 8080
|
+---- /coprarates ---> 5002
```

This is almost exactly what you're running today.

## 4. Web Server vs Reverse Proxy

This confuses everyone.

Because Nginx can be BOTH.

Imagine a person.

He can work as:

Teacher in morning

Driver in evening

Same person.

Different roles.

Nginx can work as:

Web Server

OR

Reverse Proxy

OR

Both

## Web Server Role

``` text
Config:
server {
root /var/www/html;
}
Request:
GET /index.html
```

Nginx simply finds file:

``` text
/var/www/html/index.html
```

and sends it.

This is WEB SERVER behavior.

``` text
Client
|
Nginx
|
```

HTML File

## Reverse Proxy Role

``` text
Config:
location / {
proxy_pass http://localhost:5000;
}
```

Now Nginx does NOT send file.

It forwards request.

``` text
Client
|
Nginx
|
Application
```

That's reverse proxy behavior.

## Why can't web server execute PHP?

Good question.

Let's simplify.

``` text
File:
```

```{=html}
<?php


```text
echo 100 + 200;
```


?>
```
``` text
Question:
```

Who understands PHP language?

Nginx?

No.

It's just a web server.

Need PHP interpreter.

``` text
PHP Engine
```

``` text
So:
```

``` text
Browser
|
Nginx
|
PHP Engine
|
Output
```

Nginx serves files.

PHP executes code.

Different jobs.

## Static vs Dynamic Content

Static

Already exists.

Stored on disk.

Nginx reads file.

Returns file.

No calculations.

Dynamic

Need calculations.

``` text
Request:
```

Show my salary

Server must:

Read Database

Calculate

Apply Rules

Generate Result

Nginx cannot do this.

Application does it.

``` text
Example:
```

Employee ID = 1001

``` text
Application:
salary = basic + hra + bonus
```

then returns:

``` text
{
```

"salary":50000

``` text
}
```

## Does client receive calculation logic?

Usually NO.

``` text
Example:
Backend:
salary = basic + hra + bonus
```

Browser doesn't see this code.

Browser only receives:

``` text
{
```

"salary":50000

``` text
}
```

Calculation happened on server.

## Frontend vs Backend

Exactly.

``` text
Frontend:
```

HTML

CSS

JavaScript

React

Angular

Vue

Responsible for:

UI

Buttons

Forms

Screens

``` text
Backend:
```

.NET

Java

Node.js

Python

PHP

Go

Responsible for:

Authentication

Database

Business Rules

Calculations

Email

Reports

Workflows

## Final Mental Model

Think of a company office.

``` text
Customer
|
```

Reception (Nginx)

``` text
|
+---- HR Team
|
+---- Finance Team
|
+---- IT Team
```

``` text
Nginx = Receptionist
```

Receives everyone.

Knows where to send them.

Doesn't calculate salary.

Doesn't approve leave.

Doesn't generate reports.

Just routes people to the correct department.

The departments are your .NET, Node.js, Java, PHP applications where the
actual business logic runs.

Perfect. Now we're moving from "using Nginx" to "reading Nginx like
source code."

When I teach junior DevOps engineers, I tell them:

Don't read an nginx.conf file top-to-bottom. Visualize what happens when
a browser sends a request.

Let's do exactly that.

STEP 1 - What actually starts first?

Docker Compose:

``` text
services:
nginx:
image: nginx:1.27-alpine
Meaning:
```

Create a container

Using nginx image

Inside container:

Nginx process starts

``` text
container_name: nginx
```

Docker container name.

So other containers and humans can refer to:

``` text
nginx
```

instead of random container id.

``` text
ports:
```

-   "80:80"

-   "443:443"

Most important line in entire compose.

``` text
Visualize:
```

``` text
Internet
|
|
Server Port 80
Server Port 443
|
|
Docker Container
|
Container Port 80
Container Port 443
```

``` text
Meaning:
```

Request reaches VM:443

``` text
↓
```

Forward to nginx container:443

Without this line:

``` text
Internet
|
VM
```

Request never reaches nginx.

``` text
volumes:
```

-   /opt/nginx/conf.d:/etc/nginx/conf.d:ro

``` text
Meaning:
```

Host files

become visible inside container.

``` text
Visualize:
```

``` text
VM
```

``` text
/opt/nginx/conf.d/appdev.conf
```

``` text
|
|
Container
```

``` text
/etc/nginx/conf.d/appdev.conf
```

Nginx reads this file.

:ro

``` text
means:
```

read only

Container cannot modify host file.

Networks

Most important concept in your setup.

``` text
networks:
```

-   idp-poc-network

-   gatepassmbl-network

-   marico-network

``` text
Visualize:
```

Room-A

------------------------------------------------------------------------

``` text
nginx
```

keycloak

backend

Room-B

------------------------------------------------------------------------

``` text
nginx
```

gatepass

Room-C

------------------------------------------------------------------------

``` text
nginx
```

coprarates

Nginx is connected to every room.

Therefore nginx can talk to everybody.

Without joining a network:

``` text
nginx
```

cannot see

backend

and you'll get:

host not found in upstream

which you've already encountered.

STEP 2

Now request comes.

User enters:

``` text
https://appdev.maricoapps.biz/notification/
```

What happens?

First Server Block Match

Nginx reads:

``` text
server {
listen 443 ssl;
server_name appdev.maricoapps.biz;
}
Meaning:
```

I am responsible for

appdev.maricoapps.biz

on HTTPS

``` text
Visualize:
```

Request arrives

``` text
Host:
```

appdev.maricoapps.biz

``` text
Port:
```

443

Nginx says:

This request belongs to me.

listen 443 ssl

``` text
Breakdown:
```

listen

``` text
means:
```

Wait for traffic

443

``` text
means:
```

HTTPS port

ssl

``` text
means:
```

Use TLS encryption

Without ssl:

Plain text traffic

With ssl:

Encrypted traffic

SSL Certificate Section

ssl_certificate

``` text
Think:
```

My identity card

Browser asks:

Who are you?

Nginx shows certificate.

Browser verifies:

Yes

You really are

appdev.maricoapps.biz

Then connection continues.

Include Statements

Now nginx loads:

``` text
include idp.conf;
include gatepass.conf;
include coprarates.conf;
Think:
```

Copy-Paste these files here

Not technically.

But mentally that's how to read it.

Nginx behaves as if all included files were written inside server block.

Request Evaluation

User requested:

/notification/

Nginx starts searching.

Do I have location matching this URL?

It finds:

location /notification/

and stops searching.

This block wins.

location

``` text
Meaning:
```

If request path starts with this text

execute following instructions

``` text
Request:
```

/notification/getmail

Matches?

YES

because it starts with:

/notification/

proxy_pass

Probably the most important nginx directive.

You wrote:

``` text
proxy_pass http://idp-poc-notification-service:8080/;
Meaning:
```

Forward request there

Visualize.

``` text
Before:
```

``` text
Browser
|
Nginx
```

After proxy_pass runs:

``` text
Browser
|
Nginx
|
```

Notification Service

Nginx becomes courier.

How Does Nginx Find This Container?

idp-poc-notification-service

is not magic.

Docker DNS resolves it.

``` text
Visualize:
```

Container Name

idp-poc-notification-service

``` text
↓
```

172.18.0.25

Internally.

Nginx receives IP.

Connects.

Sends request.

proxy_http_version 1.1

``` text
Normally:
```

Use HTTP 1.0

can create issues with:

keep alive

upgrades

modern applications

``` text
Therefore:
```

proxy_http_version 1.1

``` text
means:
```

Talk modern HTTP

to backend.

Headers Section

These lines confuse everybody initially.

``` text
Think:
```

Extra information attached to request

Like courier slip attached on package.

Host Header

``` text
proxy_set_header Host $host;
```

Request came as:

appdev.maricoapps.biz

Backend normally sees:

idp-poc-notification-service

which is wrong.

So nginx says:

Keep original host.

Backend sees:

appdev.maricoapps.biz

instead.

Many applications need this.

X-Real-IP

``` text
proxy_set_header X-Real-IP $remote_addr;
```

Break it.

``` text
$remote_addr
means:
```

Client IP

``` text
Example:
```

103.45.67.90

Without this:

Backend thinks:

Request came from nginx

because nginx is connecting.

Visualize.

Without header:

User

``` text
|
Nginx
|
Backend
```

Backend sees:

Nginx IP

With header:

User

``` text
|
Nginx
|
Backend
```

Header carries

103.45.67.90

Backend now knows real user IP.

Very useful for:

logging

audits

rate limits

security

X-Forwarded-For

More advanced version.

``` text
Suppose:
```

User

``` text
|
```

Cloudflare

``` text
|
Nginx
|
Backend
```

Now many proxies exist.

Need full path.

Header becomes:

103.45.67.90

20.10.10.10

172.18.0.2

showing journey.

Useful in enterprises.

X-Forwarded-Proto

``` text
proxy_set_header X-Forwarded-Proto $scheme;
$scheme
becomes:
```

http

or

https

Backend can know:

Original request was HTTPS

Very important.

Otherwise app may generate wrong redirects.

``` text
Example:
Wrong:
```

``` text
http://appdev...
```

``` text
Expected:
```

``` text
https://appdev...
```

Redirect Block

``` text
location = /sap {
return 301 /sap/;
}
```

Two concepts.

=

``` text
means:
```

Exact match only

``` text
Only:
```

/sap

matches.

``` text
Not:
```

/sap/test

301

``` text
means:
```

Permanent Redirect

Browser receives:

Go to /sap/

and automatically moves.

Why?

Because application expects:

/sap/

not

/sap

Root Location

location /

This is catch-all.

``` text
Think:
```

If nothing else matches

come here

For your config:

location /

``` text
{
```

proxy_pass http://platform-shell:4199/

``` text
}
means:
```

Unknown request?

Send to platform shell.

``` text
Keycloak Block
```

location \^\~ /keycloak/

Advanced match.

``` text
Meaning:
```

This path is special.

Prioritize it.

Nginx immediately decides:

Everything under

/keycloak/

belongs here.

## Mental Picture Of Whole Architecture

Your actual environment is roughly:

``` text
Internet
|
|
```

HTTPS 443

``` text
|
```

v

``` text
+----------------+
|     NGINX      |
+----------------+
|
+-------------------> platform-shell:4199
|
+-------------------> keycloak:8080
|
+-------------------> idp-poc-backend:8080
|
+-------------------> workflow-api:8080
|
+-------------------> sap-gateway:8080
|
+-------------------> notification-service:8080
|
+-------------------> gatepass
|
+-------------------> coprarates
```

Every request in your company environment follows:

``` text
Browser
↓
```

DNS

``` text
↓
```

appdev.maricoapps.biz

``` text
↓
VM Port 443
↓
```

Docker Port Mapping

``` text
↓
```

Nginx Container

``` text
↓
```

Location Match

``` text
↓
```

Proxy Pass

``` text
↓
```

Backend Container

``` text
↓
Response
↓
Nginx
↓
Browser
```

This is the single most important picture to keep in your head when
reading any Nginx configuration.

Once this flow clicks, every directive becomes much easier because you
can ask:

"What information is Nginx receiving right now?"

"What is Nginx adding or changing?"

"Where is Nginx forwarding the request next?"

That's exactly how experienced DevOps engineers debug Nginx. They
mentally trace the request through this pipeline.

Awesome. These are exactly the questions that make Nginx "click". Let's
go deeper.

## 1. If I type instagram.com, what does Chrome assume?

If you type:

instagram.com

Chrome assumes:

``` text
https://instagram.com
```

Modern browsers try HTTPS first.

``` text
Internally:
```

instagram.com

``` text
↓
```

DNS Lookup

``` text
↓
```

Get Public IP

``` text
↓
```

Connect to IP:443

``` text
Typically:
157.x.x.x:443
```

Then SSL/TLS handshake starts.

If HTTPS fails, some websites may redirect or fall back, but nowadays
almost everything is:

443

## 2. What actually is a Proxy?

Think of a proxy as a:

Middleman

Not necessarily hardware.

Could be:

Software

``` text
Container
Server
```

Cloud Service

``` text
Examples:
```

``` text
Nginx
```

HAProxy

Traefik

Cloudflare

Azure Application Gateway

AWS ALB

All can act as proxies.

### Forward Proxy

Imagine company laptop:

You

``` text
|
```

Corporate Proxy

``` text
|
Internet
```

``` text
Request:
```

Open Facebook

Proxy checks:

Allowed?

If yes:

Open

If no:

Blocked

That's why offices often block:

Facebook

Instagram

Torrent

Gaming sites

## Reverse Proxy

Now switch sides:

User

``` text
|
Nginx
|
Application
```

Nginx represents servers.

User doesn't know:

Backend IP

``` text
Container
```

Port

User only knows:

appdev.maricoapps.biz

## 3. Do applications still need ports when Nginx owns 80 and 443?

### YES

Every network application needs a port.

``` text
Think:
IP = Building
Port = Flat Number
Example:
```

10.10.10.20

is building.

Need apartment number too.

5000

8080

3306

1433

### Docker Case

You asked:

``` text
GatePass and GatePassMBL both use .NET. Can they both use 5000?
```

YES.

Because containers are isolated.

``` text
Container A:
GatePass
```

5000

``` text
Container B:
```

GatePassMBL

5000

No conflict.

Why?

Because internally:

``` text
Container A own network namespace
Container B own network namespace
```

``` text
Think:
```

``` text
House A
```

Room 5000

and

``` text
House B
```

Room 5000

No issue.

## Non-Docker Case

Now same apps directly on VM.

``` text
GatePass
```

GatePassMBL

Both run on VM.

``` text
Now:
```

``` text
GatePass -> 5000
GatePassMBL -> ??
```

Can't use:

5000

again.

Linux says:

Port already in use

Must use:

``` text
GatePass      -> 5000
GatePassMBL   -> 5001
Workflow      -> 5002
```

etc.

Then nginx:

``` text
/gatepass     -> localhost:5000
/gatepassmbl  -> localhost:5001
```

## 4. How does request reach Nginx container?

Let's follow your actual setup.

User enters:

``` text
https://appdev.maricoapps.biz/notification/
```

Step 1

DNS

appdev.maricoapps.biz

resolves to:

``` text
VM Public IP
```

Step 2

Browser connects:

``` text
VM-IP:443
```

Step 3

Linux checks:

Who owns 443?

Docker port mapping says:

``` text
443 -> nginx container 443
```

from your compose:

``` text
ports:
```

-   "443:443"

Linux forwards.

``` text
VM:443
```

``` text
↓
```

``` text
nginx container:443
```

Step 4

Nginx receives request.

``` text
Checks:
```

server_name appdev.maricoapps.biz

Match found.

Step 5

Checks path:

/notification/

``` text
Finds:
```

location /notification/

Step 6

``` text
Executes:
```

proxy_pass http://idp-poc-notification-service:8080/

Step 7

Request forwarded.

``` text
Browser
↓
Nginx
↓
```

Notification Service

Step 8

Response returns.

Notification Service

``` text
↓
Nginx
↓
Browser
```

# 5. A Record, CNAME, TXT?

This is DNS.

Very important.

## A Record

``` text
Maps:
```

Domain

``` text
↓
```

IP

``` text
Example:
```

appdev.maricoapps.biz

``` text
↓
```

10.10.10.15

``` text
Like:
```

Contact Name

``` text
↓
```

Phone Number

## CNAME

``` text
Maps:
```

Name

``` text
↓
```

Another Name

``` text
Example:
```

www.company.com

``` text
↓
```

company.com

## TXT Record

Stores text.

Often used for:

### Domain verification

``` text
Microsoft:
```

Are you owner?

Add TXT record.

Microsoft verifies.

### SPF

Who can send email?

``` text
v=spf1 include:outlook.com
```

### DKIM

Email anti-spoofing.

### DMARC

Email security policy.

## 6. What is inside request header?

Excellent question.

When browser sends request:

``` text
GET /notification/home HTTP/1.1
Host: appdev.maricoapps.biz
User-Agent: Chrome
Accept: /
Cookie: Session123
Referer: ...
```

Headers are metadata.

Not actual page content.

Common headers:

Host

User-Agent

Cookie

Accept

Authorization

Origin

Referer

Content-Type

Content-Length

You can see them:

``` text
Browser:
```

F12

Network Tab

Headers

``` text
Or:
curl -v https://appdev.maricoapps.biz
```

When nginx does:

``` text
proxy_set_header Host $host;
```

it is creating/updating header before forwarding.

``` text
Think:
```

Incoming Request

``` text
↓
```

Modify envelope

``` text
↓
```

Send to backend

## 7. What if application redirects?

Example backend returns:

302 Found

``` text
Location:
```

/notification/home

Nginx simply forwards it.

``` text
Flow:
```

``` text
Backend
↓
```

Redirect /notification/home

``` text
↓
Nginx
↓
Browser
```

Browser makes second request.

Login session?

Still okay.

Because session usually stored:

Cookie

JWT

Server Session

Browser sends cookie again.

``` text
Unless:
```

wrong domain

wrong path

http/https mismatch

cookie secure flag issue

These are common login-loop causes.

## 8. If I type instagram.com:5000 does browser think ASP.NET?

BIG NO.

Port number has nothing to do with technology.

This is one of the biggest misconceptions.

``` text
Port:
```

5000

does NOT mean:

ASP.NET

``` text
Port:
```

3000

does NOT mean:

NodeJS

``` text
Port:
```

8080

does NOT mean:

Java

Ports are just numbers.

``` text
Example:
```

Instagram could run on port 9999

and still be:

Python

Java

Go

Node

.NET

Anything.

When browser accesses:

``` text
instagram.com:5000
```

Browser simply does:

Connect to Instagram IP

``` text
Port 5000
```

That's it.

Browser has no idea:

.NET?

Node?

Java?

PHP?

It doesn't care.

# One Last Very Important Visualization

When you see this:

``` text
ASP.NET App (5000)
Node App (3000)
React App (8080)
```

Do NOT think:

``` text
5000 = ASP.NET
3000 = Node
8080 = React
Think:
```

Application A listening on port 5000

Application B listening on port 3000

Application C listening on port 8080

The ports are just "door numbers".

The technology behind the door is completely independent. That's why in
your environment you can run:

``` text
GatePass .NET      -> 5000
Workflow .NET      -> 8080
CopraRates .NET    -> 9000
```

and all are still .NET applications. The port number does not identify
the technology. It only identifies where the application is listening.

Honestly, you're already beyond the "beginner Nginx" stage.

The fact that you can now read:

``` text
location /notification/ {
proxy_pass http://idp-poc-notification-service:8080/;
}
```

and understand:

``` text
Request
↓
```

Location Match

``` text
↓
```

Backend Container

``` text
↓
Response
```

means you've crossed the biggest learning hurdle.

# What is left to learn in Nginx?

For a DevOps/Application Support engineer like you, I'd learn these in
order:

## Level 1 (You already know 70%)

✅ server

✅ listen

✅ location

✅ proxy_pass

✅ SSL

✅ Docker networking

✅ include

✅ headers

✅ redirects

✅ reverse proxy

## Level 2 (Must Learn)

### Location Matching Priorities

``` text
location =
```

location /

location \~

location

location \^

This causes many production issues.

``` text
Example:
```

location /api/

location /api/v2/

location /

Need to know which one wins.

### Timeouts

Very important.

proxy_connect_timeout

proxy_send_timeout

proxy_read_timeout

``` text
Prevents:
```

504 Gateway Timeout

### Buffers

proxy_buffer_size

proxy_buffers

Useful for:

Large headers

Large JWT tokens

Large cookies

### Upload Limits

``` text
client_max_body_size 100M;
```

Otherwise

413 Request Entity Too Large

### Logging

Access log

access_log

Error log

error_log

Most production debugging starts here.

# What do big production systems usually use?

You asked:

I don't want containers going down to break Nginx.

This is actually the biggest problem in your DEV environment today.

# Problem With Current Setup

``` text
Current:
proxy_pass http://coprarates-webapi;
```

When nginx starts:

Resolve container name

If container is absent:

Nginx startup fails

``` text
Then:
```

Entire nginx fails

And all applications become unavailable.

This is exactly the issue you've hit multiple times.

# Example

``` text
Suppose:
```

``` text
Nginx
GatePass
Workflow
CopraRates
GatePass dies.
```

Nginx startup:

Cannot resolve GatePass

Nginx dies.

``` text
Then:
```

``` text
Workflow unavailable
CopraRates unavailable
```

even though they are healthy.

This is bad architecture.

# Production Approach #1 (Best)

Never connect Nginx directly to container names.

Use upstream blocks.

``` text
upstream gatepass_backend {
server gatepass:5000;
}
Then:
proxy_pass http://gatepass_backend;
```

Cleaner.

Still not enough though.

# Production Approach #2 (Recommended)

Use Docker DNS Resolver.

``` text
resolver 127.0.0.11 valid=30s;
```

Docker built-in DNS.

``` text
Then:
set $backend gatepass:5000;
proxy_pass http://$backend;
```

Nginx resolves dynamically.

Now if container restarts:

Nginx survives

Huge improvement.

# Production Approach #3 (What I recommend for your PROD)

Instead of:

One Nginx

Many Includes

Everything mixed

``` text
Do:
nginx
```

conf.d

``` text
├─ gatepass.conf
├─ workflow.conf
├─ coprarates.conf
├─ keycloak.conf
└─ notification.conf
```

One application.

One config.

One owner.

Easy rollback.

# Production Approach #4

Add default fallback page.

``` text
location / {
return 503;
}
```

instead of weird routing.

# Production Approach #5

Health Checks

``` text
Example:
location /health {
return 200 "UP";
}
```

Monitoring tools check:

/health

# Production Approach #6

Custom Error Pages

Instead of users seeing:

502 Bad Gateway

``` text
Show:
```

Application under maintenance.

Please retry later.

``` text
Example:
error_page 502 503 504 /maintenance.html;
```

# Production Nginx Template I Use

``` text
server {
listen 443 ssl;
server_name appdev.maricoapps.biz;
```

ssl_certificate ...

ssl_certificate_key ...

``` text
client_max_body_size 100M;
proxy_connect_timeout 60s;
proxy_send_timeout    60s;
proxy_read_timeout    60s;
error_page 502 503 504 /maintenance.html;
}
```

This avoids many common production issues.

# Why IIS Felt Easier

What you're experiencing is normal.

IIS hides complexity.

You used to do:

Create Site

Assign Folder

Assign Pool

Done

IIS internally handled:

worker process

routing

application pool

recycling

bindings

certificates

without showing much.

With Nginx you're exposed to everything:

Port

DNS

``` text
Container
```

Network

TLS

Headers

Proxy

Timeouts

Routing

Therefore it feels harder.

# The Reality

After spending months with Nginx, most Linux engineers actually prefer
it because:

Entire server configuration = Few text files

``` text
Backups: tar czf nginx-backup.tar.gz /opt/nginx
Migration:
```

copy folder

``` text
docker compose up -d
```

Done.

# If I were preparing your PROD server today

My checklist would be:

✅ SSL certificates

✅ Nginx container

✅ Separate config per application

✅ Docker networks documented

✅ Health endpoint per app

✅ Custom 502 page

✅ client_max_body_size configured

✅ Timeouts configured

✅ Access logs enabled

✅ Error logs enabled

✅ Dynamic Docker DNS resolution

✅ Monitoring for container health

✅ Backup of /opt/nginx

✅ nginx -t validation before every restart

✅ CI/CD updates config without restarting unrelated applications

That's roughly the difference between a "working Nginx setup" and a
"production-grade Nginx setup". The biggest improvement for your current
environment would be dynamic DNS resolution and isolating app configs,
because that's what's causing your "one broken container breaks Nginx"
pain today.

You're actually thinking like an infrastructure engineer now. These are
exactly the questions people ask when moving from IIS to Linux/Nginx.

# First important correction

This statement is wrong:

".NET default port is 5000, so all .NET applications should use 5000"

No.

A .NET application does not care which port it runs on.

These are all valid:

``` text
GatePass      -> 5000
GatePassMBL   -> 5001
Workflow      -> 8080
Notification  -> 6500
```

They are all still .NET applications.

The port is like a door number.

The technology behind the door has nothing to do with the door number.

# VM Case (No Docker)

Let's say you have:

``` text
GatePass
```

GatePassMBL

running directly on Linux.

### GatePass

``` text
dotnet GatePass.dll --urls=http://0.0.0.0:5000
```

### GatePassMBL

``` text
dotnet GatePassMBL.dll --urls=http://0.0.0.0:5001
```

Perfectly valid.

# Why can't both use 5000?

Because now both applications share the same VM network.

``` text
Think:
```

``` text
VM
├── App1
└── App2
```

Only one process can own:

``` text
0.0.0.0:5000
```

Linux will reject the second one.

Same reason only one person can occupy seat A1 in a theatre.

# What if somebody accesses port directly?

Excellent question.

``` text
Suppose:
```

``` text
GatePass     -> 5000
GatePassMBL  -> 5001
```

and firewall allows those ports.

``` text
Then:
```

``` text
http://server-ip:5000
```

opens GatePass.

``` text
http://server-ip:5001
```

opens GatePassMBL.

Absolutely.

This is why in production we usually do NOT expose them.

``` text
Instead:
```

``` text
Internet
|
```

443

``` text
|
Nginx
|
+--> 5000
+--> 5001
```

``` text
Firewall:
```

ALLOW 80

ALLOW 443

BLOCK 5000

BLOCK 5001

BLOCK 5002

BLOCK 8080

Now users can only reach:

``` text
https://appdev.maricoapps.biz/gatepass
```

and cannot directly access:

``` text
http://server:5000
```

# This is actually one of Nginx's biggest security benefits

Without Nginx:

5000 exposed

5001 exposed

5002 exposed

8080 exposed

Many attack surfaces.

With Nginx:

80 exposed

443 exposed

Everything else private.

Much safer.

# Now let's compare with Docker

You said:

In docker we only have to open 80 and 443 right?

Typically YES.

For example:

``` text
gatepass:
```

No ports:

``` text
ports:
```

defined.

``` text
Then:
```

``` text
GatePass reachable only inside Docker network.
```

Not from internet.

``` text
Example:
gatepass:
expose:
```

-   5000

or even nothing at all.

Internal communication works.

``` text
Nginx:
proxy_pass http://gatepass:5000;
```

works.

Internet cannot see it.

``` text
Architecture:
```

``` text
Internet
|
|
```

443

``` text
|
```

v

``` text
+-------------+
|   NGINX     |
+-------------+
|
+--> gatepass:5000
|
+--> gatepassmbl:5000
|
+--> workflow:8080
|
+--> keycloak:8080
```

Only Nginx exposed.

# This is why containers feel cleaner

You experienced IIS.

In IIS example:

``` text
Site1 -> 5000
Site2 -> 5001
Site3 -> 5002
```

Potentially visible.

Docker allows:

``` text
Container A -> 5000
Container B -> 5000
Container C -> 5000
```

because each container has its own mini-network.

Very elegant.

# Let's address your biggest confusion

You said:

If I expect .NET on 5000 and I go to :5000, should .NET appear?

No.

The browser doesn't know .NET exists.

Browser only does:

Connect IP

Connect Port

Send HTTP Request

That's it.

``` text
Example:
server:5000
```

could be:

.NET

NodeJS

Python

Java

PHP

``` text
Nginx
```

MQTT

Custom software

Browser has no clue.

``` text
Think:
Port = house address
Technology = person inside house
```

When you knock:

5000

you don't know who lives there.

Only that someone is listening.

# How production teams usually configure it

For your PROD server, ideal architecture looks like:

Azure NSG / Firewall

``` text
Allow:
```

80

443

``` text
Block:
```

Everything Else

``` text
Docker:
```

``` text
GatePass       5000
```

GatePassMBL 5000

``` text
Workflow       8080
Keycloak       8080
```

Notification 8080

Internal only.

``` text
Nginx:
```

``` text
/gatepass     -> gatepass:5000
/gatepassmbl  -> gatepassmbl:5000
/workflow     -> workflow:8080
/keycloak     -> keycloak:8080
```

User sees only:

``` text
https://appdev.maricoapps.biz/gatepass
https://appdev.maricoapps.biz/gatepassmbl
https://appdev.maricoapps.biz/workflow
```

and has absolutely no idea:

which container

which port

which technology

which server

is serving the application.

That's actually the goal of a reverse proxy: hide the backend
implementation and expose only a clean public URL.

------------------------------------------------------------------------

## Appendix A --- Companion source text (preserved)

This appendix retains the supplied companion text in its original order,
including the initial question list, personal learning prompts,
environment paths, Docker Compose details, Nginx configuration, and the
request for line-by-line explanations. It is included to preserve exact
source wording and code.

``` text
================================================================
Questions

What is Nginx?
Why do we need Nginx?

use cases:
reverse proxy
ssl termination
load balancer
static website hosting
url routing

nginx Architecture
nginx config structure


what problem did nginx solve?
What is a Web Server?
Where is Nginx used besides containers?
Why Docker people encounter Nginx so much
Nginx in one sentence


Are 5000, 3000 default ports?
Without Nginx, how do users access?
Can browsers only access 80 and 443?


==========================================================

Are 5000, 3000 default ports?
Without Nginx, how do users access?
Can browsers only access 80 and 443?

2. What is a Proxy?
Forward Proxy & Reverse Proxy

Multiple apps wanting 80 and 443
Web Server vs Reverse Proxy
Static vs Dynamic Content
Does client receive calculation logic?

Frontend vs Backend 


==========================/ BASICS  /=========================

1st. query

nginx 
i want to learn nginx 
what is nginx
why is nginx
architecture
how to use it
where to use it
practical implemtation - 
production in big gaints how they maintain the file
and no mistakes occur in their site


2nd. query
apart from what we have learned 
treat my question as i want to learn nginx
if you dont know that i worked on its
coz i want to understand how we are working on it
actually, i just know how to work with containers
but its not only meant for container it may server other purpose
i want to know that too


===============================================
Doubts:
1. 
    +---- ASP.NET App (5000)
    |
    +---- Node App (3000)
    |
    +---- React App (8080)
    
these are the technologies default port???
.net has 5000
node app has 3000?
without nginx
users request directly on these ports?
or either
they just request on 443 & 80 port?
browsers only capable of requesting 443 and 80 right when requiring websites?

2. 
reverse proxies, SSL what is this?
i dont understand why its called reverse proxy 
sense??
what is proxy?


3. 
my server host multiple applications
all applications wants to be heard on 443 and 80 
but on a server we can only host only application on this port
so, we have nginx which listens on 443 & 80 port?
and routes the request to all the appplications
like receivng request and responding through these ports?

can you show me an architectural flow of this happening?

4. 
web server vs reverse proxy
whats the diff??
web servers recievers request and sends file back
why its not able to send php files??
web and application are diff?

what i understood is just
web serever handles 1 application?
web servers has specific location defined 
from this location, files are shared every file
is shared as 
GET /index.html
GET /kickass.cs inside this mentioned location?
server {
    listen 80;
    root /var/www/html;
}


reverse proxy handles multiple applications??
we config like in my config 
where all applications are present? 
its my understanding
i maybe wrong but why?
said this "Now Nginx couldn't process business logic."
maybe like this?
web server is static files?
business logic codes are written in php .net 
so request goes here only calculation happens??
and only output is passed?? or we pass entire calculation logic to client
and in client machine logic is happened??

so, frontend is just htl,css, javascript -- angular?
backend is logical application code


===================#now. - query==================================


3rd. query: 
Youtube Video Architecture Notes Doubts
Not Possible in Company Laptop!!!!!!!!
AI is not allowed cant create notes 
and haath se nhi banane wala meh


=================Doubts 2==============================

1. 
if i type instagram.com or any linkedin.in 
what chrome assumes?? 

2. what is a proxy like a device or what???

forward proxy is for companies or normal firewall?
which stops or gives access to the sites allowed 

reverse proxy means client asking for application
but from nginx and nginx is reverse proxy here


3. when nginx is bind to 80 & 443
what about other applications do they really need to be binded to a port? 
case1: 
with docker ofc yes since using ports only inside container we can access the application
so supppose 2 applications gatepass and gatepassmbl uses .nettheir own container can use port 5000 sepeartely no vm port used

case2: vm has multiple applications no docker 
i dont know how this setup works but same applications
they need to use vm port now? to access the application 
and now which application gatepass and gatepassmbl which uses same .net will get a chance to use port 5000?


4. 
Journey of request 
https://appdev.maricoapps.biz/notification/
reaching to my nginx container??????


5. 
Understanding of all these certificates
a b class
txt record


6. 
    proxy_set_header Host $host;
i see in location block its been used many times
it means request contains header data and that data we extracting the info which we rquire??
so can i see what more kind of data is there?? 


7. 
what about redirection urls
stored 
https://appdev.maricoapps.biz/notification/home
and our nginx fails to move to that page?? 
even if login session is maintained??

8.

All Technologies are assigned their default port right?
if i do instagram.com
it assumes it as 443 https
if i do instagram.com:5000, 
it assumes as asp.netapp logical
then what does it actually do goes to .net page??


    +---- ASP.NET App (5000)
    |
    +---- Node App (3000)
    |
    +---- React App (8080)
    
    
==============================================================


now tell me is there anything which is left for me 
to study in nginx?? 
also can u tell me a config structrue 
where even if containers are down 
it wont break the entire containers present in my production server 
this is the biggest problem right now 
i am facing also iis used to be best for deployment 
i used to cerate just the appplication give physical path 
and assgn user thats itbut heer 502 error bad gateway and 
many more config i feel as a fersher i dont know 
and i dont want the users to feel the issue 
so i want all the config that a production serevr nginx uses to be used 
    
    
===============================================================

in this VM case:
/gatepass     -> localhost:5000
/gatepassmbl  -> localhost:5001
where both have .net and its default port is 5000
giving gatepassmbl .net application 5001 is wrong??
and even if it just meant to be routed by nginx
what if someone access here
url with port 5000 and 5001 
gatepass & gatepassmbl .net applications would be visible right??
so, what i think is 
appdev.maricoapps.biz/gatepassmbl/
appdev.maricoapps.biz/gatepass/
accessing both the applications are fine with url name
but, when we want to access it directly from port 
then it may give someone issue 
like i expect .net to be on 5000 but only 1 application can be there right
and this is vm case we are saying no docker so this port should be openend directly to the world??
for accessing the .net 5000 and 5001
more ports are opened in a way

in docker we only have to open 1 port right???thats 443 and 80 and all other ports aer of containers 
less risky??? 


=========================Advance Topic=============================

Basic Web Server
Reverse Proxy
Server Blocks
Location Blocks
Proxy Pass
SSL Certificates
Docker Networking
Load Balancing
Caching
WebSockets 
Security Headers
Rate Limitings

===================
Youtube Video's
===================
1. How Web Sockets work | System Design Interview Basics
https://youtu.be/pnj3Jbho5Ck?si=Js3vIARUtNRxzEsK
how websockets are better than pooling and long polling

2. How Web Sockets work | Deep Dive
https://youtu.be/G0_e02DdH7I?si=NXATc1zTYw8d_hD8

3. Proxy vs Reverse Proxy (Real-world Examples)
https://youtu.be/4NB0NDtOwIQ?si=rEqXoyRnS9KsClgW


==========================8 - 8.15 hard line============================

Architecture - Youtube video notes


implementation has some flaws
you also count and make me aware of some of the flaws
uptil i now, 1 portal down all portals are down - 
all portals are 502 since, nginx is restarting coz of "coprarates container not upstream issue"


====================================================
                        CODES
====================================================

root@MILAZVMGRFNA:/opt/nginx# ls
conf.d  docker-compose.yaml  nginx-beforedestroy

root@MILAZVMGRFNA:/opt/nginx# cat docker-compose.yaml
services:
  nginx:
    image: nginx:1.27-alpine
    container_name: nginx

    ports:
      - "80:80"
      - "443:443"

    volumes:
      - /opt/nginx/conf.d:/etc/nginx/conf.d:ro
      - /etc/ssl/ssl26:/etc/ssl/ssl26:ro

    networks:
      - idp-poc-network
      - gatepassmbl-network
      - marico-network
      - coprarates-network

    restart: unless-stopped

    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider https://127.0.0.1/coprarates/ --no-check-certificate || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s

networks:

  idp-poc-network:
    external: true
    name: idp-poc-network

  gatepassmbl-network:
    external: true
    name: gatepassmbl-network

  marico-network:
    external: true
    name: marico-network

  coprarates-network:
    external: true
    name: coprarates-network
    
    
    
    
root@MILAZVMGRFNA:/opt/nginx# cd conf.d/
root@MILAZVMGRFNA:/opt/nginx/conf.d# l
appdev.conf  asp-modeernization.conf.bkp  includes/


root@MILAZVMGRFNA:/opt/nginx/conf.d# cat appdev.conf
server {
    listen 80;
    server_name appdev.maricoapps.biz;

    client_header_buffer_size 32k;
    large_client_header_buffers 8 64k;

    #include /etc/nginx/conf.d/includes/common.conf;
    # include /etc/nginx/conf.d/includes/uat-idp.conf;
    include /etc/nginx/conf.d/includes/coprarates.conf;
    #include /etc/nginx/conf.d/includes/aspmbl.conf;
    include /etc/nginx/conf.d/includes/gatepassmbl.conf;
    include /etc/nginx/conf.d/includes/gatepass.conf;
}

server {
    listen 443 ssl;
    server_name appdev.maricoapps.biz;

    client_header_buffer_size 32k;
    large_client_header_buffers 8 64k;

    ssl_certificate /etc/ssl/ssl26/fullchain.crt;
    ssl_certificate_key /etc/ssl/ssl26/private.key;

    # include /etc/nginx/conf.d/includes/common.conf;
    include /etc/nginx/conf.d/includes/idp.conf;
    # include /etc/nginx/conf.d/includes/uat-idp.conf;
    include /etc/nginx/conf.d/includes/coprarates.conf;
     #include /etc/nginx/conf.d/includes/aspmbl.conf;
    include /etc/nginx/conf.d/includes/gatepassmbl.conf;
    include /etc/nginx/conf.d/includes/gatepass.conf;

}


root@MILAZVMGRFNA:/opt/nginx/conf.d# cd includes/
root@MILAZVMGRFNA:/opt/nginx/conf.d/includes# l
aspmbl.conf  common.conf.bak  coprarates.conf  gatepass.conf  gatepassmbl.conf  idp.conf  uat-idp.conf  writeoff.conf


root@MILAZVMGRFNA:/opt/nginx/conf.d/includes# cat idp.conf
location = /keycloak {
    return 301 /keycloak/;
}

location /asp/backend/ {
        #    proxy_pass http://backend:8080
    proxy_pass http://idp-poc-backend:8080/;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /asp/backend;
}

location ^~ /keycloak/ {
    proxy_pass http://keycloak:8080;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_set_header X-Forwarded-Prefix /keycloak;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}

location /api/ {
    proxy_pass http://idp-poc-backend:8080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location = /asp {
  return 301 /asp/;
}

location /asp/ {
  proxy_pass http://asp-modernization-frontend-asp-portal-1:4203/;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
}

location / {
  proxy_pass http://platform-shell:4199/;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
}

location /workflow/ {
    proxy_pass http://workflowbackend-workflow-api-1:8080/;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location = /sap {
    return 301 /sap/;
}

location /sap/ {
    proxy_pass http://sap-services-sap-bapi-gateway-1:8080/;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location = /notification {
    return 301 /notification/;
}

location /notification/ {
    proxy_pass http://idp-poc-notification-service:8080/;
    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}


Entire Structure & code which 
I am following,
What i require is teach me whats happening in this code base

i want to learn each syntax meaning
each word meaning line by line

location /notification/ {
proxy_set_header X-Real-IP $remote_addr;
syntax break and its explanation
why we using this purpose of it
at total please dont repeat what you explained 
bcoz there are many blocks which same lines gets repeated 
just explain everything what you know why we written that line
i want to understand that line meaning dont repeat that line again once explained
explain each line to me 
also what is actually happening in architectural view 
also try to explain so i can visualize in m mind that this line triggered this thing and so and so
```
