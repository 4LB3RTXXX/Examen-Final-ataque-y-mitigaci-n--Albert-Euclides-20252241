# 🛡️ Examen Final — Session Hijacking por Puerto Espejo y Mitigación con HTTPS

**Autor:** Albert Euclides Garcia
**Matrícula:** 2025-2241

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-Lab-F5A623?style=for-the-badge&logo=gns3&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali-Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![DVWA](https://img.shields.io/badge/DVWA-Vulnerable%20App-red?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Capture-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-HTTPS-721412?style=for-the-badge&logo=openssl&logoColor=white)

> Laboratorio que demuestra cómo una aplicación web que transmite sesiones sobre HTTP permite el robo de cookies mediante un puerto espejo (SPAN), y cómo migrar a HTTPS con cookies `Secure`/`HttpOnly`/`SameSite` y el bloqueo del puerto 80 neutraliza el ataque.

---

## 📑 Tabla de contenido

- [🎯 Propósito](#-propósito)
- [🧮 Direccionamiento IP](#-direccionamiento-ip)
- [📡 Topología de red](#-topología-de-red)
- [🧨 El ataque: captura de cookie por puerto espejo](#-el-ataque-captura-de-cookie-por-puerto-espejo)
- [🔒 Mitigación: HTTPS + Secure + HttpOnly + bloqueo de HTTP](#-mitigación-https--secure--httponly--bloqueo-de-http)
- [✅ Comprobación: repetir el ataque sobre HTTPS](#-comprobación-repetir-el-ataque-sobre-https)
- [📁 Estructura del repositorio](#-estructura-del-repositorio)
- [⏯️ Enlace del video](https://www.youtube.com/watch?v=_Ze09S9TDRE)
---
## ⏯️ Enlace del video [VIDEO](https://www.youtube.com/watch?v=_Ze09S9TDRE)
---
## 🎯 Propósito

El escenario coloca una aplicación interna (DVWA) sirviendo sus sesiones sobre un canal sin cifrar. Un atacante dentro del mismo segmento de red, con acceso a un puerto espejo del switch, intercepta la cookie de sesión de la víctima y la reutiliza para acceder sin contraseña (*session hijacking*). Después se aplica un hardening de la aplicación (HTTPS + atributos de cookie + bloqueo de HTTP) y se comprueba en vivo que el mismo ataque deja de ser viable.

---

## 🧮 Direccionamiento IP

Red: `10.22.41.0/24`

| Equipo | Hostname | IP | Rol |
|---|---|---|---|
| Router R1 | `AG-20252241-R1` | **10.22.41.1**/24 (gateway) | Enrutamiento + NAT a internet |
| Switch SW1 | `AG-20252241-SW1` | **10.22.41.2**/24 (VLAN 1) | Switching + puerto espejo (SPAN) |
| Servidor Web | `srv-web-AlbertGarcia-20252241` | **10.22.41.10**/24 | Apache + MySQL + DVWA |
| PC Usuario | `pc-usuario-AlbertGarcia-20252241` | **10.22.41.20**/24 | Víctima: inicia sesión en DVWA |
| Kali Atacante | `kali-atacante-AlbertGarcia-20252241` | `eth0`: sin IP (escucha) / `eth1`: **10.22.41.30**/24 (activo) | Atacante: Wireshark + Firefox |

**Mapeo de puertos del switch:**

| Puerto | Conectado a |
|---|---|
| Gi0/0 | Router R1 (uplink) |
| Gi0/1 | Servidor Web |
| Gi0/2 | PC Usuario |
| Gi0/3 | Cloud1 → Kali `eth0` (destino del espejo, solo escucha) |
| Gi1/0 | Cloud2 → Kali `eth1` (tráfico activo) |

```
monitor session 1 source interface gi0/1 - 2
monitor session 1 destination interface gi0/3
```

---

## 📡 Topología de red

**Prueba 01 — Topología completa en GNS3, con nombre y matrícula visibles:**
[![Topología](images/01-topologia-direccionamiento.png)](images/01-topologia-direccionamiento.png)

```mermaid
flowchart TD
    NAT1((NAT1)) --- R1[Router R1<br/>AG-20252241-R1]
    R1 --- SW1[Switch SW1<br/>AG-20252241-SW1]
    SW1 -->|Gi0/1| SRV[Servidor Web<br/>10.22.41.10]
    SW1 -->|Gi0/2| PC[PC Usuario<br/>10.22.41.20]
    SW1 -->|Gi0/3 espejo| Cloud1((Cloud1))
    SW1 -->|Gi1/0 activo| Cloud2((Cloud2))
    Cloud1 --- KaliSniff[Kali eth0<br/>solo escucha]
    Cloud2 --- KaliActive[Kali eth1<br/>10.22.41.30]
```

**Prueba 02 — Conectividad base confirmada entre los tres equipos finales desde Kali:**
[![Conectividad base](images/02-conectividad-base.png)](images/02-conectividad-base.png)

---

## 🧨 El ataque: captura de cookie por puerto espejo

**Prueba 03 — Login de la víctima sobre HTTP (antes del ataque):**
[![Login HTTP](images/03-dvwa-login-http.png)](images/03-dvwa-login-http.png)

**Prueba 04 — Wireshark capturando la cookie `PHPSESSID` en texto plano:**
[![Cookie capturada](images/04-wireshark-cookie-http.png)](images/04-wireshark-cookie-http.png)

```
Filtro de visualización:
http.cookie or http.request.method == "POST"
```

**Prueba 05 — Cookie pegada manualmente en Firefox (Kali):**
[![Cookie pegada](images/05-firefox-cookie-pegada.png)](images/05-firefox-cookie-pegada.png)

**Prueba 06 — Acceso autenticado como `admin` sin haber escrito contraseña:**
[![Acceso sin password](images/06-acceso-sin-password.png)](images/06-acceso-sin-password.png)

**Explicación:** la cookie `PHPSESSID` es la única credencial que DVWA valida después del login. Como HTTP no cifra, el switch copia ese tráfico hacia el puerto del atacante y Wireshark lo lee sin ningún esfuerzo de descifrado. Reutilizar esa cookie equivale a "ser" la víctima ante el servidor.

---

## 🔒 Mitigación: HTTPS + Secure + HttpOnly + bloqueo de HTTP

| ID | Control aplicado | Efecto |
|---|---|---|
| M01 | Certificado autofirmado (OpenSSL) + `a2enmod ssl` + `a2ensite default-ssl` | La aplicación sirve contenido sobre HTTPS |
| M02 | `session.cookie_secure = 1` | El navegador solo envía la cookie por HTTPS, nunca por HTTP en claro |
| M03 | `session.cookie_httponly = 1` | La cookie no es legible por JavaScript (mitiga robo vía XSS) |
| M04 | `session.cookie_samesite = Strict` | Evita que la cookie viaje en solicitudes de otros sitios |
| M05 | `ufw deny 80/tcp` + `ufw allow 443/tcp` | Elimina por completo el canal sin cifrar |

**Prueba 07 — Firewall activo, puerto 80 bloqueado y 443 permitido:**
[![Firewall](images/07-mitigacion-config.png)](images/07-mitigacion-config.png)

**Prueba 08 — Mitigación aplicada en vivo y verificación inmediata de que el puerto 80 ya no responde:**
[![Verificación bloqueo HTTP](images/08-verificacion-bloqueo-http.png)](images/08-verificacion-bloqueo-http.png)
Verificado por línea de comandos (`curl -k https://10.22.41.10/dvwa/login.php`), respuesta 200 con el formulario de login servido correctamente sobre TLS.

---

## ✅ Comprobación: repetir el ataque sobre HTTPS

**Prueba 10 — Intento de ataque sobre el puerto 80 ahora bloqueado:**
[![Ataque fallido](images/10-ataque-fallido-https.png)](images/10-ataque-fallido-https.png)

```
curl -v http://10.22.41.10/dvwa/index.php --max-time 5
*   Trying 10.22.41.10:80...
curl: (28) Connection timed out after 5002 milliseconds
```

**Notas:**
- El bloqueo del puerto 80 elimina la vía de ataque original por completo.
- Con todo el tráfico cifrado, un atacante con acceso al puerto espejo ya no puede leer ninguna cookie de sesión nueva — la mitigación no depende de invalidar sesiones viejas, sino de impedir que una cookie viaje alguna vez en claro.

---

## 📁 Estructura del repositorio

```
examen-final-AlbertGarcia-20252241/
├── README.md
├── configs/
│   ├── R1-running-config.txt
│   └── SW1-running-config.txt
├── images/
│   ├── 01-topologia-direccionamiento.png
│   ├── 02-conectividad-base.png
│   ├── 03-dvwa-login-http.png
│   ├── 04-wireshark-cookie-http.png
│   ├── 05-firefox-cookie-pegada.png
│   ├── 06-acceso-sin-password.png
│   ├── 07-mitigacion-config.png
│   └── 10-ataque-fallido-https.png
└── scripts/
```

---

📺 **Video de demostración:** [VIDEO](https://www.youtube.com/watch?v=_Ze09S9TDRE)
