# 🎯 Criterios de Aceptación

> [!abstract] Definición
> Condiciones **exactas, medibles y binarias (Sí/No)** que definen cuándo una [[Historia de Usuario]] está terminada. Sin criterios, la historia es una suposición y nadie sabe cuándo cerrarla.

## ❌ Lo que no sirve

"Rápido", "fácil", "bonito", "amigable", "intuitivo" → no se pueden verificar, así que generan discusiones al final del Sprint.

## ✅ Cómo descubrirlos (4 preguntas)

1. ¿Qué datos son **obligatorios**? → contenido.
2. ¿Qué **no** debe permitir? → validaciones.
3. ¿Qué se ve **después de guardar**? → confirmación.
4. ¿Qué pasa si **falla**? → mensajes de error.

**Formato Gherkin:** `Dado que [contexto] → Cuando [acción] → Entonces [resultado esperado]`.

## 📝 Ejemplo real (Registrar cliente)

1. Formulario con exactamente 4 campos: nombre, teléfono, correo, dirección.
2. Todos obligatorios (si falta uno, no guarda y muestra error).
3. Teléfono único en BD (rechaza duplicados).
4. Correo único en BD (rechaza duplicados).
5. Sin validación de formato (solo no vacíos y no repetidos).
6. Persistencia en BD.
7. Mensaje de confirmación al guardar.

> [!warning] Las dependencias van afuera
> "¿Existe ya el listado de clientes?" **no** es un criterio de aceptación: se documenta aparte para no bloquear la historia.

---
**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 14]] · [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]] · [[Historia de Usuario]] · [[Definition of Done]] · [[Requerimientos Funcionales]] · [[SDD]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 14]]
> **Metodología:** [[Metodología de desarrollo de software Clase 13]] · [[Metodología de desarrollo de software Clase 14]] · [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]]
