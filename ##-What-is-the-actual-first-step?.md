# DevOps/SRE Startup Project: Product, Platform, and Learning Roadmap

**Status:** Working project guide  
**Environment:** Ubuntu on WSL, Docker Compose, Jenkins, Prometheus, Grafana, and Loki  
**Purpose:** Build a useful product while learning how a real engineering team plans, deploys, monitors, secures, and improves software.

> This is a hands-on learning environment designed to use realistic engineering practices. It currently runs on a single WSL host, so it is not a highly available production platform.

## 1. Project vision

We are treating this as a small startup engineering project, not as a collection of unrelated tool demos. We will build a useful website and the platform needed to deliver and operate it.

### Proposed product: Developer Operations Portal

The current website is a DevOps Resource Portal prototype. The proposed direction is to evolve it into an internal portal for a small engineering team. An engineer should be able to answer:

> What services do we run, who owns them, are they healthy, what version is deployed, and where are the instructions if something breaks?

### Initial product capabilities

Start with read-only, verifiable information:

1. **Service catalog:** service name, owner/team, environment, repository, and dependencies.
2. **Service health:** real health-check results from the running services, not decorative or hard-coded status values.
3. **Deployment history:** deployed version and Jenkins build status, once a safe integration is designed.
4. **Runbooks and incidents:** links to operating instructions and a simple record of incidents or exercises.

Do not begin with an automatic control panel that can restart services or alter infrastructure. First make the information correct, protect access, and establish an audit trail. Carefully scoped automation can be considered later.

### What to do with the current website

Keep the existing HTML as a prototype and starting point; do not assume it is a finished product. Before extending it:

- Confirm which displayed statuses and metrics are real and which are examples.
- Do not describe the WSL lab as a production cluster.
- The frontend currently uses browser-side local storage for its login behavior. That is not server-enforced authentication or role-based access control (RBAC).
- Never put database credentials, tokens, or other secrets in HTML or JavaScript delivered to a browser. If any pasted credentials are real, rotate them and remove them from the frontend.
- Decide the product requirements before choosing whether to keep the current frontend, change its language, or use an AI-assisted design tool. Any generated design must be reviewed, tested, and kept in a repository we control.

The goal is an attractive, meaningful product. Visual design matters, but it should represent real capabilities and accurate status.

## 2. DevOps, SRE, and decision-making

**DevOps** is a way of working that improves how software is built, tested, released, and operated. Some organizations also use DevOps as a team or job title.

**Site Reliability Engineering (SRE)** uses software engineering to improve service reliability. SRE work includes service-level goals, monitoring, incident response, capacity planning, recovery, and reducing repetitive manual work.

Responsibilities vary by organization, but decisions should involve the people accountable for the outcome:

| Role | Typical responsibility |
|---|---|
| Product owner or product manager | User needs, business value, priorities, and acceptance criteria |
| Developers and technical lead | Application behavior, code, tests, language, and frameworks |
| Architect or engineering lead | System boundaries, major dependencies, and technical direction |
| DevOps or platform engineer | Deployment automation, infrastructure, environments, and developer platforms |
| SRE | Reliability objectives, monitoring, incident response, capacity, and operational improvements |
| Security team | Security requirements, risk reviews, and security controls |
| Finance or cloud team | Budgets, provider accounts, cost allocation, and purchasing |

Language, framework, cloud provider, and infrastructure choices are usually shared decisions. Developers and the technical lead commonly own application-language choices. DevOps and SRE contribute operational requirements: buildability, support, security, observability, recovery, and cost. They should not choose a technology in isolation.

For a significant decision, use this process:

1. State the problem, users, and constraints.
2. Identify a small number of realistic options.
3. Compare cost, security, reliability, complexity, skills, and exit risks.
4. Test an option with a small proof of concept when useful.
5. Record the decision, reasons, owner, and conditions that might change it.

This short decision record is commonly called an **Architecture Decision Record (ADR)**.

## 3. Current system and what we know

