---
title: Documentation
description: What Shipwick is, who it is for, and how this documentation is organized.
---

# Documentation

Shipwick runs Docker applications on a single Linux server of your own: rolling deployments with health checks and rollback, HTTPS, jobs, backups, secrets and a dashboard, from one small `deploy.yaml`. This page says what it is, what it is not, and where to find things.

<div class="paths">
<div class="path">
<header>
<h3>I just want to deploy</h3>
<img src="/img/wick-check.svg" alt="" width="56" height="56">
</header>
<ol>
<li><a href="/docs/getting-started/install-cli">Install the CLI</a> on your laptop, one command</li>
<li><a href="/docs/getting-started/install">Install on a server</a>, one command from your laptop</li>
<li><a href="/docs/getting-started/first-deployment">Your first deployment</a>, from <code>init</code> to a URL</li>
</ol>
<p>You need a Linux server you can reach over SSH, a domain, and your project. <code>shipwick init</code> writes the Dockerfile for a Node, Next.js, Nuxt, SvelteKit, Remix, Astro, .NET, Go or Python project, and a folder of static files needs no container at all. <a href="/docs/getting-started/how-it-fits">How it fits together</a> is the picture in one page.</p>
</div>
<div class="path">
<header>
<h3>I run servers for a living</h3>
<img src="/img/wick-watch.svg" alt="" width="56" height="56">
</header>
<ol>
<li><a href="/docs/concepts/overview">Architecture</a>: what runs where, what is stored, how the parts talk</li>
<li><a href="/docs/security">Security</a>: the trust model, tokens and sign-in, and how to expose the API</li>
<li>Reference: <a href="/docs/reference/deploy-yaml">deploy.yaml</a>, <a href="/docs/reference/cli">CLI</a>, <a href="/docs/reference/api">API</a>, <a href="/docs/reference/agent-configuration">Agent configuration</a></li>
</ol>
<p>Every field, command, variable and endpoint is documented; every number in the reference was measured.</p>
</div>
</div>

## What Shipwick is

Shipwick is a single agent that runs on your server and turns a `deploy.yaml` into running, supervised containers.

```yaml
# deploy.yaml
name: my-api
build: .
port: 8080
domain: api.example.com
replicas: 2
```

```bash
shipwick deploy
```

It is for developers and small teams running 1–20 applications on a VPS — Hetzner, DigitalOcean, OVH, EC2 or similar — who want Docker in production without writing their own deploy scripts, restart logic, health checks, rollbacks and reverse-proxy configuration.

- **One binary, one SQLite file.** No cluster, no control plane, no external database.
- **Docker is the runtime.** Anything that runs with `docker run` runs on Shipwick. The image is pulled from a registry, or built on your machine by `shipwick deploy` and sent to the server; no registry is needed for that.
- **A failed deployment never takes down the version that works.**

The parts:

| Part | Role |
|---|---|
| Agent | Runs on the server. Owns the deployment lifecycle, supervises containers, configures Caddy. Keeps its state in SQLite. |
| `shipwick` | The command-line client, for your laptop and for CI. Builds images with `build: .`, uploads static folders, and installs the server over SSH. |
| Dashboard | The same information and everyday actions in a browser. |
| Caddy | Serves application domains over HTTPS, and static sites straight from disk. The agent tells it what to route where. |

## What Shipwick is not

Shipwick is for one server, by design. It schedules nothing across machines, runs no service mesh and has no extension model. The agent builds no images: with `build: .` the build runs on your machine, and the server only loads the result. It needs no external database or queue.

When one server is no longer enough, you have outgrown Shipwick. Until then, it is the whole platform.

