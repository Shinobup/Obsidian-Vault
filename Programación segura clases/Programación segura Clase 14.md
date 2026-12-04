# 📅 24/11/2026 - Programación Segura: Gestión de Riesgos, Activos, Arquitectura y LOGs (Unidad 2)

> [!abstract] Conexión con tu Vault
> Arrancamos la **Unidad 2** (Semana 5). Si en la Unidad 1 ([[Programación segura Clase 8]], [[Programación segura Clase 11]] y [[Programación segura Clase 13]]) nos enfocamos en las vulnerabilidades (OWASP, [[CVE]], parches), hoy subimos un nivel para ver **cómo se gobierna y diseña la seguridad desde cero**: gestionar riesgos con números (DREAD), clasificar activos, armar una arquitectura blindada y tener evidencia real (LOGs/SIEM).

---

## 🎯 1. Gestión de Riesgos: De la Suerte al Control

**¿Qué es?** Es el proceso de **identificar, analizar y controlar amenazas** que pueden afectar sistemas o datos. Sirve para evitar pérdidas económicas, proteger información y mantener los servicios operativos.
> *"Sin gestión de riesgos, la seguridad es 'solo suerte'."*

### El Ciclo de Gestión de Riesgos (Paso a Paso)

1. **Identificación de Riesgos (Conceptos Base):**
   * **Amenaza:** Evento que puede causar daño (ataque, error humano, robo, falla técnica).
   * **Vulnerabilidad:** Debilidad del sistema que permite que esa amenaza se concrete.
   * *Caso real:* **Equifax (2017)** — Vulnerabilidad sin actualizar $\rightarrow$ 147 millones de afectados *(conectado con OWASP A9 en [[Programación segura Clase 8]] y [[Programación segura Clase 11]])*.
   * 💡 **Lección:** *Actualizar software es seguridad, no simple mantenimiento.*

2. **Requisitos de Seguridad:**
   * Son las reglas y controles que una app debe cumplir para ser segura. **Se definen ANTES de escribir código.**
   * *Caso real:* **Ginebra (2019)** — En un sistema de voto digital no habían considerado encriptación; se detectó el riesgo a tiempo y se aplicó **encriptación end-to-end**.
   * 🔗 *Conexión con Metodología:* Igual que los Requerimientos Funcionales en [[Metodología de desarrollo de software Clase 12]] o los Criterios de Aceptación en [[Metodología de desarrollo de software Clase 14]], la seguridad nace en el diseño (*Shift-Left*).

3. **Análisis de Riesgos:**
   * Evalúa dos variables clave: **Probabilidad** (*¿qué tan probable es que ocurra?*) e **Impacto** (*¿qué tan grave sería si ocurre?*).
   * *Ejemplo:* **Amazon** ante ataques **DDoS** $\rightarrow$ alta probabilidad + alto impacto = fuerte inversión en infraestructura.

4. **Priorización de Riesgos:**
   * Ordenar y atender los riesgos según su gravedad real.
   * *Caso real:* **JPMorgan (2014)** — Riesgo crítico: *phishing* $\rightarrow$ Respuesta: **MFA** ([[Programación segura Clase 11]]) + **Capacitación**.
   * 💡 **Lección:** *La seguridad también es educación.*

5. **Tratamiento de Riesgos (Las 3 Estrategias):**

| Estrategia | Definición | Ejemplo de la Industria |
| :--- | :--- | :--- |
| **Mitigar** | Reducir la probabilidad o el impacto del riesgo | **Adobe:** implementación de firewalls |
| **Transferir** | Pasar el riesgo (o su costo) a un tercero | **Sony:** contratación de seguro cibernético |
| **Aceptar** | Asumir el riesgo conscientemente | **Twitter:** tolerar cierto nivel de spam interno |

> [!warning] Regla para Aceptar un Riesgo
> Solo se acepta un riesgo si el **impacto real no justifica el costo** de mitigarlo.

---

## 💎 2. Gestión y Clasificación de Activos

No puedes proteger lo que no sabes que tienes. La gestión de activos cubre todo el camino desde que un recurso entra a la empresa hasta que se destruye:

* **Clasificación:** Identificar qué se protege (**datos sensibles, hardware, software**).
  * *Ejemplo:* **Facebook** clasifica datos personales para cumplir con el **GDPR**.
* **Valoración:** Medir su importancia económica o funcional. *"Lo que vale, se protege primero."*
  * *Ejemplos:* **Microsoft** prioriza Azure y Office 365; **Amazon** asigna valor monetario directo a sus bases de datos y servidores.
* **Protección:** Aplicar controles para evitar accesos indebidos o daños. *"Proteger también implica poder recuperar."*
  * *Controles típicos:* **RBAC** / Control de acceso por roles (**Salesforce**), **Encriptación** (**Apple**) y **Backups** (**Dropbox**).
* **Ciclo de Vida del Activo:** Gestionarlo desde el ingreso y uso hasta su baja final.
  * *Prácticas:* Inventario continuo (**IBM**) y **Eliminación segura** (**HP**).
  * ⚠️ *Regla:* **Eliminación insegura = filtración de datos.**
* **Auditoría y Monitoreo:** Verificación constante del cumplimiento (**PwC** con auditorías periódicas; **Netflix** con monitoreo continuo). *"Lo que no se audita, no se mejora."*

---

## 🏗️ 3. Arquitectura de Seguridad (Los 3 Pilares del Diseño)

