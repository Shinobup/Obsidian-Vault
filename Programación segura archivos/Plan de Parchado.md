# 🩹 Plan de Parchado

> [!abstract] Definición
> Procedimiento estructurado para **gestionar actualizaciones críticas sin romper producción**. No es "instalar el parche y reiniciar": es un ciclo con inventario, priorización, pruebas, despliegue gradual y validación.

## 🔁 Los 6 movimientos

| # | Paso | Qué se hace |
| :--- | :--- | :--- |
| 1 | **Inventariar** | Identificar frameworks, módulos, versiones y responsables |
| 2 | **Evaluar** | Medir gravedad del [[CVE]] con [[CVSS]] y exposición del sistema |
| 3 | **Priorizar** | Armar la cola equilibrando urgencia vs. impacto operacional |
| 4 | **Probar** | Validar compatibilidad en Test/Staging |
| 5 | **Desplegar** | Implementación gradual, con respaldo y plan de rollback listos |
| 6 | **Validar** | Monitorear post-despliegue, confirmar que el riesgo bajó y documentar |

**Capa transversal:** comunicación, respaldos y documentación en todos los pasos.

## 🧯 Procedimiento seguro sin romper producción

`Identificar alcance` → `Revisar documentación` → `Respaldar sistema y datos` → `Definir rollback` → `Probar en Dev/QA` → `Coordinar ventana` → `Comunicar` → `Aplicar parche`.

> [!warning] "El servidor volvió a prender" no es suficiente
> Antes de cerrar el ticket hay que: verificar la **versión instalada**, ejecutar un **nuevo escaneo**, hacer **pruebas funcionales**, revisar dependencias y actualizar el inventario.

## 🎯 Priorización práctica

1. **Crítica + expuesta a Internet + parche disponible** → atención inmediata.
2. **Media + activo crítico + requiere detener servicio** → ventana de mantenimiento planificada.
3. **Alta + uso interno + sin explotación observada** → prioridad menor.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[CVE]] · [[CVSS]] · [[OWASP A9]] · [[Jira]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]]
