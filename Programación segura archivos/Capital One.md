# 🏦 Capital One (2019)

> [!abstract] Caso
> Una atacante explotó una vulnerabilidad en un componente que operaba como **WAF**, obtuvo **credenciales temporales de AWS** y usó un **rol IAM con permisos excesivos** para acceder a información almacenada en la nube.

## ⛓️ Cadena de fallas

1. **Punto de entrada vulnerable:** el componente de seguridad (WAF) tenía una falla explotable.
2. **Acceso a credenciales temporales:** desde el entorno comprometido se obtuvieron credenciales de AWS.
3. **Permisos mayores a los necesarios:** el rol IAM podía leer mucho más de lo que necesitaba.
4. **Acceso y extracción de datos:** con ese privilegio, la atacante extrajo información sensible.

> [!info] Dato técnico
> El vector se conoce como **SSRF** (*Server-Side Request Forgery*): hacer que el servidor realice una petición hacia un destino interno. En el [[OWASP Top 10]] 2021 es **A10**; en la lista 2017 que usa el ramo, A10 es registro y monitoreo insuficiente.

## ❓ La pregunta de la clase

*Si el rol IAM solo hubiese permitido acceder a un archivo sin información sensible, ¿el resultado habría sido el mismo?*

> [!important] Respuesta
> **No.** La brecha no se define solo por el punto de entrada, sino por **hasta dónde llega el atacante**. Con privilegio mínimo, el mismo acceso inicial habría entregado información inútil: el impacto se habría contenido.

## 🎓 Lecciones

* **Defensa en profundidad:** el WAF no puede ser la única barrera.
* **Privilegio mínimo:** un rol amplio transforma un fallo pequeño en una filtración masiva.
* **Credenciales temporales:** reducen el tiempo de exposición, pero no el alcance si el rol es excesivo.
* **Monitoreo:** la extracción anómala debía disparar alertas (ver [[SIEM]] y [[OWASP A10]]).

---
**Conexiones para el Grafo:** [[Programación segura Clase 15]] · [[Programación segura Clase 14]] · [[OWASP A5]] · [[OWASP A6]] · [[OWASP A10]] · [[SIEM]] · [[DREAD]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 15]]
