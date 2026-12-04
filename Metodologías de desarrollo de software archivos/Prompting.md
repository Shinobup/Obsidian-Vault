# ✍️ Prompting Profesional

> [!abstract] Definición
> Técnica de escribir instrucciones estructuradas para que una IA entregue un resultado preciso, sin inventar ni agregar cosas fuera de alcance.

## 🧱 Los 4 bloques

1. **Rol:** *"Actúa como desarrollador senior experto en Scrum"*.
2. **Historia:** la frase COMO / QUIERO / PARA (ver [[Historia de Usuario]]).
3. **Contexto técnico y límites:** stack exacto, rutas, modelos existentes, qué **no** tocar y qué **no** implementar.
4. **Salida esperada:** plan corto, código separado por archivos y cómo probarlo.

## 🛡️ Anti-alucinación

* Nombrar el stack y las rutas reales del proyecto.
* Prohibir dependencias extra y refactors no pedidos.
* Exigir los [[Criterios de Aceptación]] al 100% como [[Definition of Done]].
* Cerrar con: *"Si algo del contexto técnico no está claro, pregúntame antes de generar código."*

## 📤 Formato de salida típico

* Plan de implementación (máx. 6 pasos).
* Código final separado por archivos (`forms.py`, `views.py`, `urls.py`, template).
* Script mínimo para probar en consola.
* Mapeo de qué parte del código cubre cada criterio.

## 🧾 Variante SDD (specs → plan → código)

Con [[SDD]] el prompt cambia de "genera código" a **"lee y planifica"**:

1. **Rol:** *"Actúa como desarrollador senior aplicando SDD"*.
2. **Entrada:** las rutas reales de los tres specs (`@specs/01-idea-general.md`, etc.).
3. **Orden clave:** *"No escribas código todavía. Genera solo `specs/plan.md`"*.
4. **Revisión humana:** se lee el plan y se corrige lo que falte.
5. **Build:** *"El plan está aprobado. Crea los archivos cumpliendo los escenarios Dado/Cuando/Entonces"*.

> [!quote] La frase que cambia todo
> *"No escribas código todavía"* obliga a la IA a demostrar que entendió las reglas antes de actuar.

> [!tip] Con [[OpenCode]]
> El prompt deja de ser una sugerencia en un chat y se vuelve una **orden de trabajo** sobre el proyecto real.

---
**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 14]] · [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]] · [[OpenCode]] · [[SDD]] · [[Historia de Usuario]] · [[Criterios de Aceptación]] · [[Definition of Done]]

> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 14]] · [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]]
