# Startup DevOps & Infrastructure v2.0

## Document Information

| Field | Value |
|---|---|
| Version | 2.0 |
| Owner | Infrastructure Architect |
| Status | Draft |
| Classification | Technical -- Infrastructure |
| Dependencies | All Prior Phases v2.0 (Business | Product | Domain | Enterprise | API | Frontend | Backend | Database) |

## Document Purpose

Architecture must be enterprise-grade. Infrastructure must be startup-grade. This document defines Triangle Black's infrastructure strategy -- starting lean, scaling when justified by actual demand, not anticipated demand. Every infrastructure component must answer: "Do we need this TODAY to serve our current clients?"

The original v1.0 infrastructure document designed for a company with 50+ engineers, dedicated SRE team, and multi-region failover requirements. Triangle Black is not that company today. Triangle Black is a startup building an operational engineering platform for the hospitality industry in Egypt and the Middle East. The platform must be designed to handle enterprise-scale workloads eventually, but the infrastructure bill must reflect the current reality: a small team, early clients, and every Egyptian pound or dollar of monthly spend is precious runway.

This document is the infrastructure equivalent of the product strategy: ship what matters first, measure the result, and invest in scaling infrastructure only when the data demands it. The architecture patterns chosen in the Enterprise Architecture, Backend Architecture, and Database Architecture documents are all designed to be compatible with future scaling. The infrastructure simply delays the cost of that scaling until the revenue justifies it.

---

## Infrastructure Philosophy

### The Startup Principle

Enterprise architecture and startup infrastructure are not in conflict. They are two different concerns that operate on different timelines. Enterprise architecture defines how the system is designed -- its boundaries, its patterns, its interfaces. Startup infrastructure defines how the system is operated and paid for today. A well-architected system can run on a single server. A poorly architected system cannot be saved by Kubernetes.

Triangle Black's architecture is designed for scale. Its V1 infrastructure is designed for survival. The distinction matters because premature infrastructure investment is one of the most common ways startups burn through capital without generating revenue. Every dollar spent on a Redis cluster before a single hotel client has complained about page load times is a dollar not spent on sales, product development, or extending runway.

The principle is simple: build the system so that adding Redis, Kafka, Elasticsearch, or Kubernetes is a configuration change, not an architectural rewrite. Then delay those changes until the metrics prove they are necessary. This is not being cheap. This is being disciplined.

### Cost Discipline

Infrastructure costs are not abstract line items. They are runway. A startup with $50,000 in monthly infrastructure costs needs significantly more revenue to break even than one spending $30. Triangle Black operates in a market where enterprise software sales cycles are measured in months, not days. Every dollar of infrastructure spend must be earning its place on the balance sheet.

The phased cost targets below are not aspirational. They are budget constraints. If V1 costs exceed $40/month, the infrastructure design has failed, not the budget. The goal is not to spend as little as possible. The goal is to spend exactly what the current client base requires and not one dollar more.

| Phase | Monthly Target | Trigger |
|---|---|---|
| V1 | $25-40/month | Months 1-6, initial client onboarding |
| V2 | $100-200/month | When justified by client count and load metrics |
| V3 | $500-1,000/month | When justified by operational scale |

### The Deferred Complexity Principle

Every infrastructure component that is deferred comes with a migration cost. Adding Redis later means refactoring caching logic. Adding a message queue later means refactoring synchronous flows to asynchronous ones. Adding Elasticsearch later means building an indexing pipeline. These costs are real and acknowledged.

However, the cost of running unused infrastructure is also real and often higher. A Redis instance that serves 50 cache entries per hour is a waste of memory, a waste of operational attention, and a waste of money. The migration cost of adding Redis when it is actually needed is a one-time engineering effort. The cost of running Redis unnecessarily is a recurring monthly charge that compounds for as long as it remains unjustified.

The architecture mitigates migration costs by using patterns that are queue-compatible, cache-compatible, and search-compatible from day one. CQRS separation means adding a read-side cache is a layer, not a rewrite. Schema-per-tenant isolation means adding horizontal database scaling is a connection string change, not a data migration. Event-driven domain logic means adding a message queue is replacing a direct method call with a published event, not redesigning the domain.

### What v1.0 Got Wrong

The original v1.0 DevOps document specified the following infrastructure for day one: Redis cluster with Sentinel HA, Prometheus and Grafana monitoring stack with Loki log aggregation and Tempo tracing, Elasticsearch for search, Kubernetes with Helm charts, HashiCorp Vault for secrets management, multiple worker containers for separate queue types, Docker Swarm with overlay networks, read database replicas, and a dedicated staging environment mirroring production. This is the infrastructure of a company processing millions of requests per day. Triangle Black will not process millions of requests per day in months one through six. Planning for that scale on day one is not prudent engineering; it is cargo-cult infrastructure.

---

## Phase 1 Infrastructure (V1 -- Months 1-6)

### What We Run

The V1 infrastructure runs on a single virtual private server. This is not a limitation. This is a deliberate choice. A single VPS running Docker Compose can serve dozens of concurrent users, handle database queries for a multi-tenant SaaS application, and serve static assets through a CDN edge. The hospitality engineering industry does not have Black Friday traffic spikes. The load pattern is business-hours usage by a small number of hotel engineering teams reviewing work orders, checking dashboards, and approving quotations.

| Component | Specification | Purpose |
|---|---|---|
| VPS | Ubuntu 22.04 LTS, 4 cores, 8GB RAM, 100GB SSD | Primary and only server |
| Docker + Docker Compose | Latest stable | Containerization and orchestration |
| Nginx | 1.25+ Alpine | Reverse proxy, SSL termination, static files |
| PostgreSQL 16 | Single instance, schema-per-tenant | Primary database |
| Next.js | SSR + static export for public site | Frontend application server |
| NestJS | Application server with Prisma ORM | Backend API |
| Prisma | ORM + migration engine | Database schema management |
| Cloudflare Free Plan | DNS, CDN, WAF, DDoS protection | Edge security and performance |
| Let's Encrypt | Free SSL certificates via Certbot | TLS encryption |
| GitHub Free + Actions | CI/CD | Source control and deployment |
| Resend Free Tier | Transactional email | Email delivery |
| UptimeRobot Free Tier | Uptime monitoring | Availability tracking |

Estimated monthly cost: approximately $20 for the VPS (Hetzner or DigitalOcean), approximately $1 for domain registration amortized monthly, and $0 for everything else on free tiers. Total: approximately $21/month, well within the $25-40 target.

### What We Do NOT Run in V1

Each item below was present in the v1.0 document. Each is deliberately excluded from V1. The justification is not "we do not need this." The justification is "we do not need this TODAY to serve our current clients." The architecture supports all of these additions. The infrastructure defers them.

