# 📊 DREAD (Clasificación de Riesgos)

> [!abstract] Definición
> Modelo de **puntuación de riesgos** que toma las amenazas ya identificadas y les asigna un valor según **impacto y probabilidad de explotación**, para priorizar qué se arregla primero.

> [!tip] STRIDE vs. DREAD
> **STRIDE** *descubre* amenazas (qué puede fallar). **DREAD** las *puntúa* (qué tan grave es y qué tan urgente es). Son complementarios: STRIDE sin DREAD deja una lista sin orden.

## 🔠 Los 5 criterios

| Letra | Criterio | Pregunta clave |
| :--- | :--- | :--- |
| **D** | Daño (*Damage*) | ¿Qué tan grave es el daño si ocurre? |
| **R** | Reproducibilidad (*Reproducibility*) | ¿Qué tan fácil es repetir el ataque? |
| **E** | Explotabilidad (*Exploitability*) | ¿Qué nivel técnico se necesita para explotarlo? |
| **A** | Usuarios afectados (*Affected users*) | ¿Cuántos usuarios sufren el impacto? |
| **D** | Descubribilidad (*Discoverability*) | ¿Qué tan fácil es encontrar la falla? |

Cada criterio se puntúa (escala habitual de 1 a 10) y **la suma total define la prioridad** en la cola de mitigación.

> [!tip] DREAD vs. [[CVSS]]
> DREAD es más subjetivo y mira el **riesgo** desde el negocio; CVSS mide la **severidad técnica** con métricas y un vector reproducible. Se complementan: CVSS ordena técnicamente y DREAD ayuda a priorizar según el contexto.

## 🧪 Ejemplo práctico

**Vulnerabilidad:** falta de autenticación para acceder a una base de datos.

| Criterio | Puntaje | Justificación |
| :--- | :--- | :--- |
| Damage | Alto | Acceso directo a datos críticos |
| Reproducibility | Alto | Muy fácil de replicar |
| Exploitability | Alto | No requiere habilidades avanzadas |
| Affected users | Alto | Impacto total |
| Discoverability | Alto | Documentación pública |

**Resultado:** 🚨 Riesgo crítico → **mitigación urgente**.

---
**Conexiones para el Grafo:** [[Programación segura Clase 14]] · [[Programación segura Clase 8]] · [[Programación segura Clase 13]] · [[CVE]] · [[CVSS]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 14]]
