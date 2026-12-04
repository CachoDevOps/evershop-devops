# Homelab DevOps · Etapa 1 y 2: Instalación y preparación del host Proxmox

> Proyecto personal de aprendizaje: migración de SysAdmin a DevOps.
> Objetivo final: desplegar **EverShop** (e-commerce open source, Node.js + PostgreSQL) aplicando prácticas DevOps (IaC, contenedores, CI/CD, observabilidad, Kubernetes y cloud).

**Fecha:** 3 de diciembre de 2026
**Estado:** ✅ Etapas 1 y 2 completas

---

## 1. Hardware y decisiones

| Componente | Detalle |
|---|---|
| Equipo | Servidor físico dedicado |
| CPU | AMD Ryzen (con soporte de virtualización AMD-V / SVM) |
| RAM | 16 GB LPDDR5 (soldada, no ampliable) |
| Disco | 512 GB NVMe |
| Red | Gigabit Ethernet (RJ-45) |
| Estación de trabajo | PC de escritorio con Omarchy (Arch Linux + Hyprland) |

**Modelo de trabajo:** el escritorio es la estación de trabajo y un equipo dedicado es el servidor, administrado por SSH y por la interfaz web. Es la misma separación que en un entorno real.

### Plan de uso de RAM

| Uso | RAM |
|---|---|
| Host Proxmox | ~2 GB |
| VM `evershop` (Docker: app + PostgreSQL) | 4 GB |
| VM `tools` (runner de CI, monitoreo) | 3 GB |
| Libre (k3s / VMs descartables) | ~7 GB |

---

## 2. Etapa 1: Instalación de Proxmox VE

- Sistema de archivos: **ext4 (LVM-thin)**. Se descartó ZFS por su consumo de RAM con solo 16 GB.
- Hostname: `pve.evershop.infra`
- IP fija: `192.168.1.50/24`, gateway `192.168.1.1`
- Zona horaria: `America/Argentina/Buenos_Aires`

### Resultado
- Proxmox VE 9.3.1 instalado (base Debian 13 *trixie*).
- Interfaz web disponible en `https://192.168.1.50:8006` (realm Linux PAM).
- Storages creados por defecto: `local` y `local-lvm`.

---


## 4. Etapa 2: Preparación del host

### 4.1 SSH con clave y hardening

**En la estación de trabajo (Omarchy):**
```bash
ssh-keygen                         # ed25519 por defecto en OpenSSH moderno, con passphrase
ssh-copy-id root@192.168.1.50
```

`~/.ssh/config`:
```
Host pve
    HostName 192.168.1.50
    User root
    IdentityFile ~/.ssh/id_ed25519
```
Ahora alcanza con: `ssh pve`

> Error encontrado: `Bad configuration option: identifyfile`. Typo: la opción correcta es **`IdentityFile`**. Referencia: `man ssh_config`.

**En el servidor (drop-in de sshd):**

`/etc/ssh/sshd_config.d/hardening.conf`:
```
PasswordAuthentication no
PermitRootLogin prohibit-password
```

```bash
sshd -t                  # validar la sintaxis antes de aplicar
systemctl reload ssh     # con una sesión abierta como respaldo
```

> Se usa `prohibit-password` y **no** `PermitRootLogin no` porque Proxmox necesita SSH como root (con clave) para tareas internas como clusters y migraciones.

**Verificación:**
```bash
ssh pve                                              # entra con clave ✅
ssh -o PubkeyAuthentication=no root@192.168.1.50     # Permission denied (publickey) ✅
```

---

## 5. Resumen del estado actual

| Ítem | Estado |
|---|---|
| Proxmox VE 9.3.1 instalado y actualizado | ✅ |
| DNS funcionando | ✅ |
| Repositorio `pve-no-subscription` | ✅ |
| SSH solo con clave + alias + hardening (drop-in) | ✅ |

2. **Diagnosticar por capas:** IP → gateway → DNS.
3. **Usar drop-ins** (`*.conf.d/`) en lugar de editar los archivos principales: los cambios quedan aislados, documentados y no se pierden con las actualizaciones.
4. **Validar antes de aplicar** (`sshd -t`) y **mantener una sesión de respaldo** al tocar SSH.
5. **Verificar la persistencia** después de reiniciar, no asumirla.

## 7. Próximos pasos

- [ ] **Etapa 3:** plantilla de Ubuntu Server con **cloud-init** en Proxmox
- [ ] Usuario de Proxmox con permisos acotados (no root) para automatización
- [ ] **Terraform** con el provider de Proxmox para crear VMs como código
- [ ] **Ansible** para configurar las VMs
- [ ] EverShop en **Docker Compose**
- [ ] **GitHub Actions** con runner self-hosted (build → push → deploy)
- [ ] Reverse proxy, backups y monitoreo (Prometheus + Grafana)
- [ ] **k3s** (Kubernetes) y, más adelante, réplica en **AWS** con Terraform
- [ ] Acceso remoto con **Tailscale**
