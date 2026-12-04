# 01 · Instalación y preparación del host Proxmox

Diciembre 2026

## Hardware

| Componente | Detalle |
|---|---|
| Equipo | Servidor físico dedicado |
| CPU | AMD Ryzen |
| RAM | 16 GB |
| Disco | 512 GB NVMe |
| Red | Gigabit Ethernet |

Lo administro desde mi estación de trabajo (Omarchy) por SSH y por la interfaz web.

## Instalación

- Proxmox VE 9.3, sistema de archivos ext4 (LVM-thin).
- Hostname `pve.evershop.infra`, IP fija `192.168.1.50/24`, gateway `192.168.1.1`.

## Red

`/etc/network/interfaces`:
```
auto vmbr0
iface vmbr0 inet static
        address 192.168.1.50/24
        gateway 192.168.1.1
        bridge-ports <nic>
        bridge-stp off
        bridge-fd 0
```

`/etc/hosts`:
```
192.168.1.50 pve.evershop.infra pve
```

DNS configurado desde Node → System → DNS.

## Repositorios

Deshabilité `pve-enterprise` y `ceph` enterprise (requieren suscripción) y agregué `pve-no-subscription`. En Proxmox 9 los repos usan formato deb822 (`/etc/apt/sources.list.d/*.sources`). Después, `apt full-upgrade` y reboot por el kernel nuevo.

## SSH

Clave ed25519 desde la estación de trabajo, copiada con `ssh-copy-id`, y un alias en `~/.ssh/config`:

```
Host pve
    HostName 192.168.1.50
    User root
    IdentityFile ~/.ssh/id_ed25519
```

En el server, el hardening va en un drop-in:

`/etc/ssh/sshd_config.d/hardening.conf`:
```
PasswordAuthentication no
PermitRootLogin prohibit-password
```

`prohibit-password` en lugar de `no` porque Proxmox necesita root por SSH (con clave) para tareas internas como clusters y migraciones.

Validado con `sshd -t`. Un intento de login sin clave devuelve `Permission denied (publickey)`.

## Problemas

**IP incorrecta después de instalar.** Instalé sin el cable de red conectado y el instalador dejó la IP por defecto (`192.168.100.2`), fuera de mi red. La corregí en `/etc/network/interfaces` y `/etc/hosts` y apliqué con `ifreload -a`.

**`apt update` no resolvía nombres.** El ping a `1.1.1.1` respondía, pero a `deb.debian.org` no: era DNS, no conectividad. También había quedado mal por instalar sin red. Lo corregí desde Node → System → DNS.

## Próximo paso

Plantilla de Ubuntu Server con cloud-init.
