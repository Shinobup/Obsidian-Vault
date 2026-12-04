# 📅 01/12/2026 - Programación Segura: CVSS 4.0 y priorización de vulnerabilidades

> [!abstract] Conexión con el módulo
> Venimos de [[OWASP A5]]–[[OWASP A8]], [[Capital One]] y [[DREAD]]. Hoy cambiamos la pregunta: no *"¿qué falla?"* sino **"¿qué tan grave es y qué arreglo primero?"**. [[CVSS]] 4.0 estandariza eso con un Score de `0,0` a `10,0` y un **vector** reproducible.

---

## 🎯 1. Qué es CVSS (y qué no)

CVSS describe la **severidad técnica** de una vulnerabilidad. No es una evaluación completa de riesgo.

| Hace | No hace |
| :--- | :--- |
| Traduce el relato a métricas comparables. | No conoce el valor del activo ni la exposición real. |
| Calcula un Score de `0,0` a `10,0`. | No reemplaza el análisis de negocio. |
| Orienta la priorización. | No decide solo: se complementa con exposición y controles. |

> [!quote] La frase que resume todo
> **CVSS = severidad técnica · Riesgo = severidad + exposición + negocio + controles.**

## 🗺️ 2. Mapa de la calculadora

| Grupo | Qué mide | ¿Afecta el Score? |
| :--- | :--- | :--- |
| **Base** | Cómo se explota y qué impacto causa. | Sí. Es obligatorio. |
| **Threat** | Qué tan madura/activa está la explotación. | Sí. |
| **Environmental** | Importancia del activo en la organización. | Sí. |
| **Supplemental** | Contexto adicional. | No. |

> [!info] En los ejercicios
> Solo se completó **Base Metrics**. Threat, Environmental y Supplemental quedaron fuera.

## 🧱 3. Base Metrics: las 3 preguntas

| Pregunta | Métricas | Valores |
| :--- | :--- | :--- |
| **A. ¿Cómo llega?** | `AV` · `AC` · `AT` | `N/A/L/P` · `L/H` · `N/P` |
| **B. ¿Qué necesita?** | `PR` · `UI` | `N/L/H` · `N/P/A` |
| **C. ¿Qué afecta?** | `VC VI VA` + `SC SI SA` | `H/L/N` |

### 📍 Del relato a la métrica

| Si el caso dice… | Se selecciona |
| :--- | :--- |
| "desde Internet" | `AV:N` |
| "red interna" / "misma Wi-Fi" | `AV:A` |
| "acceso local al equipo" | `AV:L` |
| "acceso físico" | `AV:P` |
| "sin condiciones especiales" | `AC:L` · `AT:N` |
| "solo si existe una configuración X" | `AT:P` |
| "sin cuenta" | `PR:N` |
| "cuenta estándar" | `PR:L` |
| "cuenta administradora" | `PR:H` |
| "la víctima no hace nada" | `UI:N` |
| "la víctima abre el archivo" | `UI:A` |
| "lee información" | `VC:H` |
| "modifica información" | `VI:H` |
| "detiene el servicio" | `VA:H` |

> [!warning] La regla de oro
> **Cada selección necesita una frase del caso que la respalde.** Si el relato no lo dice, no se marca.

## 📊 4. Del Score a la acción

| Score | Severidad | Acción base |
| :--- | :--- | :--- |
| `0.0` | **None** | Verificar y documentar. |
| `0.1 – 3.9` | **Low** | Programar corrección y monitorear. |
| `4.0 – 6.9` | **Medium** | Priorizar en el ciclo de parchado. |
| `7.0 – 8.9` | **High** | Acelerar corrección y aplicar mitigación. |
| `9.0 – 10.0` | **Critical** | Escalar y atender inmediatamente. |

> [!warning] El Score no fija los plazos
> La política de gestión de vulnerabilidades de cada organización es la que define cuánto puede esperar un `High`.

## 🧪 5. Ejercicio 1: el demo paso a paso

