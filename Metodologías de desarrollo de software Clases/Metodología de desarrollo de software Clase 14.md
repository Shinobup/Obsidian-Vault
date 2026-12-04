# 📅 21/11/2026 - Metodología: Ágiles, El Arte de la Historia de Usuario (Scrum) y Prompting

> [!abstract] Conexión con el Módulo
> Hasta ahora veníamos de modelos pesados y lineales como [[Modelo Cascada]] y el puente intermedio de [[RUP]] / [[MSF]]. Hoy entramos de lleno al mundo **Ágil** (ciclos cortos, entregas rápidas y foco total en el valor real). Todo el material teórico base quedó en el Drive, con foco en **XP, Scrum, Kanban y Lean**.

---

## ⚡ 1. El Salto a las Metodologías Ágiles
A diferencia de los modelos tradicionales donde se documenta todo por meses antes de tirar una línea de código, las metodologías ágiles buscan **adaptarse rápido al cambio** y entregar software funcionando en ciclos cortos.
* **XP (Extreme Programming):** Foco extremo en la calidad técnica del código (pruebas continuas, programación en parejas, entregas muy frecuentes).
* **Scrum:** Marco de trabajo iterativo (Sprints) basado en roles claros, entregas incrementales y **Historias de Usuario**.
* **Kanban & Lean:** Gestión visual del flujo de trabajo y eliminación de desperdicios (hacer solo lo que aporta valor).

---

## 🧭 2. El Arte de la Historia de Usuario: Los 8 Pasos (Scrum UNO)
> [!quote] Regla Fundamental
> Las historias son de **personas reales**, nunca de sistemas ni bases de datos. Si el protagonista es *"el sistema"* o un *"usuario genérico"*, la historia nace muerta. *(Caso de estudio: **María**, encargada de almacén que quiere dejar el cuaderno de papel).*

### Paso 1: La Radiografía del Problema (Ficha de Necesidad)
Antes de redactar nada, se investiga la necesidad en **lenguaje de negocio** (cero palabras técnicas como *CRUD*, *tabla* o *módulo*):
* **Quién:** Persona concreta con un trabajo real (*María, encargada de almacén*).
* **Necesidad:** Qué hace hoy y qué le duele (*anota en un cuaderno, el inventario no cuadra*).
* **Para qué:** El valor real. **Si no hay "para qué", la historia se descarta.**

### Paso 2: La Anatomía de la Frase
Se transforma la ficha en una sola oración usando la plantilla clásica:
> **COMO** [rol concreto], **QUIERO** [una sola acción], **PARA** [beneficio real].

**Las 4 Reglas de Oro:**
1. **Una sola acción:** Si aparece una *"y"* uniendo tareas (*registrar y editar*), se parte en dos historias.
2. **El QUÉ, nunca el CÓMO:** Prohibido hablar de botones azules, formularios o tablas.
3. **Beneficio real:** No repetir la acción (nada de *"registrar para registrar"*).
4. **El idioma del cliente:** Si le lees la historia a María y te pregunta *"¿qué es un CRUD?"*, está mal escrita.

| Error | Síntoma (Mal) | Por qué falla | Cura (Bien) |
| :--- | :--- | :--- | :--- |
| **Técnico** | *Como sistema, quiero guardar en la BD...* | No hay humano ni beneficio. | *Como encargada de almacén, quiero registrar...* |
| **De Solución** | *Como usuario, quiero el módulo de compras* | "Usuario" es nadie; "módulo" es solución técnica. | *...quiero registrar los materiales que recibo...* |
| **Circular** | *...quiero registrar para registrar* | El "para qué" está vacío. | *...para que el inventario y gasto queden al día.* |

### Paso 3: Criterios de Aceptación (Las Reglas del Juego)
Dicen cuándo la historia está **terminada**.
* **Regla de Oro:** Se responden estrictamente con **SÍ o NO**. Si hay opiniones subjetivas (*"debe ser fácil"*, *"rápido"*, *"bonito"*), está mal escrito.
* **Cómo descubrirlos (3 preguntas):**
  1. ¿Qué datos van sí o sí? $\rightarrow$ **Contenido** (obligatorios).
  2. ¿Qué NO debe dejar hacer? $\rightarrow$ **Validaciones**.
  3. ¿Qué se ve después de guardar? $\rightarrow$ **Confirmación**.