**No Redis.** PostgreSQL handles caching adequately at V1 scale. For session storage, NestJS can use cookie-based sessions or database-backed sessions. For query caching, PostgreSQL's own buffer pool and query plan caching are sufficient. The application should be written as if a cache layer exists -- abstract cache access behind an interface -- but the implementation for V1 is a no-op cache or an in-process LRU cache. When average API response time exceeds 500ms for three consecutive days of business-hours traffic, Redis becomes a V2 addition, not a V1 requirement.

**No Kafka or RabbitMQ.** The v1.0 document specified five separate worker containers for notification delivery, webhook delivery, report generation, AI processing, and scheduled tasks. In V1, there are no webhooks to deliver, no AI processing queues to manage, and report generation is a synchronous operation that takes seconds, not minutes. Email notifications can be sent synchronously or queued in a simple database table with a cron-based processor. The architecture uses domain events internally, but those events are dispatched synchronously within the same request. When asynchronous processing becomes a measurable bottleneck -- defined as request latency exceeding 2 seconds due to embedded processing -- a message queue becomes justified.

**No Elasticsearch.** PostgreSQL 16 full-text search with GIN indexes is more than sufficient for the data volumes in V1. The number of work orders, quotations, and projects across all tenants in months one through six will not exceed tens of thousands of records. PostgreSQL full-text search handles this volume with sub-100ms query times. When search queries consistently exceed 500ms or tenants require advanced search features like faceted filtering, autocomplete suggestions, or relevance tuning that PostgreSQL cannot provide, Elasticsearch becomes a V3 consideration.

**No Prometheus, Grafana, Loki, or Tempo.** The v1.0 document specified a complete observability stack with metrics, dashboards, log aggregation, and distributed tracing. In V1, the monitoring approach is application health endpoints, stdout logging with logrotate, and UptimeRobot for availability checks. The NestJS application exposes a `/health` endpoint that checks database connectivity and returns service status. Application logs are written to stdout, captured by Docker, rotated by logrotate, and can be inspected with standard Unix tools. When manual log checking becomes unsustainable -- defined as more than 30 minutes per day spent investigating production issues -- a monitoring dashboard becomes a V2 addition.

**No Kubernetes.** Docker Compose manages five containers on a single server. There is no orchestration complexity that Kubernetes would simplify. There are no auto-scaling requirements because there is only one server. There are no rolling deployment requirements that cannot be handled by `docker compose up --detach --build`. The operational overhead of running Kubernetes on a single node exceeds the operational overhead of running Docker Compose by an order of magnitude. When managing containers across multiple servers becomes a manual burden -- defined as more than one server running production traffic -- container orchestration becomes a V3 consideration.

**No Object Storage (S3).** File uploads in V1 are stored on the local server disk and served through Nginx. The total file storage in months one through six will not exceed a few gigabytes of quotation PDFs, site survey photos, and equipment documentation. The 100GB SSD on the VPS is more than adequate. When total file storage exceeds 50GB or the operational cost of managing disk-based file serving becomes measurable, S3-compatible object storage becomes a V2 addition.

**No Message Queue.** All processing in V1 is synchronous. A client submits a quotation, the system generates a PDF, and returns the result in the same request cycle. A project manager assigns a work order, the system sends an email notification, and the request completes. There is no long-running processing that requires decoupling. When request processing time is impacted by embedded side effects -- measured by API latency exceeding acceptable thresholds -- a message queue becomes a V2 or V3 addition.

**No Monitoring Platform.** The monitoring approach in V1 is intentionally minimal: a health endpoint, an uptime monitor, application logs, and database logs. There are no custom dashboards, no alert rules, no incident management integrations. When the team spends more time investigating issues than building features, the investment in a monitoring platform is justified.

**No CI/CD Beyond GitHub Actions.** The v1.0 document specified SBOM generation, Cosign image signing, Trivy vulnerability scanning, and supply chain security attestation. In V1, the CI pipeline is lint, test, build, deploy. Security scanning is `npm audit` in the CI pipeline. Container images are built and pushed to GitHub Container Registry with git-SHA tags. There is no image signing, no SBOM, no supply chain attestation. When compliance requirements demand these capabilities -- driven by client contractual obligations, not internal preference -- they become additions.

**No Load Balancer.** There is one server. There is nothing to balance. Nginx on the same server routes traffic to the frontend and backend containers. When a second server is added in V2, Nginx on each server can proxy to containers on that server, and Cloudflare's load balancing (paid tier) or a simple Nginx reverse proxy on a dedicated load balancer node can distribute traffic.

**No Staging Environment.** The v1.0 document specified a production-identical staging environment with anonymized data. In V1, development happens locally with Docker Compose. The production environment is the only remote environment. Testing is done through the CI pipeline and manual verification against a local development environment seeded with test data. When the cost of a production bug exceeds the cost of maintaining a staging environment -- measured by the frequency and severity of production incidents -- a staging environment becomes a V2 addition.

**No Dedicated Database Server.** PostgreSQL runs as a Docker container on the same VPS as the application. With 8GB of RAM, PostgreSQL can be allocated 4GB of shared buffers and still leave adequate memory for the application containers. The schema-per-tenant isolation pattern means database contention between tenants is managed at the PostgreSQL connection and query level, not at the infrastructure level. When database performance becomes the bottleneck -- measured by query latency, connection pool exhaustion, or I/O wait -- a dedicated database server or managed database service becomes a V2 or V3 addition.

**No Secrets Manager.** The v1.0 document specified HashiCorp Vault with sidecar injection. In V1, secrets are stored in environment variables on the server, loaded from a `.env` file that is not committed to version control. The `.env` file is managed directly on the server, permissions are restricted to the deployment user, and the file is never transmitted over unencrypted channels. This is not ideal for enterprise security, but it is appropriate for a startup with one server and a small team. When secrets rotation, audit logging, or multi-environment secret management becomes a requirement, a secrets manager becomes a V3 addition.

### Docker Compose Architecture

The V1 Docker Compose file defines five services. This is the complete production infrastructure. There are no additional services, no sidecar containers, no init containers. Five containers running on one server, managed by Docker Compose.

```
services:
  tb-frontend:
    build:
      context: ./frontend
      target: production
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=https://api.triangleblack.com
      - NODE_ENV=production
    restart: unless-stopped
    networks:
      - tb-internal
    depends_on:
      tb-backend:
        condition: service_healthy

  tb-backend:
    build:
      context: ./backend
      target: production
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://tb:${DB_PASSWORD}@tb-database:5432/triangleblack
      - JWT_SECRET=${JWT_SECRET}
      - FRONTEND_URL=https://app.triangleblack.com
    restart: unless-stopped
    networks:
      - tb-internal
    depends_on:
      tb-database:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:3001/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  tb-database:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=tb
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=triangleblack
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    restart: unless-stopped
    networks:
      - tb-internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U tb -d triangleblack"]
      interval: 10s
      timeout: 5s
      retries: 5

  tb-nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - certbot_etc:/etc/letsencrypt:ro
      - certbot_var:/var/lib/letsencrypt
      - nginx_logs:/var/log/nginx
    restart: unless-stopped
    networks:
      - tb-internal
    depends_on:
      - tb-frontend
      - tb-backend

  tb-backup:
    build:
      context: ./backup
    environment:
      - DATABASE_URL=postgresql://tb:${DB_PASSWORD}@tb-database:5432/triangleblack
      - BACKUP_RETENTION_DAYS=30
    volumes:
      - backup_data:/backups
    restart: unless-stopped
    networks:
      - tb-internal
    depends_on:
      tb-database:
        condition: service_healthy

volumes:
  postgres_data:
  certbot_etc:
  certbot_var:
  nginx_logs:
  backup_data:

networks:
  tb-internal:
    driver: bridge
```