**Caso:** portal público, ataque desde Internet, sin cuenta, sin interacción de la víctima, lectura y modificación de datos, servidor operativo.

| Métrica | Valor | Evidencia |
| :--- | :--- | :--- |
| `AV` | `N` | "directamente desde Internet" |
| `AC` | `L` | "sin condiciones especiales" |
| `AT` | `N` | "no existen condiciones previas" |
| `PR` | `N` | "no necesita cuenta" |
| `UI` | `N` | "no requiere acción del usuario" |
| `VC` | `H` | "accede a información confidencial" |
| `VI` | `H` | "modifica registros" |
| `VA` | `N` | "el servidor sigue funcionando" |
| `SC / SI / SA` | `N` | sin impacto en otros sistemas |

```text
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N
```

**Resultado:** `9.3 / 10` → **Critical**. Es remoto, no requiere cuenta ni interacción y golpea con fuerza confidencialidad e integridad.

## 🧮 6. Los 8 ejercicios

| # | Caso | Score | Severidad | Decisión |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Portal web vulnerable | `9.3` | **Critical** | Remediación inmediata (demo). |
| 2 | App local con escalamiento de privilegios | `8.4` | **High** | Sí, entra a atención prioritaria. |
| 3 | Documento malicioso por correo | `8.3` | **High** | Parche urgente, no esperar al próximo ciclo. |
| 4 | Panel administrativo expuesto | `8.6` | **High** | Intervención inmediata. |
| 5 | Servicio solo en red interna | `8.6` | **High** | Corregir primero el equivalente expuesto a Internet. |
| 6 | Servidor público con condición específica | `9.2` | **Critical** | Atender inmediatamente. |
| 7 | Acceso físico al equipo | `5.1` | **Medium** | No compite con un `Critical` remoto. |
| 8 | Ataque desde red adyacente (Wi-Fi) | `7.1` | **High** | Actualizar; si no hay parche, aislar. |

> [!example]- Vectores usados (referencia)
> ```text
> 1. AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N  → 9.3
> 2. AV:L/AC:L/AT:N/PR:L/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N  → 8.4
> 3. AV:L/AC:L/AT:N/PR:N/UI:A/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N  → 8.3
> 4. AV:N/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N  → 8.6
> 5. AV:A/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N  → 8.6
> 6. AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N  → 9.2
> 7. AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N  → 5.1
> 8. AV:A/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:L/SC:N/SI:N/SA:N  → 7.1
> ```

## 🧠 7. Lo que dejan los ejercicios

* **`AV` es la palanca más grande:** el mismo impacto pasa de `High` a `Critical` cuando el ataque deja de ser adyacente y se vuelve `Network` (ejercicio 5).
* **`PR`, `UI` y `AT` bajan el Score:** una cuenta admin (`PR:H`), abrir un archivo (`UI:A`) o depender de una configuración (`AT:P`) reducen la explotabilidad.
* **El impacto pesa, pero se combina con el vector:** solo confidencialidad y acceso físico dan `5.1`; un ataque remoto con confidencialidad + integridad + disponibilidad llega a `9.2`.
* **Acceso físico ≠ ataque remoto:** `AV:P` deja el caso en `5.1 Medium` aunque pueda leer datos.
* **Dos casos pueden empatar en Score y no significar lo mismo:** el `8.6` del panel admin (remoto, con cuenta admin, todos los impactos) no es el `8.6` del servicio interno (adyacente, sin credenciales, sin disponibilidad). **Hay que leer el vector, no solo el número.**

> [!tip] La decisión final no es solo el número
> Un `8.6` interno puede ser menos urgente que un `7.1` expuesto a Internet si el activo es crítico. El Score ordena la cola; la exposición, el activo y los controles deciden el corte.

---

**Conexiones para el Grafo:** [[CVSS]] · [[DREAD]] · [[Plan de Parchado]] · [[OWASP Top 10]] · [[Aceptación de Riesgo]] · [[Programación segura Clase 15]] · [[Programación segura Clase 16]]
