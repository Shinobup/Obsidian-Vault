# 🛰️ SIEM (Security Information and Event Management)

> [!abstract] Definición
> Plataforma que **centraliza, correlaciona y analiza** los registros (logs) de múltiples sistemas para detectar patrones sospechosos, fallos operativos y actividad anómala, generando alertas en tiempo real.

> [!important] La diferencia clave
> `LOG = registro` · `SIEM = interpretación`.
> Guardar logs sin analizarlos es solo *"texto almacenado"*: no detecta nada por sí solo.

## 🧩 Qué hace un SIEM

1. **Recolecta** eventos de servidores, aplicaciones, firewalls y redes.
2. **Normaliza** el formato de cada fuente.
3. **Correlaciona** eventos aislados para encontrar patrones (ej. muchos fallos de login + acceso exitoso desde otra IP).
4. **Alerta** y deja evidencia para auditoría e investigación de incidentes.

**Herramientas del mercado:** Splunk, Elastic, Graylog, además de IDS/IPS complementarios.

## 🛒 Qué registrar en un e-commerce

| Categoría | Datos |
| :--- | :--- |
| **Accesos** | IP, navegador, hora |
| **Errores** | Tipo, IP, URL |
| **Configuración** | Usuario, fecha, cambio realizado |
| **Transacciones** | Producto, monto, cliente |
| **Intentos sospechosos** | Usuario, IP, hora, fallo |

> [!warning] Sin monitoreo no sirve
> Un SIEM sin responsables, prioridades y SLA solo genera **ruido**. El flujo correcto es: `Detectar` → `Correlacionar` → `Evaluar` → `Priorizar` → `Asignar` → `Corregir` → `Validar` → `Cerrar`.

---
**Conexiones para el Grafo:** [[Programación segura Clase 14]] · [[OWASP A10]] · [[Programación segura Clase 8]] · [[CVE]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 14]]
