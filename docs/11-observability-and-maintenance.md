# Observability and Application Maintenance

## 1. Introduction to Observability

Observability is the ability to understand the internal state and behavior of a software system by examining the information it produces.

In production, applications can experience problems such as:

- Unexpected crashes.
- Slow API responses.
- Database connection failures.
- High CPU or memory usage.
- Failed background jobs.
- External service failures.
- Unexpected application behavior.

Observability helps developers and operations teams understand what is happening, identify problems, and investigate their causes.

### 1.1 Why observability matters

Observability helps teams:

- Detect application failures.
- Identify performance bottlenecks.
- Understand user-facing errors.
- Monitor infrastructure health.
- Investigate production incidents.
- Track application behavior.
- Improve system reliability.
- Make informed operational decisions.

### 1.2 Observability vs monitoring

Monitoring tracks predefined indicators and alerts teams when something goes wrong.

Observability provides deeper information that helps investigate unexpected problems.

| Monitoring | Observability |
|---|---|
| Tracks predefined conditions | Helps investigate system behavior |
| Uses metrics and alerts | Uses logs, metrics, traces, and context |
| Detects known problems | Helps explore unknown problems |
| Answers whether something is wrong | Helps explain why something is wrong |

Both are important for production systems.

## 2. The Three Pillars of Observability

The three commonly recognized pillars are:

1. Logs.
2. Metrics.
3. Traces.

They provide different perspectives on application behavior.

### 2.1 Logs

Logs are records of events that happen inside an application or infrastructure.

Examples:

- User login successful.
- API request received.
- Database connection failed.
- Payment processing failed.
- Background job completed.

Example Node.js logging:

```javascript
console.log("Application started");

console.error("Database connection failed");
```

For production systems, structured logging is generally more useful than relying only on plain console messages.

### 2.2 Metrics

Metrics are numerical measurements collected over time.

Examples:

- CPU usage.
- Memory consumption.
- API request count.
- Error rate.
- Average response time.
- Database connection count.
- Queue length.

Example:

```text
API requests per minute: 1200
Error rate: 2%
Average response time: 180 ms
CPU usage: 65%
Memory usage: 72%
```

Metrics help identify trends and performance changes.

### 2.3 Distributed traces

A trace follows a request as it moves through different services.

Consider an application architecture:

```text
Client
  |
  v
API Gateway
  |
  v
Node.js API
  |
  +------> MongoDB
  |
  +------> Redis
  |
  +------> Payment Service
```

A distributed trace helps identify how much time each component takes to process a request.

For example:

| Component | Time |
|---|---:|
| API Gateway | 10 ms |
| Node.js API | 30 ms |
| MongoDB | 120 ms |
| Payment Service | 250 ms |
| Total | 410 ms |

This helps identify where performance problems occur.

## 3. Understanding Application Logging

Logging is the practice of recording events that happen during application execution.

Logs are essential for debugging, monitoring, security investigations, and incident analysis.

### 3.1 Types of logs

**Application logs**

Record application events, errors, and business operations.

**Access logs**

Record incoming HTTP requests and their responses.

**Error logs**

Record failures, exceptions, and unexpected conditions.

**Security logs**

Record security-relevant events such as authentication failures and access violations.

**Audit logs**

Record important actions performed by users or administrators.

**Infrastructure logs**

Record operating-system, server, network, and infrastructure events.

### 3.2 Log levels

Log levels help classify the importance of messages.

| Level | Purpose |
|---|---|
| TRACE | Very detailed execution information |
| DEBUG | Diagnostic information |
| INFO | Normal application events |
| WARN | Unexpected conditions that may need attention |
| ERROR | Operations that failed |
| FATAL | Critical failures that may stop the application |

Not every logging library supports every level.

### 3.3 Node.js logging example

```javascript
console.log("Application started");

console.info("User logged in");

console.warn("API response is slower than expected");

console.error("Database connection failed");
```

For larger applications, use a dedicated logging library.

Common Node.js logging libraries include:

- Pino.
- Winston.
- Bunyan.

## 4. Structured Logging

Structured logging stores log information in a consistent format, commonly JSON.

It makes logs easier to search, filter, analyze, and process automatically.

### 4.1 Plain-text logging

```text
User login failed for user 123
```

This is readable, but searching and analyzing specific fields can be difficult.

### 4.2 Structured JSON logging

```json
{
  "level": "error",
  "message": "User login failed",
  "userId": "123",
  "timestamp": "2026-12-03T10:00:00.000Z"
}
```

Structured fields make it easier to filter logs by user, event, severity, and time.

### 4.3 Installing Pino

```bash
npm install pino
```

### 4.4 Creating a logger

Create `logger.js`:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info"
});

export default logger;
```

### 4.5 Using the logger

```javascript
import logger from "./logger.js";

logger.info("Application started");

logger.warn({
  message: "High response time detected",
  responseTime: 1200
});

logger.error({
  message: "Database connection failed",
  database: "MongoDB"
});
```

### 4.6 Logging HTTP requests

For Express applications, Pino can be integrated with HTTP request logging middleware such as `pino-http`.

Install:

```bash
npm install pino-http
```

Example:

```javascript
import express from "express";
import pinoHttp from "pino-http";

const app = express();

app.use(pinoHttp());

app.get("/", (req, res) => {
  res.json({
    message: "Application is running"
  });
});

