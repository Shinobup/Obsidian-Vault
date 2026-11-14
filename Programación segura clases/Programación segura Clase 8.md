##### 📅 10/11/2026 - Programación Segura: Casos OWASP, JSON y Metodologías SDL 

**Objetivo de la clase:** Análisis de vulnerabilidades OWASP Top 10 con casos reales de la industria, manipulación de JSON vs Datos Planos, estándar PCI-DSS y metodologías de diseño seguro (ASVS, STRIDE, SDL).

---
## 🚨 1. "Torpedo" OWASP Top 10: Casos Reales (Clave para pruebas)
El profe asoció cada vulnerabilidad a un desastre real de ciberseguridad corporativa:
* **Inyección (SQLi):** Caso TalkTalk (2015). Atacantes inyectaron comandos en la web para robar datos confidenciales.
* **Autenticación Rota:** Caso Facebook (2018). Falla en la función "Ver como" permitió robar tokens de acceso de 50 millones de cuentas.
* **Exposición de Datos Sensibles:** Caso Equifax (2017). Falla en Apache Struts expuso datos de 147 millones de personas.
* **XXE (XML External Entities):** Caso Uber (2016). Falla al procesar XML permitió a un atacante exfiltrar archivos internos del servidor.
* **Broken Access Control:** Caso GitLab (2020). Falla de lógica en la API permitió acceder a proyectos privados sin los permisos correspondientes.
* **Security Misconfiguration:** Caso Accenture (2017). Dejaron servidores de AWS en la nube expuestos sin configuración de seguridad ni contraseñas.
* **XSS (Cross-Site Scripting):** Caso Twitter (2011). Falla de *onmouseover* en enlaces permitía ejecutar scripts maliciosos con solo pasar el ratón por encima.
* **Insecure Deserialization:** Caso Atlassian Jira (2019). Deserialización insegura permitió la ejecución remota de código (RCE) en los servidores.
* **Insufficient Logging:** Caso Target (2013). Robaron datos de 40 millones de tarjetas y el sistema no emitió alertas a tiempo por falta de monitorización.
* **Componentes Vulnerables:** Caso Marriott (2018). Usaron software desactualizado y con fallos conocidos, comprometiendo 500 millones de datos.

---
## 📄 2. JSON, Datos Planos, APIs y GitHub
* **JSON (JavaScript Object Notation):** Formato de texto estructurado mediante "clave: valor".
  * **Regla de oro:** JSON NO es un mecanismo de seguridad. No cifra ni valida. El servidor siempre debe validar los datos usando HTTPS, autenticación y autorización.
  * **Manipulación:** Un atacante puede interceptar el JSON y cambiar `"rol": "usuario"` a `"rol": "administrador"`. El frontend solicita, pero el backend siempre debe decidir y verificar.
* **Datos Planos (TXT, CSV):** Registros simples delimitados por comas o tabulaciones.
  * **Riesgo:** Exponer secretos. Subir archivos de texto plano con credenciales o **API Keys a repositorios como GitHub** (lo que conversaste con el profe). Esto regala accesos directos a tu base. Siempre se deben usar Tokens y variables de entorno externas.
* **Jira:** Es una herramienta de gestión de trabajo, no un formato. Se usa para registrar, priorizar y dar seguimiento (trazabilidad) a las vulnerabilidades descubiertas en el código.

---
## 🛡️ 3. Control de Fraudes y Mitigaciones
* **Fuentes de información:** **CVE** es el registro global de vulnerabilidades (con revisión de expertos), y **CSIRT** es la entidad gubernamental chilena que monitorea fraudes locales para que las empresas se anticipen.
* **Mitigaciones clave (Mapa de Solución):**
  * **Falta de validación de entrada:** Usar *Allowlist* (lista permitida) estricta en el servidor. Rechazar malas palabras con *Denylist* no es suficiente.
  * **XSS:** Codificar la salida según el contexto (HTML, JavaScript) y usar librerías de sanitización confiables.
  * **Desbordamiento de búfer:** Usar lenguajes seguros para la memoria y definir límites de lectura estrictos.
  * **Deserialización:** Usar formatos simples (JSON) sin tipos ejecutables y rechazar objetos no confiables.

---
## 🏗️ 4. Metodologías de Diseño Seguro y Normativas
### A. Norma PCI DSS v4.0.1 (Tarjetas de Pago)
* Estándar mundial para proteger datos de tarjetas bancarias. Exige cifrado en transmisión, desarrollar software seguro (Requisito 6), estricto control de acceso y pruebas continuas de seguridad.

### B. OWASP ASVS (Application Security Verification Standard)
* Define historias de usuario verificables. Tiene 3 niveles (L1, L2, L3) que se aplican según el impacto de la aplicación (L1 para bajo riesgo, L3 para sistemas críticos).

### C. Modelo de Amenazas STRIDE (Microsoft)
Evalúa los riesgos en la arquitectura desde la fase de diseño respondiendo 6 preguntas:
1. **S**poofing (Suplantar identidad) -> Vulnera Autenticidad.
2. **T**ampering (Modificar datos) -> Vulnera Integridad.
3. **R**epudiation (Negar acción) -> Vulnera No repudio.
4. **I**nformation disclosure (Robar datos) -> Vulnera Confidencialidad.
5. **D**enial of service (Botar el sistema) -> Vulnera Disponibilidad.
6. **E**levation of privilege (Subir permisos) -> Vulnera Autorización.

### D. Microsoft SDL (Security Development Lifecycle)
* **Filosofía "Shift Left + Stay Right":** La seguridad NO se deja para el final. Se integra obligatoriamente en cada fase: **Diseño** -> **Código** -> **Build & Deploy** -> **Run**.
* Exige modelamiento de amenazas temprano y revisiones de código antes de salir a producción.