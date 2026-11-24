# 📅 Súper Resumen: Metodología de Desarrollo de Software (Profe Iván Ayala)

**Objetivo General:** Comprender los modelos de ciclo de vida del software (Cascada vs. Iterativo/Incremental), el levantamiento de requerimientos y el diseño centrado en la arquitectura mediante el proceso RUP.

---

## 🌳 1. Fundamentos y el Modelo en Cascada
* **El Síndrome del "Árbol":** La brecha de expectativas. Lo que el cliente explica, lo que el analista entiende y lo que el programador construye suelen ser cosas totalmente distintas. La metodología existe para alinear esto.
* **Modelo en Cascada (Waterfall):** Enfoque tradicional y lineal. Las fases (1 al 6) deben terminarse por completo antes de pasar a la siguiente. 
  1. Requisitos.
  2. Diseño.
  3. Implementación (Codificación).
  4. Pruebas (Verificación y Validación - V&V).
  5. Despliegue.
  6. Mantenimiento (La fase más larga y costosa).
* **Caso Práctico evaluado ("Prototipo 2 - Subasta"):** Aplicamos estos conceptos levantando los requerimientos funcionales, diseñando los Casos de Uso (UCs) y diagramando el sistema para una plataforma de subastas.

---

## 🎯 2. La Regla de Oro: El Cliente y los RF (Clase 5)
La clave absoluta de toda metodología es el **Cliente** y la captura de sus **Requerimientos Funcionales (RF)**. Si una metodología no deja perfectamente claro cómo capturar y documentar estos requerimientos, no sirve de nada, porque el software jamás resolverá el problema real.

---

## 🔄 3. El Método RUP (Rational Unified Process) (Clases 5 y 6)
> 💡 **Dato Rosa:** IBM (dueños de Rational) posicionó a RUP como una metodología *top* a nivel mundial. Es el **punto de inflexión** entre lo Tradicional (exige mucha documentación y UML) y lo Ágil (usa prototipos y retroalimentación constante del cliente).

RUP es un proceso **Iterativo e Incremental**. No espera al final para entregar algo (como Cascada), sino que divide el trabajo en mini-proyectos. El primer incremento es un "prototipo fundamental" funcional, y los siguientes añaden características según lo que el cliente evalúa.

### Las 4 Fases de RUP:
1. **Inicio (Objetivos y Alcance):** Se define el ámbito, se modela el negocio y se levantan los Casos de Uso principales. Termina cuando hay acuerdo en costos, tiempos y alcance.
2. **Elaboración (Arquitectura):** Se analiza el problema, se documenta el 80% de los Casos de Uso y se crea un prototipo arquitectónico para eliminar los riesgos más grandes.
3. **Construcción (Desarrollo funcional):** Se programa y completa el producto (software, manuales y pruebas). Termina cuando el sistema es estable para usarse.
4. **Transición (Depurar y Entregar):** Etapa "beta". El usuario ya usa el software, mientras el equipo corrige errores menores y extiende funcionalidades hasta el lanzamiento oficial.

### El Rol de UML y los Casos de Uso
RUP es dirigido por Casos de Uso (ej. Sistema ATM: actores "Cliente/Banco" interactúan con "Giro/Depósito"). UML traduce los RF a diagramas (Secuencia, Clases, Estado) para los programadores.
* ⚠️ **La advertencia del profe:** "UML es un lenguaje de modelado. Puedes crear modelos maravillosos, pero si el sistema no se desarrolla, no tiene sentido crearlos."

---

## 🏗️ 4. Arquitectura y el Modelo 4+1 Vistas (Clases 7 y 8)
La Arquitectura organiza las partes más relevantes del sistema para que todos los involucrados tengan una visión común. Como un cliente no entiende de código y un programador no hace marketing, Philippe Kruchten inventó el **Modelo 4+1 Vistas**:

* **👁️ 1. Vista Lógica (El "Qué hace"):** 
  * **Para quién:** Usuarios finales.
  * **Qué muestra:** Funcionalidad del sistema. (Diagramas: Clase, Comunicación, Secuencia).
* **💻 2. Vista de Desarrollo (El "Cómo se arma"):** 
  * **Para quién:** Programadores.
  * **Qué muestra:** Administración del código e implementación. (Diagramas: Componentes, Paquetes).
* **⚙️ 3. Vista de Proceso (El "Cómo se mueve"):** 
  * **Para quién:** Integradores.
  * **Qué muestra:** Comportamiento dinámico, rendimiento y escalabilidad. (Diagramas: Actividad).
* **🔌 4. Vista Física (El "Dónde vive"):** 
  * **Para quién:** Ingenieros de sistemas / Redes.
  * **Qué muestra:** Topología de hardware y despliegue. (Diagramas: Despliegue).
* **🎬 +1. Escenarios (El "Pegamento"):** 
  * **Para quién:** Para todos.
  * **Qué muestra:** Los Casos de Uso. Valida y une todas las demás vistas mostrando cómo funciona todo en la vida real.

*(Nota sobre la Clase 8: Se dio un vistazo rápido, pero no introdujo materia nueva evaluable. El foco está 100% en dominar RUP y el modelo 4+1).*