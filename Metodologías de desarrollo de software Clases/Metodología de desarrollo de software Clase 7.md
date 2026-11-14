##### 📅 05/11/2026 - Metodología de Desarrollo de Software: Verificación, Ruteo y Mantenimiento (Profe Iván)

**💡 Énfasis inicial del Profe Iván (El Árbol y la Brecha de Expectativas):**
El profe volvió a recalcar la viñeta del árbol (*Cómo lo explicó el cliente* $\rightarrow$ *Cómo lo entendió el líder* $\rightarrow$ *Cómo se diseñó*...). Toda la metodología de pruebas en el [[Modelo Cascada]] existe para **cerrar esa brecha de expectativas** y transformar un requerimiento ambiguo en el neumático firme que el cliente realmente necesitaba.

---

## 🧪 Etapa 4 del [[Modelo Cascada]]: Verificación y Validación (V&V)

En esta fase, el equipo de Desarrollo entrega el código listo al equipo de Calidad (**QA testers**), quienes buscan y documentan metódicamente cualquier error antes de la implementación final. Si surgen problemas graves, el proyecto puede tener que regresar a la fase 1 para reevaluarse.

### ⚖️ Diferencia clave: ¿Verificación o Validación?
Es un conjunto de procesos de comprobación y análisis presentes en cada etapa, pero responden a preguntas distintas:
- **Verificación (*¿Estamos construyendo el producto correctamente?*):** Comprueba que el software cumple con los **requisitos funcionales y no funcionales** de su especificación técnica (asegura que el código funciona mecánicamente).
- **Validación (*¿Estamos construyendo el producto correcto?*):** Comprueba que el software cumple con las **expectativas reales del cliente** y resuelve su problema.
- **📌 Regla de oro:** *Nunca se va a poder demostrar que el software está completamente libre de defectos*.

---

## 🪜 Las 4 Etapas de las Pruebas (Conectadas al Árbol)

El descubrimiento de un defecto en cualquiera de estas etapas obliga a repetir las etapas anteriores:

1. **Prueba de Unidades (Métodos y Clases):** Se prueba cada método y clase de forma aislada e independiente.
2. **Prueba de Integración (o de Subsistemas):** Se prueban agrupaciones de clases o módulos relacionados*(Nota: Aquí se conectan los subsistemas de los [[Casos de Uso]])*.
	- 👉 **Fórmula del Profe:** `Pruebas de Unidades + Integración = VERIFICACIÓN` *(Aseguran que el código funciona mecánicamente)*.
3. **Prueba de Sistema:** Se prueba el sistema completo funcionando como un todo.
4. **Prueba de Validación (o de Aceptación):** Prueba en el entorno real de trabajo con intervención directa del **usuario final**.
	- 👉 **Fórmula del Profe:** `Pruebas de Sistema + Aceptación = VALIDACIÓN` *(Aseguran que el producto final resuelve el problema real del cliente)*.

---

## 🐛 Depuración, Tipos de Fallos y el Peligro del `While True`

- **Proceso de Depuración (Debugging):** Localiza y corrige los errores descubiertos en V&V. Es complejo porque el error no siempre se detecta cerca de donde se originó.
- **Pruebas de Regresión:** Después de reparar un error, es obligatorio **volver a probar el sistema**, ya que la solución del primer fallo puede generar nuevos fallos.

### 📋 Checklist de los 6 Tipos de Fallos a buscar en el código
1. **Fallos de Datos:** ¿Variables inicializadas antes de usarse? ¿Constantes con nombre? ¿Límite superior de arrays igual a su tamaño? ¿Strings con delimitadores explícitos? ¿Riesgo de desbordamiento de búfer (*buffer overflow*)?
2. **Fallos de Control:** ¿Condiciones correctas en los `if`? **¿Todos los ciclos terminan?** ¿Bloques bien delimitados? ¿Están todos los casos en los `switch/case` y sus `break`? ¿Hay código inalcanzable?
	- ⚠️ **Crítica del Profe Iván al `While True`:** Al profe le carga el uso de `while (true)` porque **no es confiable, rompe el control de terminación de ciclos, es muy fácil que provoque la caída del sistema** (bucle infinito / agotamiento de recursos) y abre brechas fáciles de vulnerar o hackear. Siempre se debe usar una condición de salida explícita y controlada (como `while (bottom <= top)`).
3. **Fallos de Entrada/Salida (I/O):** ¿Se usan todas las variables de entrada? ¿Tienen valor asignado las variables de salida antes de salir? ¿Las entradas inesperadas corrompen los datos?
4. **Fallos de Interfaz:** ¿Llamadas a funciones/métodos con el número, tipo y orden correcto de parámetros? ¿Se usan los resultados devueltos? ¿Hay funciones nunca invocadas?
5. **Fallos de Gestión de Almacenamiento:** ¿Se reasignan bien los punteros? ¿Se asigna y libera explícitamente la memoria dinámica?
6. **Fallos de Gestión de Excepciones:** ¿Se consideran todas las condiciones de error posibles?

---

## 🔬 Clasificación de Pruebas y el Concepto de [[Ruteo]]

### 1. Según su Objetivo
- **Pruebas de Defectos:** Buscan inconsistencias entre el programa y su especificación. **Una prueba de defectos exitosa es aquella que logra hacer fallar al programa** (demuestran la *presencia* de un fallo, nunca su ausencia). Como no es posible hacer pruebas infinitas, se usan políticas: ejecutar cada instrucción al menos una vez, probar todas las funciones de menú y meter entradas tanto correctas como incorrectas.
- **Pruebas Estadísticas:** Evalúan la fiabilidad y carga de trabajo habitual (midiendo número de caídas y tiempos de respuesta).

