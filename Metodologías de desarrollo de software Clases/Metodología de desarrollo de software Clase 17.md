# 📅 28/11/2026 - Metodología: Repaso de SDD y del prompt profesional

> [!abstract] Clase de repaso
> Volvimos al Word de [[SDD]] (`este.docx`) y a la estructura del buen prompt que ya habíamos visto en [[Metodología de desarrollo de software Clase 16]]. **No hay contenido nuevo**: la sesión sirvió para consolidar el flujo sobre el mismo material.

---

## 🔁 1. Qué se repasó

| Tema | Dónde está el detalle | Idea que se reforzó |
| :--- | :--- | :--- |
| SDD y la analogía del albañil | [[SDD]] · [[Metodología de desarrollo de software Clase 16]] | La IA obedece; si no le das medidas, inventa. |
| Los 3 specs + `plan.md` | [[Especificación]] | Primero el **qué** y las reglas; después el **cómo**. |
| Validación del nombre y del RUN | [[Módulo 11]] | "Válido" no significa nada hasta escribirlo: tildes, `ñ`, apóstrofo, puntos y dígito verificador. |
| Prompt profesional | [[Prompting]] | Rol + contexto + límites + salida esperada. |
| "No escribas código todavía" | [[Metodología de desarrollo de software Clase 16]] | El plan es la prueba de que la IA entendió. |
| OpenCode Plan/Build | [[OpenCode]] | **Tab** cambia de modo; no se pasa a Build sin leer el plan. |

## 🧠 2. Lo que me queda claro (sin repetir el resumen completo)

* La spec no es un trámite: es el **contrato** que evita que la IA adivine.
* El orden importa: **spec → plan → revisión → build**.
* El prompt cambia según la herramienta, pero el método es el mismo.
* Un plan malo se corrige en minutos; un código malo cuesta una tarde.
* Si la spec no define los errores, la IA inventa el comportamiento.

> [!quote] La frase que se repitió
> "Construye exactamente lo que dice aquí, ni más ni menos."

## ✅ 3. Checklist para la próxima vez que use IA

1. ¿Escribí la idea general en lenguaje de negocio?
2. ¿Las reglas se pueden responder con **Sí/No**?
3. ¿Definí los límites técnicos y lo que **no** se va a hacer?
4. ¿Pedí el `plan.md` antes del código?
5. ¿Leí y aprobé el plan?
6. ¿Recién ahora pasé a Build?

> [!tip] Conexión con la actividad
> Es el mismo flujo que usé en `Usuario creativo`: tres specs, plan revisable y después los tres archivos. Ver [[Metodología de desarrollo de software Clase 16]] §5.

---

**Conexiones para el Grafo:** [[SDD]] · [[Especificación]] · [[Módulo 11]] · [[Prompting]] · [[OpenCode]] · [[Metodología de desarrollo de software Clase 16]] · [[Criterios de Aceptación]]