app.listen(3000);
```

HTTP request logging can capture useful information such as:

- Request method.
- Request URL.
- Response status.
- Request duration.
- Request identifier.

### 4.7 Logging best practices

- Use consistent log levels.
- Prefer structured logs.
- Include timestamps.
- Include request or correlation IDs.
- Record useful error context.
- Avoid logging passwords and authentication tokens.
- Avoid logging sensitive personal information.
- Configure log retention.
- Rotate log files where applicable.
- Restrict access to production logs.

## 5. Application Metrics

Metrics are numerical measurements used to understand application performance and health.

They are commonly collected at regular intervals and displayed through dashboards.

### 5.1 Important application metrics

| Metric | What it measures |
|---|---|
| Request rate | Number of requests received |
| Error rate | Percentage of failed requests |
| Response time | Time taken to process requests |
| CPU usage | Processor utilization |
| Memory usage | Application memory consumption |
| Throughput | Amount of work completed |
| Queue length | Number of pending jobs |
| Database connections | Active database connections |

### 5.2 The RED method

The RED method is commonly used to monitor request-driven services.

It focuses on:

**Rate**

How many requests are being processed?

**Errors**

How many requests are failing?

**Duration**

How long are requests taking?

Example:

```text
Request rate: 500 requests/second
Error rate: 1.5%
95th percentile latency: 250 ms
```

### 5.3 The USE method

The USE method helps monitor infrastructure resources.

It focuses on:

**Utilization**

How much of a resource is being used?

**Saturation**

How much work is waiting because a resource is busy?

**Errors**

How many resource-related errors are occurring?

It is particularly useful for CPU, memory, storage, and network analysis.

### 5.4 Understanding percentiles

Average response time alone does not show the complete performance picture.

Consider these response times:

```text
50 ms
60 ms
70 ms
80 ms
500 ms
```

The average is 152 ms, but one request is significantly slower.

Common percentiles include:

- P50: Median response time.
- P90: 90% of requests completed within this time.
- P95: 95% of requests completed within this time.
- P99: 99% of requests completed within this time.

P95 and P99 help identify slow requests that averages can hide.

## 6. Monitoring Tools and Dashboards

Monitoring tools collect application and infrastructure data and present it through dashboards and alerts.

### 6.1 Popular monitoring tools

| Tool | Primary use |
|---|---|
| Prometheus | Metrics collection and querying |
| Grafana | Dashboards and visualization |
| Datadog | Infrastructure and application monitoring |
| New Relic | Application performance monitoring |
| Zabbix | Infrastructure monitoring |
| Netdata | Real-time system monitoring |
| AWS CloudWatch | AWS resource and application monitoring |

Tool selection depends on budget, infrastructure, scale, and operational requirements.

### 6.2 Prometheus

Prometheus is an open-source monitoring and alerting toolkit.

It collects metrics from configured targets and stores them as time-series data.

Common concepts:

- Targets.
- Scraping.
- Metrics.
- Labels.
- Queries.
- Alert rules.

### 6.3 Grafana

Grafana is used to visualize monitoring data through dashboards.

Teams can create dashboards for:

- API performance.
- Server CPU and memory.
- Database activity.
- Request rates.
- Error rates.
- Infrastructure availability.

### 6.4 Example monitoring dashboard

A production API dashboard might contain:

```text
API Requests per Minute
API Error Rate
P95 Response Time
CPU Utilization
Memory Utilization
Database Connection Count
Background Queue Length
Server Availability
```

Dashboards should highlight meaningful operational information rather than displaying every available metric.

## 7. Application Health Checks

Health checks help determine whether an application or service is functioning correctly.

They are commonly used by load balancers, container platforms, deployment systems, and monitoring tools.

### 7.1 Liveness check

A liveness check determines whether an application process is alive and functioning sufficiently to continue running.

Example:

```javascript
app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive"
  });
});
```

### 7.2 Readiness check

A readiness check determines whether an application is ready to accept traffic.

It may check required dependencies such as:

- Database connectivity.
- Required configuration.
- Initialization completion.
- Critical external dependencies.

Example:

```javascript
app.get("/health/ready", async (req, res) => {
  try {
    await checkDatabaseConnection();

    res.status(200).json({
      status: "ready"
    });
  } catch {
    res.status(503).json({
      status: "not ready"
    });
  }
});
```

`checkDatabaseConnection()` represents a project-specific database health-check function.

### 7.3 Liveness vs readiness

| Liveness | Readiness |
|---|---|
| Checks whether the process is alive | Checks whether it can accept traffic |
| Helps detect stuck applications | Helps avoid sending traffic to unready applications |
| Failure may trigger a restart | Failure usually removes the instance from traffic |

A readiness failure should not automatically cause an application restart.

### 7.4 Health-check best practices

- Keep health endpoints lightweight.
- Use separate liveness and readiness checks.
- Avoid exposing sensitive information.
- Configure reasonable timeouts.
- Avoid making unnecessary expensive database queries.
- Test health checks during deployment.
- Monitor repeated failures.

## 8. Application Performance Monitoring (APM)

Application Performance Monitoring (APM) provides detailed visibility into application execution and performance.

APM tools help developers understand:

- Slow API endpoints.
- Database query performance.
- External service latency.
- Application errors.
- Transaction execution.
- Distributed request behavior.

### 8.1 Why APM is useful

Suppose users report that an API is slow.

Without APM, developers may need to inspect multiple logs manually.

With APM, they can investigate:

1. Which endpoint is slow?
2. Which requests are affected?
3. Which database query takes the most time?
4. Is an external service delaying the response?
5. Did a recent release introduce the problem?

### 8.2 Popular APM tools

- Datadog APM.
- New Relic APM.
- Elastic APM.
- Dynatrace.
- AppDynamics.
- OpenTelemetry-based observability platforms.

### 8.3 OpenTelemetry

OpenTelemetry is an open-source observability framework for generating and collecting telemetry data.

It supports:

- Traces.
- Metrics.
- Logs.

It helps standardize telemetry instrumentation across different applications and services.

Official documentation:

https://opentelemetry.io/docs/

## 9. Observability Planning Checklist

- [ ] Identify important application events.
- [ ] Define appropriate log levels.
- [ ] Implement structured logging.
- [ ] Avoid logging secrets and sensitive information.
- [ ] Identify key application metrics.
- [ ] Track request rates and error rates.
- [ ] Measure response-time percentiles.
- [ ] Configure infrastructure monitoring.
- [ ] Create useful dashboards.
- [ ] Implement liveness checks.
- [ ] Implement readiness checks.
- [ ] Identify suitable APM requirements.
- [ ] Plan log and metric retention.
- [ ] Restrict access to observability systems.

## 10. Key Takeaways

- Observability helps teams understand application behavior.
- Monitoring detects predefined problems; observability supports deeper investigation.
- Logs record events, metrics measure behavior, and traces follow requests.
- Structured logging makes production troubleshooting easier.
- RED and USE methods help organize monitoring.
- Percentiles reveal slow requests hidden by averages.
- Health checks help deployment systems determine application availability.
- APM provides detailed visibility into application performance.
- OpenTelemetry helps standardize telemetry collection.

## 11. Distributed Tracing

Distributed tracing helps developers understand how a request travels through multiple services.

For example, an e-commerce request might pass through:

1. API Gateway
2. Authentication Service
3. Product Service
4. Order Service
5. Payment Service
6. Database

A trace records the journey of a request across these components.

### Important tracing concepts

- **Trace:** The complete journey of a request.
- **Span:** An individual operation within a trace.
- **Trace ID:** A unique identifier for the complete request.
- **Span ID:** An identifier for an individual operation.
- **Parent Span:** The operation that initiated another span.

### Example

```text
Trace ID: abc123

