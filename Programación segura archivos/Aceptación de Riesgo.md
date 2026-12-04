# ⚖️ Aceptación de Riesgo

> [!abstract] Definición
> Estrategia de tratamiento en la que la organización **asume conscientemente** el riesgo residual en lugar de mitigarlo, transferirlo o evitarlo. No es "no hacer nada": es una decisión informada, documentada y con condiciones.

> [!warning] Aceptar ≠ ignorar
> Aceptar un riesgo sin evidencia, sin plazo y sin responsable es **negligencia**, no gestión. La diferencia está en el registro y en el control.

## ✅ Cuándo es válida

* El **impacto real no justifica el costo** de mitigarlo o suspender la operación.
* Existe una decisión **explícita** de un responsable identificado.
* Hay **controles compensatorios** mientras dura la excepción.
* Existe **monitoreo** para detectar si el riesgo se materializa.
* Hay un **plazo máximo** y un plan de corrección.
* Hay un **criterio de aborto**: si se detecta explotación, se suspende.

## 🧰 Controles compensatorios

Son barreras temporales que reducen la probabilidad o el impacto cuando el control definitivo aún no existe:

| Control | Ejemplo |
| :--- | :--- |
| **Restricción de funciones** | Dejar la app en modo solo lectura |
| **Verificación de usuarios** | Permitir solo cuentas ya validadas |
| **Monitoreo reforzado** | Alertas por accesos anómalos ([[SIEM]]) |
| **Segmentación** | Aislar el módulo vulnerable del resto |
| **Ventana de corrección** | Fecha límite para aplicar el parche real |

## 🗣️ Aplicación al debate de clase

En el caso de la aplicación financiera con falla crítica de control de acceso:

* **Grupo A (suspender):** elimina el riesgo, pero corta el servicio.
* **Grupo B (continuar):** acepta el riesgo **con** funciones restringidas, monitoreo reforzado y usuarios verificados.
* **Grupo C (decidir):** exige evidencia, condiciones, plazo y responsable.

> [!important] La lección
> La continuidad es defendible **solo si** B presenta controles concretos y C fija las condiciones. Si B solo dice *"sigamos"*, la respuesta correcta es suspender. Ver [[Programación segura Clase 15]].

## 🔗 Conexión con la teoría

En [[Programación segura Clase 14]] las estrategias eran **mitigar**, **transferir** y **aceptar**. Este debate es la aplicación real de la tercera: aceptar con evidencia y con un plan para dejar de aceptar.

---
**Conexiones para el Grafo:** [[Programación segura Clase 14]] · [[Programación segura Clase 15]] · [[DREAD]] · [[SIEM]] · [[OWASP A5]] · [[Capital One]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 14]] · [[Programación segura Clase 15]]
