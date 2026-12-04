# 📅 26/11/2026 - Metodología: SDD (Desarrollo Guiado por Especificaciones) y el flujo Spec → Plan → Build

> [!important] 🧠 La idea que me llevo
> La IA no es lenta: es **obediente**. Si le pido "hazme una casa bonita", la va a hacer a su manera y después tengo que pelear para desarmarla. Si le paso un papel con las medidas exactas, construye eso y nada más. **SDD es escribir el papel antes de tocar un ladrillo.**

---

## 🏠 1. ¿Qué es SDD? (La analogía del albañil)

Imagina que contratas a un albañil muy rápido (la IA):

| Forma | Qué pasa |
| :--- | :--- |
| **Improvisando** | Le dices "hazme una casa bonita". Pega ladrillos a toda velocidad, pero pone el baño en la entrada y las puertas muy bajas. Después hay que pelear para que lo desarme y lo arregle. |
| **Con SDD** | Antes de tocar un ladrillo escribes: "2 habitaciones, puerta de 2 metros, baño al fondo". Ese papel es la **Especificación (Spec)**. Le pasas el papel y le dices: "construye exactamente lo que dice aquí, ni más ni menos". |

> [!quote] Definición
> **SDD (Spec-Driven Development / Desarrollo Guiado por Especificaciones):** metodología donde primero se escribe una especificación clara, completa y verificable, y **después** se le pide a la IA (o al equipo) que construya exactamente eso. El código deja de ser una interpretación y pasa a ser el cumplimiento de un contrato.

### 🎯 El cambio de mentalidad

* **Antes:** el prompt era una idea suelta → la IA adivinaba → el error aparecía al final → retrabajo caro.
* **Con SDD:** el prompt es un contrato → la IA planifica → el error se detecta en el papel → corregir cuesta minutos, no días.

> [!warning] La spec no es código
> Escribir la spec **no es** programar más lento: es mover el esfuerzo al momento donde equivocarse es barato. Un error en la spec se corrige con una frase; el mismo error en el código se corrige con refactor, pruebas y una tarde perdida.

---

## 📁 2. Los 4 documentos del flujo

| Archivo | Pregunta que responde | Qué contiene |
| :--- | :--- | :--- |
| `01-idea-general.md` | **¿Qué** se quiere construir? | Problema, datos a solicitar y resultado esperado, en lenguaje simple. |
| `02-reglas-validacion.md` | **¿Qué es válido y qué no?** | Reglas de negocio, campos obligatorios, formatos y escenarios **Dado / Cuando / Entonces**. |
| `03-contexto-tecnico.md` | **¿Con qué** se construye? | Stack permitido, archivos esperados, restricciones (offline, sin librerías) y estilo del código. |
| `plan.md` | **¿Cómo** lo va a hacer? | Plan revisable que la IA escribe **antes** de programar. |

Los tres primeros son la **entrada**; el `plan.md` es la **prueba de comprensión**. Si el plan no menciona el apóstrofo de `O´Arayan` o los puntos del RUN, la IA no entendió y todavía no se le permite escribir código.

---

## 🪜 3. El paso a paso de la clase

### Paso 1 — Definir la pantalla
Una pantalla web para **ingresar y validar el nombre y el RUN chileno de un cliente**. Nada más: sin backend, sin base de datos, sin login.

### Paso 2 — Crear el espacio de trabajo
Carpeta vacía `registro-clientes/` y dentro una subcarpeta `specs/`. Ahí viven las instrucciones, separadas del código.

![[SDD paso 1.png]]

### Paso 3 — Escribir la idea general
Se crea `specs/01-idea-general.md` con tres bloques: qué se quiere construir, qué datos se piden y qué se espera al presionar el botón.

![[SDD paso 2.png]]

> [!tip] Regla de la idea general
> Se escribe para que la entienda **alguien que no programa**. Si aparece "CRUD", "endpoint" o "tabla", todavía no es una idea general: es una solución técnica disfrazada.

### Paso 4 — Bajar las reglas de negocio
"Nombre válido" y "RUN válido" no significan nada hasta que se escriben. En `02-reglas-validacion.md` se define:

* **Nombre:** obligatorio, mínimo 2 caracteres, letras A–Z, tildes, diéresis, `ñ`/`Ñ`, espacios, guion medio, apóstrofo `'` y tilde aguda `´` (para `O'Arayan` / `O´Arayan`). Sin números ni otros símbolos.
* **RUN:** obligatorio, formato estricto con puntos y guion (`12.345.678-5`), validado con **Módulo 11**, aceptando `k` y `K`.
* **Errores:** cada caso se escribe como escenario **Dado / Cuando / Entonces**, con mensaje claro por campo.

![[SDD paso 3.png]]

