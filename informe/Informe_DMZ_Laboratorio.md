# Informe Técnico - Laboratorio DMZ

## 1. Información general

**Nombre del laboratorio:** DMZ Lab - Seguridad de Redes con Packet Tracer  
**Herramienta utilizada:** Cisco Packet Tracer  
**Autor:** Bryan Calderon Herrera  

## 2. Objetivo

El objetivo de este laboratorio fue configurar una red segmentada en tres zonas: LAN interna, DMZ y red externa.

Se aplicó NAT estático y Listas de Control de Acceso ACL para permitir acceso HTTP controlado hacia el servidor ubicado en la DMZ y proteger la red interna contra accesos no autorizados.

## 3. Topología

La topología utilizada está compuesta por:

- Router_FW Cisco ISR 2911
- SW_Internal para la red LAN
- SW_DMZ para la red DMZ
- SW_External para la red externa
- PC_Internal
- Server-PT Web_DMZ
- PC_External

## 4. Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Máscara | Gateway |
|---|---|---|---|---|
| Router_FW | G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router_FW | G0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| Router_FW | G0/2 | 192.168.3.1 | 255.255.255.0 | N/A |
| PC_Internal | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Web_DMZ | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC_External | NIC | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

## 5. Configuración del router

### 5.1 Interfaces

```bash
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0

interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 ip access-group 110 in
 ip nat inside

interface GigabitEthernet0/2
 ip address 192.168.3.1 255.255.255.0
 ip access-group 100 in
 ip nat outside
```

### 5.2 NAT estático

Se configuró NAT estático para publicar el servidor web de la DMZ mediante la IP 192.168.3.1.

```bash
ip nat inside source static 192.168.2.10 192.168.3.1
```

### 5.3 ACL 100

La ACL 100 permite únicamente tráfico HTTP hacia la IP pública del servidor DMZ.

```bash
access-list 100 permit tcp any host 192.168.3.1 eq www
```

Esta ACL fue aplicada en la interfaz externa G0/2 en sentido inbound.

### 5.4 ACL 110

La ACL 110 bloquea el tráfico desde la red DMZ hacia la red LAN interna.

```bash
access-list 110 deny ip 192.168.2.0 0.0.0.255 192.168.1.0 0.0.0.255
access-list 110 permit ip any any
```

Esta ACL fue aplicada en la interfaz DMZ G0/1 en sentido inbound.

## 6. Pruebas de validación

### 6.1 Acceso HTTP desde PC_External

Desde el navegador del PC_External se accedió a:

```text
http://192.168.3.1
```

**Resultado:** Exitoso. Se cargó la página web del servidor DMZ.

![Acceso HTTP DMZ](../evidencias/acceso_http_dmz.png)

### 6.2 Bloqueo desde DMZ hacia LAN

Desde Web_DMZ se ejecutó:

```bash
ping 192.168.1.10
```

**Resultado:** Bloqueado. El servidor DMZ no pudo comunicarse con el PC_Internal.

![Bloqueo DMZ LAN](../evidencias/bloqueo_dmz_lan.png)

### 6.3 Verificación de ACLs

En el router se ejecutó:

```bash
show access-lists
```

**Resultado:** Las ACLs mostraron coincidencias en las reglas configuradas.

![Verificación ACL](../evidencias/verificacion_acl.png)

### 6.4 Verificación de NAT

En el router se ejecutó:

```bash
show ip nat translations
```

**Resultado:** Se observó la traducción estática entre 192.168.2.10 y 192.168.3.1.

![Verificación NAT](../evidencias/verificacion_nat.png)

## 7. Resultados obtenidos

- El servidor Web_DMZ fue accesible desde la red externa mediante HTTP.
- El tráfico desde la DMZ hacia la LAN fue bloqueado correctamente.
- La ACL 100 permitió únicamente tráfico web hacia el servidor publicado.
- La ACL 110 protegió la red interna contra accesos desde la DMZ.
- NAT estático funcionó correctamente para publicar el servidor DMZ.

## 8. Conclusión

El laboratorio permitió aplicar conceptos básicos de seguridad perimetral en redes.

La segmentación entre LAN, DMZ y red externa permitió separar los recursos internos de los servicios publicados. NAT estático permitió exponer el servidor web de la DMZ, mientras que las ACLs controlaron el tráfico permitido y bloquearon comunicaciones no autorizadas.

Con las pruebas realizadas se comprobó que la configuración cumple con los objetivos de seguridad establecidos.