**Key design decisions for the Docker Compose architecture:**

The database port is bound to `127.0.0.1` only, meaning PostgreSQL is not accessible from the public internet. Only containers on the `tb-internal` Docker network and local SSH tunnel connections can reach the database. This is a simple but effective security measure that requires no additional infrastructure.

The backup container runs as a separate service with its own cron-based schedule. This separation means backup logic is isolated from the application logic and can be updated or replaced independently. The backup container mounts the same Docker network as the database and connects directly for `pg_dump` operations.

Nginx serves as the single entry point for all traffic. It terminates SSL, routes requests to the frontend or backend based on the URL path or hostname, and serves static assets directly. In V1, Nginx also handles the Certbot SSL certificate challenge by sharing the Let's Encrypt certificate volumes.

The frontend and backend containers are both built with multi-stage Dockerfiles. The production target of each Dockerfile includes only the compiled artifacts and production dependencies. No TypeScript compiler, no test frameworks, no development tools are present in the production images. This reduces image size to approximately 200MB for the frontend and 250MB for the backend.

### Nginx Configuration (V1)

Nginx in V1 serves as a reverse proxy with SSL termination, not as a load balancer. There is only one upstream for each service because there is only one instance of each service.

```
upstream tb_backend {
    server tb-backend:3001;
}

upstream tb_frontend {
    server tb-frontend:3000;
}

server {
    listen 80;
    server_name app.triangleblack.com api.triangleblack.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.triangleblack.com;

    ssl_certificate /etc/letsencrypt/live/api.triangleblack.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.triangleblack.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    client_max_body_size 50m;

    location / {
        proxy_pass http://tb_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }

    location /health {
        proxy_pass http://tb_backend;
        access_log off;
    }
}

server {
    listen 443 ssl http2;
    server_name app.triangleblack.com;

    ssl_certificate /etc/letsencrypt/live/app.triangleblack.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.triangleblack.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://tb_frontend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The security headers that were extensively defined in v1.0 are simplified for V1. The critical headers -- HSTS, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy -- are included. The full Content-Security-Policy with nonce-based script-src is deferred to V2 when the frontend matures and the specific CSP requirements are understood through actual usage rather than theoretical configuration.

Rate limiting in V1 is handled primarily by Cloudflare's free tier. Nginx provides a secondary rate limit on the authentication endpoint to prevent brute-force attacks. The comprehensive per-tenant rate limiting defined in v1.0 is not needed in V1 because the number of tenants is small and Cloudflare's global rate limiting provides adequate protection.

### CI/CD Pipeline (GitHub Actions)

The V1 CI/CD pipeline has three workflows: continuous integration on pull requests, build and deploy on merge to main, and a manual production deployment trigger. This is the minimum viable CI/CD pipeline. It ensures code quality before merge, builds tested artifacts, and deploys them to production in a repeatable process.

**Workflow 1: CI on Pull Requests (.github/workflows/ci.yml)**

Triggered on every pull request to main and every push to main. Runs lint, type checking, unit tests, and a build verification. Integration tests that require a database run against a PostgreSQL service container provided by GitHub Actions. There is no staging deployment. There is no security scanning beyond `npm audit`. There is no image building on PRs.

Jobs run in parallel where possible. Lint and type check take approximately 2 minutes. Unit tests take approximately 3 minutes. Build verification takes approximately 2 minutes. The total CI pipeline completes in under 5 minutes for most changes, providing fast feedback to developers.

**Workflow 2: Build and Deploy (.github/workflows/deploy.yml)**

Triggered on push to main (after PR merge). Builds Docker images for frontend, backend, and nginx. Pushes images to GitHub Container Registry tagged with the git SHA. Then SSHs into the production server, pulls the new images, runs any pending Prisma migrations, and restarts the services with `docker compose up --detach`.

The deploy step is intentionally simple. There is no blue-green deployment because there is one server. There is no canary release because there are no replicas. Rolling back means changing the image tag in the docker-compose.yml to the previous SHA and running `docker compose up --detach` again. The entire deployment process, from merge to live, takes approximately 8 minutes: 5 minutes for CI, 3 minutes for build, push, and restart.

**Workflow 3: Manual Deploy (.github/workflows/manual-deploy.yml)**

A `workflow_dispatch` trigger that allows a developer to manually deploy a specific git SHA or branch to production. This is the emergency deploy path. It skips the CI pipeline (which already ran on the PR) and goes directly to build and deploy. It requires manual confirmation and is logged in GitHub Actions history.

**Branch Strategy: GitHub Flow**

The branch model is simple GitHub Flow. There is one long-lived branch: `main`. All work happens on feature branches. Pull requests to `main` require at least one approval and passing CI checks. There is no `develop` branch, no `release` branch, no complex branching model. This simplicity reduces cognitive overhead and deployment complexity.

Branch protection rules on `main` require pull request reviews, passing status checks, and up-to-date branches before merging. Only the lead developer and CTO have merge access to `main`. Conventional commits are encouraged but not enforced in V1. Semantic versioning tags are applied manually for the first release, then automated when the release cadence stabilizes.

### Backup Strategy

Data is the most valuable asset on the server. Client quotations, project records, work order histories, and financial data cannot be recreated from source code. The backup strategy in V1 is simple, automated, and verified.

**Daily PostgreSQL Backup:** The `tb-backup` container runs a cron job that executes `pg_dump` every day at 02:00 UTC. The dump is compressed with gzip and stored in the `backup_data` Docker volume. Backups are retained for 30 days. A cleanup script runs after each backup to remove files older than 30 days. The backup filename includes the date and database name for easy identification.

The `pg_dump` command uses the custom format (`-Fc`) which supports parallel restoration and selective table restoration if needed. Each tenant schema is included in the backup because they all reside in the same PostgreSQL instance. There is no per-tenant backup in V1 because the overhead of managing separate backup schedules does not justify the benefit when tenant count is low.

**Weekly Full Backup (Optional):** A weekly script can copy the backup files to an offsite location. In V1, this can be as simple as an SCP to a second server, an upload to a free S3-compatible tier (such as Backblaze B2 free tier or Hetzner Storage Box), or even a download to a developer's local machine. The key requirement is that at least one backup exists off the primary server. If the server fails, the backup must be recoverable from somewhere else.

The weekly offsite backup is marked as optional in V1 not because it is unimportant, but because the simplest implementation -- manual download by a team member -- is free and sufficient for the first few months. Automation of offsite backup is a V2 improvement.

**Application Backup:** Docker volumes for the frontend and backend do not contain persistent application state. All state lives in PostgreSQL. The Nginx configuration and SSL certificates are version-controlled or managed by Let's Encrypt and can be recreated. The only volume that matters for disaster recovery is `postgres_data` and `backup_data`.

**Backup Verification:** Once per month, a restore test should be performed. This means spinning up a local Docker Compose environment, restoring the most recent backup, and verifying that the application starts and data is intact. This test takes approximately 15 minutes and can be performed by any developer. The restore test is not automated in V1, but the process is documented in the Infrastructure Runbook section of this document.

### Monitoring (V1 Minimal)

Monitoring in V1 answers one question: "Is the system up and serving clients correctly?" It does not answer questions about performance percentiles, resource utilization trends, or business metrics. Those answers require infrastructure that is not justified in V1.

**Application Health Endpoint:** The NestJS backend exposes a `/health` endpoint that checks database connectivity, returns the application version, and reports the status of critical subsystems. This endpoint is called by UptimeRobot every 5 minutes from three geographic locations. If the endpoint returns a non-200 status or does not respond within 30 seconds, UptimeRobot sends an alert to the on-call developer via email.

The health endpoint returns a JSON response with the following structure:

```json
{
  "status": "ok",
  "version": "1.0.0",
  "timestamp": "2025-01-15T10:30:00Z",
  "checks": {
    "database": "ok",
    "memory": "ok"
  }
}
```

This is not a sophisticated health check. It does not measure response times, check queue depths, or verify external service connectivity. It confirms that the application process is running and can connect to the database. For V1, this is sufficient.

**Uptime Monitoring:** UptimeRobot free tier monitors up to 50 monitors with 5-minute intervals. Triangle Black needs three monitors: the API health endpoint, the frontend homepage, and the SSL certificate expiry date. UptimeRobot sends email alerts on downtime and weekly uptime reports. There is no Slack integration, no PagerDuty escalation, no incident management workflow in V1.

**Application Logging:** NestJS writes structured JSON logs to stdout. Docker captures stdout and writes it to `/var/lib/docker/containers/{container-id}/{container-id}-json.log`. Logrotate is configured on the host to rotate these logs weekly, compress old logs, and retain them for 30 days. Developers SSH into the server and use `docker compose logs --tail 100 tb-backend` or `docker compose logs --follow tb-backend` to inspect logs in real time.

There is no log aggregation, no log search, no log dashboards. Finding a specific error means grepping through rotated log files. This is acceptable when log volume is low and incidents are infrequent. When log investigation becomes a recurring time sink, log aggregation becomes a V2 addition.

**Database Logging:** PostgreSQL is configured with `log_statement = 'ddl'` (log all schema changes), `log_min_duration_statement = 1000` (log queries slower than 1 second), and standard error logging. Slow query logging is the most valuable database monitoring signal in V1 because it identifies performance issues before they become user-facing problems. There is no query analysis dashboard; slow queries are reviewed periodically by reading the PostgreSQL log file.

**Error Tracking (Optional):** Sentry free tier provides error tracking for up to 5,000 events per month. Integration is a single npm package and a single line of configuration. Sentry captures unhandled exceptions, groups them by stack trace, and provides a web dashboard for reviewing errors. In V1, Sentry is optional but recommended because the integration cost is near-zero and the value of knowing about production errors before clients report them is significant.

### Security (V1)

Security in V1 is pragmatic, not comprehensive. The threat model is not nation-state actors or sophisticated attack campaigns. The threat model is automated bots, credential stuffing, and basic web application vulnerabilities. The security measures in V1 address these threats adequately.

**Cloudflare WAF (Free Tier):** Cloudflare's free Web Application Firewall provides managed rules for OWASP Top 10 vulnerabilities, SQL injection, cross-site scripting, and common bot attacks. The WAF operates at the edge before traffic reaches the origin server. The free tier includes basic rulesets that are sufficient for V1. Custom WAF rules and advanced bot protection are paid features that can be added in V2 if needed.

**SSL/TLS Encryption:** Let's Encrypt provides free SSL certificates with 90-day validity. Certbot running in a cron job renews certificates automatically before expiry. Full TLS encryption is enforced: Cloudflare terminates SSL at the edge and re-encrypts to the origin with an origin certificate. HTTP traffic is redirected to HTTPS. HSTS is enabled via Cloudflare (free) to instruct browsers to always use HTTPS.

**Database Firewall:** PostgreSQL is accessible only from within the Docker network (`tb-internal`). The port binding `127.0.0.1:5432:5432` means external connections to the database are rejected at the operating system level. Even if the Docker network is compromised, the database requires authentication with a password stored in environment variables.

**Environment Variables for Secrets:** All secrets -- database passwords, JWT secrets, email API keys -- are stored in environment variables on the server, sourced from a `.env` file in the deployment directory. This file is owned by the deployment user, has permissions set to `600` (read/write for owner only), and is never committed to version control. The `.env` file is listed in `.gitignore` at the repository root. This is the minimum viable secrets management approach.

**Basic Rate Limiting:** Cloudflare's free tier provides automatic rate limiting against DDoS attacks and bot traffic. Nginx provides a secondary rate limit on the authentication endpoints: 20 requests per minute per IP address. This prevents brute-force attacks on login endpoints without requiring additional infrastructure.

**Security Headers:** Nginx injects critical security headers on every response: `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `X-XSS-Protection: 1; mode=block`. The comprehensive Content-Security-Policy defined in v1.0 is deferred because it requires per-route tuning that is best done after the frontend is stable in production.