The project already has a Docker Compose application and monitoring environment on WSL. Preserve it while learning; do not dismantle a working stack just to recreate the same setup.

```text
Users
  |
  v
NGINX load balancer (host port 80)
  |                         |
  v                         v
frontend_1                frontend_2
  \                         /
   \---- application backend ---- MongoDB

Docker containers -- cAdvisor ---------\
WSL Linux host ---- Node Exporter -------+--> Prometheus --> Grafana
Application metrics --------------------/                   |
Docker logs ---------------------------> Loki ---------------/

Jenkins --> current deploy.sh --> Docker image/container
```

### Components already used or configured

- **WSL Ubuntu:** Linux environment where the project is operated.
- **Docker Compose:** defines and runs the multi-service stack.
- **NGINX:** load-balances requests to the frontend containers.
- **Frontend containers:** Compose services `frontend_1` and `frontend_2`, with container names `app_node_1` and `app_node_2`.
- **Backend and MongoDB:** application service and database.
- **cAdvisor:** exposes container resource metrics.
- **Node Exporter:** exposes Linux/WSL host metrics.
- **Prometheus:** scrapes configured metrics targets.
- **Grafana:** visualizes Prometheus metrics.
- **Loki:** receives and stores container logs for viewing with Grafana.
- **Jenkins:** is already set up and has a job for building/deploying the app.

Container metrics and WSL host metrics are different: cAdvisor monitors containers; Node Exporter monitors the Linux environment. Node Exporter in WSL does not by itself monitor the Windows host.

### Current limitations

- The environment is a single WSL host. Host failure takes down the services hosted there.
- We have not yet verified every service health check, alert, backup, or recovery procedure.
- A dashboard can show "No data" when its Prometheus data source or job/instance variables do not match the labels on the metrics.
- The README describes a cron-based self-healing monitor, but the root user's crontab entries for `monitor.sh` and `dockerstop.sh` are commented out. This cron configuration does not schedule either job.
- The inspected `monitor.sh` checks `http://localhost` and attempts to start `my-devops-container`. The known Compose stack uses a load balancer on host port 80 and containers named `production_load_balancer`, `app_node_1`, and `app_node_2`; the script therefore does not target a known current container.
- The script's log path uses `$HOME/devops_project/monitor.log`, and the commented cron example points to `/root/devops_project/monitor.sh`; the project path shared in this session is `/opt/devops_project`. Verify and correct paths before considering the script for use.
- The monitor writes a "HEALTHY" line on every successful check. If scheduled frequently, this can grow the log continuously. It also has no explicit curl timeout.
- The website is a prototype. Its browser-side status indicators are not proof that its services are healthy.
- The existing shell monitor is not active through the crontab shown. Do not uncomment it as-is: its target container and paths do not match the known deployment, and its behavior has not been tested safely.

## 4. Jenkins: what it is and how this job currently works

**Jenkins** is an automation server. It runs jobs or pipelines in response to a person, a schedule, or a code change. A job can check out code, run tests, build an artifact such as a Docker image, deploy it, and verify that the service is healthy.

The intended workflow is:

```text
Code change
  -> Jenkins checks out the intended revision
  -> automated tests and checks
  -> build a versioned image
  -> deploy to the intended environment
  -> verify health
  -> report the result and retain rollback information
```

Based on the Jenkins screenshot and `deploy.sh` shared so far:

- The job is named `devops-portal-deployer`.
- Its source-control setting appears to be **None**; this should be verified in Jenkins.
- The screenshot shows a shell build step rather than a pipeline definition.
- The step runs the deployment script with a version supplied on standard input, for example `echo "1.7.0" | ./deploy.sh`.
- The job screenshot does not show a configured Git trigger. Confirm the actual job settings before treating it as fully automated.
- The script builds `my-custom-app:<version>`, removes a container named `my-live-app` if present, then tries to start a new container publishing host port 80.

This is a useful first automation exercise, but it is not yet a safe deployment pipeline for the Compose stack. It does not show automated tests, a health check, approval, rollback, or deployment through the existing load balancer.

