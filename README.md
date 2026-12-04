# evershop-devops

Homelab para aprender DevOps: despliegue de [EverShop](https://github.com/evershopcommerce/evershop) (e-commerce open source en Node.js y PostgreSQL) sobre infraestructura propia, armada desde cero.

Vengo de SysAdmin, así que arranqué desde el hardware: un servidor con Proxmox VE. Sobre esa base voy sumando el resto: cloud-init, Terraform, Ansible, Docker, CI/CD, monitoreo, Kubernetes y AWS. En cada etapa documento lo que hice y los problemas que fueron apareciendo.

## Arquitectura actual

```
┌──────────────────────────┐        SSH (clave ed25519)        ┌──────────────────────────────┐
│  Estación de trabajo     │  ───────────────────────────────▶ │  Servidor Proxmox VE 9.3     │
│  Omarchy (Arch Linux)    │        HTTPS :8006 (web UI)       │  pve.evershop.infra          │
│  Git · Terminal · VS Code│                                    │  16 GB RAM · 512 GB NVMe     │
└──────────────────────────┘                                    └──────────────────────────────┘
```

## Stack

| Área | Herramienta | Estado |
|---|---|---|
| Virtualización | Proxmox VE (KVM) | Listo |
| Aprovisionamiento de VMs | cloud-init | En curso |
| Infraestructura como código | Terraform | Pendiente |
| Gestión de configuración | Ansible | Pendiente |
| Contenedores | Docker, Docker Compose | Pendiente |
| CI/CD | GitHub Actions (runner self-hosted) | Pendiente |
| Observabilidad | Prometheus, Grafana | Pendiente |
| Orquestación | k3s | Pendiente |
| Cloud | AWS | Pendiente |

## Etapas

1. [Instalación y preparación del host Proxmox](docs/01-proxmox-host-setup.md)
2. Plantilla de VM con cloud-init
3. Terraform contra Proxmox
4. Ansible para configurar las VMs
5. EverShop en Docker Compose
6. CI/CD con GitHub Actions
7. Reverse proxy, backups y monitoreo
8. EverShop en k3s
9. Réplica en AWS con Terraform

## Estructura

```
docs/       documentación de cada etapa
configs/    archivos de configuración versionados
```

Más adelante: `terraform/`, `ansible/` y `deploy/`.

---

Marcos Fresl · Mar del Plata, Argentina