**Regular Security Updates:** The VPS runs Ubuntu 22.04 LTS, which receives security updates for five years. Unattended-upgrades is configured to automatically install security updates daily. Docker base images are updated when the application is rebuilt (which happens on every deployment). Node.js dependencies are updated through regular `npm audit fix` runs, triggered by Dependabot PRs (free on GitHub).

**SSH Security:** SSH access to the VPS is key-based only (password authentication disabled). The default SSH port can be changed to reduce automated scanning. Root login via SSH is disabled. A dedicated `deploy` user with sudo access is used for all server operations. SSH keys are managed individually per developer and can be revoked without affecting other team members.

### Disaster Recovery (V1)

Disaster recovery in V1 is not about minimizing downtime to seconds. It is about having a documented, tested process for recovering from the most likely failure scenarios. The most likely failure is a hardware failure on the single VPS, which results in complete loss of the server and all local data.

**Recovery Point Objective (RPO): 24 hours.** The daily backup runs at 02:00 UTC. In the worst case, up to 24 hours of data could be lost. For a hospitality engineering SaaS platform in its first six months, this is acceptable. Hotel engineering teams are not entering data every minute. A day of lost data is a significant inconvenience but not a business-ending event. When the RPO needs to be tighter -- driven by client contractual obligations or regulatory requirements -- the backup frequency can be increased to hourly at minimal cost.