### Deployment attempt and observed result

The `my-custom-app:1.7.0` image built successfully. Starting the standalone `my-live-app` container then failed because host port 80 was already allocated by the Compose load balancer. This confirms that the script targets a different deployment model from the currently running Compose stack.

The script uses `set -e`, so it stopped after Docker reported the port-binding error and did not print its success message. Before changing or rerunning the job, check which containers are running and decide on one deployment source of truth. Do not let a standalone `docker run -p 80:80` deployment compete with the load balancer.

We will later adapt the Jenkins deployment to the chosen Compose workflow, add health verification, and define recovery. No deployment should be called successful merely because an image built or a container command was attempted.

## 5. Realistic project workflow

Use the same small workflow for each project task:

1. **Understand the need:** Who needs this, what problem does it solve, and what is out of scope?
2. **Record acceptance criteria:** What observable result proves the task is done?
3. **Assess risk:** What might break, what data is affected, and how will we recover?
4. **Plan the change:** Select tools based on requirements, existing skills, cost, security, and support.
5. **Implement a small change:** Keep it reviewable and avoid unrelated changes.
6. **Test before deployment:** Run relevant application, configuration, and security checks.
7. **Deploy to the intended environment:** Use a versioned artifact and a controlled process.
8. **Verify after deployment:** Check service health, logs, metrics, and user-facing behavior.
9. **Record the outcome:** Link the change to its task, test evidence, deployment version, and any follow-up.
10. **Learn and improve:** If a failure occurred, record the cause and preventive action without blame.

For a real organization, confirm owners early: who owns the application, who approves production changes, who responds to alerts, and who restores the database?

## 6. Roadmap: learn and improve in safe stages

Phases can overlap, but each should have a clear outcome. We will keep the current working stack intact while using isolated test services or environments for risky learning.

### Phase 0 - Establish the baseline and protect access

**Work**

- Inventory services, ports, networks, volumes, health checks, and dependencies.
- Confirm where Jenkins runs and what its agent can access.
- Verify the actual Jenkins job settings, `deploy.sh`, `monitor.sh`, and cron schedule.
- Treat the cron-based self-healing claim as unverified/inactive until a correct, bounded, and tested recovery design is agreed.
- Check which credentials are real and rotate any that have been exposed.
- Record current running containers and how to restore the known-good state.

**Done when:** the architecture and current deployment path are documented accurately, and no known secret remains in frontend code or tracked files.

### Phase 1 - Define the product and service requirements

**Work**

- Identify the portal's users and their most important tasks.
- Define the initial service-catalog, real-health, deployment-history, and runbook features.
- Choose measurable acceptance criteria for each feature.
- Define what "healthy" means for the website and its dependencies.
- Decide what information may be visible to which users.

**Done when:** a small product brief, service map, and first prioritized tasks exist.

### Phase 2 - Establish source control and team work

**Work**

- Confirm the project's Git repository and what files are versioned.
- Use issues or tickets with descriptions, acceptance criteria, risk, and test evidence.
- Review changes before merging.
- Record important technical choices in ADRs.

**Done when:** each change can be traced from a task to a reviewed commit and its validation.

### Phase 3 - Learn the application on WSL, then containerize deliberately

The desired learning progression is to understand a service running directly in Linux first, then package the same service in Docker, and then orchestrate it. The existing project already uses Docker Compose, so do not break or remove it to simulate an earlier phase.

**Work**

- Use an isolated, non-production test service to learn the WSL-native run/build/test process.
- Capture its requirements and a repeatable smoke test.
- Containerize that same service and compare behavior with the WSL-native version.
- Keep the existing Compose stack as a separate, working environment.

**Done when:** the same application can be started and checked in both environments, and the difference is understood.

### Phase 4 - Improve the existing Jenkins pipeline

**Work**

