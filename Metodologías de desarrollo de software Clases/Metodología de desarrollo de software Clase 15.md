# 📅 24/11/2026 - Metodología: Scrum 2 (Las 5 Capas), Prompting Profesional y OpenCode

> [!important] 🚀 Herramienta Clave de la Clase: OpenCode
> El profe nos enseñó a usar **OpenCode** y **lo tengo que implementar sí o sí en mi vida diaria**. A diferencia de un chat normal donde hay que copiar y pegar código a mano, OpenCode **se mete directamente en mis archivos locales**, lee el contexto del proyecto y edita/crea el código ahí mismo. Combinado con una buena Historia de Usuario de Scrum, te ahorra horas de trabajo.

---

## 🏗️ 1. Anatomía de la Historia de Usuario Perfecta (Las 5 Capas)

Una Historia de Usuario no es una simple frase descriptiva; es un **artefacto estructurado de 5 capas** diseñado para eliminar toda ambigüedad antes de escribir una sola línea de código.

### Capa 1: La Ecuación (La Historia Base)
La columna vertebral que mantiene el desarrollo centrado en el usuario y en el valor de negocio:
> **[COMO]** (Rol) + **[QUIERO]** (Acción) + **[PARA]** (Beneficio)

* **Regla de Oro:** **Un solo rol por historia.** Escribir para múltiples usuarios al mismo tiempo (ej. vendedor, encargado y cliente a la vez) destruye la claridad.
* *Ejemplo de la clase:* *"Como administrador que registra un cliente de tienda física, quiero registrar los datos personales de un cliente nuevo (nombre, teléfono, correo electrónico y dirección), para llevar un control ordenado de la cartera de clientes de la tienda."*

### Capa 2: Criterios de Aceptación (El Filtro de Ambigüedad)
Sin criterios, una historia es solo una suposición y nadie sabe cuándo está terminada. Son condiciones exactas, medibles y binarias (**Sí/No**) que se dividen en dos frentes:
* **Diseño Visual e Interfaz:** Qué campos exactos muestra el formulario, mensajes de confirmación al guardar y mensajes de error si falta algo.
* **Lógica de Negocio y Base de Datos:** Obligatoriedad estricta, rechazo por duplicados (teléfono y correo), reglas explícitas de formato (en este caso, *sin validación de formato*) y persistencia en el listado maestro.

### Capa 3: Dependencias (Manejo de Bloqueos)
En Scrum, las dependencias se documentan **fuera de los criterios de aceptación** para aislar el comportamiento y evitar cuellos de botella.
* *Ejemplo del caso:* **¿Existe ya el módulo de Listado de Clientes?**
  * **Si SÍ existe:** El cliente nuevo aparece en él al guardarse (flujo normal).
  * **Si NO existe:** La historia igual guarda el registro internamente y el listado se construye en una historia futura. **La historia no se bloquea.**

### Capa 4: Radar de Calidad (El Filtro del Sprint)
Antes de pasar a desarrollo, la historia debe pasar el chequeo de calidad (los 10 puntos / INVEST):
1. Rol claro · 2. Acción concreta · 3. Beneficio real · 4. Funcionalidad única · 5. Negociable · 6. Valiosa · 7. Estimable · 8. Pequeña (7 criterios claros) · 9. Testeable · 10. Independiente (dependencia manejada lógicamente).
* **Resultado:** ✅ *Sello de aprobación: Lista para Sprint.*

### Capa 5: Estimación (Dimensionamiento)
Scrum **no estima en horas exactas**, sino en esfuerzo y complejidad relativa. Además, la estimación **no vive dentro del texto** de la historia, es un metadato que el equipo adjunta.
* **Escalas:** Tallas de camiseta (`XS, S, M, L, XL`) y Sucesión de Fibonacci (`1, 2, 3, 5, 8, 13`).
* **Análisis del caso ("Registrar cliente nuevo"):**

| Factor | Detalle | Nivel |
| :--- | :--- | :--- |
| **Complejidad** | Formulario de 4 campos | Baja |
| **Validaciones** | Obligatorios + Duplicados | Media-Baja |
| **Integraciones** | Ninguna externa | Baja |
| **Incógnitas** | Solo la consulta a BD por duplicados | Baja-Media |
| **Trabajo** | Una pantalla + lógica simple | Baja |

* **Veredicto:** **Talla S | 3 Puntos.** *(Se le asigna 3 en vez de 2 porque validar teléfonos y correos duplicados exige consultar la base de datos antes de guardar).*

---

## 🤖 2. Del Artefacto al Código: Los Prompts de Scrum 1 y Scrum 2

El profe mostró cómo transformó tanto la ficha de **Scrum 2 (Clientes)** como la de **Scrum 1 (Materiales)** en prompts de nivel profesional para pasarle a la IA (o a **OpenCode**) y obtener código limpio en **Python / Django + PostgreSQL** sin que alucine.

### La Estructura Ganadora del Prompt (4 Bloques)
1. **Historia de Usuario:** La frase exacta `COMO / QUIERO / PARA`.
2. **Contexto Técnico y Límites (Anti-alucinación):**
   * Stack exacto (`Python`, `Django`, `PostgreSQL`) y ruta del proyecto (`d:/ejemploxp`).
   * Modelos que ya existen (*"No modifiques el modelo"*).
   * Reglas de estilo: nombres en español, cero dependencias extra, no refactorizar código ajeno y **qué NO implementar** (ej. no hacer el listado maestro ni comparar contra pedidos).
3. **Criterios de Aceptación (Definition of Done):** La lista numerada que el código debe cumplir al 100%.
4. **Formato de Salida Esperado:**
   * Plan corto de implementación (máx. 6 pasos).
   * Código final separado por archivos (`forms.py`, `views.py`, `urls.py`, `template`).
   * Script mínimo para probarlo en consola (`python manage.py shell`).
   * Mapeo de qué parte del código cubre cada criterio.
   * **Cláusula de oro al final:** *"Si algo del contexto técnico no está claro, pregúntame antes de generar código."*

### Comparativa de lo que generó la IA en ambos casos
* **Prompt Scrum 1 (HU-01 · Registrar materiales comprados — 9 criterios):**
  * Usó `ModelForm` en `forms.py` para exigir obligatoriedad, validar `cantidad > 0` y `precio >= 0`, autocompletar la fecha de hoy (modificable) y calcular totales sin IVA.
  * Sobrescribió el método `clean()` para asignar la unidad de medida automática y lanzar un aviso (*Warning*) de duplicados **sin bloquear** el guardado.
  * Entregó un script de consola para testear las validaciones numéricas negativas.
* **Prompt Scrum 2 (Registrar cliente nuevo — 7 criterios):**
  * Creó `ClienteForm` con métodos `clean_telefono` y `clean_correo_electronico` para rechazar duplicados.
  * Manejó la **dependencia condicional (Criterio 7)** en `views.py` usando un bloque `try/except`: si la ruta del listado maestro existe, redirige allá; si no existe, igual guarda el registro y no bloquea la operación.
