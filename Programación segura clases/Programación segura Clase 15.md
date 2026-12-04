# 📅 26/11/2026 - Programación Segura: OWASP A5–A8, caso Capital One y debate Seguridad vs. Continuidad (Semana 7)

> [!abstract] Conexión con tu Vault
> Seguimos en la **Unidad 2**. En [[Programación segura Clase 14]] trabajamos gestión de riesgos, activos, [[DREAD]] y la estrategia de **Aceptar** un riesgo; hoy aterrizamos cuatro riesgos concretos del [[OWASP Top 10]] (**A5 a A8**) y cerramos con un **debate de aceptación de riesgo** que es la aplicación práctica de todo eso.

---

## 🚪 1. OWASP A5: Pérdida de Control de Acceso (2017)

> [!abstract] Definición
> Ocurre cuando el sistema **no aplica bien las restricciones de autenticación y autorización**. El usuario está identificado, pero puede hacer o ver cosas que no le corresponden.

### Causas principales

| Causa | Qué permite |
| :--- | :--- |
| **Autenticación/autorización mal implementadas** | Acciones privilegiadas sin ser el usuario correcto |
| **Gestión de sesiones deficiente** | Robar una sesión válida y actuar en nombre de otro |
| **Falta de control a nivel de función** | Ejecutar funciones restringidas sin permiso |

### Impacto
* Acceso y modificación no autorizada de datos sensibles.
* Ejecución de funciones privilegiadas.
* Violación de la privacidad del usuario.

### Mitigación
1. Autenticación y autorización **robustas**.
2. Sesiones seguras (tokens bien generados y manejados).
3. Control de acceso **por función y por dato**.

### Ejemplo de la clase
Una app no bloquea la cuenta tras varios intentos fallidos → el atacante adivina las credenciales de un usuario con privilegios → como tampoco hay control de autorización, accede a información confidencial y modifica registros.

> [!tip] Idea clave
> **Autenticación ≠ autorización.** Un login correcto solo prueba *quién eres*; el control de acceso decide *qué puedes hacer*.

---

## ⚙️ 2. OWASP A6: Configuración de Seguridad Incorrecta

> [!abstract] Definición
> El sistema está **mal configurado**: se dejan valores por defecto inseguros, permisos amplios o servicios activos que no deberían estarlo.

### Causas

| Causa | Ejemplo |
| :--- | :--- |
| Configuración por defecto insegura | Servicios y puertos activos que nadie usa |
| Permisos mal asignados | Archivos o directorios legibles por cualquiera |
| Falta de monitoreo de la configuración | Cambios que nadie revisa |

### Impacto
Exposición de información, acceso no autorizado a recursos, ejecución de código y pérdida de datos.

### Mitigación
* Configuración segura **por defecto**.
* Auditoría y monitoreo continuo.
* **Principio de menor privilegio**.

### Ejemplo: servidor web mal configurado

1. **Directorios expuestos:** listado de archivos habilitado → revela la estructura interna y posibles archivos de configuración.
2. **Versión obsoleta:** sin parches → vulnerable a fallas ya conocidas.
3. **Permisos laxos:** lectura/escritura de archivos sensibles → filtración o ejecución de código malicioso.

> [!warning] Regla
> Todo servicio, puerto o permiso que no sea necesario **debe apagarse**. La configuración por defecto no es una decisión de seguridad.

---

## 🧪 3. OWASP A7: Cross-Site Scripting (XSS)

> [!abstract] Definición
> Vulnerabilidad que permite **inyectar scripts maliciosos** en páginas que ven otros usuarios. El script se ejecuta en el navegador de la víctima y puede robar sesión, datos o actuar en su nombre. Ver nota completa: [[XSS]].

### Causas
* Falta de validación/escapado de la entrada del usuario.
* Uso incorrecto de funciones de salida al mostrar datos dinámicos.

### Impacto
Robo de cookies de sesión, robo de información, acciones no autorizadas en nombre del usuario e inyección de contenido malicioso.

### Mitigación
* Validar y **escapar** entrada y salida.
* **CSP** (Content Security Policy).
* Educación del equipo y WAF como capa extra.

### Ejemplo
Un e-commerce permite comentarios y no filtra el texto. El atacante publica un script; el sitio lo guarda y lo muestra a otros usuarios; el script roba sus cookies y el atacante suplanta la sesión.

> [!tip] Idea clave
> En XSS el código ajeno se ejecuta en **el navegador de la víctima**, no en el servidor.

---

## 📦 4. OWASP A8: Deserialización Insegura

> [!abstract] Definición
> La aplicación recibe datos serializados y los **deserializa sin validar**, confiando en que vienen sanos. El atacante manipula el objeto y logra ejecutar código o alterar el comportamiento del sistema.

### Causas
* Deserializar sin validación.
* Usar objetos deserializables peligrosos, capaces de ejecutar lógica.

### Ejemplo (Java)
Una app Java deserializa objetos que llegan por la red → el atacante intercepta y modifica el flujo → la app confía y deserializa → **ejecuta código malicioso** en su contexto.

### Impacto
Ejecución de código no autorizado, compromiso de integridad y disponibilidad, acceso a recursos sensibles.

### Mitigación
* Validar y filtrar antes de deserializar.
* Usar mecanismos de deserialización segura del lenguaje.
* Limitar los privilegios del proceso que deserializa.

---

## 🕵️ 5. Actividad: detecta la vulnerabilidad

