#### 26/10/2026 

##### 📅 Clase 1 - Metodología de Desarrollo de Software (Profe Iván)

**Importancia de las Metodologías:** Para desarrollar un sistema informático es fundamental seguir un conjunto de pasos y procedimientos ordenados que permitan tener una idea clara de qué se desea desarrollar y cómo se logrará. Su objetivo principal es **organizar los equipos de trabajo** para desarrollar software de manera productiva y eficaz.

---

## 🌊 [[Modelo Cascada]] (Waterfall)

Es una metodología que ordena rigurosamente las etapas del proceso de desarrollo de sistemas de forma **secuencial**: el inicio de cada etapa debe esperar sí o sí a la finalización de la etapa anterior.
- **Origen:** Surgió de los sectores de fabricación y construcción (ej. *no puedes construir las paredes de una casa sin tener listos los cimientos*).

### 🪜 Etapas del Modelo Cascada
1. **Requisitos**
2. **Diseño**
3. **Implementación**
4. **Verificación**
5. **Mantenimiento**

---

## 📋 Etapa 1: Análisis e Ingeniería de Requisitos

A partir de consultas con los usuarios, se analiza qué servicios, restricciones y metas del sistema existen. Al final de esta fase, se debe contar con un **Documento de Requisitos** claro y distribuido al equipo.
- **Características de buenos requisitos:** Deben ser concisos, valiosos y procesables. No se refieren a *cómo* satisfacemos las necesidades, sino a *qué* se necesita para tener éxito.

### ⚙️ 1. Requisitos Funcionales
Definen **qué debe hacer el sistema** y cómo debe comportarse para satisfacer las necesidades del usuario (son las características que el usuario detecta). Se componen de dos partes:
- **Función:** Lo que hace el sistema (ej. *"iniciar sesión"* o *"calcular impuesto sobre las ventas"*).
- **Comportamiento:** Cómo lo hace (ej. *"El sistema permitirá iniciar sesión con usuario y contraseña"* o *"multiplicando el precio de compra por la tasa impositiva"*).
- **Conexión técnica:** Aquí entran las operaciones básicas de persistencia de datos conocidas como **[[CRUD]]** (*Create, Read, Update, Delete* / Crear, Leer, Actualizar y Borrar), que definen las acciones fundamentales que el sistema realiza sobre la información.

### 🛡️ 2. Requisitos No Funcionales
Explican las **limitaciones y restricciones** del sistema a diseñar (cómo debe funcionar internamente). No tienen impacto directo en la funcionalidad básica, pero son vitales. Se subclasifican en:
- **Interfaz de usuario / Usabilidad:** (Ej. *Que el sistema se visualice y funcione bien en cualquier navegador web*).
- **Confiabilidad**
- **Seguridad y Legales:** (Ej. *Cumplir con la Ley de Datos Personales y reglamentos de seguridad*).
- **Performance (Rendimiento):** (Ej. *Que el sistema no tarde más de 5 segundos en mostrar los resultados de una búsqueda*).
- **Mantenimiento**
- **Estándares**

**💡 Énfasis del Profe Iván (Sistema Robusto):** 
En los requisitos no funcionales entra el concepto de que un sistema tiene que ser **==ROBUSTO==**. ¿Qué significa que sea robusto? Simple: **"Que haga lo que debe hacer"** (que sea firme, confiable y no se caiga ante situaciones inesperadas).

---

## 🕵️‍♂️ Recopilación (Obtención / Elicitación) de Requisitos

Es el proceso de investigar, descubrir, comprender y documentar los requisitos exactos mediante la comunicación con clientes y usuarios.
- **El mito de *"El cliente no sabe lo que quiere"*:** El cliente sí sabe lo que quiere, pero muchas veces **no sabe cómo expresarlo**. Nuestro trabajo como informáticos es hacer las ==preguntas correctas== para ayudarlos a explicarse.

### 👣 Los 4 Pasos para la Obtención de Requisitos
1. **Paso 1 - Fuentes de requisitos:** Recopilar información desde los interesados (stakeholders), sistemas existentes, documentos previos, competidores/sistemas similares, interfaces con otros sistemas, leyes, normas y políticas de la empresa.
2. **Paso 2 - Establecer el alcance del proyecto:**
	- Descubrir por qué se inicia el proyecto y definir objetivos clave.
	- Elaborar una declaración de trabajo (para dividir tareas en el equipo), enumerar entregables finales e hitos clave.
	- Identificar restricciones/limitaciones.
	- **Lo que NO hace el sistema:** Crear una lista explícita de elementos **excluidos** del alcance. *(💡 **Tip del Profe Iván:** Cuando tengamos listo el programa o el alcance, siempre debemos preguntarnos **¿qué NO hace el sistema?** para dejar los límites claros)*.
	- Hacer que las partes interesadas **firmen** el documento de alcance como confirmación.