* **Formato lógico (Gherkin):** `Dado que [contexto] -> Cuando [acción] -> Entonces [resultado esperado]`.

### Paso 4: Tamaño, Señales de Alarma y Corte Vertical
Una historia debe terminarse en **pocos días** (caber en un Sprint).
* **🚨 5 Señales de que es demasiado grande:** Más de 8-10 criterios, varias acciones juntas, palabras vagas (*"gestionar"*, *"administrar"*, *"módulo"*), múltiples pantallas, o conectores como *"y además" / "que también"*.
* **Cómo partirla (4 cortes):** Por acción (`registrar` vs `consultar`), Simple vs. Completo (`1 material` vs `varios`), Obligatorio vs. Opcional (`datos` vs `foto`), Normal vs. Excepciones.

> [!warning] La Regla Inquebrantable del Corte (El Pastel)
> * ❌ **Corte Horizontal (MAL):** Hacer una historia solo para la BD, otra para el Backend y otra para la Pantalla. María no puede usar una tabla vacía.
> * ✅ **Corte Vertical (BIEN):** Un pedazo pequeño pero **completo de principio a fin** (BD + Lógica + Pantalla). **Prueba rápida:** *Si entrego solo esto, ¿el cliente ya puede hacer algo que antes no podía?*

### Paso 5: El Filtro I.N.V.E.S.T. (Control de Calidad)
* **I — Independiente:** Funciona sola (el orden natural de construcción es aceptable, pero no una dependencia que la bloquee).
* **N — Negociable:** Define el QUÉ, dejando libre el CÓMO técnico.
* **V — Valiosa:** Aporta valor real. *(Si falla aquí, se descarta).*
* **E — Estimable:** Hay datos suficientes para medir esfuerzo. *(Si falla aquí, faltan preguntas).*
* **S — Small (Pequeña):** Se termina en pocos días ($\le 10$ criterios).
* **T — Testeable:** Cada criterio se verifica con Sí/No.

### Paso 6: Estimación Relativa y Priorización
* **6A. Pesaje Relativo (Sin horas):** No se estima en horas, se compara contra una historia base usando la **Escala Fibonacci (`1, 2, 3, 5, 8, 13`)** o **Tallas de Camiseta (`XS, S, M, L, XL`)**. Lo que sube el puntaje es la **incertidumbre y los casos excepcionales**, no la cantidad de código. *(Si sale 8+ o "no sé", vuelve al Paso 4 a partirla).*
* **6B. Matriz Valor vs. Esfuerzo:**
  * **Alto Valor + Poco Esfuerzo (1-3):** 🔥 Hacer primero (lo que más duele hoy).
  * **Alto Valor + Mucho Esfuerzo (5-8):** ✂️ Partir y hacer primero lo más valioso.
  * **Bajo Valor + Poco Esfuerzo:** ⏳ Después, si sobra tiempo.
  * **Bajo Valor + Mucho Esfuerzo:** 🚫 No hacer por ahora.

### Paso 7: La Conversación (Cerrar Brechas)
La tarjeta es un recordatorio para hablar con el cliente. **Inventar la respuesta es el error más caro.** Todo acuerdo se anota en la tarjeta con 3 destinos posibles:
1. **Nuevo Criterio** (si es verificable Sí/No, ej. *"el total se muestra sin IVA"*).
2. **Nota de Alcance** (límites claros, ej. *"no se compara contra pedido"*).
3. **Historia Nueva** (si aparece otra acción, ej. *HU-06: Alta de material nuevo*).

### Paso 8: La Prueba de la Realidad (Cierre)
Una historia no se cierra cuando el código compila; se cierra cuando:
1. Todos los criterios pasaron (`OK` / `NO`, sin *"casi"*) usando **datos reales** (nada de `test1`).
2. Cero pendientes del Paso 7 y alcance respetado.
3. **La Prueba Reina:** El usuario real (María) logra hacer su trabajo de principio a fin **sola**. *Si hay que explicarle dónde hacer clic, la historia no está terminada.*

