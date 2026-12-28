# Homelab as Code

Infrastructure-as-code and configuration management repository for a self-hosted Proxmox VE homelab running containerized services and centralized observability across Debian LXC hosts.

## Overview & Problem Statement

Managing self-hosted media, personal cloud, and monitoring services manually across multiple Linux containers leads to configuration drift, inconsistent package updates, and fragile deployments. This repository centralizes all Docker Compose service definitions, host inventories, and Ansible automation playbooks in Git to provide repeatable, auditable, multi-host operations.

## Architecture

```mermaid
flowchart TB
    subgraph Proxmox["Proxmox VE Host (babynas / proxmox.lan)"]
        Proxy["proxy.lan (VMID 102)\nNon-Docker LXC"]
        Media["media.lan (VMID 103)\nJellyfin, *arr stack, Navidrome"]
        Cloud["cloud.lan (VMID 104)\nImmich, Valkey, Postgres"]
        Monitor["monitor.lan (VMID 105)\nPrometheus, Grafana, Loki, Portainer"]
    end

    Ansible["Ansible Automation\n(Inventory + Playbooks)"] --> Proxmox
    Media -->|"Metrics & Logs\n(Node Exporter, cAdvisor, Alloy)"| Monitor
    Cloud -->|"Metrics & Logs\n(Node Exporter, cAdvisor, Alloy)"| Monitor
    Proxmox -->|"PVE Exporter"| Monitor
```

## Tech Stack & Key Features

- **Virtualization & OS**: Proxmox VE, Debian LXC containers
- **Automation & Configuration Management**: Ansible (`serial: 1` rolling execution, host/group vars, modular task includes)
- **Containerization**: Docker, Docker Compose
- **Observability**: Prometheus, Grafana, Loki, Grafana Alloy, Node Exporter, cAdvisor, Blackbox Exporter, PVE Exporter, SNMP Exporter, Speedtest Exporter
- **Hosted Workloads**:
  - **Cloud**: Immich (photo/video management) backed by Valkey and PostgreSQL (VectorChord)
  - **Media**: Jellyfin, Navidrome, Sonarr, Radarr, Prowlarr, Bazarr, qBittorrent, Telegram Downloader
  - **Operations**: Portainer CE, What's Up Docker (WUD)

## Implementation Details & Technical Highlights

- **Selective Project Deployment**: `deploy-compose.yml` and `copy-deploy-compose.yml` accept project filters (`-e p=<project>` or `all`) with pre-task assertions that validate project names against the Ansible inventory before execution.
- **Rolling Execution**: Playbooks run with `serial: 1` across `docker` hosts to isolate failures and prevent simultaneous service disruption.
- **Automated System Maintenance**: `update-system.yml` handles APT cache updates, `dist`/`safe` upgrades differentiated by host group (`proxmox` vs. `lxc`), and `/var/run/reboot-required` detection.
- **Shared Telemetry Pattern**: Every Docker-enabled LXC runs a standardized `shared/compose/monitoring` stack (Node Exporter, cAdvisor, Grafana Alloy) that ships host metrics, container metrics, and logs to the central `monitor` host.

## Project Structure

```text
.
├── ansible.cfg                  # Ansible configuration defaults
├── inventory/
│   ├── hosts.yml                # Proxmox and LXC host definitions
│   ├── group_vars/              # Group-level variables (lxc, proxmox)
│   └── host_vars/               # Per-host compose project mappings
├── playbooks/
│   ├── audit.yml                # Host and service auditing
│   ├── check-compose.yml        # Compose validation checks
│   ├── copy-compose.yml         # Config synchronization
│   ├── deploy-compose.yml       # Controlled Compose deployment
│   ├── copy-deploy-compose.yml  # Sync + deploy pipeline
│   ├── update-system.yml        # Rolling APT upgrades & reboot checks
│   └── tasks/                   # Reusable task includes (sync-config, manage-compose)
└── docker/
    ├── cloud/                   # Immich, Valkey, PostgreSQL stacks
    ├── media/                   # Media & automation stacks
    ├── monitor/                 # Prometheus, Grafana, Loki, exporters, Portainer
    └── shared/                  # Per-host telemetry agents (Alloy, cAdvisor, Node Exporter)
```