API Request
  ├── Authentication (20 ms)
  ├── Product Service (40 ms)
  │     └── Database Query (15 ms)
  ├── Order Service (80 ms)
  │     └── Database Insert (25 ms)
  └── Response (10 ms)
```

### Distributed tracing tools

- OpenTelemetry
- Jaeger
- Grafana Tempo
- Zipkin
- Datadog APM
- New Relic

### Best practices

- Propagate trace context between services.
- Include trace IDs in application logs.
- Monitor slow spans.
- Avoid collecting unnecessary sensitive data.
- Sample traces appropriately in high-traffic systems.

---

## 12. Error Tracking and Exception Monitoring

Error tracking helps identify application failures and unexpected behavior.

Instead of discovering errors through user complaints, developers can receive alerts when failures occur.

### Common errors to monitor

- Unhandled exceptions
- Unhandled promise rejections
- API failures
- Database connection errors
- Authentication failures
- Third-party service failures
- Frontend JavaScript errors
- Background job failures

### Error tracking tools

- Sentry
- Bugsnag
- Rollbar
- Datadog Error Tracking
- New Relic

### Node.js error handling example

```javascript
process.on("uncaughtException", (error) => {
  console.error("Uncaught exception:", error);

  // Record the error using your monitoring service.
  // Begin controlled shutdown.
  process.exit(1);
});

process.on("unhandledRejection", (reason) => {
  console.error("Unhandled rejection:", reason);

  // Record the error and follow a controlled
  // shutdown strategy where appropriate.
});
```

These process-level handlers are last-resort safeguards, not replacements for proper error handling.

### Error tracking best practices

- Capture useful stack traces.
- Record request and trace IDs.
- Group duplicate errors.
- Track error frequency and trends.
- Identify the release version associated with an error.
- Never expose passwords, tokens, or sensitive personal data.
- Avoid silently swallowing exceptions.

---

## 13. Alerting and Notification Systems

Monitoring collects information. Alerting notifies the responsible team when action is needed.

Not every unusual metric requires an alert.

Alerts should focus on conditions that affect users, security, reliability, or business operations.

### Common alerts

| Condition | Example |
|---|---|
| High error rate | API errors exceed an agreed threshold |
| High latency | API response time becomes unusually slow |
| Service unavailable | Health check fails |
| High CPU | CPU usage remains elevated |
| High memory | Memory approaches its limit |
| Database issue | Database connections are exhausted |
| Disk space | Storage is nearly full |
| Queue backlog | Background jobs are accumulating |
| Certificate expiry | SSL certificate is nearing expiration |

### Alert severity

- **Critical:** Major service outage or serious security incident.
- **High:** Significant degradation affecting important functionality.
- **Medium:** Limited impact requiring investigation.
- **Low:** Informational condition or minor issue.

### Notification channels

- Email
- Slack
- Microsoft Teams
- SMS
- PagerDuty
- Opsgenie
- Incident management platforms

### Alerting best practices

1. Alert on symptoms users experience, not just infrastructure numbers.
2. Define severity and ownership.
3. Include useful diagnostic information.
4. Avoid duplicate notifications.
5. Set thresholds based on normal system behavior.
6. Test alert delivery.
7. Review noisy or unused alerts regularly.

---

## 14. Service Level Indicators, Objectives, and Agreements

Reliability needs measurable targets.

Three important concepts are SLI, SLO, and SLA.

### Service Level Indicator (SLI)

An SLI is a measurement of service performance.

Examples:

- API availability
- Request success rate
- Response latency
- Data processing success rate

### Service Level Objective (SLO)

An SLO is the target value for an SLI.

Example:

```text
SLI: Successful API requests

SLO: 99.9% successful requests
     over a rolling 30-day period
