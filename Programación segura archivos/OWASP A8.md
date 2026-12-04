# 📦 OWASP A8: Deserialización Insegura

> [!abstract] Definición
> Categoría del [[OWASP Top 10]] (2017) en la que la aplicación recibe datos serializados y los **deserializa sin validar**, confiando en que vienen sanos. El atacante manipula el objeto y logra ejecutar código o alterar el comportamiento del sistema.

## 🧠 Qué es serializar y deserializar

* **Serializar:** convertir un objeto en un formato transportable (bytes, JSON, XML).
* **Deserializar:** reconstruir el objeto a partir de esos datos.

El problema aparece cuando el segundo paso se hace con datos que vienen de **fuera** y sin controles: el objeto reconstruido puede traer lógica maliciosa.

## 🧩 Causas

* **Deserialización sin validación:** se confía en la integridad de los datos recibidos.
* **Objetos deserializables peligrosos:** clases que, al reconstruirse, ejecutan código o acceden a recursos.

## ☕ Ejemplo (Java)

1. La app deserializa objetos que llegan por la red (cola de mensajes, cliente).
2. El atacante intercepta y **modifica** los datos serializados.
3. La app los deserializa **sin validar**.
4. El código malicioso se ejecuta en el contexto de la aplicación.

## 💥 Impacto
Ejecución de código no autorizado, compromiso de integridad y disponibilidad, acceso a recursos sensibles.

## 🛡️ Mitigación

* Validar y filtrar estrictamente antes de deserializar.
* Usar mecanismos de **deserialización segura** del lenguaje.
* Evitar deserializar datos no confiables (preferir formatos simples como JSON con validación de esquema).
* Limitar los privilegios del proceso que deserializa.

> [!warning] Regla
> **Nunca** deserialices datos de una fuente no confiable con mecanismos que puedan instanciar clases arbitrarias.

---
**Conexiones para el Grafo:** [[Programación segura Clase 15]] · [[OWASP]] · [[OWASP Top 10]] · [[OWASP A5]] · [[OWASP A6]] · [[Capital One]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 15]]
