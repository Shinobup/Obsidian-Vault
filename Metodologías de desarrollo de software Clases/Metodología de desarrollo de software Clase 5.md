##### 📅 29/10/2026 - Clase 2: Diseño, UML y Casos de Uso (Profe Iván)

**💡 Reflexión inicial del Profe Iván:** 
En el [[Modelo Cascada]], **todo lo que rodea al código es fundamental**. Codear es importante, pero representa *solo la parte del código*; si algún día nos toca ser **jefes de proyecto**, nuestro trabajo no será sentarnos a programar, sino encargarnos de todo el resto de la metodología (levantamiento, análisis, diseño, gestión y documentación).

---

## 🎨 Etapa 2 y 3 del [[Modelo Cascada]]: Diseño e Implementación

### 📐 1. Fase de Diseño
Una vez definidos los requisitos, el equipo diseña el sistema **sin escribir ni una sola línea de código todavía**.
- **¿Qué se define aquí?** Especificaciones de hardware, lenguajes de programación, interfaz de usuario, diseño de arquitectura (alto nivel) y diseño de algoritmos/componentes (bajo nivel).
- **Propósito:** Preparar y planificar el software para comenzar a codificar con pasos organizados en lugar de programar abruptamente.

### 💻 2. Fase de Implementación (Codificación)
Es la fase donde todo entra en acción y se traslada el diseño a código para crear un producto funcional.
- Generalmente se implementa el código en pequeñas porciones que luego se integran.
- *"No existe mucha ciencia tras esta etapa: si el diseño y los requerimientos están bien definidos y lo dictan, el código simplemente lo hace"*.
- **¿De dónde obtengo qué llevar a código?** Directamente de los **[[Casos de Uso]]** trabajados en la etapa anterior.

---

## 📊 Introducción a [[UML]] y [[Casos de Uso]]

### ¿Qué es [[UML]] (Lenguaje Unificado de Modelado)?
- *"Una imagen vale más que mil palabras"*.
- Es una técnica y **notación (principalmente gráfica)** que usan los métodos para especificar y expresar el diseño de un sistema en todas sus fases.

### ¿Para qué sirven los [[Casos de Uso]]?
1. Explicar el funcionamiento del sistema.
2. Priorizar requerimientos (especialmente en desarrollo incremental).
3. Elaborar manuales de usuario y especificar pruebas de aceptación.
4. **Mejorar la trazabilidad** de los requerimientos durante el desarrollo.

### 📄 Tipos de Especificación de un Caso de Uso (en texto/tablas)
Antes o junto a los dibujos ("monitos"), los casos de uso se documentan en tres niveles de profundidad:
1. **Especificación Textual:** Un párrafo narrativo que cuenta paso a paso cómo el Actor interactúa con el sistema (ej. *El profesor ingresa login y password, el sistema verifica y muestra lista de estadísticas...*).
2. **Especificación Esencial:** Tabla simple a dos columnas (**Actor** vs. **Sistema**) que resume las acciones de ida y vuelta.
3. **Especificación Detallada (Plantilla completa):** Ficha técnica formal que incluye:
	- **Nombre, Descripción y Objetivo.**
	- **Actores:** Principal (quien inicia) y Secundarios (ej. otro sistema externo).
	- **Precondiciones y Postcondiciones:** Qué debe cumplirse antes de empezar y cómo queda el sistema al terminar.
	- **Escenario Principal (Flujo normal) y Alternativas (Errores/Excepciones):** Ej. *Si al 3er intento falla la clave, bloquear IP por 15 minutos*.
	- **Asociaciones (`<<include>>`) y Puntos de Extensión (`<<extend>>`).**
	- **Requisitos No Funcionales asociados:** Ej. *Soportar 100 sesiones simultáneas sin degradar el rendimiento más de un 50%*.

---

## 🛠️ Metodología del Profe Iván: Los 9 Pasos para crear [[Casos de Uso]]
*(¿Cómo llegamos desde una idea suelta hasta los "monitos" del diagrama UML?)*

*(Nota: Usamos como referencia el ejercicio de pizarra del profe: **"Sistema de Compra de Zapatos"**)*.

### 👣 Paso 0: La Idea (El Problema original)
Es el relato inicial o necesidad del cliente. Puede venir como una sola línea, una charla o un informe.
- *Ejemplo en pizarra:* "Un cliente para comprar zapatos debe escoger de un aparador los de su gusto, llama a un vendedor al cual le solicita los zapatos en la talla requerida, se los prueba y luego se dirige a la caja donde cancela..."

### ✍️ Paso 1: Reescribir la Idea
Se toma la idea original y **se reescribe con nuestras palabras**.
- **¿Por qué se hace esto?** Para que quede **100% entendible y sin ambigüedades**. 
- *(💡 **Ejemplo del Profe:** Si pides "hacer pan", cada persona lo entiende y lo hace diferente; por eso hay que estandarizar el relato).*
- *Reescritura del ejemplo:* "Cuando un cliente desea comprar zapatos debe escoger dentro de un catálogo lo que le gusta, luego solicita la ayuda de un vendedor para que le busque el calzado. Luego de probarse los zapatos y estar satisfecho con su elección, deben dirigirse a caja para efectuar el pago..."