```

### Service Level Agreement (SLA)

An SLA is a formal agreement between a service provider and its customer. It may define service targets, responsibilities, and remedies when commitments are not met.

### Comparison

| Term | Meaning |
|---|---|
| SLI | What is measured |
| SLO | The target for that measurement |
| SLA | The formal service commitment |

### Error budget

An error budget represents the amount of unreliability allowed under an SLO.

For example, a 99.9% availability target allows approximately 0.1% unavailability during the measurement period.

Teams can use error budgets to balance feature development and reliability improvements.

---

## 15. Database Monitoring and Maintenance

Databases are critical components of most applications.

Database monitoring helps detect performance problems before they cause major failures.

### Important database metrics

- Query execution time
- Slow query count
- Active connections
- Connection pool usage
- CPU and memory consumption
- Database storage usage
- Index usage
- Lock waits
- Replication lag
- Transaction failures

### MySQL slow query logging

MySQL can record queries that exceed a configured execution time.

Example configuration:

```ini
slow_query_log = ON
long_query_time = 2
slow_query_log_file = /var/log/mysql/slow.log
```

The actual configuration location and permissions depend on the operating system and MySQL installation.

### MongoDB monitoring

Useful MongoDB metrics include:

- Operation execution time
- Connections
- Memory usage
- Index performance
- Replication health
- Document scan counts
- Query execution statistics

Useful commands:

```javascript
db.serverStatus();

db.currentOp();

db.collection.explain("executionStats").find({
  status: "active"
});
```

### Database maintenance checklist

- Review slow queries.
- Check missing or ineffective indexes.
- Monitor connection pools.
- Verify backup completion.
- Test database restoration.
- Monitor storage growth.
- Review replication health.
- Remove unnecessary data according to retention policies.

---

## 16. Infrastructure Monitoring

Infrastructure monitoring tracks the health and resource usage of servers and supporting systems.

### Important metrics

| Resource | Metrics |
|---|---|
| CPU | Usage, load average |
| Memory | Used memory, available memory, swap |
| Disk | Space, IOPS, disk latency |
| Network | Bandwidth, packet loss, latency |
| Processes | Running processes, restarts |
| Containers | CPU, memory, restarts |
| Server | Uptime, availability |

### Linux monitoring commands

Check memory:

```bash
free -h
```

Check disk space:

```bash
df -h
```

Check CPU and processes:

```bash
top
```

Check running processes:

```bash
ps aux
```

Check network connections:

```bash
ss -tulpn
```

Check system uptime:

```bash
uptime
```

### Infrastructure monitoring tools

- Prometheus
- Grafana
- Netdata
- Zabbix
- Datadog
- AWS CloudWatch

### Best practices

- Monitor resource usage continuously.
- Set alerts for capacity risks.
- Track resource trends over time.
- Monitor disk growth.
- Review unexpected process restarts.
- Plan capacity before reaching resource limits.

---

## 17. Uptime Monitoring

Uptime monitoring checks whether an application or service is reachable and responding.

It can detect outages from outside the application server.

### Types of uptime checks

**HTTP checks:** Verify that a URL returns an expected response.

**TCP checks:** Verify that a network port is reachable.

**DNS checks:** Verify that domain resolution works.

**Synthetic checks:** Simulate user actions to verify important workflows.

### Example

A monitoring service periodically requests:

```text
GET https://example.com/health
```

Expected response:

```json
{
  "status": "ok"
}
```

### Uptime monitoring tools

- UptimeRobot
- Better Stack
- Pingdom
- StatusCake
- Checkly

### Best practices

- Monitor important public endpoints.
- Check from more than one location when appropriate.
- Monitor critical user journeys.
- Configure outage notifications.
- Avoid exposing internal system information through public health endpoints.

---

## 18. Log Aggregation and Centralized Logging

In applications with multiple servers or services, logs may be distributed across many machines.

Centralized logging collects these logs in one searchable location.

### Why centralized logging matters

- Search logs across services.
- Investigate production incidents.
- Identify recurring failures.
- Correlate events using request IDs.
- Analyze application behavior.
- Retain logs according to operational and legal requirements.

### Common logging architecture

```text
Application Servers
       |
       v
Log Collectors
       |
       v
Log Processing
       |
       v
Centralized Log Storage
       |
       v