### 2. Según el Conocimiento del Código
- **Pruebas Funcionales (Caja Negra):** Se seleccionan casos de prueba basándose solo en la **especificación externa** (entradas que provocan comportamiento anómalo $\rightarrow$ salidas que revelan defectos), sin mirar cómo está escrito el código por dentro.
- **Pruebas Estructurales (Caja Blanca):** Se aplican a módulos pequeños mirando la implementación interna. El probador analiza el código para deducir qué valores de entrada probar de modo que cada línea se ejecute al menos una vez.

### 🩻 Rayos X del Código: El [[Ruteo]] (Prueba Unitaria en Acción)
En la lámina de búsqueda binaria (`search`), el profe destacó el concepto de **Ruteo** (traza o rastro de ejecución paso a paso):

```java
public static int search(int valor, int[] secuencia) {
    int bottom = 0;
    int top = elemArray.length - 1;
    int mid;
    int index = -1;
    while (bottom <= top) { // <-- Condición controlada, NO while(true)
        mid = (top + bottom) / 2;
        if (elemArray[mid] == key)
            return index;
        // ...
    }
}
```

- **¿Qué es el Ruteo y cómo se conecta con los pasos de clase?** Es construir una tabla de seguimiento (*Input array*, *key buscada*, *resultado esperado `r`*) y seguir manualmente o mediante pruebas unitarias **cómo van cambiando matemáticamente los estados de las variables internas** (`bottom`, `top`, `mid`) en cada vuelta del ciclo.
- **Propósito:** Permite capturar **Fallos de Control** y **Fallos de Datos** en los requerimientos funcionales individuales *antes* de que el código avance a la etapa de Integración (Subsistemas).

---

## 🔧 Etapa 5 del [[Modelo Cascada]]: Mantenimiento de Software

Una vez instalado y puesto en marcha el sistema, comienza el mantenimiento: cambiar, modificar y actualizar el software después de su lanzamiento para corregir errores no detectados antes, mejorar el rendimiento y adaptarlo a nuevos requerimientos.

- **💡 Realidad local (Comentario del Profe Iván):** El profe enfatizó que el mantenimiento es vital, pero **duda mucho que en Chile se realice de forma completa y rigurosa** en la práctica empresarial (muchas veces se entrega el software y se abandona hasta que algo explota, tal como el árbol talado de la viñeta *"Cómo se le dio soporte"*).

### 🛠️ Los 4 Tipos de Mantenimiento de Software
1. **Mantenimiento Correctivo (Arreglar fallos):** La forma clásica. Resuelve fallos y errores reportados por los usuarios cuando algo sale mal en producción. Si la empresa los detecta antes que el usuario, gana reputación y confianza.
2. **Mantenimiento Preventivo (Mirar al futuro):** Aborda pequeños problemas o **"fallas latentes"** que hoy parecen sin importancia, pero que podrían convertirse en fallas graves ("fallas efectivas") en el futuro.
3. **Mantenimiento Perfectivo (Evolucionar funciones):** Ajusta el software agregando **nuevas características** pedidas por los usuarios y eliminando funciones irrelevantes para mantener el producto competitivo en el mercado.
4. **Mantenimiento Adaptativo (Cambios del entorno):** Adapta el software a tecnologías, reglas o políticas cambiantes externas (ej. *cambios de Sistema Operativo, migración a la nube, nuevo hardware o nuevas leyes*).

### 🔄 Los 7 Pasos del Proceso de Mantenimiento
*(Nota: Es prácticamente un mini-ciclo en cascada dentro del mantenimiento)*:
1. **Identificación y rastreo:** Determinar qué parte del software necesita modificarse.
2. **Análisis:** Evaluar la modificación sugerida y sus efectos potenciales en el resto del sistema.
3. **Diseño:** Diseñar los nuevos cambios usando especificaciones de requisitos.
4. **Implementación:** Codificación de los nuevos módulos por los programadores.
5. **Prueba del sistema:** Probar el software completo antes de lanzarlo.
6. **Prueba de aceptación:** Los usuarios prueban la modificación para aceptarla.
7. **Entrega:** Despliegue de la actualización o nueva instalación hacia los clientes.

### 💰 Costos y Estrategias Clave
- **Alto Costo:** El mantenimiento puede consumir hasta **dos tercios (66%) o más del 50% del presupuesto total** de todo el ciclo de vida del software. Cuanto más antiguo es el sistema y el lenguaje, más caro resulta mantenerlo.
- **Estrategia 1 - Documentación:** Si la documentación no está actualizada, escalar el software es casi imposible.
- **Estrategia 2 - Control de Calidad (QA) temprano:** Integrar QA desde la etapa de planificación inicial facilita enormemente los cambios futuros.

---

### 💻 Mantenimiento Operativo y de Sistemas (Nivel Infraestructura / OS)
El PDF cierra recordando las prácticas de mantenimiento preventivo a nivel de equipos y entorno Windows para asegurar que el software corra de forma estable y segura:
- **Actualizaciones:** Mantener actualizado el Sistema Operativo (parches de seguridad contra ciberdelincuentes), navegadores, aplicaciones y controladores (*drivers*).
- **Backups (Copias de seguridad):** Imprescindibles ante fallos de hardware (discos/memorias), errores de software o virus/ransomware.
- **Seguridad activa:** Escanear malware (incluyendo pendrives y discos externos), usar contraseñas robustas (largas, alfanuméricas, sin palabras de diccionario) y renovarlas periódicamente.
- **Optimización en Windows:** Eliminar programas en desuso, limpiar el Registro del sistema (`regedit`), desfragmentar discos duros mecánicos, reducir la carga de arranque (`msconfig`) y mantener activa la **Restauración del sistema**.