::: info Status: stable
From 1.0 on, `deploy.yaml`, the API and the files on the server change only with a migration and a documented upgrade, a minor release removes and renames nothing, and a 1.x CLI works against any 1.x agent: [Versions and compatibility](/docs/versions) says what that means in full, and the [changelog](https://github.com/shipwick/shipwick/blob/main/CHANGELOG.md) names every change.
:::

## How the documentation is organized

### Getting started

Install the CLI and the server, then deploy an application.

- [How it fits together](/docs/getting-started/how-it-fits) — what runs where, which parts you need, the order to set up a fresh server in, and the problems people meet on the way
- [Install the CLI](/docs/getting-started/install-cli)
- [Install Shipwick on a server](/docs/getting-started/install)
- [Install from a package](/docs/getting-started/install-from-a-package)
- [Your first deployment](/docs/getting-started/first-deployment)

### Concepts

How Shipwick works and why it behaves the way it does.

- [Architecture](/docs/concepts/overview)
- [Deployments](/docs/concepts/deployments)
- [Rollback](/docs/concepts/rollback)
- [Health checks and supervision](/docs/concepts/health-and-supervision)
- [Routing and HTTPS](/docs/concepts/routing-and-https)
- [Resource limits and metrics](/docs/concepts/resources)
- [Security](/docs/security)
- [Versions and compatibility](/docs/versions)

### Tasks

How to do one specific thing.

**Deploy and run**

- [From Docker Compose](/docs/tasks/from-docker-compose)
- [Coming from Dokku](/docs/tasks/coming-from-dokku)
- [Coming from Coolify](/docs/tasks/coming-from-coolify)
- [Deploy from CI](/docs/tasks/deploy-from-ci)
- [Deploy from GitLab CI](/docs/tasks/deploy-from-gitlab)
- [Deploy from Azure Pipelines](/docs/tasks/deploy-from-azure-pipelines)
- [Staging and production](/docs/tasks/staging-and-production)
- [Scan an image before it is deployed](/docs/tasks/scan-images)
- [Roll back and redeploy](/docs/tasks/roll-back)
- [Get deploy.yaml back from the server](/docs/tasks/get-the-configuration-back)
- [See what is running: applications, status and logs](/docs/tasks/inspect-and-logs)
- [Find out why it died](/docs/tasks/find-out-why-it-died)
- [Use the dashboard](/docs/tasks/dashboard)
- [Run scheduled jobs and one-off commands](/docs/tasks/jobs)
- [Call one application from another](/docs/tasks/call-another-application)
- [Keep secrets on the server](/docs/tasks/secrets)
- [Pull from private registries](/docs/tasks/private-registries)

**Domains and HTTPS**

- [Serve several hostnames and redirect www](/docs/tasks/several-hostnames)
- [Share a hostname by path and configure the proxy](/docs/tasks/paths-and-proxy)
- [Put Cloudflare in front of the server](/docs/tasks/cloudflare)
- [Admit Cloudflare only](/docs/tasks/cloudflare-only)
- [Use a certificate of your own](/docs/tasks/certificates)
- [Expose a service that is not HTTP](/docs/tasks/non-http-services)

**Data and backups**

- [Run a database or other stateful application](/docs/tasks/stateful-applications)
- [Back up and restore volumes](/docs/tasks/backups)
- [Bring a lost server back](/docs/tasks/restore-the-agent-state)
- [Move to a new server](/docs/tasks/move-to-a-new-server)
- [Keep a second server ready](/docs/tasks/standby)
- [Where your data is](/docs/tasks/where-your-data-is)

**Access**

- [Create tokens for CI and teammates](/docs/tasks/tokens)
- [Sign in with your company's accounts](/docs/tasks/sign-in)
- [See who changed what](/docs/tasks/audit)
- [Rotate the encryption key](/docs/tasks/rotate-the-encryption-key)
- [Keep the encryption key off the server's disk](/docs/tasks/key-off-the-disk)

**Watch**

- [Get notified](/docs/tasks/notifications)
- [Get alerts and scrape metrics](/docs/tasks/alerts-and-metrics)
- [See what the proxy served](/docs/tasks/traffic)

**The server**

- [Prepare a server](/docs/tasks/prepare-a-server)
- [Upgrade Shipwick](/docs/tasks/upgrade)
- [Verify a release](/docs/tasks/verify-a-release)
- [When things break](/docs/tasks/when-things-break)
- [Reach the API without a hostname](/docs/tasks/access-without-a-hostname)
- [Run behind a corporate proxy or without internet](/docs/tasks/corporate-network)
- [The Docker socket](/docs/tasks/less-than-the-docker-socket)

### Reference

Every field, command, variable and endpoint.

- [deploy.yaml](/docs/reference/deploy-yaml), and `shipwick.yaml` for several applications
- [shipwick](/docs/reference/cli)
- [Agent configuration](/docs/reference/agent-configuration)
- [REST API](/docs/reference/api)

### Security

An admin token is equivalent to root SSH access to the server. Read [Security](/docs/security) before you put Shipwick on a machine that matters. [Where your data is](/docs/tasks/where-your-data-is) collects what a server stores, encrypts, logs and sends, for whoever has to answer a questionnaire about it.

## Source and license

Shipwick is open source under the Apache License 2.0. The source, the issue tracker and the releases are at [github.com/shipwick/shipwick](https://github.com/shipwick/shipwick).
