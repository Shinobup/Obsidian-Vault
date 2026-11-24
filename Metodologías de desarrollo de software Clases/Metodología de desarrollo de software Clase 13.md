# 📅 19/11/2026 - Metodología: MSF (Microsoft Solution Framework) y Scrum UNO

> [!important] Avisos Clave de la Clase
> * **El Portafolio:** El profe hizo *muchísimo* énfasis en esto. Es nuestro cuaderno principal y clave para las pruebas.
> * **Carpeta `2026` en los repositorios:** Creada para todo el material de **SCRUM**, que se verá desde hoy hasta el sábado.

---

## 💻 1. Microsoft Solution Framework - MSF (Clases 8 y 9)

**¿Qué es?** Un conjunto de disciplinas, principios y buenas prácticas creadas por Microsoft en los años 90 (época de Windows 95) para entregar software de calidad ajustado a tiempos y presupuestos. Se basa en una mezcla del **Modelo en Cascada** y el **Modelo en Espiral**.

> 💡 **Dato de clase (La contradicción de Microsoft):** El profe comentó lo curioso que es que hoy Microsoft haya adoptado Linux (dándole un apartado propio para correrlo en Windows), cuando históricamente jamás le había dado espacio a otro sistema operativo.

### Evolución rápida de MSF
* **1993 (v1.0):** Nace con enfoque tradicional (procesos y equipo).
* **1997 (v2.0):** Integra metodologías ágiles.
* **2002 (v3.0):** Unifica modelos de equipo y procesos en 5 fases; agrega gestión de riesgos y enlace con MOF (Microsoft Operations Framework).
* **2005 (v4.0):** Crea un metamodelo flexible con dos plantillas prescriptivas: **MSF4ASD** (Desarrollo Ágil) y **MSF4CMMI** (Modelo de Madurez de Capacidad).

### Los 8 Principios Fundamentales de MSF
1. **Fomentar la comunicación abierta:** Flujo libre de información y avances documentados para evitar malentendidos y retrabajo.
2. **Trabajar para lograr una visión compartida:** Todo el equipo y el cliente tienen claras las metas desde la fase de Visualización.
3. **⭐ Potenciar a los miembros del equipo (Énfasis del profe):** Empoderar significa que el equipo acepta la responsabilidad y propiedad de su trabajo, comprometiéndose con fechas reales.
   * *Lo que explicó en pizarra:* Un buen equipo se potencia entre sí (si alguien se queda atrás o es nuevo, el equipo lo integra y lo hace bueno), a diferencia de un mal equipo donde todos trabajan desconectados y terminan rindiendo mal.
1. **Rendición de cuentas clara y responsabilidad compartida:** Todos responden por la calidad; el proyecto puede fallar por el error de una sola persona
2. **Concentrarse en el valor del negocio:** El valor real solo existe cuando la solución ya está operando en producción
3. **Manténgase ágil, espere un cambio:** Asumir que los requisitos cambiarán y prepararse para corregirlos en iteraciones.
4. **Invertir en calidad:** Pruebas unitarias y de integración en cada iteración.
5. **Aprender de todas las experiencias:** Compartir lo aprendido con otros equipos para identificar mejores prácticas.

> [!quote] 🗣️ Debate de Clase (Punto 4.1.1.8: Aprender de experiencias)
> El profe puso como ejemplo que **iPhone copiaba cosas de Samsung**. En la discusión salió la pregunta clave para nuestra carrera: *¿Es mal programador el que toma cosas ya vistas, las corrige y las mejora, o es mejor el que hace todo desde cero?*
> 
> **Mi conclusión personal:** Es una pregunta demasiado personal y difícil de responder en blanco y negro. Para mí, **el buen programador es el que cumple con lo que le piden (código y trabajo en equipo) y sabe arreglar las cosas cuando fallan**.

### El Modelo de Equipo de MSF ("Equipos de Pares")
MSF rompe con la jerarquía rígida de arriba hacia abajo y propone una **organización horizontal**, donde todos los roles tienen la misma voz en decisiones críticas y se conectan a través de la **Comunicación** en el centro:
* **Gerencia del Proyecto**
* **Gerencia del Producto**
* **Desarrollo**
* **Pruebas**
* **Puesta en Operación**

---

## 🚀 2. Scrum UNO: El Arte de la Historia de Usuario

> [!warning] ⚠️ ¡REPASAR ESTO! PERDÍ LA ATENCIÓN
> Esta parte se vio al final de la clase y no le presté mucha atención. Leer con calma antes de la prueba.

