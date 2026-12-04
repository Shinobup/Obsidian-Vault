# 🚪 OWASP A5: Pérdida de Control de Acceso

> [!abstract] Definición
> Categoría del [[OWASP Top 10]] (2017) en la que el sistema **no aplica bien autenticación y autorización**: el usuario está identificado, pero puede acceder a funciones o datos que no le corresponden.

> [!warning] Autenticación ≠ autorización
> El login prueba **quién eres**. El control de acceso decide **qué puedes hacer**. Una app puede tener un login perfecto y seguir siendo vulnerable a A5.

## 🧩 Causas

| Causa | Qué permite |
| :--- | :--- |
| Autenticación/autorización mal implementadas | Acciones privilegiadas sin ser el usuario correcto |
| Gestión de sesiones deficiente | Robar una sesión válida y actuar como otro |
| Falta de control a nivel de función | Ejecutar funciones restringidas sin permiso |

## 💥 Impacto
* Acceso y modificación no autorizada de datos sensibles.
* Ejecución de funciones privilegiadas.
* Violación de la privacidad del usuario.

## 🛡️ Mitigación

1. Autenticación y autorización **robustas**.
2. Sesiones seguras: tokens bien generados, expiración y revocación.
3. Control de acceso **por función y por objeto**.
4. Denegar por defecto: si no hay permiso explícito, no se accede.

## 🔍 IDOR: el caso clásico

Cambiar `cliente=152` por `cliente=153` y ver los datos de otra persona es **IDOR** (*Insecure Direct Object Reference*): se modifica el identificador en la petición y el servidor no verifica que el objeto pertenezca al usuario autenticado.

> [!tip] Regla
> Cada petición debe comprobar que el recurso solicitado **pertenece al usuario** (o que su rol tiene permiso sobre él). No basta con comprobar que está logueado.

---
**Conexiones para el Grafo:** [[Programación segura Clase 15]] · [[Programación segura Clase 14]] · [[OWASP]] · [[OWASP Top 10]] · [[OWASP A6]] · [[Capital One]] · [[Aceptación de Riesgo]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 15]]
