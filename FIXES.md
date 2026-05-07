# FIXES.md

Document every issue you find and fix in this file.

---

## Fix 1: [Improved service-a docker file configuration ]

**What was wrong:**
container ran as root user
use larger base image
coppy all app files befor dependency installation 

**Why it is a problem:**
ran as root user create security risk for production
large image consume more resources and takes time in build images and run container
It can increase image build time 

**How I fixed it:**

replaced python:3.11 with lightweight python:3.11-slim
Added non-root container user
Optimized Docker layer caching by copying requirements.txt first

**What could go wrong if left unfixed:**
Container would remain less secure, less efficient, and less reliable in production-like environments.
---

## Fix 2: [Improved service-b docker file configuration ]

**What was wrong:**
container ran as root user
use larger base image
coppy all app files befor dependency installation 

**Why it is a problem:**
ran as root user create security risk for production
large image consume more resources and takes time in build images and run container
It can increase image build time 

**How I fixed it:**

replaced node:18 with lightweight node:18:alpine
Added non-root container user
Optimized dependency caching using package.json

**What could go wrong if left unfixed:**

Container would remain less secure, less efficient, and less reliable in production-like environments.

## Fix 3: [Improved docker-compose file]

**What was wrong:**
 incorrect inter-container communication using "localhost"
 missing application readiness validation
 hardcoded credentials 
 missing restart policies 

**Why it is a problem:**
Inside docker containers: "localhost" refers to the current container itself rather than another service container.

Additionally, service-b could start before service-a became fully ready.

**How I fixed it:**

Updated Service-B to use docker compose internal DNS
added .env file to store secrets 
Added healthcheck to service-a
Added restart policies to both services

**What could go wrong if left unfixed:**

Service-B would fail to connect to service-a.
Without health checks and restart policies, services could become unresponsive without automatic recovery.
Hardcoded credentials could expose sensitive information.

## Self-initiated Improvements

### Improvement 1:
Added .dockerignore files for both services to exclude unnecessary files such as:
.env

Replaced hardcoded credentials with .env  

### Improvement 2:

Added health checks to both services to ensure they are running properly and can recover from failures.
