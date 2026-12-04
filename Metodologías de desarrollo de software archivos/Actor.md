# 👤 Actor (UML)

> [!abstract] Definición
> Rol **externo** que interactúa con el sistema para lograr un objetivo. No es una persona concreta: es el **papel** que cumple (Cliente, Cajero, Administrador, sistema externo).

## 🎭 Tipos

* **Actor primario:** inicia el [[Casos de Uso]] y recibe el valor.
* **Actor secundario:** participa o es consultado (ej. pasarela de pago, servicio de correo).

## ✏️ Cómo identificarlo

1. ¿Quién usa el sistema directamente?
2. ¿Quién recibe su resultado?
3. ¿Qué sistemas externos se conectan?
4. ¿Quién mantiene o administra la información?

Se dibuja como "monito" fuera del rectángulo del sistema, en el diagrama de [[Casos de Uso]].

> [!warning] Errores comunes
> * **"El sistema" no es un actor:** siempre está fuera del límite.
> * **"Usuario" genérico** no sirve: hay que nombrar el rol real (Encargada de almacén, Vendedor, Cliente).

---
**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 5]] · [[Metodología de desarrollo de software Clase 6]] · [[Casos de Uso]] · [[UML]] · [[Requerimientos Funcionales]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 6]]
> **Metodología:** [[Metodología de desarrollo de software Clase 5]] · [[Metodología de desarrollo de software Clase 6]] · [[Metodología de desarrollo de software Clase 8]] · [[Metodología de desarrollo de software Clase 12]]