> [!warning] Los ejemplos del Word son de formato, no de dígito verificador
> El Word muestra `12.345.678-9` y `1.234.567-K` como ejemplos de **formato**. Si los pasas por Módulo 11 no cuadran: el DV de `12.345.678` es **5**, y `1.234.567` termina en **4**. Para probar el algoritmo usa `12.345.678-5`, que sí es válido. Ver [[Módulo 11]].

### Paso 5 — Poner los límites técnicos
En `03-contexto-tecnico.md` se prohíbe lo que la IA suele agregar sola: Bootstrap, Tailwind, React, jQuery, CDNs o conexiones a internet. Solo **HTML5 + CSS3 + JavaScript puro**, tres archivos exactos (`index.html`, `styles.css`, `app.js`), comentados en español y funcionando **100 % offline**.

![[SDD paso 4.png]]

### Paso 6 — Pedir el plan, no el código
Este es el corazón de SDD: a la IA se le pide leer los tres archivos y escribir `specs/plan.md` explicando cómo estructurará el HTML, los estilos y la lógica (incluida la expresión regular del nombre y los pasos del Módulo 11). **Todavía no se escribe ni una línea de código.**

### Paso 7 — Revisar y aprobar
El programador lee el plan. Si cumple (no usa Bootstrap, no acepta RUN sin puntos, contempla los escenarios), se aprueba. Si no, se corrige el plan. **El plan es barato; el código mal escrito no.**

### Paso 8 — Construir
Recién ahí se autoriza la construcción con una orden final:

> "El plan está aprobado. Guarda ese plan en `specs/plan.md` y luego crea los archivos `index.html`, `styles.css` y `app.js` cumpliendo estrictamente con todas las especificaciones y escenarios Dado/Cuando/Entonces."

---

## 🤖 4. Los tres prompts según la herramienta

El mismo flujo cambia según dónde se ejecute la IA:

| Herramienta | Cómo se le pasa el contexto | Prompt clave |
| :--- | :--- | :--- |
| **Editor con IA** (VS Code + Copilot, Cursor, Windsurf, Antigravity) | Abrir la carpeta completa del proyecto | "Lee `specs/01...`, `02...` y `03...`. Crea `specs/plan.md` explicando paso a paso cómo estructurarás el HTML, los estilos y la lógica. **No escribas código todavía.**" |
| **Chat web** (ChatGPT, Claude) | Copiar y pegar el contenido de los tres `.md` | La misma instrucción al final: "Crea el contenido para `plan.md`… **No escribas código todavía**." |
| **[[OpenCode]]** | Abrir la carpeta y referenciar los archivos con `@` | "Lee `@specs/01-idea-general.md`, `@specs/02-reglas-validacion.md` y `@specs/03-contexto-tecnico.md`. Analiza todas las reglas… y propón el contenido para `specs/plan.md`." |

> [!example]- Prompt completo "desarrollador senior" (para editor con IA)
> Actúa como un desarrollador senior aplicando la metodología **Spec-Driven Development (SDD)**.
> Lee atentamente las tres especificaciones de mi proyecto:
> 1. `01-idea-general.md`: formulario web para ingresar y validar nombre completo y RUN chileno.
> 2. `02-reglas-validacion.md`: nombre obligatorio, mínimo 2 caracteres, solo letras (A–Z, tildes, diéresis, `ñ`/`Ñ`), espacios, guion medio, apóstrofo recto y tilde aguda suelta; RUN obligatorio con puntos y guion, validado con Módulo 11, aceptando `k`/`K`; escenarios Dado/Cuando/Entonces.
> 3. `03-contexto-tecnico.md`: solo HTML5, CSS3 y JavaScript puro, sin frameworks ni librerías, 100 % offline, en `index.html`, `styles.css` y `app.js`, comentado en español para nivel junior.
>
> **Instrucción importante:** no escribas todavía el código. Genera únicamente el contenido propuesto para `specs/plan.md` detallando: (1) la estructura de `index.html`, (2) el diseño visual de `styles.css` y (3) paso a paso la lógica de `app.js`, incluida la expresión regular del nombre y los pasos del Módulo 11.

### 🧭 OpenCode: modo Plan vs. modo Build

* **Modo Plan:** OpenCode lee, analiza y propone. **No modifica archivos.**
* **Modo Build:** ya con el plan aprobado, crea y edita los archivos.
* Se cambia con **Tab**. La regla de oro es no pasar a Build hasta haber leído el plan.

> [!tip] Por qué "no escribas código todavía" es tan potente
> Obliga a la IA a **demostrar que entendió** antes de actuar. Si el plan está mal, lo ves en texto; si el código está mal, lo ves cuando ya se mezcló con el resto del proyecto.

---

## 🧪 5. Actividad práctica: "Usuario creativo"

