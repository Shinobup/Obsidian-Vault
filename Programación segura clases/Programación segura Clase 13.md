# 📅 23/11/2026 - Programación Segura: Resolución Evaluación Formativa (Semana 4)

> [!info] Registro de Clase
> **Tipo:** Clase de recuperación (revisión completa de la evaluación formativa de la Semana 4).
> **Foco:** Aplicación práctica de [[CVE]], casos históricos ([[EternalBlue]] y [[Heartbleed]]), gestión de componentes ([[OWASP A9]]), [[Plan de Parchado]] y [[Autenticación Robusta]].

---

## 🧩 1. Riesgo en Dependencias, CVE y Priorización (Preguntas 1–5)

### ¿Biblioteca antigua = vulnerabilidad automática? (P1 y P4)
**No necesariamente.** Que una biblioteca lleve 3 años sin actualizarse (o que una vulnerabilidad tenga 7 años) no define el riesgo por sí solo.
* **Qué revisar antes de concluir:** Versión exacta del componente, [[CVE]] conocidos, si el componente realmente se usa en la app, nivel de exposición (Internet vs. red interna, permisos, datos), si aún tiene soporte y el cálculo de **probabilidad + impacto**.
* **Ojo con las vulnerabilidades viejas:** Antigüedad **no** significa menor riesgo. De hecho, las fallas antiguas suelen ser más fáciles de explotar por obsolescencia tecnológica y disponibilidad de exploits públicos.

### ¿Qué es un CVE y cuál es su ciclo? (P2 y P3)
Es un **identificador estandarizado** para vulnerabilidades conocidas que permite a los equipos de **Desarrollo, Seguridad y Operaciones** hablar el mismo idioma, identificar versiones afectadas y coordinar la mitigación.
* **Etapas:** `Identificar` $\rightarrow$ `Reportar` $\rightarrow$ `Analizar y validar` $\rightarrow$ `Asignar código CVE` $\rightarrow$ `Publicar` $\rightarrow$ `Parche / Mitigación`.
* > [!warning] Trampa clásica de prueba
  > Asignar un CVE **no soluciona** la vulnerabilidad; solo la documenta y la hace visible. Cada organización debe aplicar la corrección en sus propios sistemas.

### Amenazas frecuentes en Chile vs. Contexto Interno (P5)
No se debe priorizar una amenaza solo porque esté en el ranking de detecciones en Chile. Antes hay que levantar un análisis interno revisando:
1. Si la organización usa tecnologías vulnerables a esa amenaza y qué activos se verían afectados.
2. Exposición a Internet y redes internas/externas + probabilidad real de explotación.
3. Impacto sobre la tríada **CIA** (Confidencialidad, Integridad y Disponibilidad) y criticidad del proceso de negocio.

---

## 💥 2. Casos Históricos: EternalBlue vs. Heartbleed (Preguntas 6–10)

| Aspecto | EternalBlue (WannaCry) | Heartbleed |
| :--- | :--- | :--- |
| **Componente afectado** | Protocolo **SMB de Windows** | **OpenSSL** |
| **Forma de explotación** | Ejecución remota y propagación lateral | Lectura indebida de fragmentos de memoria |
| **Tipo de impacto** | Cifrado/secuestro masivo (ransomware) | Exposición de datos sensibles (contraseñas, credenciales, tokens, cookies, correos) |
| **Propagación interna** | **Muy rápida** (impacto interno más veloz por propagación lateral entre equipos) | No se propaga automáticamente entre equipos |
| **Control preventivo** | Parches actualizados | Actualizar OpenSSL |

### Decisiones y Orden de Respuesta (Clave para pruebas)
* **Brote de Ransomware / SMB vulnerable (P7):**
  1. **Aislar equipos:** Detener o reducir la propagación lateral.
  2. **Comunicar:** Escalar el incidente, activar respuestas y coordinar responsables.
  3. **Respaldar:** Solo si no compromete respaldos sanos ni propaga el malware.
  4. **Aplicar el parche:** Corregir la falla antes de restaurar o reintegrar los equipos.
* **Post-exposición a Heartbleed (P9):**
  Actualizar OpenSSL solo protege *hacia adelante*, no borra lo que ya se filtró de la memoria. Por eso se debe:
  1. **Regenerar claves** (asumir robo de llaves privadas).
  2. **Cambiar credenciales**.
  3. **Invalidar sesiones activas**.
  4. **Monitorear** actividad sospechosa.

---

