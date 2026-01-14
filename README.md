# CCC Operations Stack

Infrastructure monitoring and security tools for Triple C Consulting.

## Overview

This project sets up essential operations infrastructure on the CCC Mac Desktop server (10.0.0.217):

| Tool | Purpose | Port |
|------|---------|------|
| **Uptime Kuma** | Service monitoring & status pages | 3001 |
| **Vaultwarden** | Password management (Bitwarden-compatible) | 8080 |

## Why These Tools?

### Uptime Kuma
- **Know before clients do** - Get Slack alerts when services go down
- **Professional image** - Public status page shows reliability
- **Historical data** - Track uptime percentages over time

### Vaultwarden
- **Security** - No more passwords in spreadsheets or sticky notes
- **Team sharing** - Secure credential sharing for CCC team
- **Instant offboarding** - Revoke access immediately when needed

## Phases

### Phase 1: Uptime Kuma (Issues #1-5)
Deploy monitoring to track:
- Helpdesk (desk.cccops.com)
- MediaMTX streams (ports 8554, 8888, 8889)
- n8n automation (port 5678)
- cccops.com website

### Phase 2: Vaultwarden (Issues #6-10)
Deploy password manager:
- Self-hosted Bitwarden alternative
- Organization structure for CCC
- Browser extension integration
- Credential migration

## Server Info

| Property | Value |
|----------|-------|
| **Server** | Mac Desktop |
| **IP Address** | 10.0.0.217 |
| **OS** | macOS |
| **Docker** | Required |

## Getting Started

1. Check the [Issues](../../issues) tab
2. Start with Issue #1 (Phase 1 Overview)
3. Complete issues in order
4. Ask questions in Slack

## Resources

- [Uptime Kuma GitHub](https://github.com/louislam/uptime-kuma)
- [Vaultwarden GitHub](https://github.com/dani-garcia/vaultwarden)
- [Docker Documentation](https://docs.docker.com/)

## Questions?

- Slack: CCC workspace
- Email: jon@cccops.com
