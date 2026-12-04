# 🧾 SDD (Desarrollo Guiado por Especificaciones)

> [!abstract] Definición
> Metodología en la que **primero se escribe la especificación** (qué, para qué, con qué reglas y límites) y **después** se construye. La IA o el equipo no interpretan una idea vaga: cumplen un contrato verificable.

## 🏠 La analogía que lo explica

Contratas a un albañil muy rápido (la IA). Si le dices *"hazme una casa bonita"*, va a pegar ladrillos a toda velocidad y pondrá el baño en la entrada. Si antes le pasas un papel con **"2 habitaciones, puerta de 2 metros, baño al fondo"**, construye eso y nada más. Ese papel es la [[Especificación]]; el flujo completo es SDD.

## 📁 Los 4 documentos

| Archivo | Pregunta que responde | Función |
| :--- | :--- | :--- |
| `01-idea-general.md` | ¿Qué se quiere construir? | Problema, datos y resultado esperado, en lenguaje de negocio. |
| `02-reglas-validacion.md` | ¿Qué es válido y qué no? | Reglas, formatos y escenarios **Dado / Cuando / Entonces**. |
| `03-contexto-tecnico.md` | ¿Con qué se construye? | Stack, archivos, restricciones y estilo. |
| `plan.md` | ¿Cómo lo va a hacer? | Plan que la IA escribe **antes** de programar. |

## 🔁 El ciclo

1. **Idea:** se define el problema y el alcance.
2. **Specs:** se escriben los tres documentos de entrada.
3. **Plan:** la IA propone cómo lo hará, sin tocar código.
4. **Revisión:** el programador aprueba o corrige el plan.
5. **Build:** recién ahí se genera el código.
6. **Verificación:** se comprueban los escenarios y criterios.

> [!warning] El orden no es negociable
> Si se salta el plan, la IA empieza a construir sobre supuestos. Si se salta la spec, el plan no tiene contra qué validarse. **Cada etapa existe para hacer barata la corrección de la anterior.**

## ✅ Qué hace buena a una spec

* **Unívoca:** una sola interpretación posible.
* **Medible:** se puede responder Sí/No.
* **Completa:** contempla el caso feliz y los errores.
* **Acotada:** dice qué **no** se va a hacer.
* **Verificable:** cada regla se prueba con datos reales.
* **En lenguaje del negocio:** sin jerga técnica innecesaria.

## 🚫 Anti-patrones

* *"Hazme una app bonita y rápida"* → no hay nada que verificar.
* Spec que en realidad es código → se pierde la revisión humana.
* Spec sin escenarios de error → los bugs aparecen en producción.
* Plan aprobado sin leerlo → se convierte en un trámite.
* Cambiar el alcance y no actualizar la spec → documentación mentirosa.

## ⚖️ Ventajas y límites

| Ventajas | Límites |
| :--- | :--- |
| Errores detectados antes de escribir código. | Escribir specs toma tiempo y criterio. |
| Menos alucinación: la IA tiene contexto y límites. | Una spec mala produce código perfecto para el problema equivocado. |
| El plan es revisable y discutible. | No reemplaza pruebas ni revisión humana. |
| Documentación viva y auditable. | Cada cambio de alcance obliga a actualizar la spec. |

> [!tip] Relación con [[Prompting]]
> Un buen prompt no basta si la IA no conoce el proyecto. SDD agrega dos reglas: **leer los archivos reales** y **no escribir código hasta aprobar el plan**.

---

**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]] · [[Especificación]] · [[Módulo 11]] · [[Prompting]] · [[OpenCode]] · [[Criterios de Aceptación]] · [[Historia de Usuario]] · [[Definition of Done]]

> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]]
