# DMZ Lab - Seguridad de Redes con Packet Tracer

Este repositorio contiene un laboratorio de seguridad de redes realizado en Cisco Packet Tracer.

El objetivo del proyecto es configurar una red segmentada en tres zonas:

- LAN interna
- DMZ
- Red externa

Se implementó direccionamiento IP, NAT estático y Listas de Control de Acceso ACL para permitir el acceso web al servidor ubicado en la DMZ y bloquear accesos no autorizados hacia la red interna.

## Topología

La red está formada por:

- Router_FW Cisco ISR 2911
- SW_Internal para la red LAN
- SW_DMZ para el servidor web
- SW_External para la red externa
- PC_Internal
- Server-PT Web_DMZ
- PC_External

## Direccionamiento IP

| Dispositivo | Interfaz | IP | Máscara | Gateway |
|---|---|---|---|---|
| Router_FW | G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router_FW | G0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| Router_FW | G0/2 | 192.168.3.1 | 255.255.255.0 | N/A |
| PC_Internal | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Web_DMZ | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External | NIC | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

## Configuración principal

### NAT estático

```bash
ip nat inside source static 192.168.2.10 192.168.3.1
```

### ACL 100 - Acceso HTTP desde red externa

```bash
access-list 100 permit tcp any host 192.168.3.1 eq www

interface GigabitEthernet0/2
ip access-group 100 in
```

### ACL 110 - Bloqueo desde DMZ hacia LAN

```bash
access-list 110 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 110 permit ip any any

interface GigabitEthernet0/1
ip access-group 110 in
```

## Pruebas realizadas

| Prueba | Resultado |
|---|---|
| Acceso HTTP desde PC_External hacia 192.168.3.1 | Exitoso |
| Ping desde Web_DMZ hacia PC_Internal | Bloqueado |
| Verificación de ACLs | Correcta |
| Verificación de NAT estático | Correcta |

## Evidencias

Las capturas de pantalla se encuentran en la carpeta `evidencias/`.

Archivos esperados:

- `acceso_http_dmz.png`
- `bloqueo_dmz_lan.png`
- `verificacion_acl.png`
- `verificacion_nat.png`
- `running_config_router.png`

## Contenido del repositorio

```text
dmz-lab/
├── README.md
├── packet-tracer/
│   └── DMZ_Laboratorio_Final.pkt
├── informe/
│   └── Informe_DMZ_Laboratorio.md
└── evidencias/
    ├── acceso_http_dmz.png
    ├── bloqueo_dmz_lan.png
    ├── verificacion_acl.png
    ├── verificacion_nat.png
    └── running_config_router.png
```

## Herramientas utilizadas

- Cisco Packet Tracer
- Git
- GitHub
- Markdown

## Autor

Bryan Calderon Herrera