| Caso | Vulnerabilidad | Qué podría ocurrir | Control primero |
| :--- | :--- | :--- | :--- |
| **1.** `cliente=152` → `cliente=153` | **A5** (IDOR) | Ver los datos de otra persona | Autorización por objeto |
| **2.** Listado público de directorios | **A6** | Exponer estructura y archivos internos | Deshabilitar el listado |
| **3.** Comentario publicado sin filtrar | **A7** (XSS) | Robo de sesión del visitante | Escapado de salida |
| **4.** Objeto Java recibido desde Internet | **A8** | Ejecución remota de código | No deserializar datos no confiables |

> [!tip] Patrón común
> Los cuatro casos son **entradas no confiables** que el sistema acepta sin control. Cambia el punto de entrada; la lógica de defensa es la misma.

---

## 🏦 6. Mini caso: Capital One (2019)

### Qué ocurrió
Una atacante explotó una vulnerabilidad en un componente que operaba como **WAF**. Obtuvo **credenciales temporales de AWS** y usó un **rol IAM con permisos excesivos** para acceder a información almacenada en la nube.

### Cadena de fallas
1. Punto de entrada vulnerable.
2. Acceso a credenciales temporales.
3. Permisos **mayores a los necesarios**.
4. Acceso y extracción de datos.

### La pregunta de la clase
*Si el rol IAM solo hubiese permitido acceder a un archivo sin información sensible, ¿el resultado habría sido el mismo?*

> [!important] Respuesta
> **No.** La brecha no se define solo por el punto de entrada, sino por **hasta dónde llega el atacante**. Con privilegio mínimo, el mismo acceso inicial habría entregado información inútil: el impacto se habría contenido.

> [!warning] Lección
> **Defensa en profundidad + privilegio mínimo.** Un WAF vulnerable es grave; un rol IAM demasiado amplio convierte ese fallo en una filtración masiva. Ver [[Capital One]] y [[OWASP A5]].

---

## ⚖️ 7. Debate final: Seguridad vs. Continuidad ⭐

> [!quote] El escenario
> Una aplicación financiera tiene una **vulnerabilidad crítica de control de acceso**. Suspenderla protege los datos, pero deja a miles de clientes sin atención. Existe una **mitigación temporal**: funciones restringidas, monitoreo reforzado y usuarios verificados.

### Las tres posiciones

| Grupo | Postura | Argumento base |
| :--- | :--- | :--- |
| **A** | **Suspender** | Datos expuestos, acciones no autorizadas, regulación y posibilidad de explotación activa |
| **B** | **Continuar** | Clientes, controles compensatorios, monitoreo y tiempo de corrección |
| **C** | **Decidir** | Evidencia necesaria, condiciones de continuidad, plazo máximo y responsable de aceptar el riesgo |

**Formato:** 5 minutos para preparar la posición y 2 minutos para defenderla.

### 🏆 Resultado: nuestro grupo (C) eligió al Grupo B

> [!important] Por qué
> No ganó el *"seguimos porque sí"*. Ganó **cómo argumentaron**: B no negó el riesgo, lo **acotó** con controles concretos (funciones restringidas, monitoreo reforzado, usuarios verificados) y un **tiempo de corrección**. Eso convierte una decisión peligrosa en una **aceptación de riesgo controlada**.

### Qué hizo fuerte al argumento de B

1. **Reconoció el riesgo** en vez de minimizarlo.
2. **Controles compensatorios** mientras no existe el parche definitivo.
3. **Monitoreo reforzado** para detectar explotación durante la excepción.
4. **Alcance restringido:** solo usuarios verificados y funciones mínimas.
5. **Plazo de corrección** y responsable de la decisión.

### El rol real de C (nuestro grupo)

C no tenía que elegir entre "seguridad" o "negocio": tenía que **fijar las condiciones** para que la continuidad fuera aceptable. Al elegir B, C validó que esas condiciones estaban bien argumentadas. Si B hubiera dicho *"seguimos y vemos qué pasa"*, C debía elegir A.

> [!tip] Criterio de decisión
> La continuidad es defendible **solo si** existe:
> `Evidencia del alcance` + `Controles compensatorios` + `Monitoreo` + `Plazo máximo` + `Responsable que acepta el riesgo` + `Criterio de aborto` (si se detecta explotación, se suspende).

### Conexión con la teoría

| Concepto de [[Programación segura Clase 14]] | Cómo aparece en el debate |
| :--- | :--- |
| **Aceptar un riesgo** | B propone asumirlo de forma temporal y controlada |
| **Regla para aceptar** | Solo si el impacto no justifica el costo de suspender |
| **Controles compensatorios** | Restricción de funciones + monitoreo + verificación |
| **Responsable** | C exige quién firma la aceptación |
| **DREAD** | Prioriza la urgencia real de la vulnerabilidad |

> [!quote] Idea final
> *"La seguridad no evita ataques, evita daños."* El debate no era cerrar o no cerrar: era **decidir con evidencia y con un plan para volver a estar seguros**.

---

## 🧠 Cierre de la clase

1. **A5–A8** son fallas de **control**: quién entra, cómo está configurado el sistema, qué se ejecuta y qué datos se confían.
2. **Capital One** demuestra que el impacto depende del **privilegio**, no solo del punto de entrada.
3. **Debate:** la decisión correcta no es A ni B; es una **decisión condicionada, con plazo y responsable**.

---
**Conexiones para el Grafo:** [[Programación segura Clase 8]] · [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[Programación segura Clase 14]] · [[OWASP]] · [[OWASP Top 10]] · [[OWASP A5]] · [[OWASP A6]] · [[XSS]] · [[OWASP A8]] · [[Capital One]] · [[Aceptación de Riesgo]] · [[DREAD]] · [[SIEM]]
