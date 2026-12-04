# 📅 03/12/2026 - Programación Segura: Revisión de los ejercicios de CVSS

> [!abstract] Clase de repaso
> Se revisaron los **8 ejercicios** de [[CVSS]] de la clase anterior. No hubo teoría nueva: el foco estuvo en comparar los vectores, los puntajes y las decisiones. El desarrollo completo quedó en [[Programación segura Clase 17]] y en el Word `Ejercicio PrograSegura 01.12.26.docx`.

---

## ✅ 1. Qué se revisó en cada ejercicio

| Punto | Qué se miraba |
| :--- | :--- |
| **Vector** | Que cada métrica tuviera una frase del caso que la respaldara. |
| **Score** | Que el cálculo diera el puntaje anotado. |
| **Severidad** | Coherencia con el rango: Low, Medium, High o Critical. |
| **Decisión** | Que la acción se justificara con el Score y con el contexto del caso. |

## 📊 2. Resultados revisados

| # | Caso | Score | Severidad |
| :--- | :--- | :--- | :--- |
| 1 | Portal web vulnerable | `9.3` | **Critical** |
| 2 | App local con escalamiento de privilegios | `8.4` | **High** |
| 3 | Documento malicioso por correo | `8.3` | **High** |
| 4 | Panel administrativo expuesto | `8.6` | **High** |
| 5 | Servicio solo en red interna | `8.6` | **High** |
| 6 | Servidor público con condición específica | `9.2` | **Critical** |
| 7 | Acceso físico al equipo | `5.1` | **Medium** |
| 8 | Ataque desde red adyacente (Wi-Fi) | `7.1` | **High** |

> [!info] Material de referencia
> El Word quedó con el desarrollo de los 8 casos: vector, métricas seleccionadas, Score y respuesta accionable. Es la evidencia de cómo los resolví.

## 🧠 3. Criterios que se repitieron

* **La métrica se elige por evidencia**, no por intuición: si el caso no lo dice, no se selecciona.
* **`AV` es la palanca más grande:** el mismo impacto en `AV:A` da `8.6 High`, pero en `AV:N` escala a `9.3 Critical`.
* **`PR:H`, `UI:A` y `AT:P` reducen la explotabilidad**, aunque un caso con todos los impactos altos puede seguir en `High` o `Critical`.
* **Los impactos se combinan:** solo confidencialidad no pesa lo mismo que confidencialidad + integridad + disponibilidad.
* **El Score no decide solo:** exposición, criticidad del activo y controles pueden cambiar la prioridad.
* **Un `High` no se ignora:** significa acelerar la corrección y aplicar mitigación, no esperar al próximo ciclo.

> [!tip] Checklist para revisar un caso
> - ¿Cada métrica tiene una frase que la respalde?
> - ¿El vector coincide con el Score?
> - ¿La severidad coincide con el rango?
> - ¿La acción se justifica con el Score **y** con el contexto?

---

**Conexiones para el Grafo:** [[CVSS]] · [[Programación segura Clase 17]] · [[DREAD]] · [[Plan de Parchado]] · [[Aceptación de Riesgo]] · [[OWASP Top 10]]