---

## 🤖 3. Prompting Profesional con Scrum (De la Ficha al Código)
El profe mostró cómo usar una **Historia de Usuario cerrada** para darle instrucciones precisas a una IA y obtener código limpio sin que alucine ni agregue basura:

1. **Rol:** *"Actúa como un desarrollador senior y experto en Scrum..."*
2. **La Historia:** Pegar la frase `Como / Quiero / Para`.
3. **Contexto Técnico y Restricciones (Clave):** Definir el stack exacto, nombres de variables, qué NO tocar y qué queda fuera de alcance (evita sobre-ingeniería).
4. **Criterios de Aceptación como Definition of Done (DoD):** Exigir cumplimiento estricto de cada criterio numerado.
5. **Formato de Salida:** Pedir plan corto, código separado por capas y cómo probarlo.

> [!tip] Conexión con [[Programación Segura]]
> Acotar el alcance en el prompt y definir validaciones explícitas (obligatoriedad, unicidad, tipos de datos) se conecta directo con la **Validación de Entradas en Servidor** y el principio de **no confiar en el cliente**.

---

## 🛠️ 4. Actividad Práctica: Mi Historia Implementada (Scrum DOS)
Aplicamos todo el flujo de los 8 pasos para crear y ejecutar el caso **"Registrar cliente nuevo de tienda física"**.

### Ficha de la Historia Cerrada
* **Historia:** *Como administrador que registra un cliente de tienda física, quiero registrar los datos personales de un cliente nuevo (nombre, teléfono, correo electrónico y dirección), para llevar un control ordenado de la cartera de clientes de la tienda.*
* **Estimación:** Talla **S** / **3 puntos Fibonacci** (formulario simple de 4 campos + lógica de consulta de duplicados en BD, sin integraciones externas).
* **Dependencia documentada (fuera de los criterios):** *Listado de clientes*. Si existe, aparece ahí; si no existe aún, esta historia solo guarda en BD y **no se bloquea**.
* **Alcance estricto:** Solo registrar (prohibido listar, editar o eliminar).

### Los 7 Criterios de Aceptación (DoD)
1. Formulario con exactamente 4 campos: `nombre`, `teléfono`, `correo electrónico`, `dirección`.
2. Todos obligatorios (si falta alguno, no guarda y muestra error).
3. Teléfono único en BD (rechaza y avisa si ya existe).
4. Correo único en BD (rechaza y avisa si ya existe).
5. **Sin validación de formato** en teléfono ni correo (solo no vacíos y no repetidos).
6. Persistencia en BD (listo para aparecer en listado).
7. Mensaje de confirmación al guardar con éxito.

### Resultado de la Implementación (Stack: MySQL + Python/Flask + HTML/JS)
Usando mi prompt estructurado con la ficha cerrada, se generó la solución completa respetando cada regla:
* **Base de Datos (`schema.sql`):** Tabla `clientes` con `NOT NULL` en los 4 campos y constraints `UNIQUE` en `telefono` y `correo_electronico` para blindar la integridad a nivel de motor.
* **Backend (`app.py`):** Endpoint `POST /api/clientes` que limpia espacios, valida campos vacíos (HTTP `400`), hace `SELECT` previos para avisar exactamente si falló el teléfono o el correo (HTTP `409`), guarda con consultas parametrizadas (protección contra SQLi) y retorna éxito (HTTP `201`).
* **Frontend (`registro_cliente.html`):** Formulario limpio con `novalidate` y todos los inputs como `type="text"` (obedeciendo el **Criterio 5** de no validar formato), manejando el feedback visual de error y éxito con `fetch`.

> [!info] 🔀 Tema compartido con Programación Segura
> [[SCRUM]], [[Kanban]] y [[Extreme Programming (XP)]] ya se habían presentado en [[Programación segura Clase 2]]. Acá se profundizan; las notas base quedaron en la carpeta de Programación segura.