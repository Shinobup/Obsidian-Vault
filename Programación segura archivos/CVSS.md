# 🧮 CVSS 4.0 (Common Vulnerability Scoring System)

> [!abstract] Definición
> Estándar para **describir y puntuar la severidad técnica** de una vulnerabilidad con un número de `0,0` a `10,0` y un **vector** reproducible. No mide el riesgo completo del negocio: mide qué tan explotable y dañina es la falla en las condiciones descritas.

## 🎯 Qué hace y qué no

| Hace | No hace |
| :--- | :--- |
| Convierte el relato del caso en métricas comparables. | No reemplaza una evaluación de riesgo. |
| Calcula un Score de `0,0` a `10,0`. | No conoce el valor del activo ni la exposición real. |
| Permite priorizar y comunicar severidad. | No dice por sí solo si hay un exploit activo. |

> [!quote] La frase de la clase
> **CVSS = severidad técnica · Riesgo = severidad + exposición + negocio + controles.**

## 🗺️ Los 4 grupos de métricas

| Grupo | Qué mide | ¿Afecta el Score? |
| :--- | :--- | :--- |
| **Base** | Cómo se explota y qué impacto causa. | Sí. Es obligatorio. |
| **Threat** | Madurez/actividad de la explotación (`E`). | Sí. |
| **Environmental** | Importancia del activo y controles de la organización. | Sí. |
| **Supplemental** | Contexto adicional (Safety, Automatable, Recovery, etc.). | No. |

> [!info] En la clase
> Los ejercicios se resolvieron **solo con Base Metrics**. No se completaron Threat, Environmental ni Supplemental.

## 🧱 Base Metrics: las 3 preguntas

| Pregunta | Métricas | Valores posibles |
| :--- | :--- | :--- |
| **A. ¿Cómo llega el atacante?** | `AV` · `AC` · `AT` | `N/A/L/P` · `L/H` · `N/P` |
| **B. ¿Qué necesita?** | `PR` · `UI` | `N/L/H` · `N/P/A` |
| **C. ¿Qué puede afectar?** | `VC VI VA` + `SC SI SA` | `H/L/N` en cada una |

### 📍 Traducir el caso a métricas

| Frase del caso | Métrica |
| :--- | :--- |
| "desde Internet" | `AV:N` (Network) |
| "red interna" / "Wi-Fi cercana" | `AV:A` (Adjacent) |
| "acceso local al equipo" | `AV:L` (Local) |
| "acceso físico" | `AV:P` (Physical) |
| "sin condiciones especiales" | `AC:L` · `AT:N` |
| "solo si existe una configuración X" | `AT:P` |
| "sin cuenta / sin login" | `PR:N` |
| "cuenta estándar" | `PR:L` |
| "cuenta administradora" | `PR:H` |
| "la víctima no hace nada" | `UI:N` |
| "la víctima descarga y abre el archivo" | `UI:A` (Active) |
| "puede leer información" | `VC:H` o `L` |
| "puede modificar información" | `VI:H` o `L` |
| "puede detener el servicio" | `VA:H` o `L` |
| "afecta a otro sistema" | `SC` / `SI` / `SA` |

> [!warning] No se elige por intuición
> Cada opción debe estar respaldada por una frase del caso. Si el relato no lo dice, no se selecciona.

### 🔐 Los impactos

| Métrica | Pregunta |
| :--- | :--- |
| **VC** | ¿Puede leer o divulgar información? |
| **VI** | ¿Puede crear, modificar o eliminar información? |
| **VA** | ¿Puede degradar, interrumpir o detener el servicio? |
| **SC / SI / SA** | ¿Afecta a sistemas posteriores? |

## 🧬 Anatomía del vector

```text
CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N
```

| Segmento | Significado |
| :--- | :--- |
| `CVSS:4.0` | Versión del estándar. |
| `AV:N` | Ataque por red (Internet). |
| `AC:L` | Complejidad baja. |
| `AT:N` | Sin requisitos de ataque adicionales. |
| `PR:N` | Sin privilegios. |
| `UI:N` | Sin interacción del usuario. |
| `VC:H` / `VI:H` / `VA:N` | Impacto en el sistema vulnerable. |
| `SC:N` / `SI:N` / `SA:N` | Impacto en sistemas posteriores. |

## 📊 Severidad y acción

| Score | Severidad | Acción base |
| :--- | :--- | :--- |
| `0.0` | **None** | Verificar el escenario y documentar. |
| `0.1 – 3.9` | **Low** | Programar corrección y monitorear. |
| `4.0 – 6.9` | **Medium** | Priorizar en el ciclo de parchado. |
| `7.0 – 8.9` | **High** | Acelerar corrección y aplicar mitigación. |
| `9.0 – 10.0` | **Critical** | Escalar y atender inmediatamente. |

> [!warning] Los plazos no los pone CVSS
> La acción concreta depende de la **política de gestión de vulnerabilidades** de cada organización.

## 🧪 Ejemplo: 9.3 Critical

Caso: portal público, ataque desde Internet, sin cuenta, sin interacción de la víctima, lectura y modificación de datos, servidor operativo.

| Métrica | Valor | Evidencia |
| :--- | :--- | :--- |
| `AV` | `N` | "directamente desde Internet" |
| `AC` | `L` | "sin condiciones especiales" |
| `AT` | `N` | "no existen condiciones previas" |
| `PR` | `N` | "no necesita cuenta ni login" |
| `UI` | `N` | "no requiere acción del usuario" |
| `VC` | `H` | "accede a información confidencial" |
| `VI` | `H` | "modifica registros" |
| `VA` | `N` | "el servidor sigue funcionando" |
| `SC / SI / SA` | `N` | sin impacto en otros sistemas |

**Resultado:** `9.3 / 10` → **Critical**. ¿Por qué? Es remoto, no requiere cuenta ni interacción y afecta con fuerza confidencialidad e integridad.

## 🆚 CVSS vs. DREAD

| | [[DREAD]] | CVSS |
| :--- | :--- | :--- |
| Enfoque | Riesgo percibido por el equipo. | Severidad técnica estandarizada. |
| Cálculo | Suma de 5 criterios. | Métricas + vector reproducible. |
| Subjetividad | Alta. | Baja. |
| Uso | Priorización interna. | Estándar de industria (CVE, parches). |

Se complementan: DREAD ayuda a mirar el negocio; CVSS permite comparar técnicamente dos vulnerabilidades.

## ⚠️ Errores típicos

* Confundir el Score con el **riesgo total**: falta exposición, activo y controles.
* Puntuar por intuición sin una frase del caso que lo respalde.
* Usar `AV:N` para todo lo que "está en la red" (una red interna suele ser `AV:A`).
* Olvidar `AT:P` cuando el ataque solo funciona bajo una configuración específica.
* Poner `PR:N` solo porque "no hay login", cuando el caso exige una cuenta estándar (`PR:L`).
* Creer que un `High` (7–8.9) puede esperar: significa **acelerar**, no dormir.
* Confundir [[CVE]] (identificador de la vulnerabilidad) con CVSS (su puntaje).

---

**Conexiones para el Grafo:** [[Programación segura Clase 17]] · [[Programación segura Clase 18]] · [[DREAD]] · [[Plan de Parchado]] · [[CVE]] · [[OWASP Top 10]] · [[Aceptación de Riesgo]] · [[Programación Segura]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 17]] · [[Programación segura Clase 18]]