3. **Paso 3 - Tareas de Recolección (Planificación):** Responder *¿Por qué implementarlo?* (objetivos y riesgos), *¿Quién será responsable?* (profesionales de elicitación), *¿Cuándo?* (agenda/presupuesto) y *¿Cómo?* (estrategias).
4. **Paso 4 - Documentación de los Requisitos:** Plasmar todo en un documento inicial. Al principio estará incompleto o desorganizado, pero es el punto de partida editable.
	- *(💡 **Énfasis del Profe Iván:** La documentación suele verse como un **"dolor de muelas"** y los programadores tenemos la mala maña de no hacerla, pero es indispensable para que el proyecto no fracase)*.

---

## 🛠️ Técnicas de Recopilación de Requisitos

**💡 Regla de oro del Profe Iván:** Las diapositivas dicen **"Entrevistas"** en plural, no "entrevista" en singular. Nunca basta con preguntar una sola vez; hay que realizar **varias sesiones** y combinar **varios documentos y técnicas** para asegurarse de que todo quede bien entendido.

- **Entrevistas:** Ideales para explorar ideas y obtener datos cualitativos. Fomentan el contacto directo entre desarrollador y usuario, aunque toman mucho tiempo.
- **Cuestionarios:** Responden preguntas específicas (datos cuantitativos y cualitativos) con mayor alcance, pero tienen baja tasa de respuesta y deben diseñarse con cuidado.
- **Lluvia de ideas (Brainstorming):** Generación de nuevas ideas y soluciones junto a expertos en el dominio o materia.
- **Prototipado:** Demostraciones frecuentes con el cliente para descubrir requisitos faltantes y darle una idea visual clara de cómo quedará el producto.
- **Estudio y análisis de documentos existentes:** Revisar manuales, informes, regulaciones y estándares actuales. No consume tiempo del usuario y es muy útil para proyectos de **migración de sistemas**.
- **Casos de uso:** Combinación de texto y gráficos que describen el **"qué"** hace el proyecto, centrándose menos en el "cómo".

---

## 🌳 Caso Clásico: La Analogía del Columpio del Árbol

El profe Iván hizo fuerte énfasis en las viñetas del columpio en el árbol, que reflejan qué pasa cuando falla la comunicación, el levantamiento de requisitos y la documentación:

- **Lo que el cliente explicó:** Un columpio con tres tablas de asiento (no sabía expresar bien su necesidad real).
- **Cómo el líder de proyecto lo entendió / Analista lo diseñó:** Un columpio mal colgado que choca contra el tronco o obliga a cortar el árbol por la mitad y sostenerlo con palos.
- **Cómo el programador lo escribió:** El columpio amarrado directo al tronco arrastrándose por el suelo (no funciona).
- **Cómo el vendedor lo describió:** Un sillón de lujo increíble colgado del árbol (sobreventa irreal).
- **Cómo fue documentado el proyecto:** ==Un potrero completamente vacío== (reflejo directo de la maña de no documentar nada).
- **Cómo fue facturado al cliente:** Como si fuera una montaña rusa gigante (sobrecosto enorme).
- **Cómo se le dio soporte:** El árbol talado reducido a un tocón.
- **Lo que el cliente realmente necesitaba:** Un simple neumático colgado de una cuerda en una rama firme.

---

## 🎵 Ejercicio Práctico en Clase: Tienda de Música Online

Transformación del problema de un cliente a requisitos de software:

- **Lo que pide el cliente (Problema):** *"Quiero vender música por Internet. Los usuarios comprarán créditos para adquirir canciones, buscarán temas, tendrán algunos días para descargarlos a su PC y quiero hacer ofertas generales y particulares"*.
- **Traducción a Requisitos Funcionales (Qué debe hacer):**
	1. Registrar la información de los usuarios y el saldo de créditos que poseen.
	2. Permitir a usuarios registrados comprar créditos y proveer herramientas de pago.
	3. Almacenar el catálogo de canciones disponibles y su precio en créditos.
	4. Permitir buscar y consultar información de las canciones.
	5. Permitir canjear una canción descontando los créditos correspondientes.
	6. Registrar las canciones adquiridas junto con la **fecha de compra** para controlar el plazo de descarga, permitiendo bajarlas solo mientras ese plazo siga vigente.