La seguridad no es un parche que se pega al final; se diseña desde los cimientos combinando tres principios que se refuerzan mutuamente:

| Principio | En qué consiste | Cómo se implementa | Qué evita |
| :--- | :--- | :--- | :--- |
| **Seguridad por Defecto** | El sistema nace seguro desde su instalación, sin que el usuario tenga que "activar" la seguridad. | Configuraciones seguras por defecto, deshabilitar puertos y servicios innecesarios, reducir componentes (menor superficie de ataque). | Errores de configuración (*Security Misconfiguration*). |
| **Privilegio Mínimo** | Usuarios y sistemas solo tienen los permisos estrictamente necesarios para su rol. | Roles según funciones, evitar permisos excesivos, auditoría continua de privilegios. (*Más permisos = más riesgo*). | Abuso de permisos (*Broken Access Control*). |
| **Defensa en Profundidad** | Múltiples capas de seguridad para que, si una cae, la siguiente detenga el ataque. | `Firewalls + IDS + Encriptación + Monitoreo`, diversificar controles y parchar constantemente. (*Una sola barrera es una sola oportunidad de fallar*). | Fallas únicas. |

---

## 📊 4. Clasificación de Riesgos: Modelo DREAD

> [!tip] Conexión Clave: STRIDE vs. DREAD
> En [[Programación segura Clase 8]] vimos **STRIDE**, que sirve para **descubrir** amenazas pero *no puntúa* el riesgo. **DREAD** es el complemento: toma esas amenazas y les pone **puntaje** según impacto y probabilidad de explotación para priorizar qué se arregla primero.

Cada criterio se puntúa y la suma total determina el nivel de riesgo:
* **D — Daño (*Damage*):** ¿Qué tan grave es el daño si ocurre?
* **R — Reproducibilidad (*Reproducibility*):** ¿Qué tan fácil es replicar el ataque?
* **E — Explotabilidad (*Exploitability*):** ¿Qué nivel técnico se necesita para explotarlo?
* **A — Usuarios afectados (*Affected users*):** ¿Cuántos usuarios sufren el impacto?
* **D — Descubribilidad (*Discoverability*):** ¿Qué tan fácil es encontrar la falla?

### Ejemplo Práctico de DREAD
**Vulnerabilidad:** Falta de autenticación en acceso a una base de datos.
* **Damage:** Alto $\rightarrow$ Acceso directo a datos críticos.
* **Reproducibility:** Alto $\rightarrow$ Muy fácil de replicar.
* **Exploitability:** Alto $\rightarrow$ No requiere habilidades avanzadas.
* **Affected users:** Alto $\rightarrow$ Impacto total.
* **Discoverability:** Alto $\rightarrow$ Documentación pública.
* **Resultado:** 🚨 **Riesgo Crítico $\rightarrow$ Mitigación urgente.**

---

## 🔎 5. LOGs, SIEM y OWASP A10 (Registro Insuficiente)

Un **LOG** es el registro cronológico de los eventos importantes de un sistema. Sirve para **auditoría, detección de problemas, investigación de incidentes y análisis de rendimiento**.
> *"Sin logs no hay evidencia; sin evidencia no hay seguridad."*

### Del Texto Plano a la Inteligencia (LOG vs. SIEM)
Guardar logs sin mirarlos no sirve de nada (*"son solo texto almacenado"*). Se analizan para detectar patrones sospechosos, fallos operativos y alertar actividad anómala usando herramientas como **SIEM, IDS, Splunk, Elastic y Graylog**.
* **Regla crítica:** `LOG = registro` | `SIEM = interpretación`.

**Ejemplo en un e-commerce (qué registrar):**
* **Accesos:** IP, navegador, hora.
* **Errores:** Tipo, IP, URL.
* **Configuración:** Usuario, fecha, cambio realizado.
* **Transacciones:** Producto, monto, cliente.
* **Intentos sospechosos:** Usuario, IP, hora, fallo.

### OWASP A10: Registro y Monitoreo Insuficiente
Ocurre cuando la app no registra eventos críticos o nadie los monitorea *(mismo fallo que vimos en el caso **Target** en [[Programación segura Clase 8]])*.
* **Impacto:** Ataques exitosos que pasan **invisibles** y cero evidencia para investigar. *"Lo que no se registra no existe en seguridad."*
* **Ejemplo (Tienda online ciega):**
  * No registra intentos de acceso $\rightarrow$ ataques invisibles.
  * No monitorea transacciones $\rightarrow$ fraudes no detectados.
  * No registra cambios de configuración $\rightarrow$ redirecciones a sitios maliciosos.
* **Mitigación:** Registrar eventos relevantes + **alertas automáticas** + auditoría periódica.

---

## 🧠 6. Cierre General de la Clase

$$\text{Seguridad} = \text{Arquitectura} + \text{Control} + \text{Evidencia}$$

1. **Diseñar seguro:** Seguridad por defecto + Privilegio mínimo + Defensa en profundidad.
2. **Evaluar riesgos:** Priorizar con datos usando **DREAD**.
3. **Registrar y monitorear:** **LOGs + SIEM** para ver lo que pasa en producción.

> *"La seguridad no evita ataques, evita daños."*

---
**Conexiones para el Grafo:** [[Programación segura Clase 8]] · [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[Metodología de desarrollo de software Clase 12]] · [[Metodología de desarrollo de software Clase 14]] · [[CVE]] · [[DREAD]] · [[SIEM]] · [[OWASP A10]]