# 🛡️ Informe de Incidente de Seguridad: SOC-2026-001

**Estado:** 🔴 Cerrado / Mitigado  
**Analista:** Cristian Josue Bernal Nuñez  
**ID de Incidente:** 2026-02-05-34204  
**Severidad:** ALTA

---

## 1. Resumen Ejecutivo (The WHAT)
Se ha detectado una actividad anómala de fuerza bruta dirigida al servicio SSH del servidor. El incidente involucra una ráfaga de alta intensidad proveniente de una dirección IP asociada a infraestructura en la nube. No se registraron accesos exitosos, por lo que la integridad del sistema se mantiene intacta.

## 2. Identificación del Atacante (The WHO & WHERE)
Mediante el uso de herramientas de recolección y análisis forense de logs, se identificaron los siguientes datos:

* **Dirección IP:** `34.204.227.175`
* **Origen:** Estados Unidos (Northern Virginia)
* **ASN / Proveedor:** AS14618 - AMAZON-AES (AWS)
* **Servicio Vulnerado:** SSH (Secure Shell) en puerto 22.



## 3. Cronología y Análisis de Intensidad (The WHEN)
El análisis del archivo `auth.log` permitió reconstruir la línea de tiempo del ataque con alta precisión:

| Métrica | Detalle |
| :--- | :--- |
| **Inicio del Ataque** | 05/Feb/2026 - 11:37:45 |
| **Fin del Ataque** | 05/Feb/2026 - 11:41:39 |
| **Duración Total** | 234 segundos (3.9 min) |
| **Volumen de Intentos** | 86 fallidos |
| **Intensidad Calculada** | **22.05 req/min** |

**Conclusión del Triage:** La intensidad superior a 20 peticiones por minuto confirma que se trata de un script automatizado y no de un error humano, clasificándose como **Fuerza Bruta Crítica**.

---

## 4. Investigación de Amenazas (Threat Intelligence)
Se realizó un enriquecimiento de datos utilizando la plataforma **VirusTotal** para determinar la peligrosidad de la IP.

### Hallazgo de Falso Negativo:
* **Reputación en VirusTotal:** `0/93` (Limpia).
* **Análisis del Analista:** El reporte externo indica que la IP no ha sido analizada en los últimos **3 años**. 
* **Veredicto:** Se identifica un **Falso Negativo**. La IP pertenece a infraestructura de AWS, que suele ser utilizada para ataques efímeros. El comportamiento detectado localmente por el script de análisis prevalece sobre la falta de reportes externos actualizados.

---

## 5. Alineación Normativa (ISO 27001)
Este análisis y reporte se realizaron bajo los lineamientos de la norma **ISO/IEC 27001**:
* **Control A.12.4.1:** Registro de eventos (Logs).
* **Control A.12.4.3:** Protección de la información de registro.
* **Control A.16.1.1:** Gestión de incidentes de seguridad de la información.

## 6. Plan de Respuesta y Mitigación (The WHY)
Para neutralizar la amenaza y fortalecer el sistema, se aplicaron/recomendaron las siguientes medidas:

1.  **Contención Inmediata:** Bloqueo de la IP atacante mediante Firewall.
    * `sudo iptables -A INPUT -s 34.204.227.175 -j DROP`
2.  **Mitigación de Largo Plazo:**
    * Implementación de **Fail2Ban** para automatizar el baneo de IPs agresivas.
    * Deshabilitar el acceso vía contraseña y migrar a **Autenticación por Llaves RSA/Ed25519**.
    * Cambio del puerto SSH por defecto (22) para reducir el ruido de bots básicos.

---
*Este informe ha sido generado para demostrar competencias en monitoreo de seguridad, análisis de logs y respuesta ante incidentes para posiciones de Analista SOC Blue Team.*