Search and Dashboards
```

### Popular tools

- Elastic Stack (Elasticsearch, Logstash, Kibana)
- Grafana Loki
- Fluent Bit
- Fluentd
- Splunk
- Datadog Logs
- AWS CloudWatch Logs

### Best practices

- Use structured logs.
- Include timestamps and service names.
- Include correlation and trace IDs.
- Apply retention policies.
- Restrict access to logs.
- Redact sensitive information.
- Monitor log ingestion and storage costs.

---

## 19. Dashboards and Operational Visibility

A dashboard presents important system information in a visual and understandable format.

Dashboards help developers and operations teams understand system health quickly.

### Useful dashboard sections

**Application health**
- Request rate
- Error rate
- Response latency
- Active users

**Infrastructure health**
- CPU usage
- Memory usage
- Disk space
- Network traffic

**Database health**
- Query latency
- Connections
- Slow queries
- Replication status

**Background processing**
- Queue length
- Job completion rate
- Failed jobs
- Processing duration

### Dashboard design principles

- Show the most important information first.
- Use clear labels and units.
- Display meaningful time ranges.
- Provide links to relevant logs and traces.
- Avoid unnecessary metrics.
- Make critical problems easy to identify.

---

## 20. Incident Management and Postmortems

An incident is an unplanned event that affects application availability, reliability, security, or functionality.

Incident management provides a structured way to respond and restore normal service.

### Incident response lifecycle

1. Detection
2. Acknowledgement
3. Assessment
4. Containment
5. Resolution
6. Recovery
7. Communication
8. Post-incident review

### Example incident

A production API becomes unavailable because the database connection limit has been reached.

Possible response:

1. Monitoring detects failed health checks.
2. The on-call engineer receives an alert.
3. The team investigates database connections.
4. Unnecessary connections are released or the affected service is stabilized.
5. Application health is verified.
6. Users and stakeholders receive appropriate updates.
7. The team investigates why the connection limit was reached.

### Postmortem

A postmortem documents what happened, why it happened, how it was resolved, and how similar incidents can be prevented.

A useful postmortem includes:

- Incident summary
- Impact on users and business
- Timeline of events
- Root causes and contributing factors
- Detection and response effectiveness
- Resolution details
- Corrective and preventive actions
- Assigned owners and deadlines

### Blameless postmortem principles

- Focus on systems and processes, not individuals.
- Encourage honest reporting.
- Identify contributing conditions.
- Turn lessons into measurable improvements.
- Track corrective actions until completion.

### Incident management checklist

- [ ] Define incident severity levels.
- [ ] Assign incident ownership.
- [ ] Maintain escalation procedures.
- [ ] Keep communication channels ready.
- [ ] Document incident timelines.
- [ ] Verify recovery before closing an incident.
- [ ] Conduct postmortems for significant incidents.
- [ ] Track follow-up actions.

## 21. Application Maintenance Fundamentals

Application maintenance is the continuous process of keeping software reliable, secure, efficient, and compatible with changing requirements.

Software maintenance does not stop after deployment.

Applications require regular improvements as users, technologies, infrastructure, and business requirements evolve.

### Types of software maintenance

| Type | Description | Example |
|---|---|---|
| Corrective | Fixing existing problems | Fixing a login failure |
| Adaptive | Adapting to environmental changes | Supporting a new Node.js version |
| Perfective | Improving existing functionality | Improving API response time |
| Preventive | Preventing future problems | Refactoring risky code |

### Maintenance activities

- Fix production bugs.
- Update dependencies.
- Monitor application performance.
- Review application logs.
- Apply security patches.
- Optimize database queries.
- Maintain infrastructure.
- Improve documentation.
- Review technical debt.
- Verify backups.

---

## 22. Backup and Recovery Strategies

Backups protect application data against accidental deletion, hardware failure, corruption, ransomware, and other incidents.

A backup strategy should cover both data and the information required to restore the application.

### What should be backed up?

- Database data
- Uploaded files
- Application configuration
- Infrastructure configuration
- Important deployment artifacts
- Encryption keys and secrets, using secure backup procedures

Never store backup credentials or encryption keys in publicly accessible locations.

### Types of backups

**Full backup:** Copies all selected data.

**Incremental backup:** Copies changes since the most recent backup.

**Differential backup:** Copies changes since the last full backup.

### Backup strategy example

```text
Daily:
- Database backup
- Important uploaded files backup

Weekly:
- Full backup verification
- Storage usage review

Monthly:
- Restore test
- Backup retention review
```

The appropriate schedule depends on how frequently data changes and how much data loss the business can tolerate.

### Example MongoDB backup

```bash
mongodump \
  --uri="mongodb://localhost:27017/taskflow" \
  --out="./backups/taskflow"
```

### Example MongoDB restore

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  ./backups/taskflow
```

Use secure credentials and appropriate access controls when running backup and restoration commands.

### Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 1 hour
```

The recovery strategy should aim to limit data loss to approximately one hour or less.

### Recovery Time Objective (RTO)

RTO defines the target time for restoring a service after a disruption.

Example:

```text
RTO = 2 hours
```

The service should be restored within the agreed two-hour target.

### Backup best practices

- Automate backups.
- Encrypt sensitive backups.
- Store copies separately from production.
- Define retention policies.
- Monitor backup failures.
- Test restoration regularly.
- Document recovery procedures.
- Restrict backup access.

A backup that has never been tested should not be assumed to be recoverable.

---

## 23. Disaster Recovery Planning

Disaster recovery is the process of restoring applications and infrastructure after a major disruption.

Possible disasters include:

- Complete server failure
- Cloud provider outage
- Database corruption
- Accidental data deletion
- Ransomware attack
- Data center failure
- Major configuration mistake

### Disaster recovery components

1. Critical application inventory
2. Backup strategy
3. Recovery objectives (RPO and RTO)
4. Infrastructure restoration procedure
5. Database restoration procedure
6. DNS and network recovery
7. Security and access recovery
8. Communication plan
9. Recovery testing

### Example recovery procedure

```text
Production Infrastructure Failure
          |
          v
Assess the Incident
          |
          v
Provision Replacement Infrastructure
          |
          v
Restore Application Configuration
          |
          v
Restore Database and Files
          |
          v
Deploy Application
          |
          v
Verify Health and Functionality
          |
          v
