# 🆔 CVE (Common Vulnerabilities and Exposures)

> [!abstract] Definición
> Identificador **único y estandarizado** (ej. `CVE-2017-0144`) para una vulnerabilidad o exposición conocida. Es el "nombre y apellido" global de un fallo de seguridad: permite que Desarrollo, Seguridad y Operaciones hablen el mismo idioma, buscar información precisa y coordinar la mitigación.

**Formato:** `CVE` + **año** de publicación + **número de secuencia** asignado por la autoridad correspondiente.

## 🔄 Ciclo de vida

| Etapa | Qué ocurre |
| :--- | :--- |
| **Identificar** | Se detecta la debilidad en un componente. |
| **Reportar** | Se informa el hallazgo (CNA, vendor o CSIRT). |
| **Analizar y validar** | Expertos confirman que la falla es real y explotable. |
| **Asignar código CVE** | Se le otorga el identificador oficial. |
| **Publicar** | Se actualizan las bases de datos de ciberseguridad. |
| **Parche / Mitigación** | Cada organización aplica la corrección en sus sistemas. |

> [!warning] Trampa clásica de prueba
> Asignar un CVE **no soluciona** la vulnerabilidad; solo la **documenta y la hace visible**. La corrección depende de cada organización.

## 💥 Casos históricos

| Caso | CVE | Componente |
| :--- | :--- | :--- |
| [[EternalBlue]] (WannaCry) | `CVE-2017-0144` | Protocolo SMB de Windows |
| [[Heartbleed]] | `CVE-2014-0160` | OpenSSL |
| Equifax (2017) | Apache Struts | Componente sin parchear |

> [!tip] Antigüedad ≠ irrelevancia
> Una vulnerabilidad vieja puede ser **más** peligrosa: hay más exploits públicos, más documentación y sistemas sin actualizar. La prioridad se decide por **exposición + impacto**, no por la fecha.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[Programación segura Clase 14]] · [[OWASP A9]] · [[Plan de Parchado]] · [[EternalBlue]] · [[Heartbleed]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[Programación segura Clase 14]]
