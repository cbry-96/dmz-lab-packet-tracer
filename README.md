# DMZ Lab — Seguridad de redes con Packet Tracer

![Categoría](https://img.shields.io/badge/Categor%C3%ADa-Network%20Security-blue)
![Herramienta](https://img.shields.io/badge/Herramienta-Cisco%20Packet%20Tracer-orange)
![Bootcamp](https://img.shields.io/badge/4Geeks-Cybersecurity%20Bootcamp-blue)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen)

Laboratorio de seguridad de redes en el que se configura una arquitectura **DMZ** (zona desmilitarizada) con tres segmentos de red: LAN interna, DMZ y red externa.

Se implementó **NAT estático** y **Listas de Control de Acceso (ACL)** en un router Cisco para permitir el acceso HTTP controlado al servidor web de la DMZ, bloqueando al mismo tiempo cualquier comunicación directa entre la DMZ y la red interna.

---

## Aviso ético

> Este laboratorio se realizó íntegramente en **Cisco Packet Tracer**, un simulador de red. No se atacó ni se configuró ningún equipo o red de terceros. Las técnicas documentadas tienen fines **exclusivamente educativos, defensivos y de portafolio profesional**.

---

## Resumen

| Indicador | Valor |
|-----------|-------|
| Topología | 3 zonas: LAN interna, DMZ, red externa |
| Dispositivos | Router Cisco ISR 2911, 3 switches, 2 PCs, 1 servidor web |
| Controles aplicados | NAT estático, ACL 100 (acceso HTTP), ACL 110 (bloqueo DMZ→LAN) |
| Resultado | Acceso HTTP desde red externa → servidor DMZ ✅ · Acceso DMZ → LAN ❌ bloqueado |
| Contexto | Práctica del Bootcamp de Ciberseguridad de 4Geeks Academy |

---

## Topología

La red se segmenta en tres zonas conectadas a un router Cisco ISR 2911 que actúa como firewall:

```
                    ┌──────────────┐
                    │  Router_FW   │
                    │  ISR 2911    │
                    └──┬───┬───┬──┘
                       │   │   │
              G0/0 ────┘   │   └──── G0/2
         192.168.1.1       │       192.168.3.1
                           │
                      G0/1 │
                    192.168.2.1
                           │
    ┌──────────┐    ┌──────┴──────┐    ┌──────────────┐
    │ SW_Internal│    │  SW_DMZ    │    │ SW_External  │
    └─────┬────┘    └─────┬──────┘    └──────┬───────┘
          │               │                  │
    ┌─────┴────┐    ┌─────┴──────┐    ┌──────┴───────┐
    │PC_Internal│    │ Web_DMZ    │    │ PC_External  │
    │.1.10      │    │ .2.10      │    │ .3.10        │
    └──────────┘    └────────────┘    └──────────────┘

    ──── LAN ────   ──── DMZ ────   ── RED EXTERNA ──
```

---

## Direccionamiento IP

| Dispositivo | Interfaz | IP | Máscara | Gateway |
|-------------|----------|----|---------|---------| 
| Router_FW | G0/0 (LAN) | 192.168.1.1 | 255.255.255.0 | N/A |
| Router_FW | G0/1 (DMZ) | 192.168.2.1 | 255.255.255.0 | N/A |
| Router_FW | G0/2 (Externa) | 192.168.3.1 | 255.255.255.0 | N/A |
| PC_Internal | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Web_DMZ | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External | NIC | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

---

## Configuración principal

### NAT estático

Publica el servidor web de la DMZ (`192.168.2.10`) mediante la IP de la interfaz externa del router (`192.168.3.1`):

```
ip nat inside source static 192.168.2.10 192.168.3.1
```

### ACL 100 — Acceso HTTP desde red externa

Permite únicamente tráfico HTTP (puerto 80) hacia la IP pública del servidor DMZ:

```
access-list 100 permit tcp any host 192.168.3.1 eq www

interface GigabitEthernet0/2
 ip access-group 100 in
```

### ACL 110 — Bloqueo de DMZ hacia LAN

Impide cualquier comunicación directa entre la DMZ y la red interna:

```
access-list 110 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 110 permit ip any any

interface GigabitEthernet0/1
 ip access-group 110 in
```

---

## Pruebas realizadas

| Prueba | Resultado | Evidencia |
|--------|-----------|-----------|
| Acceso HTTP desde PC_External hacia 192.168.3.1 | ✅ Exitoso | `acceso_http_dmz.png.png` |
| Ping desde Web_DMZ hacia PC_Internal | ❌ Bloqueado | `bloqueo_dmz_lan.png.png` |
| Verificación de ACLs (`show access-lists`) | ✅ Correcta | `verificacion_acl.png.png` |
| Verificación de NAT (`show ip nat translations`) | ✅ Correcta | `verificacion_nat.png.png` |
| Running config del router | ✅ Documentada | `running_config_router.png.png` |

---

## Evidencias

Las capturas de pantalla se encuentran en la carpeta `evidencias/`:

| Archivo | Descripción |
|---------|-------------|
| `acceso_http_dmz.png.png` | Navegador del PC externo accediendo al servidor web de la DMZ |
| `bloqueo_dmz_lan.png.png` | Ping desde el servidor DMZ hacia la LAN, bloqueado por la ACL 110 |
| `verificacion_acl.png.png` | Salida de `show access-lists` en el router |
| `verificacion_nat.png.png` | Salida de `show ip nat translations` en el router |
| `running_config_router.png.png` | Configuración completa del router |
| `running_config_router_ok.png.png` | Verificación final de la running-config |

---

## Estructura del repositorio

```
dmz-lab-packet-tracer/
├── README.md
├── packet-tracer/
│   ├── DMZ-LABORATORIO-FINAL.pka    # Topología final verificada
│   └── DMZ_PROJECT.pka              # Versión de desarrollo
├── informe/
│   └── Informe_DMZ_Laboratorio.md   # Informe técnico detallado
├── evidencias/
│   ├── acceso_http_dmz.png.png
│   ├── bloqueo_dmz_lan.png.png
│   ├── running_config_router.png.png
│   ├── running_config_router_ok.png.png
│   ├── verificacion_acl.png.png
│   └── verificacion_nat.png.png
└── .gitignore
```

> **Nota:** los archivos de evidencias tienen doble extensión (`.png.png`). Es un error de nomenclatura al subirlos; las imágenes se visualizan correctamente.

---

## Herramientas utilizadas

- **Cisco Packet Tracer** — simulación de la topología de red
- **Git / GitHub** — control de versiones y documentación
- **Markdown** — formato del informe y README

---

## Referencias

- [Cisco — Configuración de NAT estático](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/15-mt/nat-15-mt-book.html)
- [Cisco — Listas de Control de Acceso (ACL)](https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html)
- [NIST SP 800-41 — Guía de firewalls y política de firewall](https://csrc.nist.gov/publications/detail/sp/800-41/rev-1/final)

---

## Créditos

Práctica basada en un ejercicio del **Bootcamp de Ciberseguridad de 4Geeks Academy**. La topología, la configuración, las evidencias y la documentación de este repositorio son de elaboración propia.

## Autor

**Bryan Calderón Herrera** · Ciberseguridad | Redes y Telecomunicaciones
[GitHub: cbry-96](https://github.com/cbry-96)