Restore Traffic
```

### Disaster recovery testing

Perform recovery exercises to verify that:

- Backups are usable.
- Infrastructure can be recreated.
- Application configuration is available.
- Database restoration works.
- DNS and networking can be restored.
- Recovery objectives are achievable.

---

## 24. Capacity Planning and Resource Management

Capacity planning ensures that infrastructure can handle current and expected workloads.

Without capacity planning, applications may experience slow responses, service outages, and unexpected infrastructure costs.

### Important capacity indicators

- CPU usage
- Memory consumption
- Disk usage
- Network bandwidth
- Database connections
- API request volume
- Queue backlog
- Concurrent users
- Storage growth

### Example capacity planning

Assume an application currently handles:

```text
Requests per minute: 1,000
Average CPU usage: 35%
Average memory usage: 50%
```

If traffic grows significantly, the team should evaluate whether existing infrastructure can support the increased workload.

Do not assume resource usage grows linearly. Load testing and historical measurements provide better estimates.

### Scaling strategies

**Vertical scaling**

Increase the resources of an existing server.

Examples:
- More CPU
- More RAM
- Faster storage

**Horizontal scaling**

Add more application instances or servers.

Examples:
- Multiple Node.js instances
- Load balancers
- Container orchestration

### Capacity planning checklist

- [ ] Review historical traffic.
- [ ] Identify resource bottlenecks.
- [ ] Estimate future demand.
- [ ] Test expected workloads.
- [ ] Monitor infrastructure costs.
- [ ] Define scaling thresholds.
- [ ] Plan for traffic spikes.

---

## 25. Dependency and Runtime Maintenance

Applications depend on external packages, frameworks, runtimes, and operating system components.

Outdated dependencies may introduce security vulnerabilities, compatibility issues, or performance problems.

### Dependency maintenance activities

- Review package updates.
- Monitor security advisories.
- Remove unused dependencies.
- Upgrade outdated packages.
- Review breaking changes.
- Test upgrades before production.
- Keep lockfiles committed.
- Maintain supported runtime versions.

### Node.js dependency inspection

List installed dependencies:

```bash
npm list --depth=0
```

Check outdated packages:

```bash
npm outdated
```

Check known vulnerabilities:

```bash
npm audit
```

Apply compatible fixes where appropriate:

```bash
npm audit fix
```

Do not blindly run force upgrades. Review proposed changes and test the application.

### Node.js runtime maintenance

Keep the Node.js runtime on a supported release line.

Before upgrading:

1. Review release notes.
2. Check package compatibility.
3. Upgrade in a development environment.
4. Run automated tests.
5. Test staging deployment.
6. Monitor production after release.

---

## 26. Technical Debt Management

Technical debt is the future cost created by choosing a quick or less maintainable solution instead of a better long-term approach.

Technical debt is not always bad. Sometimes a temporary shortcut is reasonable when delivery speed is important.

However, unmanaged technical debt makes future changes slower and riskier.

### Common examples

- Duplicate code
- Large controller files
- Missing automated tests
- Poor database design
- Unclear naming
- Outdated dependencies
- Missing documentation
- Inconsistent error handling
- Hardcoded configuration
- Unnecessary complexity

### Managing technical debt

1. Identify the problem.
2. Document its impact.
3. Estimate the effort required.
4. Prioritize by risk and business value.
5. Create improvement tasks.
6. Refactor in manageable steps.
7. Add tests to protect existing behavior.

### Example technical debt record

```text
Title:
Refactor order controller

Problem:
The controller contains validation,
business logic, and database operations.

Impact:
Difficult to test and maintain.

Proposed improvement:
Move business logic into a service layer.

Priority:
Medium

Status:
Planned
```

### Technical debt best practices

- Do not attempt to rewrite everything at once.
- Address high-risk debt first.
- Include refactoring in regular planning.
- Add tests before changing critical behavior.
- Track recurring maintenance problems.

---

## 27. Performance Maintenance

Performance optimization is an ongoing activity.

A system that performs well today may become slow as data volume, traffic, and application complexity increase.

### Common performance problems

- Slow database queries
- Missing indexes
- Excessive API requests
- Large response payloads
- Memory leaks
- Inefficient algorithms
- Blocking operations
- Poor caching strategies
- Unoptimized frontend assets
- Insufficient infrastructure resources

### Node.js memory monitoring

Basic process memory information:

```javascript
const memory = process.memoryUsage();

console.log({
  rss: memory.rss,
  heapTotal: memory.heapTotal,
  heapUsed: memory.heapUsed,
  external: memory.external
});
```

Important memory fields:

- `rss`: Total resident memory used by the process.
- `heapTotal`: Total V8 heap allocated.
- `heapUsed`: V8 heap currently used.
- `external`: Memory used by native objects associated with JavaScript objects.

### Performance maintenance checklist

- [ ] Review slow API endpoints.
- [ ] Analyze database query performance.
- [ ] Monitor memory consumption.
- [ ] Check CPU utilization.
- [ ] Review caching effectiveness.
- [ ] Remove unnecessary processing.
- [ ] Monitor background job duration.
- [ ] Run periodic load tests.
- [ ] Compare performance across releases.

---

## 28. Application Maintenance Schedule

A maintenance schedule helps teams perform important tasks consistently.

The following is an example schedule. Adjust it according to application criticality and operational needs.

### Daily

- Review critical alerts.
- Check application availability.
- Investigate major errors.
- Monitor failed background jobs.
- Verify backup execution.

### Weekly

- Review application logs.
- Investigate slow queries.
- Check infrastructure usage.
- Review dependency advisories.
- Examine error trends.

### Monthly

- Review technical debt.
- Update dependencies where appropriate.
- Test database restoration.
- Review access permissions.
- Analyze performance trends.
- Review monitoring alerts and dashboards.

### Quarterly

- Conduct disaster recovery exercises.
- Review architecture and infrastructure.
- Perform security reviews.
- Evaluate capacity requirements.
- Review retention policies.
- Update operational documentation.

---

## 29. Practical Example: Maintaining a Node.js Production Application

Consider TaskFlow, a task management application built with:

- Node.js
- Express.js
- MongoDB
- Redis
- Socket.IO
- PM2
- Nginx
- Docker

### Production maintenance workflow

**Step 1: Monitor application health**

Check the health endpoint:

```bash
curl http://localhost:5000/health
```

**Step 2: Review application processes**

```bash
pm2 status
```

Review process logs:

```bash
pm2 logs
```

**Step 3: Check server resources**

```bash
free -h
df -h
top
```

**Step 4: Review database performance**

Inspect slow queries, connection usage, and index performance.

**Step 5: Verify backups**

Check whether the latest database and file backups completed successfully.

**Step 6: Review application errors**

Inspect centralized logs and error tracking dashboards.

**Step 7: Update dependencies**

Review available updates and security advisories.

**Step 8: Test changes**

Run automated tests before deploying maintenance changes.

**Step 9: Deploy safely**

Use a controlled deployment process with rollback capability.

**Step 10: Verify production**

Check application health, API responses, error rates, and performance after deployment.

### Example maintenance record

```text
Application: TaskFlow
Date: 2026-12-03