**Recovery Time Objective (RTO): 4 hours.** The process for recovering from a complete server failure is: provision a new VPS (15 minutes), install Docker and Docker Compose (5 minutes), clone the repository (2 minutes), restore the `.env` file from a secure offline copy (5 minutes), download the most recent backup from offsite storage (10 minutes), restore the PostgreSQL backup (15 minutes), run `docker compose up --detach` (5 minutes), verify the application is healthy (5 minutes), and update DNS if the server IP changed (5 minutes, propagated by Cloudflare within minutes). Total estimated time: approximately 60-90 minutes. The 4-hour RTO provides substantial buffer for unexpected complications.

**The Recovery Runbook:** The disaster recovery process is documented step-by-step in the Infrastructure Runbook section below. Every step is a single command or a known procedure. The runbook is tested monthly during the backup verification test. If the runbook has not been tested in 30 days, it is considered stale and must be re-tested before it can be relied upon for actual disaster recovery.

**What is NOT covered in V1 DR:** There is no automated failover because there is no secondary server. There is no data replication because there is no second database. There is no DNS-based failover because Cloudflare's free tier does not support health-check-based DNS routing. These capabilities become available in V2 when a second server is provisioned.

---

## Phase 2 Infrastructure (V2 -- When Justified)

V2 is not a timeline. V2 is a threshold. Each addition below has a specific, measurable trigger criterion. The infrastructure architect does not decide when V2 begins. The metrics decide.

### Redis (Cache Layer)

**Add when:** Average API response time exceeds 500ms for 3 consecutive business days, and profiling confirms the bottleneck is repeated database queries for read-heavy endpoints (dashboards, quotation lists, work order lists).

**Implementation:** Redis is added as a Docker container to the docker-compose.yml. The NestJS application already abstracts cache access behind an interface (designed in the backend architecture). The implementation switches from the no-op cache to a Redis-backed cache. Session storage moves from database-backed to Redis-backed. Rate limiting counters move from Nginx to Redis for accuracy. Estimated additional cost: $0 (same VPS, Redis container uses approximately 256MB RAM).

**What Redis enables:** Sub-50ms dashboard loads, efficient session management for concurrent users, accurate distributed rate limiting, and the foundation for background job processing with BullMQ (which requires Redis).

### Object Storage (S3-Compatible)

**Add when:** Total file storage exceeds 50GB, or file serving through Nginx becomes a measurable load on the VPS CPU or bandwidth.

**Implementation:** S3-compatible storage (Hetzner Storage Box, DigitalOcean Spaces, or Backblaze B2) is configured. The application is updated to upload files to S3 and generate presigned URLs for downloads. Nginx no longer serves uploaded files. Existing files are migrated from local disk to S3 with a one-time script. Estimated additional cost: $5-15/month depending on storage volume.

**What object storage enables:** Virtually unlimited file storage, CDN-backed file serving (Cloudflare can cache S3 objects), simplified backup strategy (database only, files are already in the cloud), and the ability to serve files independently of the application server.

### Better Email Service

**Add when:** Email volume exceeds the free tier limit (typically 3,000 emails/month for Resend), or email deliverability becomes a concern (emails landing in spam for specific hotel domains).

**Implementation:** Upgrade from free tier to paid tier of the email provider, or switch to a more capable provider (Amazon SES, SendGrid) if volume demands it. Estimated additional cost: $10-20/month for the first paid tier.

### Basic Monitoring Dashboard

**Add when:** The team spends more than 30 minutes per day investigating production issues through log files, or more than 2 production incidents per week require log investigation.

**Implementation:** A lightweight Grafana instance running as a Docker container, connected to a Prometheus instance that scrapes metrics from the NestJS application and PostgreSQL exporter. Dashboards show request rates, error rates, response time percentiles, database connection pool usage, and system resource utilization. Estimated additional cost: $0 (same VPS, approximately 512MB additional RAM for Prometheus and Grafana).

### Second Server and Load Balancing

**Add when:** CPU consistently exceeds 70% during business hours for 5 consecutive business days, or memory usage consistently exceeds 80% and cannot be reduced through query optimization or caching.

**Implementation:** A second VPS is provisioned. The application containers (frontend and backend) run on both servers. Nginx on each server proxies to local containers. Cloudflare's paid tier load balancing (or a dedicated Nginx load balancer node) distributes traffic across both servers. PostgreSQL remains on the primary server (database migration to a dedicated server is a separate V2 or V3 decision). Estimated additional cost: $20/month for the second VPS, $5-20/month for Cloudflare Pro if used for load balancing.

**What a second server enables:** Horizontal scaling of application containers, zero-downtime deployments (deploy to one server at a time), basic high availability (if one server fails, the other handles all traffic at reduced capacity), and separation of application and database workloads.

### Automated Offsite Backup

**Add when:** Manual backup verification has been skipped or delayed more than once in a 30-day period, indicating that manual processes are not reliable at the current team capacity.

**Implementation:** The backup container is updated to automatically upload daily backups to S3-compatible storage. A lifecycle policy retains 30 daily backups and 12 monthly backups. A weekly restore test runs automatically in a temporary Docker Compose environment. Estimated additional cost: $2-5/month for backup storage.

### Staging Environment

**Add when:** More than 2 production incidents in a month are traced to changes that would have been caught by pre-deployment testing in a production-like environment, or client-facing demos require a stable environment separate from ongoing development.

**Implementation:** A smaller VPS (2 cores, 4GB RAM, 50GB SSD) runs a second Docker Compose stack with anonymized data. The CI pipeline deploys to staging automatically on merge to main. Production deployment requires manual approval after staging verification. Estimated additional cost: $10-15/month for the staging VPS.

---

## Phase 3 Infrastructure (V3 -- Scale)

V3 represents the transition from startup infrastructure to growth-stage infrastructure. The triggers for V3 are not about convenience or best practices. They are about the infrastructure becoming a bottleneck to business growth.

### Kubernetes (Container Orchestration)

**Add when:** Managing 5 or more containers across 2 or more servers requires manual coordination for deployments, scaling, and health monitoring. The operational overhead of SSH-based deployments and manual container management exceeds 2 hours per week.

**Implementation:** Migrate from Docker Compose to Kubernetes. Use a managed Kubernetes service (DigitalOcean Kubernetes, Hetzner Kubernetes) to avoid the operational overhead of self-hosting. Helm charts replace docker-compose.yml files. HorizontalPodAutoscaler replaces manual container count management. Estimated additional cost: $30-100/month for the Kubernetes control plane, depending on node count.

