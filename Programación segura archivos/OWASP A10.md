# 📝 OWASP A10: Registro y Monitoreo Insuficiente

> [!abstract] Definición
> Categoría de riesgo de [[OWASP]] que ocurre cuando una aplicación **no registra eventos críticos** o **nadie los monitorea**. El ataque puede tener éxito y pasar completamente invisible: sin evidencia no hay detección, ni respuesta, ni investigación posible.

> [!quote] Regla de oro
> *"Lo que no se registra no existe en seguridad."*

## 🕳️ Cómo se ve el fallo

| Síntoma | Consecuencia |
| :--- | :--- |
| No registra intentos de acceso | Ataques de fuerza bruta invisibles |
| No monitorea transacciones | Fraudes no detectados |
| No registra cambios de configuración | Redirecciones a sitios maliciosos sin rastro |

**Caso de referencia:** el ataque a **Target** (mismo fallo analizado en [[Programación segura Clase 8]]): las alertas existían, pero nadie las interpretó.

## ✅ Mitigación

1. Registrar eventos relevantes (accesos, errores, configuración, transacciones, intentos sospechosos).
2. Generar **alertas automáticas** ante patrones anómalos.
3. Hacer **auditoría periódica** de los registros.
4. Centralizar y correlacionar con un [[SIEM]].

> [!info] Ojo con las versiones del Top 10
> En la lista **2017** este riesgo es **A10**. En la lista **2021** pasó a **A09** y el A10 quedó para **SSRF**. En este ramo se usa la nomenclatura 2017, igual que [[OWASP A9]] (componentes vulnerables).

---
**Conexiones para el Grafo:** [[Programación segura Clase 14]] · [[Programación segura Clase 8]] · [[OWASP]] · [[OWASP Top 10]] · [[SIEM]] · [[OWASP A9]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 8]] · [[Programación segura Clase 14]]