Health:
Healthy

Application:
All PM2 processes online

Database:
Connections within expected range

Backups:
Latest backup verified

Errors:
No unresolved critical errors

Dependencies:
Updates reviewed

Action items:
- Investigate one slow query
- Review Redis memory usage

Status:
Maintenance completed
```

---

## 30. Common Application Maintenance Mistakes

Avoid these common mistakes:

1. Ignoring production alerts.
2. Treating successful backups as proof of recoverability.
3. Updating dependencies without testing.
4. Restarting services without investigating recurring crashes.
5. Ignoring memory and disk usage.
6. Keeping technical debt undocumented.
7. Logging sensitive information.
8. Creating too many noisy alerts.
9. Skipping disaster recovery exercises.
10. Making production changes without rollback plans.
11. Failing to assign maintenance ownership.
12. Ignoring user-reported performance problems.

---

## 31. Complete Observability and Maintenance Checklist

### Observability

- [ ] Structured application logging implemented.
- [ ] Appropriate log levels configured.
- [ ] Important application metrics collected.
- [ ] Distributed tracing configured where needed.
- [ ] Error tracking enabled.
- [ ] Health checks implemented.
- [ ] Monitoring dashboards created.
- [ ] Alerts configured and tested.
- [ ] Sensitive information excluded from logs.

### Reliability

- [ ] SLIs and SLOs defined where appropriate.
- [ ] Critical services monitored.
- [ ] Incident response process documented.
- [ ] Incident owners assigned.
- [ ] Postmortems conducted for significant incidents.

### Maintenance

- [ ] Regular dependency reviews scheduled.
- [ ] Runtime versions maintained.
- [ ] Database performance reviewed.
- [ ] Technical debt tracked.
- [ ] Performance reviewed periodically.
- [ ] Maintenance ownership assigned.

### Backup and recovery

- [ ] Automated backups configured.
- [ ] Backup encryption enabled where needed.
- [ ] Retention policy defined.
- [ ] Restore tests performed.
- [ ] RPO and RTO defined.
- [ ] Disaster recovery procedures documented.

### Infrastructure

- [ ] CPU and memory monitored.
- [ ] Disk space monitored.
- [ ] Network health monitored.
- [ ] Capacity requirements reviewed.
- [ ] Infrastructure costs monitored.
- [ ] Scaling strategy documented.

---

## 32. Final Recommendations

A reliable application requires more than successful deployment.

It requires continuous visibility, maintenance, testing, and improvement.

Remember these principles:

1. Monitor applications from the beginning.
2. Use logs, metrics, and traces together.
3. Create meaningful alerts.
4. Measure reliability using clear objectives.
5. Automate backups and test restoration.
6. Monitor databases and infrastructure.
7. Keep dependencies and runtimes supported.
8. Manage technical debt continuously.
9. Prepare for incidents before they happen.
10. Treat maintenance as a permanent part of software development.

Observability helps teams understand what is happening inside a system. Maintenance helps ensure the system continues working reliably over time.

## 33. Observability Maturity Levels

Observability can be introduced gradually as an application grows.

Not every project needs a complex monitoring platform from day one.

### Level 1: Basic visibility

- Application logs are available.
- Errors are recorded.
- Basic health endpoints exist.
- Server uptime is monitored.

### Level 2: Structured monitoring

- Structured logging is implemented.
- Application metrics are collected.
- Dashboards are available.
- Critical alerts are configured.

### Level 3: Advanced observability

- Distributed tracing is implemented.
- Centralized logging is available.
- Error tracking is integrated.
- Service-level objectives are defined.
- Incident response procedures are documented.

### Level 4: Mature operations

- Monitoring and alerting are automated.
- Reliability trends guide engineering decisions.
- Capacity planning is performed regularly.
- Incident reviews produce measurable improvements.
- Observability is integrated into deployment workflows.

The goal is not to reach the highest level immediately. Build capabilities according to system complexity and business needs.

---

## 34. Runbooks and Operational Documentation

A runbook is a document that explains how to perform a specific operational task or respond to a known problem.

Runbooks reduce confusion during production incidents.

### Examples of runbooks

- Restart an application safely.
- Restore a database backup.
- Investigate high CPU usage.
- Respond to an API outage.
- Renew an SSL certificate.
- Investigate failed background jobs.
- Roll back a deployment.

### Example runbook

```markdown
# Runbook: Node.js API Unavailable

## Symptoms
- API requests fail.
- Health endpoint returns an error.
- Monitoring reports service downtime.

## Investigation
1. Check PM2 process status.
2. Review application logs.
3. Check server CPU and memory.
4. Verify database connectivity.
5. Check Nginx configuration and logs.

## Resolution
1. Identify the root cause.
2. Apply the appropriate fix.
3. Restart the service only if required.
4. Verify the health endpoint.
5. Monitor error rates after recovery.