- Understand the current job and its execution environment before editing it.
- Connect source control if appropriate and make the source revision explicit.
- Add automated checks and tests before deployment.
- Build and tag an immutable, versioned image.
- First deploy to a test target, not the live port.
- Add a health check, clear failure reporting, and a tested rollback path.
- Store credentials in Jenkins credential management or another approved secret store, not in scripts or repository files.
- Prevent two pipelines from deploying to the same environment at the same time.

**Done when:** a known code revision can be built, tested, deployed to test, verified, and rolled back through a repeatable job.

### Phase 5 - Make the Compose deployment safe

**Work**

- Choose Compose as the deployment mechanism for the current multi-container application unless a documented requirement says otherwise.
- Deploy the frontend through the existing NGINX/load-balancer arrangement instead of starting another standalone container on host port 80.
- Add or verify health checks and sensible startup/shutdown behavior.
- Practice updating one frontend while the other can still serve traffic.
- Test rollback with a previously built image.

**Done when:** deployment behavior is predictable, health is verified, and a failed release can be recovered. Zero downtime is a goal only where the number of healthy instances and architecture make it achievable.

### Phase 6 - Make observability useful to responders

**Work**

- Verify Prometheus targets and the labels used by dashboards.
- Use real application health and metrics rather than mock frontend values.
- Add a small number of actionable alerts, such as a failed health check, unavailable scrape target, sustained high memory use, or low disk space.
- For each alert, document its meaning, owner, first checks, and recovery steps.
- Test alerts and confirm that they do not produce unnecessary noise.

**Done when:** a responder can detect a defined failure, find relevant evidence, and follow a useful runbook.

### Phase 7 - Practice incidents, backups, and recovery

**Work**

- Perform controlled tests such as stopping a frontend or making a test dependency unavailable.
- Record expected behavior, observed behavior, detection time, recovery, and follow-up work.
- Back up MongoDB and test restoring into an isolated environment.
- Review container OOM behavior without assuming that an OOM event always means the whole container stopped.

**Done when:** recovery has been demonstrated, not merely assumed, and each exercise produces useful learning.

### Phase 8 - Migrate tools deliberately, without service interruption where possible

Tool migration is for a real learning or business reason, not just to collect tools. Before a migration, document feature needs, cost, risks, compatibility, data movement, support, and rollback.

#### Jenkins to GitHub Actions example

1. Keep Jenkins as the known-good deployment path.
2. Recreate build and test steps in GitHub Actions without deploying to the live environment.
3. Run both systems against the same revisions and compare artifacts and test results.
4. Test the new deployment process in an isolated environment.
5. Choose a controlled cutover and keep Jenkins available for rollback.
6. Ensure only one system can deploy to the same environment at a time.

Moving CI checks can usually be done without application downtime because those checks do not have to change the running service. Moving continuous delivery is more sensitive. Zero downtime depends on deployment design and healthy application instances; it cannot be promised by a tool migration alone.

The same approach applies to other tools: write down why a replacement is needed, validate it beside the current tool, plan data/configuration migration, and retain a tested rollback path.

**Done when:** the replacement meets agreed requirements, produces equivalent verified results, has an owner, and the old path can be restored during the transition.

### Phase 9 - Move the same application to local Kubernetes

Only after the Compose deployment is understood:

- Evaluate a local WSL-compatible cluster such as Minikube or kind, based on host resources and the learning objective.
- Map Compose services to Kubernetes concepts such as Deployments, Services, ConfigMaps, Secrets, probes, and persistent storage.
- Deploy the same versioned application image.
- Test health checks, service discovery, scaling, rollout, and rollback.
- Keep secrets out of images and source control.

**Done when:** the application can be deployed, observed, updated, and rolled back on the local cluster, and the operational differences from Compose are documented.

### Phase 10 - Consider cloud or production architecture only with requirements

AWS, Azure, GCP, or on-premises infrastructure should be chosen from business, geographic, security, compliance, reliability, cost, and team-skill requirements. Do not select a provider just because it is popular.

Before creating billable infrastructure, estimate ongoing costs and get the appropriate approval. A local cluster is sufficient for learning Kubernetes fundamentals.