**What Kubernetes enables:** Declarative infrastructure management, automatic pod rescheduling on node failure, horizontal auto-scaling based on CPU/memory/custom metrics, rolling deployments with automatic rollback, and secrets management through Kubernetes Secrets.

### Message Queue (Asynchronous Processing)

**Add when:** API request latency is impacted by embedded side effects (email sending, PDF generation, webhook delivery) measured by p95 response time exceeding 2 seconds for endpoints that trigger these operations, or when the volume of background tasks exceeds 1,000 per hour.

**Implementation:** Redis is already running (V2). Add BullMQ on top of Redis for queue management. Worker containers that were deferred from V1 are now justified: separate workers for notifications, report generation, and scheduled tasks. The domain events that are dispatched synchronously in V1 are now published to BullMQ queues for asynchronous processing. Estimated additional cost: $0 if Redis is already running, $10-20/month for additional worker container resources.

### Elasticsearch (Advanced Search)

**Add when:** PostgreSQL full-text search query latency exceeds 500ms for common search patterns, or tenants require search features that PostgreSQL cannot provide: faceted filtering, autocomplete with fuzzy matching, relevance tuning, or search analytics.

**Implementation:** Elasticsearch (single node, V1 equivalent) is added as a Docker container. An indexing pipeline synchronizes data from PostgreSQL to Elasticsearch using Change Data Capture (CDC) or periodic bulk indexing. The application search queries are routed to Elasticsearch. PostgreSQL remains the source of truth. Estimated additional cost: $0 (same server), or $20-40/month on a dedicated node if resource contention is observed.

### Prometheus + Grafana (Full Observability)

**Add when:** The business requires operational dashboards for client SLA reporting, or the engineering team requires more than basic metrics to diagnose performance issues. This is typically triggered by a client asking for uptime or performance reports as part of a contract.

**Implementation:** The basic Grafana + Prometheus setup from V2 is expanded with Loki for log aggregation, Alertmanager for multi-channel alerting (email, Slack), and custom dashboards for business metrics (client activity, API usage per tenant, error rates by module). Distributed tracing with Grafana Tempo is added if microservice decomposition makes request tracing across services necessary. Estimated additional cost: $0-20/month depending on storage retention requirements.

### Dedicated Database Server

**Add when:** PostgreSQL is the performance bottleneck measured by: query latency exceeding acceptable thresholds despite query optimization and indexing, connection pool exhaustion during peak hours, or I/O wait exceeding 20% of CPU time.

**Implementation:** PostgreSQL is moved to a dedicated VPS or a managed database service (DigitalOcean Managed Database, Hetzner Cloud Database). The application containers connect to the database over a private network. Read replicas can be added for analytics queries that would otherwise impact transactional performance. Estimated additional cost: $15-40/month for a dedicated database VPS, or $30-100/month for a managed database service.

---

## Architecture-Infrastructure Alignment

The architecture is designed for all the V2 and V3 additions described above. The infrastructure delays them until justified. This section documents how each architectural decision in the Enterprise Architecture, Backend Architecture, and Database Architecture documents supports future scaling without requiring V1 infrastructure investment.

### CQRS Pattern and Future Caching

The backend architecture uses CQRS (Command Query Responsibility Segregation) to separate write operations from read operations. In V1, both command and query handlers execute against the same PostgreSQL database. When Redis is added in V2, the query side can be backed by a Redis cache without any changes to the command side. The cache invalidation strategy is straightforward because commands and queries are already separated: a successful command invalidates the relevant query cache entries. There is no cache stampede risk because the architecture does not rely on cache-aside patterns mixed with write-through patterns.

The NestJS module structure supports this separation. Query services are in separate files from command handlers. Adding a cache decorator to query methods is a one-line change when Redis is available. The CQRS pattern does not add infrastructure cost in V1. It adds a thin architectural layer that pays dividends when scaling.

### Schema-per-Tenant and Future Horizontal Scaling

The database architecture uses schema-per-tenant isolation within a single PostgreSQL instance. In V1, all tenant schemas reside on the same server. When horizontal scaling becomes necessary, the data is already partitioned by tenant. Migrating specific tenant schemas to a separate database server is a matter of exporting the schema, importing it on the new server, and updating the connection routing in the application.

The Prisma middleware that sets the search_path per tenant request is the integration point for future multi-database routing. When a tenant is migrated to a separate database, the middleware simply resolves the connection string for that tenant to a different database. The application code does not change. The SQL queries do not change. Only the connection routing changes.

### Event-Driven Design and Future Message Queues

The domain layer publishes domain events for significant state changes: quotation approved, project milestone completed, work order assigned, snag item resolved. In V1, these events are dispatched synchronously within the same request. When a message queue is added, the event dispatcher is replaced with a queue publisher. Event handlers that currently execute synchronously become queue consumers.

The event schemas are already defined and versioned in the domain layer. There is no need to redesign events for async consumption because events are already immutable records of things that happened. The idempotency keys on events (implicit in the domain event design) prevent duplicate processing when messages are delivered more than once, which is a guarantee that any message queue provides.

### API-First Design and Future Integrations

The API architecture is versioned, documented with OpenAPI, and designed for both internal and external consumers. In V1, the only API consumers are the Next.js frontend and the client portal. When mobile applications or third-party integrations are built, the API is ready. No new endpoints need to be created for mobile access. No API gateway needs to be deployed for external partner access. The versioning strategy (URL path versioning: `/v1/`) ensures that the existing API contract is stable while new versions can be introduced without breaking existing consumers.

### Modular NestJS and Future Microservices

The backend is structured as a monolith composed of well-defined NestJS modules. Each module (projects, quotations, procurement, work-orders, etc.) has clear boundaries: its own controllers, services, repositories, and domain events. When the monolith needs to be decomposed into microservices -- triggered by independent scaling requirements or independent deployment needs -- the module boundaries are already clean. Extracting a module into a separate service means copying the module directory, adding a new NestJS bootstrap file, and updating inter-module communication from direct method calls to HTTP or message-based calls.

This decomposition path does not require any V1 infrastructure investment. It requires only that the module boundaries are respected during development, which is enforced by the architecture rules in the Backend Architecture document.

---

## Cost Architecture

### V1 Monthly Cost Breakdown

| Component | Monthly Cost | Provider | Notes |
|---|---|---|---|
| VPS (4 cores, 8GB RAM, 100GB SSD) | $20 | Hetzner CX22 or DigitalOcean $20 droplet | Primary and only server |
| Domain Registration (amortized) | $1 | Cloudflare Registrar | Annual cost divided by 12 |
| Transactional Email | $0 | Resend Free Tier | 3,000 emails/month |
| SSL Certificates | $0 | Let's Encrypt | Auto-renewed via Certbot |
| CDN, DNS, WAF, DDoS Protection | $0 | Cloudflare Free Plan | Includes bot protection |
| CI/CD (Build Minutes) | $0 | GitHub Free | 2,000 minutes/month |
| Container Registry | $0 | GHCR | 500MB storage free |
| Uptime Monitoring | $0 | UptimeRobot Free | 50 monitors, 5-min intervals |
| Error Tracking (optional) | $0 | Sentry Free Tier | 5,000 events/month |
| **Total** | **~$21/month** | | |