## Escalation
Contact the responsible infrastructure
or backend engineer if the issue persists.
```

### Runbook best practices

- Keep instructions clear and actionable.
- Include commands where useful.
- Document expected results.
- Include rollback or recovery steps.
- Assign an owner.
- Review documentation after major system changes.
- Never include passwords or secret tokens.

---

## 35. Maintenance Automation

Automation reduces repetitive work and helps teams perform maintenance consistently.

### Common automation opportunities

| Activity | Automation example |
|---|---|
| Backups | Scheduled database backups |
| Dependency checks | Automated update reports |
| Security checks | Dependency vulnerability scanning |
| Health checks | Periodic endpoint monitoring |
| Log cleanup | Log rotation |
| Notifications | Alerts for failed jobs |
| Deployment | CI/CD pipelines |
| Certificates | Automated certificate renewal |

### Example scheduled backup using cron

Open the cron configuration:

```bash
crontab -e
```

Example entry:

```bash
0 2 * * * /usr/local/bin/backup-taskflow.sh
```

This schedules the backup script to run daily at 2:00 AM, using the server's configured timezone.

### Automation safety

- Log automation results.
- Notify responsible people when critical tasks fail.
- Avoid overlapping backup jobs.
- Secure scripts and credentials.
- Test scripts before scheduling them.
- Verify that automated tasks actually complete.

---

## 36. Log Rotation and Retention

Application logs can consume significant disk space if they are not managed.

Log rotation prevents uncontrolled log growth.

### Why log rotation matters

- Controls disk usage.
- Maintains manageable log files.
- Supports retention requirements.
- Simplifies troubleshooting.
- Prevents disk exhaustion caused by logs.

### Linux logrotate example

Example configuration:

```text
/var/log/taskflow/*.log {
    daily
    rotate 14
    compress
    missingok
    notifempty
    copytruncate
}
```

This example rotates matching logs daily, retains up to 14 rotated files, and compresses them.

Choose rotation settings based on application logging behavior and operational requirements. For some applications, reopening log files is preferable to `copytruncate`.

### Log retention considerations

- Retain logs according to operational and legal requirements.
- Protect logs from unauthorized access.
- Avoid storing unnecessary personal information.
- Apply appropriate deletion policies.
- Monitor log storage costs.

---

## 37. Production Change and Maintenance Windows

Some maintenance activities can affect application availability.

A maintenance window is a planned period during which operational changes can be performed.

### Activities that may require maintenance planning

- Database migrations
- Major runtime upgrades
- Infrastructure changes
- Storage migrations
- Network configuration changes
- Breaking API changes
- Major dependency upgrades

### Maintenance planning checklist

1. Identify the change.
2. Evaluate potential impact.
3. Define the maintenance window if needed.
4. Notify affected stakeholders.
5. Verify backups.
6. Prepare rollback procedures.
7. Perform the change.
8. Validate application functionality.
9. Monitor after completion.
10. Document the outcome.

### Zero-downtime maintenance

Where appropriate, techniques such as rolling deployments, backward-compatible database migrations, and blue-green deployments can reduce downtime.

Zero downtime should not be promised unless the architecture and operational process actually support it.

---

## 38. Observability Cost and Data Management

Monitoring and observability services can become expensive as application traffic and data volume increase.

A good strategy collects useful information without retaining unnecessary data.

### Factors affecting observability costs

- Log volume
- Metrics cardinality
- Trace volume
- Data retention period
- Number of monitored services
- Data ingestion frequency
- Storage and query usage

### Cost optimization practices

- Use appropriate trace sampling.
- Avoid high-cardinality metric labels.
- Remove unnecessary debug logging from production.
- Set log retention policies.
- Filter repetitive or low-value events.
- Monitor observability platform costs.
- Choose retention periods based on actual requirements.

### Data privacy considerations

Observability data may contain sensitive information.

Never collect or expose:

- Passwords
- Authentication tokens
- Private encryption keys
- Payment credentials
- Unnecessary personal information
- Sensitive request payloads

Apply access controls and data retention policies to monitoring platforms as well as application databases.

---

## 39. Maintenance Ownership and Responsibilities

Maintenance should have clear ownership.

Without assigned responsibility, alerts may be ignored and important operational tasks may remain incomplete.

### Example responsibility model

| Responsibility | Owner |
|---|---|
| Application errors | Backend team |
| Frontend errors | Frontend team |
| Infrastructure monitoring | DevOps team |
| Database maintenance | Database administrator or assigned engineer |
| Security updates | Security and engineering teams |
| Backup verification | Operations team |
| Incident coordination | Incident commander or designated lead |

In smaller teams, one person may own several responsibilities.

### Ownership best practices

- Define primary and backup owners.
- Establish escalation paths.
- Document operational responsibilities.
- Review ownership when teams change.
- Ensure critical alerts always have a responsible recipient.

---

## 40. Final Observability and Maintenance Principles

Use these principles when designing and operating production systems:

1. Start monitoring before production launch.
2. Build logging into application architecture.
3. Collect metrics that help explain system behavior.
4. Use distributed tracing when requests cross multiple services.
5. Alert on actionable conditions.
6. Define reliability targets that matter to users.
7. Automate backups and regularly test restoration.
8. Maintain clear incident response procedures.
9. Keep operational runbooks updated.
10. Control log and monitoring costs.
11. Protect sensitive information in observability systems.
12. Assign clear maintenance ownership.
13. Review operational performance regularly.
14. Use incidents as opportunities to improve systems.

---

## Chapter 11 Completion Checklist

Before considering this chapter complete, verify that it covers:

- [ ] Observability fundamentals
- [ ] Monitoring and the three pillars
- [ ] Structured application logging
- [ ] Metrics and distributed tracing
- [ ] Health checks and APM
- [ ] Error tracking and alerting
- [ ] SLI, SLO, SLA, and error budgets
- [ ] Database and infrastructure monitoring
- [ ] Uptime monitoring and centralized logging
- [ ] Dashboards and incident management
- [ ] Application maintenance
- [ ] Backup and disaster recovery
- [ ] Capacity planning
- [ ] Dependency and runtime maintenance
- [ ] Technical debt and performance maintenance
- [ ] Runbooks and automation
- [ ] Log rotation and retention
- [ ] Maintenance windows
- [ ] Observability cost and data privacy
- [ ] Maintenance ownership