## 📦 3. Gestión de Componentes, Alertas y Automatización (Preguntas 11–15)

* **Inventario de componentes (P11):** Debe registrar como mínimo: *nombre, versión, aplicación donde se usa, dependencias, responsable/propietario, fecha de actualización, vulnerabilidades conocidas y criticidad*.
* **Alertas sin contexto = ruido (P12):** Recibir cientos de alertas diarias sin cruzarlas con el inventario real no sirve. Flujo correcto:
  `Detectar` $\rightarrow$ `Correlacionar` $\rightarrow$ `Evaluar` $\rightarrow$ `Priorizar` $\rightarrow$ `Asignar` $\rightarrow$ `Corregir` $\rightarrow$ `Validar` $\rightarrow$ `Cerrar` (con evidencia y trazabilidad).
* **"Todavía funciona" $\neq$ Seguro (P13):** Mantener un framework viejo solo por evitar esfuerzo de migración expone al sistema. Si se decide mantenerlo temporalmente, es obligatorio definir **controles compensatorios** y una **fecha/plan de migración**.
* **Revisión Humana vs. Automatización (P14):** Se complementan.
  * *Herramientas:* Análisis rápido y repetible de código, dependencias, patrones y fallas conocidas.
  * *Humanos:* Comprensión del contexto, **lógica de negocio** y fallas de autorización difíciles de detectar automáticamente.
* **Por qué la automatización sola falla (P15):** *Detectar no significa corregir.* Una alerta por correo olvidada por 2 meses demuestra falta de gestión. Se requiere: **responsable definido**, **ticket** para trazabilidad (ej. [[Jira]]), **prioridad y SLA**, **escalamiento**, seguimiento y evidencia de cierre.

---

## 🛠️ 4. Plan de Parchado y Validación (Preguntas 16–18)

### Ejercicio de Priorización (P16)
1. **1° Componente A** *(Crítica + expuesto a Internet + parche disponible)* $\rightarrow$ **Atención inmediata.**
2. **2° Componente C** *(Media + activo crítico + requiere detener servicio)* $\rightarrow$ **Planificar ventana de mantenimiento**, pruebas y recuperación por el impacto al negocio.
3. **3° Componente B** *(Alta + uso interno + sin explotación observada)* $\rightarrow$ **Prioridad menor** por exposición limitada.

### Procedimiento seguro de parchado sin romper producción (P17)
`Identificar alcance` $\rightarrow$ `Revisar documentación/requisitos` $\rightarrow$ `Respaldar sistema y datos` $\rightarrow$ `Definir plan de rollback` $\rightarrow$ `Probar en Dev/QA (funcional y técnico)` $\rightarrow$ `Coordinar ventana de mantenimiento` $\rightarrow$ `Comunicar a áreas afectadas` $\rightarrow$ `Aplicar parche`.

### ¿Por qué "el servidor volvió a prender" no basta? (P18)
Cerrar la tarea solo porque el servicio levantó es insuficiente. Antes de cerrar hay que:
* Verificar la versión instalada y confirmar que el parche quedó aplicado.
* Ejecutar un **nuevo escaneo de vulnerabilidades** (comprobación de seguridad).
* Realizar pruebas funcionales y revisar integraciones/dependencias.
* Actualizar el inventario y dejar registro de incidencias.

---

## 🔐 5. Autenticación Robusta y CAPTCHA (Preguntas 19 y 20)

* **Más allá de la contraseña compleja (P19):** Una clave fuerte por sí sola no basta. Una estrategia robusta exige: **MFA (doble factor)**, gestión centralizada de identidades, **SSO** cuando corresponda, políticas actualizadas de contraseñas, **expiración controlada** y **revocación de sesiones/tokens**.
* **Uso inteligente de CAPTCHA — Caso Airbnb (P20):**
  * **Cuándo activarlo:** Solo ante señales de automatización o riesgo (alta cantidad de solicitudes en poco tiempo, creación masiva de cuentas, muchos intentos desde una misma IP/dispositivo o formularios/reservas repetitivas). No se muestra a todos para no arruinar la experiencia de usuario.
  * **Alternativa accesible:** Desafío de **audio** (complementado con herramientas de detección de bots y análisis de comportamiento anómalo).

---
**Conexiones para el Grafo:** [[Programación Segura]] · [[OWASP]] · [[OWASP A9]] · [[CVE]] · [[EternalBlue]] · [[Heartbleed]] · [[Plan de Parchado]] · [[Autenticación Robusta]] · [[Jira]]