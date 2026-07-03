 VPN Site to Site - Basada en Enrutamiento VTI (IPSec IKEv2)

**Autor:** Roger Rodriguez  
**Matrícula:** 20250757  
**Fecha:** Julio 2026  
**Link:** https://youtu.be/KXmnBc2jxdQ

---

## Objetivo del laboratorio

Demostrar la implementación de una VPN site to site punto a punto **basada en
enrutamiento**, utilizando **IPSec con IKEv2** sobre una interfaz de túnel
virtual (VTI), entre dos routers peer (R1 y R2) separados por un router ISP
de tránsito. A diferencia de la VPN basada en políticas, aquí el tráfico a
cifrar no se define con una ACL, sino que se determina por la tabla de
enrutamiento: cualquier paquete cuya ruta apunte hacia la interfaz Tunnel se
cifra automáticamente.

---

## Objetivo de la configuración

1. Establece la asociación de seguridad IKEv2 con cifrado AES-CBC 256,
   integridad SHA-256, autenticación por llave precompartida y grupo
   Diffie-Hellman 14
2. Define el Transform-Set IPSec con AES 256 y SHA-256 en modo túnel
3. Crea la interfaz Tunnel2, protegida por el perfil IPSec basado en IKEv2
4. Enruta el tráfico hacia la LAN remota mediante una ruta estática que
   apunta a la interfaz Tunnel2

---

## Parámetros usados

| Parámetro | Valor | Descripción |
|---|---|---|
| `IKE` | `IKEv2` | Protocolo de intercambio de llaves |
| `ENCRYPTION` | `AES-CBC 256` | Cifrado de la SA IKEv2 |
| `INTEGRITY` | `SHA-256` | Integridad de la SA IKEv2 |
| `AUTH` | `pre-share` | Autenticación por llave precompartida |
| `GROUP` | `14` | Grupo Diffie-Hellman |
| `TRANSFORM-SET` | `esp-aes 256 esp-sha256-hmac` | Cifrado/hash IPSec |
| `MODE` | `tunnel` | Modo de encapsulación IPSec |
| Interfaz de túnel | `Tunnel2` | 10.7.57.96/30 |
| Ruteo | Ruta estática | LAN remota vía Tunnel2 |

---

## Requisitos para utilizar la configuración

### Software / Plataforma
- EVE-NG
- Cisco IOS c7206vxr

### Acceso a modo de configuración
```bash
enable
configure terminal
```

---

## Documentación del funcionamiento

### ¿Cómo funciona una VPN basada en enrutamiento (VTI)?

En lugar de definir el tráfico interesante con una ACL, se crea una interfaz
lógica de túnel (Tunnel2) que actúa como cualquier otra interfaz de red. El
router simplemente enruta hacia esa interfaz, y el propio túnel se encarga
de cifrar todo lo que sale por ahí usando el perfil IPSec asociado. Esto
permite escalar mejor a múltiples redes o rutas dinámicas sin mantener ACLs.

### Flujo de la VPN

```
PC1 --ping 10.7.57.66--> R1 (ruta hacia 10.7.57.64/27 vía Tunnel2)
      --cifra automáticamente-->
      ESP (10.7.57.1 -> 10.7.57.6) --> ISP --> R2 (descifra vía Tunnel2)
      --> PC2 --> respuesta exitosa
```

---

## Documentación de la red

### Topología

![Topología](<img width="393" height="340" alt="image" src="https://github.com/user-attachments/assets/41145864-30c2-4ef0-8278-9cfd6144b800" />
)

### Interfaces y direccionamiento

| Dispositivo | Interfaz | IP | Conecta a |
|---|---|---|---|
| R1 | Fa0/0 | 10.7.57.1/30 | ISP Fa0/0 |
| R1 | Fa1/0 | 10.7.57.33/27 | SW1 |
| R1 | Tunnel2 | 10.7.57.97/30 | VTI hacia R2 |
| ISP | Fa0/0 | 10.7.57.2/30 | R1 |
| ISP | Fa1/0 | 10.7.57.5/30 | R2 |
| R2 | Fa0/0 | 10.7.57.6/30 | ISP Fa1/0 |
| R2 | Fa1/0 | 10.7.57.65/27 | SW2 |
| R2 | Tunnel2 | 10.7.57.98/30 | VTI hacia R1 |
| PC1 | eth0 | 10.7.57.34/27 | SW1 |
| PC2 | eth0 | 10.7.57.66/27 | SW2 |

---

## Aplicación de la configuración

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/vpn-vti-ikev2

# Entrar al directorio
cd vpn-vti-ikev2

# Copiar y pegar R1.txt en la consola de R1
# Copiar y pegar R2.txt en la consola de R2
```

### Resultado esperado
```
R1#show crypto ikev2 sa
Status: READY
Encr: AES-CBC, keysize: 256, Hash: SHA256, DH Grp:14

R1#show interface tunnel 2
Tunnel2 is up, line protocol is up

R1#show crypto ipsec sa
inbound esp sas:  Status: ACTIVE(ACTIVE)
outbound esp sas: Status: ACTIVE(ACTIVE)
```

---

## Nota técnica de resolución de problemas

Durante la implementación, el túnel se establecía correctamente (IKEv2
READY, Tunnel2 up/up), pero el tráfico en tránsito de los hosts (PC1/PC2) no
lograba atravesarlo, aunque el tráfico originado por los propios routers sí.
Con `show adjacency Tunnel2 detail` se identificó que la cadena de reenvío
de CEF no resolvía correctamente la adyacencia hacia el túnel para tráfico
transitado. La solución fue deshabilitar CEF en ambos routers:

```
no ip cef
```

Tras esto, el tráfico en tránsito se resolvió correctamente por la ruta
estática hacia Tunnel2 en ambos sentidos.

---