### V2 Monthly Cost Breakdown (Estimated Range)

| Component | Monthly Cost | Trigger |
|---|---|---|
| V1 Base | $21 | Always |
| Redis | $0 (same VPS) | Cache bottleneck measured |
| Object Storage | $5-15 | Storage exceeds 50GB |
| Email (Paid Tier) | $10-20 | Exceeds free tier |
| Monitoring (Grafana + Prometheus) | $0 (same VPS) | Manual monitoring unsustainable |
| Second VPS | $20 | CPU/Load exceeds threshold |
| Staging VPS | $10-15 | Production incidents from untested changes |
| Automated Backup Storage | $2-5 | Manual backup unreliable |
| **Total Range** | **$68-96/month** | Depending on which triggers fire |

### V3 Monthly Cost Breakdown (Estimated Range)

| Component | Monthly Cost | Trigger |
|---|---|---|
| V2 Base | $68-96 | Previous phase |
| Kubernetes Control Plane | $30-100 | Multi-server orchestration needed |
| Additional Worker Nodes | $20-60 each | Async processing, horizontal scaling |
| Message Queue (BullMQ on Redis) | $0-20 | Async processing needed |
| Elasticsearch Node | $0-40 | Search performance insufficient |
| Dedicated Database Server | $15-100 | Database bottleneck |
| Full Observability Stack | $0-20 | Business requires dashboards |
| Managed Database Service | $30-100 | Database management overhead |
| **Total Range** | **$183-536/month** | Depending on scale |

### Cost-to-Revenue Ratio Discipline

Infrastructure cost as a percentage of monthly recurring revenue (MRR) should not exceed 10% in the early stages. If Triangle Black's MRR is $500/month, infrastructure should not exceed $50/month. This ratio tightens as the business scales: at $10,000 MRR, infrastructure should not exceed $700/month (7%). These ratios are guidelines, not hard rules, but they provide a quick sanity check: if infrastructure costs are growing faster than revenue, the scaling strategy needs review.

---

## Infrastructure Runbook Index

This section provides quick-reference procedures for the most common infrastructure operations in V1. Each procedure assumes SSH access to the production VPS and familiarity with Docker Compose basics.

### R001: Deploy New Version

**Trigger:** New code merged to main branch, CI passed, ready for production.

**Procedure:**
1. Verify CI pipeline passed on GitHub (all green checks).
2. SSH into production server: `ssh deploy@{server-ip}`.
3. Navigate to project directory: `cd /opt/triangleblack`.
4. Pull latest code: `git pull origin main`.
5. Pull latest images: `docker compose pull`.
6. Run database migrations: `docker compose run --rm tb-backend npx prisma migrate deploy`.
7. Restart services: `docker compose up --detach --build`.
8. Verify health: `curl -s https://api.triangleblack.com/health | jq .`.
9. Check logs for errors: `docker compose logs --tail 50 tb-backend`.

**Rollback:** If the deployment causes issues, identify the previous working git SHA from `git log --oneline -5`, checkout that SHA (`git checkout {sha}`), and repeat steps 5-9.

### R002: Restart Services

**Trigger:** Service misbehaving, memory leak suspected, or manual intervention needed.

**Procedure:**
1. SSH into production server.
2. Navigate to project directory: `cd /opt/triangleblack`.
3. Restart all services: `docker compose restart`.
4. Restart a single service: `docker compose restart tb-backend`.
5. Verify all services healthy: `docker compose ps`.
6. Check logs: `docker compose logs --tail 100 --follow {service-name}`.

### R003: Restore Database from Backup

**Trigger:** Data corruption, accidental data deletion, or disaster recovery.

**Procedure:**
1. SSH into production server.
2. List available backups: `ls -lh /opt/triangleblack/backups/`.
3. Identify the backup file to restore (format: `triangleblack_YYYY-MM-DD.dump`).
4. Stop the backend service to prevent writes: `docker compose stop tb-backend`.
5. Drop and recreate the database: `docker compose exec tb-database psql -U tb -c "DROP DATABASE triangleblack; CREATE DATABASE triangleblack;"`.
6. Restore from backup: `docker compose exec -T tb-database pg_restore -U tb -d triangleblack --clean --if-exists < /opt/triangleblack/backups/triangleblack_YYYY-MM-DD.dump`.
7. Restart the backend: `docker compose up --detach tb-backend`.
8. Verify data integrity: `docker compose exec tb-backend npx prisma migrate status`.
9. Check application health: `curl -s https://api.triangleblack.com/health | jq .`.

### R004: Check Application Logs

**Trigger:** Investigating an error, monitoring system behavior, or debugging a user report.

**Procedure:**
1. SSH into production server.
2. Navigate to project directory: `cd /opt/triangleblack`.
3. View recent logs (all services): `docker compose logs --tail 100`.
4. Follow logs in real time: `docker compose logs --follow tb-backend`.
5. Filter by timestamp range: `docker compose logs --since "2025-01-15T10:00:00" --until "2025-01-15T11:00:00" tb-backend`.
6. Search for errors: `docker compose logs tb-backend 2>&1 | grep -i "error" | tail -20`.
7. View database slow queries: `docker compose exec tb-database tail -100 /var/lib/postgresql/data/log/postgresql-*.log`.

### R005: Update SSL Certificates

**Trigger:** Certificate expiry warning from Let's Encrypt, or certificate renewal failed.

**Procedure:**
1. SSH into production server.
2. Check current certificate expiry: `docker compose exec tb-nginx openssl x509 -in /etc/letsencrypt/live/api.triangleblack.com/fullchain.pem -noout -dates`.
3. Manually renew all certificates: `docker compose run --rm certbot certonly --webroot --webroot-path /var/www/certbot -d api.triangleblack.com -d app.triangleblack.com`.
4. Reload Nginx to pick up new certificates: `docker compose exec tb-nginx nginx -s reload`.
5. Verify new certificate is active: repeat step 2 and confirm the expiry date is approximately 90 days in the future.

**Note:** Certbot should be configured with automatic renewal via cron. This procedure is for manual intervention if automatic renewal fails.

### R006: Add or Update Environment Variable

**Trigger:** New feature requires configuration, API key rotation, or database password change.

**Procedure:**
1. SSH into production server.
2. Navigate to project directory: `cd /opt/triangleblack`.
3. Edit the environment file: `nano .env`.
4. Add or modify the variable: `NEW_VARIABLE=value`.
5. Save and exit the editor.
6. Restart affected services: `docker compose up --detach`.
7. Verify the variable is loaded: `docker compose exec tb-backend printenv NEW_VARIABLE`.

