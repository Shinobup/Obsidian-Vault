# 🔐 Autenticación Robusta

> [!abstract] Definición
> Estrategia de autenticación que **no depende solo de una contraseña compleja**. Combina identidad centralizada, segundo factor, sesiones controladas y protección contextual para reducir el riesgo de robo de credenciales.

> [!warning] Contraseña fuerte ≠ cuenta segura
> Una clave compleja puede filtrarse por phishing, reutilización o brecha de un tercero. La robustez viene de **capas**, no de la longitud de la clave.

## 🧱 Las 4 capas

| Capa | Qué aporta |
| :--- | :--- |
| **Identidad centralizada** | Credenciales administradas de forma consistente |
| **MFA / 2FA** | Segunda evidencia que frena el uso de contraseñas robadas |
| **SSO** | Acceso único y controlado a múltiples servicios |
| **Políticas de contraseña** | Requisitos claros, coherentes y exigibles |

## 🔒 Después del login: la sesión

* **Expiración controlada** de sesiones y tokens.
* **Revocación** inmediata ante sospecha o cierre de cuenta.
* **Invalidación** de sesiones activas tras un incidente (ej. [[Heartbleed]]).
* **Monitoreo** de accesos anómalos (ver [[SIEM]]).

## 🤖 CAPTCHA con criterio (caso Airbnb)

* **Cuándo activarlo:** solo ante señales de automatización (muchas solicitudes, creación masiva de cuentas, muchos intentos desde una IP/dispositivo).
* **Por qué no siempre:** mostrarlo a todos arruina la experiencia de usuario.
* **Alternativa accesible:** desafío de audio + detección de bots y análisis de comportamiento.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[Programación segura Clase 14]] · [[SIEM]] · [[Heartbleed]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]]
