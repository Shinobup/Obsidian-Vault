# 🩸 Heartbleed (CVE-2014-0160)

> [!abstract] Definición
> Vulnerabilidad en **OpenSSL** que permitía a un atacante enviar una petición *Heartbeat* manipulada y recibir **más memoria de la que correspondía**. El servidor filtraba fragmentos de memoria con claves privadas, usuarios, contraseñas, tokens y cookies.

## 🧠 Qué la hace distinta

| Aspecto | EternalBlue | Heartbleed |
| :--- | :--- | :--- |
| **Componente** | SMB de Windows | OpenSSL |
| **Impacto** | Ransomware y propagación | Exposición silenciosa de datos |
| **Propagación** | Automática entre equipos | No se propaga sola |
| **Señal de ataque** | Muy visible | Casi invisible |

> [!danger] Actualizar no borra lo ya filtrado
> Parchear OpenSSL solo protege **hacia adelante**. Los datos que ya salieron de la memoria siguen comprometidos.

## 🧯 Orden de respuesta estricto

1. **Actualizar OpenSSL** (cerrar el agujero).
2. **Regenerar claves** (asumir robo de la llave privada).
3. **Cambiar credenciales** de los usuarios expuestos.
4. **Invalidar sesiones y tokens** activos.
5. **Monitorear** actividad sospechosa.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[CVE]] · [[OWASP A9]] · [[Plan de Parchado]] · [[Autenticación Robusta]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]]
