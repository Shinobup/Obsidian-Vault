# 🧪 XSS (Cross-Site Scripting)

> [!abstract] Definición
> Vulnerabilidad que permite **inyectar scripts maliciosos** en páginas que ven otros usuarios. El script se ejecuta en el navegador de la víctima y puede robar su sesión, sus datos o realizar acciones en su nombre.

**Categoría:** [[OWASP Top 10]] **A7** (2017).

## 🧩 Causas

* **Falta de validación de entrada:** no se valida ni escapa lo que escribe el usuario.
* **Uso incorrecto de funciones de salida:** se insertan datos dinámicos en la página sin filtrar.

## 💥 Impacto
* Robo de cookies de sesión.
* Robo de información del usuario.
* Ejecución de acciones no autorizadas en su nombre.
* Inyección de contenido malicioso en la página.

## 🛡️ Mitigación

1. **Validar y escapar** entrada y salida.
2. **CSP** (Content Security Policy) para limitar scripts.
3. **WAF** como capa extra de detección.
4. Educación del equipo: no confiar en datos del cliente.

## 🛒 Ejemplo de la clase

Un e-commerce permite comentarios y no filtra el texto:

1. El atacante publica un comentario con un script.
2. El sitio lo guarda o lo refleja sin escapar.
3. Un usuario legítimo abre la página y el script se ejecuta en **su** navegador.
4. El script envía las cookies de sesión al servidor del atacante.
5. El atacante suplanta al usuario.

> [!tip] Idea clave
> En XSS el código ajeno se ejecuta en **el navegador de la víctima**, no en el servidor. Por eso el servidor puede estar "sano" y el usuario igual estar comprometido.

---
**Conexiones para el Grafo:** [[Programación segura Clase 6]] · [[Programación segura Clase 8]] · [[Programación segura Clase 15]] · [[OWASP]] · [[OWASP Top 10]] · [[OWASP A5]] · [[OWASP A6]] · [[OWASP A8]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 6]] · [[Programación segura Clase 8]] · [[Programación segura Clase 15]]
