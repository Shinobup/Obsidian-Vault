# 📄 Especificación (Spec)

> [!abstract] Definición
> Documento breve y verificable que describe **qué** debe hacer el sistema, bajo qué reglas y con qué límites, **antes** de escribir código. Es el contrato que permite revisar el trabajo sin discutir interpretaciones.

## 🧱 Anatomía (la que usamos en clase)

1. **Idea general:** problema, datos de entrada y resultado esperado, en lenguaje simple.
2. **Reglas de negocio:** qué es válido, qué es obligatorio y qué se rechaza.
3. **Contexto técnico:** stack permitido, archivos esperados y prohibiciones.
4. **Escenarios:** casos de éxito y de error en formato **Dado / Cuando / Entonces**.
5. **Fuera de alcance:** lo que explícitamente **no** se va a construir.

## 🆚 Spec, plan y código

| Artefacto | Responde | Quién lo escribe | Costo de cambiarlo |
| :--- | :--- | :--- | :--- |
| **Spec** | ¿Qué y con qué reglas? | Persona + negocio | Minutos |
| **Plan** | ¿Cómo lo hará? | IA (revisada por humano) | Minutos |
| **Código** | ¿Cómo quedó? | IA / equipo | Horas o días |

## ✅ Buena vs. mala especificación

| Mala | Buena |
| :--- | :--- |
| "El nombre tiene que ser válido". | "Obligatorio, mínimo 2 caracteres, letras A–Z, tildes, `ñ`, espacios, guion y apóstrofo; sin números". |
| "El RUN se valida". | "Formato `12.345.678-5`, dígito verificador por Módulo 11, acepta `k` y `K`". |
| "Mostrar error si algo falla". | "Si el nombre tiene números, bloquear y mostrar el error en el campo Nombre". |
| "Debe ser rápido y bonito". | "Sin librerías externas; debe abrir `index.html` sin conexión". |

## 🧪 Ejemplo real

En la clase, la spec del formulario de clientes obligó a decidir cosas que un prompt vago jamás menciona:

* ¿Se acepta `ñ`? ¿Y `ü`? ¿Y el apóstrofo de `O'Arayan`?
* ¿El RUN lleva puntos obligatoriamente o se puede escribir sin ellos?
* ¿Qué pasa si el dígito verificador no cuadra?
* ¿El error se muestra en un mensaje general o en el campo afectado?

Cada respuesta se convirtió en una regla o en un escenario verificable.

## 🔗 Relación con otros artefactos

* **[[Historia de Usuario]]:** describe el valor desde el rol del usuario; la spec baja eso a reglas concretas.
* **[[Requerimientos Funcionales]]:** la spec es una forma acotada y verificable de expresarlos.
* **[[Criterios de Aceptación]]:** los escenarios Dado/Cuando/Entonces son el filtro de terminado.
* **[[SDD]]:** metodología que usa la spec como punto de partida obligatorio.

> [!warning] Una spec no es código
> Si la spec incluye funciones, clases o frameworks, dejó de ser una spec y se convirtió en una solución. La solución se decide en el **plan**, no en la spec.

---

**Conexiones para el Grafo:** [[SDD]] · [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]] · [[Historia de Usuario]] · [[Criterios de Aceptación]] · [[Requerimientos Funcionales]] · [[Módulo 11]]

> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]]