El profe pidió repetir el mismo flujo con otra idea y **sacar capturas paso por paso**. Las imágenes de la sección 3 son el demo sobre `registro-clientes`; acá va mi versión con otra idea. El proyecto quedó en `Desktop\Usuario creativo` y es un **Generador de Nicks Creativos**: dos campos, un botón y combinaciones aleatorias.

### Las tres specs del proyecto

| Archivo | Decisión que quedó escrita |
| :--- | :--- |
| `01-idea-general.md` | Dos nicks de entrada; al presionar "Generar un nickname" se combinan; después aparece "Generar otro nickname". |
| `02-reglas-validacion.md` | Obligatorios, 2–15 caracteres, solo `A-Z a-z 0-9 _ .`; prohibidos espacios internos, tildes, `ñ` y símbolos; mínimo 6 patrones; nunca repetir el resultado anterior. |
| `03-contexto-tecnico.md` | HTML5 + CSS3 + JS puro, sin librerías ni red, tres archivos exactos, comentado en español, 100 % offline. |

### Lo que produjo el `plan.md`

* **8 patrones** de combinación (la spec pedía mínimo 6): `xX_..._Xx`, `The...`, `...Pro`, leetspeak (`Sh1n0_Uchiha`), clan `...Cl`, fusión de sílabas (`Shiha42`), iniciales (`SU42`) y separador con sufijo (`Shino_Uchihax99`).
* **Máquina de estados** de la interfaz: `INICIAL → RESULTADO → ERROR`, y al editar un campo se vuelve a `INICIAL`.
* **10 criterios de aceptación** en formato Dado/Cuando/Entonces, incluyendo "nunca repite el anterior", "ambos campos inválidos muestran los dos errores" y "funciona sin internet".
* **Regla anti-repetición determinista:** 12 intentos y, si igual coincide, una variante forzada con sufijo numérico.

### Cómo quedó el código

| Archivo | Qué hace |
| :--- | :--- |
| `index.html` | Formulario semántico con `novalidate`, `aria-describedby`, `aria-live` y botón "Generar otro" oculto hasta la primera combinación. |
| `styles.css` | Tema oscuro tipo gamer, acento cian/violeta, responsivo, sin dependencias. |
| `app.js` | Validación en cascada (vacío → longitud → espacio → tilde/`ñ` → carácter inválido), 8 patrones, anti-repetición y manejo de foco. |

> [!success] Lo que confirmé con la actividad
> La spec no fue un trámite: **cada decisión escrita se convirtió en una validación concreta**. "Sin espacios internos", "sin `ñ`", "máximo 15" y "no repetir" no son detalles: son los casos que, sin spec, aparecen después como bugs.

---

## ⚖️ 6. Por qué funciona (y dónde tiene límites)

| Ventajas | Límites |
| :--- | :--- |
| Los errores se detectan en el papel, cuando son baratos. | Escribir buenas specs toma tiempo y criterio. |
| La IA deja de adivinar: tiene contexto, límites y criterios. | Si la spec está mal, el código sale perfecto para el problema equivocado. |
| El plan es revisable y discutible antes de construir. | No reemplaza las pruebas ni la revisión humana. |
| Las specs quedan como documentación viva y auditable. | Un cambio de alcance obliga a actualizar la spec, no solo el código. |

> [!warning] SDD no es "documentar por documentar"
> La spec existe para **decidir**. Si una regla no cambia el comportamiento del sistema, sobra. El objetivo no es un documento bonito: es eliminar ambigüedad antes de programar.

---

## 🔗 7. Conexión con lo que ya veníamos viendo

* **[[Historia de Usuario]] / [[Criterios de Aceptación]]:** la spec es la versión "de proyecto" de una historia; los escenarios **Dado / Cuando / Entonces** son los mismos criterios de aceptación.
* **[[Definition of Done]]:** el `plan.md` y los criterios definen cuándo el trabajo está realmente terminado, no cuando "compila".
* **[[Prompting]]:** los 4 bloques siguen viviendo; SDD agrega dos reglas: **leer los archivos del proyecto** y **no escribir código hasta aprobar el plan**.
* **[[OpenCode]]:** es el entorno natural para SDD porque lee los `specs/` reales y separa Plan de Build.
* **[[Programación Segura]]:** validar formato, longitud y dígito verificador es la misma idea de **no confiar en la entrada**; en un sistema real esa validación se repite en el servidor.

---

**Conexiones para el Grafo:** [[SDD]] · [[Especificación]] · [[Módulo 11]] · [[OpenCode]] · [[Prompting]] · [[Criterios de Aceptación]] · [[Historia de Usuario]] · [[Definition of Done]] · [[Metodología de desarrollo de software Clase 15]]
