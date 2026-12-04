# 🤖 OpenCode

> [!abstract] Definición
> Agente de IA que trabaja **directamente sobre los archivos locales** del proyecto: lee el contexto, crea y edita código sin copiar y pegar desde un chat.

## 🚀 Por qué importa

* **Contexto real:** ve la estructura del proyecto, no solo el fragmento pegado.
* **Edición directa:** aplica cambios en los archivos y ejecuta comandos.
* **Se combina con una buena [[Historia de Usuario]]:** mientras mejor definida esté la tarea, menos alucina.

## 🧠 Diferencia con un chat normal

| Chat | OpenCode |
| :--- | :--- |
| Copiar y pegar código a mano | Edita los archivos del proyecto |
| No conoce el resto del repo | Lee el contexto y las dependencias |
| Respuesta aislada | Cambios aplicados y verificables |

## 🧭 Modo Plan y modo Build

* **Plan:** lee los archivos, analiza y propone un plan. **No modifica nada.**
* **Build:** con el plan aprobado, crea y edita los archivos.
* Se alterna con **Tab**. La regla es simple: **no pasar a Build sin haber leído el plan**.

> [!tip] La dupla con [[SDD]]
> OpenCode es el entorno natural para el Desarrollo Guiado por Especificaciones: puede leer los `specs/` reales, escribir `plan.md` y esperar aprobación antes de tocar el código.

> [!warning] No reemplaza el criterio
> La IA ejecuta; el programador define **qué** y **con qué límites** (ver [[Prompting]]). Sin alcance claro, el resultado es basura rápida.

---
**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]] · [[Prompting]] · [[SDD]] · [[Historia de Usuario]] · [[Definition of Done]]

> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 15]] · [[Metodología de desarrollo de software Clase 16]] · [[Metodología de desarrollo de software Clase 17]]