**Idea central:** Las Historias de Usuario (HU) son de **personas reales**, no de sistemas ni de bases de datos. Si el protagonista es "el sistema" o un "usuario genérico", la historia nace muerta. *(Caso de estudio del PPT: **María**, encargada de almacén que quiere dejar de anotar todo en un cuaderno de papel)*[cite: 165].

### Los 8 Pasos para crear una Historia de Usuario

1. **Paso 1 - La Radiografía del Problema (Ficha de Necesidad):**
   * **Quién:** Rol concreto (María, encargada de almacén).
   * **Necesidad:** Qué problema tiene hoy (anotar materiales, cantidad y precio).
   * **Para Qué:** Beneficio real (que cuadre el inventario sin usar cuaderno). *¡Cero palabras técnicas!*[cite: 166]

2. **⭐ Paso 2 - La Anatomía de la Frase (MUY IMPORTANTE EN CLASE):**
   Estructura obligatoria:
   > **[COMO]** encargada de almacén, **[QUIERO]** registrar los materiales que recibo del proveedor con su cantidad y precio, **[PARA]** que el inventario y el gasto de la tienda queden al día sin depender del cuaderno.
   
   **Las 4 Reglas de Oro:**
   * **Una sola acción:** Si hay una "y" (*registrar y editar*), se divide en dos historias.
   * **El QUÉ, no el CÓMO:** Prohibido hablar de diseño o tecnología ("botón azul", "formulario").
   * **Beneficio real:** No ser circular (prohibido decir *"registrar para registrar"*).
   * **El idioma de María:** Si el cliente pregunta *"¿qué es un CRUD?"*, está mal escrita.

3. **Paso 3 - Criterios de Aceptación (Las Reglas del Juego):**
   Se responden estrictamente con **SÍ o NO** (nada de opiniones subjetivas como *"debe ser fácil"*). Cubren:
   * **Contenido:** Datos obligatorios.
   * **Validaciones:** Lo que el sistema NO debe dejar hacer (ej. cantidad mayor a 0).
   * **Confirmación:** Lo que el usuario ve tras guardar.
   * *Formato lógico:* **Dado que... / Cuando... / Entonces...

4. **Paso 4 - Señales de Alarma y Corte Vertical:**
   * **Señales de que la historia es muy grande:** Más de 8-10 criterios, palabras vagas (*"gestionar"*, *"módulo"*), varias pantallas o conectores como *"y además"*.
   * **Regla del Corte:** Nunca hacer **Corte Horizontal** (entregar solo la Base de Datos o solo la Pantalla, porque María no puede hacer nada con eso). Siempre hacer **Corte Vertical** (un pedazo pequeño pero completo de principio a fin que ya aporte valor real).

5. **Paso 5 - El Filtro I.N.V.E.S.T. (Control de Calidad):**
   * **I**ndependiente (funciona sola).
   * **N**egociable (dice el QUÉ, deja libre el CÓMO).
   * **V**aliosa (aporta valor real; si falla aquí, se descarta).
   * **E**stimable (hay datos suficientes; si falla aquí, faltan preguntas).
   * **S**mall / Pequeña (se termina en pocos días).
   * **T**esteable (criterios medibles de Sí/No).

6. **Paso 6 - Estimación (6A) y Priorización (6B):**
   * **Pesaje Relativo (6A):** No se estima en horas, se compara esfuerzo usando la **Escala Fibonacci** (`1, 2, 3, 5, 8`). Lo que aumenta los puntos son la incertidumbre y los casos excepcionales, no las líneas de código.
   * **Matriz de Orden (6B):** Cruza **Valor de Negocio vs. Esfuerzo**. Primero se hace lo de alto valor y poco esfuerzo (lo que más "duele" hoy, ej. Registrar y Corregir); lo caro y poco urgente (ej. Foto de factura) se deja para después.

7. **Paso 7 - La Conversación (Cerrar Brechas):**
   Nunca inventar respuestas (es el error más caro). Las dudas se preguntan al cliente y lo acordado se escribe en la tarjeta como **Nuevo Criterio**, **Nota de Alcance** (qué queda fuera) u **Otra Historia**.

8. **Paso 8 - La Prueba de la Realidad (Cierre):**
   Se prueba con datos reales (no con `test1`). **La prueba reina:** Que María pueda usar el sistema sola de principio a fin. *Si hay que explicarle cómo usarlo, la historia no está terminada*