**Security note:** Never commit the `.env` file to version control. Never share environment variable values in unencrypted channels (Slack, email). Rotate secrets periodically.

### R007: Scale Up VPS Resources

**Trigger:** CPU or memory consistently exceeds thresholds and optimization is insufficient.

**Procedure:**
1. Review current resource usage: `docker stats --no-stream`.
2. Review VPS resource usage: `htop`, `df -h`, `free -m`.
3. If optimization (query tuning, caching, log rotation) does not resolve the issue, plan a VPS upgrade.
4. Coordinate a maintenance window with the team (typically early morning Egypt time, 02:00-04:00).
5. Upgrade the VPS through the hosting provider's console (Hetzner or DigitalOcean).
6. If the upgrade requires a restart, notify the team and proceed.
7. After restart, verify all services are running: `docker compose ps`.
8. Verify application health: `curl -s https://api.triangleblack.com/health | jq .`.
9. Verify resource usage reflects the upgrade: `htop`, `free -m`.

### R008: Add New Subdomain or Service Route

**Trigger:** New service needs to be exposed (e.g., client portal at `portal.triangleblack.com`).

**Procedure:**
1. Add DNS record in Cloudflare: A record for the new subdomain pointing to the VPS IP, with proxy enabled (orange cloud).
2. SSH into production server.
3. Add SSL certificate for the new subdomain: `docker compose run --rm certbot certonly --webroot --webroot-path /var/www/certbot -d portal.triangleblack.com`.
4. Add Nginx server block in `nginx/conf.d/portal.triangleblack.com.conf` with the new subdomain's SSL certificate paths and proxy configuration.
5. Test Nginx configuration: `docker compose exec tb-nginx nginx -t`.
6. Reload Nginx: `docker compose exec tb-nginx nginx -s reload`.
7. Verify the new subdomain is accessible: `curl -s https://portal.triangleblack.com/health`.

### R009: Investigate UptimeRobot Alert

**Trigger:** UptimeRobot sends an email alert that the API health endpoint is down.

**Procedure:**
1. Do not panic. UptimeRobot alerts from a single monitoring location can be false positives.
2. Check UptimeRobot dashboard to confirm: is the alert from all three monitoring locations or just one?
3. SSH into production server.
4. Check if Docker is running: `docker compose ps`.
5. Check if the VPS is reachable: `ping {server-ip}`.
6. Check application health locally: `curl -s http://localhost:3001/health` (bypassing Nginx).
7. Check Nginx status: `docker compose logs --tail 20 tb-nginx`.
8. Check application logs: `docker compose logs --tail 50 tb-backend`.
9. If the service is down, restart it: `docker compose restart tb-backend`.
10. If the issue is with Cloudflare, check Cloudflare status page at `www.cloudflare.com/status`.
11. After resolving, confirm UptimeRobot shows the service as up.

### R010: Monthly Infrastructure Review Checklist

**Trigger:** First Monday of each month.

**Procedure:**
1. Review infrastructure costs against budget (V1 target: $25-40/month).
2. Review UptimeRobot uptime report for the previous month (target: 99.5% or higher).
3. Review Sentry error report for recurring errors (if Sentry is enabled).
4. Verify daily backups are running: `ls -lh /opt/triangleblack/backups/ | tail -5`.
5. Perform monthly backup restore test on local machine.
6. Review PostgreSQL slow query log: `docker compose exec tb-database tail -200 /var/lib/postgresql/data/log/postgresql-*.log | grep "duration"`.
7. Review disk usage: `df -h` (target: less than 70% disk usage).
8. Review Docker image sizes: `docker images`.
9. Check for security updates: `ssh deploy@server "sudo unattended-upgrade --dry-run"`.
10. Review V2 trigger criteria: are any thresholds being approached?
11. Document findings and any recommended infrastructure changes.

---

## Phase Transition Decision Framework

Moving from one phase to the next is not a project milestone. It is a data-driven decision. The framework below ensures that infrastructure investment is always tied to measurable need.

### Decision Process

1. **Identify the trigger.** A specific, measurable threshold defined in this document has been met or is consistently approached.
2. **Quantify the cost of inaction.** What is the business impact of not adding the infrastructure component? Measured in user experience degradation, developer productivity loss, or revenue risk.
3. **Evaluate alternatives.** Is there a simpler, cheaper solution that addresses the same problem? For example, before adding Redis, can the query be optimized? Before adding a second server, can the application be profiled and optimized?
4. **Calculate ROI.** The cost of the infrastructure component (monthly) versus the value it provides. If the ROI is positive, proceed. If the ROI is uncertain, defer and measure more.
5. **Implement and measure.** Add the component, measure the impact against the original trigger metric, and confirm the investment was justified. If the metric does not improve, investigate why before investing further.

### Anti-Patterns to Avoid

**Premature optimization of infrastructure.** Adding Redis because "caching is best practice" is premature. Adding Redis because "average dashboard load time is 3 seconds and profiling shows 80% of that is database queries" is justified. The difference is data.

**Infrastructure-driven architecture.** Designing the application around what Kubernetes, Kafka, or Elasticsearch requires rather than what the business requires. The architecture should dictate the infrastructure, not the other way around.

**Cost blindness.** Failing to track monthly infrastructure costs against budget. A $5/month S3 bucket is negligible. Five $5/month services are $25/month. Ten are $50/month. Costs compound and must be reviewed monthly.

**Single point of failure denial.** Running everything on one server is a single point of failure. This is acknowledged and accepted in V1. The mitigation is backups and a documented recovery process. Pretending that adding a second server eliminates all single points of failure is false; it introduces new ones (network partition, split-brain, deployment coordination).

---

## Document Governance

### Version History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2024 | Infrastructure Architect | Original enterprise-scale document |
| 2.0 | 2025 | Infrastructure Architect | Complete rewrite: phased startup infrastructure |

### Review Cadence

This document is reviewed monthly as part of the Infrastructure Review Checklist (R010). The phase transition criteria are evaluated against current metrics. Infrastructure changes that affect this document (adding a component, changing a provider, updating cost estimates) are recorded here.

### Related Documents

- `00-MASTER-CONTEXT.md` -- Company identity, geography, and business model context
- `11-ENTERPRISE-ARCHITECTURE.md` -- System architecture that infrastructure must support
- `12-BACKEND-ARCHITECTURE.md` -- Application architecture with caching, CQRS, and event patterns
- `13-DATABASE-ARCHITECTURE.md` -- Schema-per-tenant design, PostgreSQL configuration
- `14-API-ARCHITECTURE.md` -- API versioning, authentication, and rate limiting design

### Amendment Process

Changes to this document require approval from the Infrastructure Architect and the CTO. Emergency changes (e.g., changing a provider due to an outage) can be executed immediately and documented retroactively. All changes are recorded in the version history table above.