**Done when:** there is a documented decision, cost estimate, security review, ownership model, and recovery plan for the selected environment.

### Phase 11 - Add carefully controlled AI assistance

AI may help summarize logs, explain alerts, draft a diagnosis, or suggest a change. Begin with read-only assistance:

1. AI summarizes evidence from a test alert.
2. A person checks whether the evidence supports the diagnosis.
3. AI proposes a specific action.
4. A person approves any operational action.
5. Actions are limited, logged, and verified.
6. Consider narrow, reversible automation only after repeated safe tests.

Do not give an AI agent broad production access as an initial experiment.

## 7. Free and open-source tools for team-style practice

Use the smallest set that supports the current task:

| Need | Current or possible tool |
|---|---|
| Source control and review | Git and GitHub, or a self-hosted alternative if there is a reason |
| CI/CD | Jenkins is already set up; GitHub Actions is a possible migration exercise |
| Local services | Docker Compose |
| Metrics and dashboards | Prometheus and Grafana |
| Logs | Loki |
| Host metrics | Node Exporter |
| Container metrics | cAdvisor |
| Infrastructure automation | Compose for the current stack; OpenTofu later if cloud infrastructure is in scope |
| Repeated machine configuration | Ansible if a real repeatable setup need emerges |
| Container image checks | Trivy in a later security phase |
| Local Kubernetes | Minikube or kind, selected after checking WSL resources |
| Diagrams | Mermaid or diagrams.net |
| Tickets | GitHub Issues or a self-hosted tool such as Forgejo, chosen based on the learning goal |

Self-hosted software may have no license fee but still requires time, storage, updates, backups, and security. Avoid installing multiple tools that solve the same problem unless comparing them is the explicit learning exercise.

## 8. Work-item template

Use this format for project issues:

```text
Title:
User/business need:
Current behavior:
Expected behavior:
Acceptance criteria:
Risks and dependencies:
Implementation plan:
Test and verification:
Rollback or recovery:
Result and lessons learned:
```

Example:

```text
Title: Deploy the portal through the existing Compose load balancer

User/business need:
Release a new portal version without competing for the host's port 80.

Acceptance criteria:
- Jenkins builds a versioned image.
- The image is deployed using the selected Compose workflow.
- The load balancer continues serving a healthy frontend during the update,
  where the current architecture permits it.
- A failed health check stops the release and reports a clear failure.
- The previous image can be restored using a documented procedure.

Risks and dependencies:
- Port 80 is already bound by the Compose load balancer.
- Confirm Compose service names, health checks, and Jenkins Docker access.

Test and verification:
- Test in an isolated environment first.
- Check the service health endpoint, container status, logs, and dashboard.

Rollback or recovery:
- Restore the last known-good image and verify the service.
```

## 9. Working principles

- Explain why a change is needed before choosing a tool.
- Prefer small, reviewable, reversible changes.
- Keep development, test, and production-like environments distinct.
- Do not use real credentials in HTML, screenshots, logs, or tracked configuration.
- Verify behavior after deployment; a successful build is not proof of a healthy release.
- Avoid claiming high availability, self-healing, RBAC, or zero downtime until each is implemented and tested.
- Treat incidents as opportunities to improve systems and documentation, not to blame people.
- Use AI to accelerate learning and drafting, but verify generated code, configurations, designs, and recommendations.

## 10. Immediate next steps

1. Preserve the running Compose stack and record its current state.
2. Confirm Jenkins controller/agent location, job settings, source-control configuration, and build history.
3. Review the current `deploy.sh`, Compose service definitions, `monitor.sh`, and cron configuration together.
4. Rotate any credentials that were real and remove secrets from browser-delivered HTML.
5. Define the first portal user and the exact information the first useful page must show.
6. Create the first project issue: route a test deployment through Compose, verify health, and document rollback.

The first task is understanding and making the current system safe. Then we can improve the website and pipeline in small, verifiable stages.