### 🔢 Paso 2: Marcar y enumerar los verbos
En el texto que acabamos de reescribir, subrayamos y numeramos todos los **verbos en infinitivo** (acciones: *desear, comprar, escoger, solicitar, buscar, probar, estar, elegir, dirigir, pagar, entregar*).

### 🏷️ Paso 3: Colocar nombre al Sistema
Definir un título claro que encierre todo el límite del sistema.
- *Ejemplo:* **`SISTEMA DE COMPRA DE ZAPATOS`**.

### 📝 Paso 4: Listar todos los verbos con contexto
Se hace una lista numerada del 1 al N poniéndole el "apellido" o contexto entre corchetes a cada verbo encontrado en el Paso 2:
1. Desear `[comprar]`
2. Comprar `[zapatos]`
3. Escoger `[zapatos]`
4. Solicitar `[ayuda]`
5. Buscar `[calzado]`
6. Solicitar `[calzado]`
7. Probar `[zapatos]`
8. Estar `[satisfecho]`
9. Elegir `[zapatos]`
10. Dirigir `[a la caja]`
11. Comprar `[zapatos]`
12. Escoger `[método de pago]`
13. Pagar `[zapatos]`
14. Entregar `[boleta y zapatos]`

### ✅ Paso 5: Definir Requerimientos Funcionales
Seleccionar y filtrar de esa lista cuáles de esos verbos con contexto representan realmente requerimientos funcionales (acciones válidas dentro del proceso).

### 📦 Paso 6: Agrupar (Regla de los > 5 requerimientos)
**Regla:** Si tenemos **más de 5 requerimientos funcionales**, debemos **agruparlos** en macro-procesos o etapas lógicas para no saturar el diagrama principal.
- *En el ejemplo (como son 14 verbos, se agrupan en 3 bloques):*
	- **Grupo 1: Buscar Zapatos** (agrupa los verbos `1, 2, 3, 4, 5, 6`).
	- **Grupo 2: Probar Zapatos** (agrupa los verbos `7, 8, 9`).
	- **Grupo 3: Pagar Zapatos** (agrupa los verbos `10, 11, 12, 13, 14`).

### 📋 Paso 7: Cuadro de Responsabilidad (Asignar Actores)
A cada requerimiento funcional del Paso 5 se le debe asignar un **Responsable (Actor)** haciéndose la pregunta lógica: *¿Quién escoge el pan? El cliente. ¿Quién me ayuda con el modelo? El vendedor.*

| Responsable (Actor) | # | Acción / Verbo |
| :--- | :---: | :--- |
| **Cliente** | 1 al 4 | Desear, Comprar, Escoger, Solicitar (ayuda) |
| **Vendedor** | 5 | Buscar (calzado) |
| **Cliente** | 6 al 13 | Solicitar, Probar, Estar, Elegir, Dirigir, Comprar, Escoger (pago), Pagar |
| **Cajero** | 14 | Entregar (boleta y zapatos) |

### 🖼️ Paso 8: Primer Diagrama de Caso de Uso (Con las agrupaciones)
Se dibuja la caja del **`Sistema Compra Zapatos`** con los **Actores** afuera (*Cliente, Vendedor, Cajero*) conectados únicamente a los **3 grandes óvalos agrupados** en el Paso 6:
- `( Buscar Zapatos )` ⬅ Conectado a *Cliente* y *Vendedor*.
- `( Probar Zapatos )` ⬅ Conectado a *Cliente*.
- `( Pagar Zapatos )` ⬅ Conectado a *Cliente* y *Cajero*.

### 🔍 Paso 9: Diagramas de Caso de Uso Desagregados (Subsistemas)
**¿Qué es lo de los "Subsistemas" que nombró el profe?**
Como en el Paso 8 solo dibujamos los 3 grupos generales para que el dibujo principal se viera limpio, en el **Paso 9 hacemos un "zoom" por separado a cada grupo**. Cada grupo pasa a llamarse un **Subsistema**, y adentro dibujamos los óvalos de los verbos individuales que le correspondían junto con sus actores:
1. **Subsistema: Buscar Zapatos (Verbos 1 al 6):** Caja con los óvalos *Desear, Comprar, Escoger, Solicitar ayuda, Buscar calzado, Solicitar calzado* (conectados a **Cliente** y **Vendedor**).
2. **Subsistema: Probar Zapatos (Verbos 7 al 9):** Caja con los óvalos *Probar, Estar, Elegir* (conectados solo al **Cliente**).
3. **Subsistema: Pagar Zapatos (Verbos 10 al 14):** Caja con los óvalos *Dirigir, Comprar, Escoger, Pagar* (conectados al **Cliente**) y el óvalo *Entregar* (conectado al **Cajero**).