# ⚙️ OWASP A6: Configuración de Seguridad Incorrecta

> [!abstract] Definición
> Categoría del [[OWASP Top 10]] (2017) en la que el sistema está **mal configurado**: valores por defecto inseguros, permisos demasiado amplios o servicios activos que no deberían estarlo.

> [!warning] Lo que no se configura, queda inseguro
> La configuración por defecto está pensada para funcionar, no para proteger. Si nadie la revisa, el sistema hereda todos los accesos que trae de fábrica.

## 🧩 Causas

| Causa | Ejemplo |
| :--- | :--- |
| Configuración por defecto insegura | Puertos y servicios activos que nadie usa |
| Permisos mal asignados | Archivos o directorios legibles por cualquiera |
| Falta de monitoreo de la configuración | Cambios que nadie revisa |

## 🖥️ Ejemplo: servidor web mal configurado

1. **Directorios expuestos:** el listado de archivos está habilitado → se revela la estructura interna y archivos de configuración.
2. **Versión obsoleta:** sin parches → vulnerable a fallas ya conocidas.
3. **Permisos laxos:** archivos sensibles con lectura/escritura para cualquiera → filtración o ejecución de código.

## 💥 Impacto
Exposición de información sensible, acceso no autorizado a recursos, ejecución de código y pérdida de datos.

## 🛡️ Mitigación

* Configuración segura **por defecto** (hardening).
* Auditoría y monitoreo continuo de la configuración.
* **Principio de menor privilegio**.
* Apagar todo servicio, puerto o permiso que no sea necesario.
* Mantener versiones y parches al día.

> [!tip] Regla práctica
> Cada componente que se instala debe pasar por una revisión: *¿qué trae activado?*, *¿quién puede acceder?*, *¿lo necesitamos?*.

---
**Conexiones para el Grafo:** [[Programación segura Clase 15]] · [[Programación segura Clase 14]] · [[OWASP]] · [[OWASP Top 10]] · [[OWASP A5]] · [[Capital One]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 15]]
