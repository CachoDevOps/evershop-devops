# evershop-devops

Homelab DevOps: despliegue de **[EverShop](https://github.com/evershopcommerce/evershop)** (e-commerce open source en Node.js + PostgreSQL) sobre infraestructura propia, construida desde cero.

El proyecto empieza en el hardware: un servidor físico con **Proxmox VE**. Sobre esa base se va construyendo el resto de la pila: infraestructura como código, gestión de configuración, contenedores, CI/CD, observabilidad, Kubernetes y cloud.

> Proyecto personal de aprendizaje en mi transición de SysAdmin a DevOps. Cada etapa está documentada, incluidos los problemas que surgieron y cómo los resolví.

---

## Arquitectura actual

```
┌──────────────────────────┐        SSH (clave ed25519)        ┌──────────────────────────────┐
│  Estación de trabajo     │  ───────────────────────────────▶ │  Servidor Proxmox VE 9.3     │
│  Omarchy (Arch Linux)    │        HTTPS :8006 (web UI)       │  pve.evershop.infra               │
│  Git · Terminal · VS Code│                                    │  16 GB RAM · 512 GB NVMe     │
└──────────────────────────┘                                    └──────────────────────────────┘
```

## Stack

| Área | Herramienta | Estado |
|---|---|---|
| Virtualización | Proxmox VE (KVM) | ✅ |
| Sistema operativo | Debian 13 (host) · Ubuntu Server (VMs) | 🟡 En curso |
| Aprovisionamiento de VMs | cloud-init | ⏳ |
| Infraestructura como código | Terraform | ⏳ |
| Gestión de configuración | Ansible | ⏳ |
| Contenedores | Docker · Docker Compose | ⏳ |
| CI/CD | GitHub Actions (runner self-hosted) | ⏳ |
| Reverse proxy | Nginx / Caddy | ⏳ |
| Observabilidad | Prometheus · Grafana | ⏳ |
| Orquestación | k3s (Kubernetes) | ⏳ |
| Cloud | AWS | ⏳ |
| Acceso remoto | Tailscale | ⏳ |

✅ Completo · 🟡 En curso · ⏳ Pendiente

## Roadmap y documentación

| # | Etapa | Documentación |
|---|---|---|
| 1-2 | Instalación y preparación del host Proxmox | [docs/01-proxmox-host-setup.md](docs/01-proxmox-host-setup.md) |
| 3 | Plantilla de VM con cloud-init | — |
| 4 | Terraform contra Proxmox | — |
| 5 | Ansible para configurar las VMs | — |
| 6 | EverShop en Docker Compose | — |
| 7 | CI/CD con GitHub Actions | — |
| 8 | Reverse proxy, backups y monitoreo | — |
| 9 | EverShop en Kubernetes (k3s) | — |
| 10 | Réplica en AWS con Terraform | — |

## Estructura del repositorio

```
evershop-devops/
├── README.md
├── docs/            # Documentación de cada etapa
├── configs/         # Archivos de configuración versionados (drop-ins, etc.)
│   └── pve/
├── terraform/       # (próximamente)
├── ansible/         # (próximamente)
└── deploy/          # Docker Compose / Kubernetes (próximamente)
```

## Autor

**Marcos Fresl** · SysAdmin en transición a DevOps · Mar del Plata, Argentina
