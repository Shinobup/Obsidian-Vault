##### 📅 07/11/2026 - Metodología de Desarrollo de Software: Clase 7 (Aplicaciones Cascada, IA y Pauta de Prueba)

## 🤖 Pruebas en vivo con IA (Gemini) y Precisión Técnica

El profe Iván utilizó Gemini en el navegador para demostrar cómo consultar y estructurar requerimientos y validar conceptos técnicos de bases de datos:

### 1. Ejemplos cotidianos: Funcionales vs. No Funcionales
- **🚗 Ejemplo del Automóvil:**
	- **Requisitos Funcionales (Qué hace):** Que el vehículo arranque, tenga motor funcional, avance, frene y doble correctamente.
	- **Requisitos No Funcionales (Rendimiento / Atributos de calidad):** Que acelere de ==0 a 100 km/h en 1 segundo== (Performance/Velocidad), nivel de seguridad o consumo de combustible.
- **💬 Ejemplo de WhatsApp:**
	- **Requisitos Funcionales:** Enviar mensajes de texto, mandar audios, crear y gestionar grupos.
	- **Requisitos No Funcionales:** Que los mensajes lleguen en milisegundos, cifrado de extremo a extremo (Seguridad) y soporte para millones de usuarios conectados al mismo tiempo.

### 2. Precisión en Bases de Datos: ¿RUT o RUN? (Captura de clase)
Aunque en el día a día en Chile usamos "RUT" para todo, al modelar bases de datos y sistemas existe una distinción legal e informática clave:
- **RUN (Rol Único Nacional):** Es el identificador único de todas las **personas naturales** (chilenos y extranjeros residentes), otorgado por el **Registro Civil** e impreso en la cédula de identidad (`CI`).
- **RUT (Rol Único Tributario):** Es el identificador de los **contribuyentes** ante el **Servicio de Impuestos Internos (SII)** para efectos tributarios. Lo usan las personas jurídicas (empresas, fundaciones) y personas naturales que inician actividades económicas.
- **Origen del campo `ID` en tablas:** En las bases de datos se suele usar un `ID` numérico autoincremental como llave primaria (*Primary Key*) interna más allá del RUN/RUT para optimizar las búsquedas e indexaciones sin exponer datos personales en las relaciones entre tablas.

---

## 🏗️ Ejemplos de Planeación en [[Modelo Cascada]] (PDF Cascada 6)

### 1. Software de Desarrollo Multimedia (POO - Topologías de Red)
1. **Análisis de requisitos:** Aplicación donde el usuario selecciona especificaciones y tipo de topología de red. Requiere una plantilla principal con dos menús: *"Archivo"* (submenú con ayuda) y *"Contenido"* (toda la información del programa).
2. **Diseño del sistema:** Elaboración de formularios y ventanas usando Programación Orientada a Objetos (POO).
3. **Diseño del programa:** Elaboración de los módulos y contenidos internos.
4. **Codificación:** Creación de sentencias y rutinas en lenguaje POO.
5. **Pruebas:** Análisis exhaustivo de las tareas del software corrigiendo errores en las topologías de red.
6. **Implantación:** Instalación y verificación en diferentes sistemas operativos.
7. **Mantenimiento:** Correcciones post-lanzamiento y documentación completa del software.

### 2. Analogía: Proyecto de Comida en un Restaurante
1. **Requisitos:** Pedido del cliente según el menú con sus especificaciones.
2. **Diseño:** Receta cuidando las especificaciones del cliente.
3. **Desarrollo (Implementación):** Preparación del plato en cocina.
4. **Pruebas:** Aceptación y degustación del chef principal antes de salir de la cocina.
5. **Implantación:** Servir el platillo en la mesa.
6. **Evaluación (Mantenimiento):** Calificación del platillo y del servicio por parte del cliente.

---

## 🏛️ Caso Completo en Cascada: Sistema de Recaudación de Patentes

Este proyecto sigue las 5 fases clásicas (*Especificación de requerimientos $\rightarrow$ Diseño $\rightarrow$ Implementación $\rightarrow$ Pruebas $\rightarrow$ Mantenimiento*):

### 📋 1. Análisis de Requerimientos y Flujo
El sistema interactúa con dos actores principales (**Administrador** y **Recaudador**):
- **Flujo del Administrador:** Registrar/Modificar/Eliminar Usuarios $\rightarrow$ Generar permisos de usuario $\rightarrow$ Registrar/Modificar/Eliminar Contribuyentes $\rightarrow$ Registrar/Modificar/Eliminar montos de Patentes $\rightarrow$ Registrar/Modificar/Eliminar Patentes $\rightarrow$ Imprimir comprobante $\rightarrow$ Visualizar reportes.
- **Flujo del Recaudador:** Ingreso al Sistema $\rightarrow$ Visualizar patentes generadas $\rightarrow$ Cobro de patentes $\rightarrow$ Imprimir comprobante $\rightarrow$ Visualizar reportes.

### ⚙️ 2. Requisitos Funcionales (RF)
| Requisito | Descripción |
| :--- | :--- |
| **Crear usuarios** | Permitir crear cuentas con nombre, apellido, teléfono, cédula, usuario y contraseña, además de guardar, actualizar y eliminar ([[CRUD]]). |
| **Asignar permisos de usuario** | Habilitar ciertos módulos del sistema según el usuario registrado. |
| **Crear tipo de contribuyentes** | Crear categorías como personas naturales, civiles, asociaciones, etc. |
| **Crear contribuyentes** | Registrar a cada contribuyente con negocio sujeto a pago de patente anual (guardar, actualizar y eliminar). |
| **Crear patentes** | Crear la patente respectiva por cada contribuyente registrado (guardar, actualizar y eliminar). |
| **Generar pagos por patentes** | Generar automáticamente la carta de pago anual de cada patente registrada. |
| **Visualizar deuda de patente** | Mostrar la cantidad de deuda actual de cada contribuyente al momento de la consulta. |
| **Imprimir comprobantes** | Generar e imprimir el comprobante una vez cancelado el valor de la patente. |
| **Visualizar reportes** | Mostrar reportes de valores recaudados y valores por acreditar durante el año en curso. |

### 🛡️ 3. Requisitos No Funcionales (RNF)
- **Usabilidad:** Fácil de utilizar, aprender, entender y atractivo para el usuario.
- **Funcionalidad:** Responder correctamente a las peticiones solicitadas según el caso.
- **Rendimiento:** Responder a las peticiones en el menor tiempo posible.
- **Seguridad:** Salvaguardar la información mediante un sistema de *logueo* que garantice acceso solo a usuarios autorizados.
- **Disponibilidad:** Permitir el acceso **24/7 todos los días del año**.

### 📊 4. Diseño: [[Casos de Uso]], Vista Física y Base de Datos
- **Diagramas de [[Casos de Uso]]:**
	- **Relación general:** El *Recaudador* (`+Cobra` patente) depende (`+Depende`) del *Administrador* (`+Genera` patente).
	- **Casos del Recaudador (4 óvalos):** *Ingreso al sistema, Visualiza las patentes generadas, Recauda patentes, Imprime comprobante de pagos*.
	- **Casos del Administrador (11 óvalos):** *Registra perfiles de usuario, Registra usuario, Registra tipo de contribuyente, Registra contribuyentes, Registra Ordenanza municipal, Genera patentes, Asigna permiso de usuarios, Asigna parámetros generales, Visualiza reportes, Recauda patentes, Imprime comprobantes de pago*.
- **Vista Física (Arquitectura):** `Usuarios (Terminales)` $\leftrightarrow$ `Base de datos` $\leftrightarrow$ `Servidor web`.
- **Diagrama de Base de Datos (Modelo Relacional):** Compuesto por 12 tablas conectadas por llaves foráneas (`INT(11)`): `usuario`, `tipo_usuario`, `menu_usuario`, `menu`, `modulo`, `tipo_modulo`, `contribuyente`, `tipo_contribuyente`, `patente_c`, `tipo_negocio`, `pago_patente`, `ordenanza`, `parroquia` y `configuracion`.

---

## 🎯 Pauta de la Prueba (Próxima Semana) - Basada en `Prototipo Dos`

El profe Iván repasó el **Caso de la Feria de Subastas (`Prototipo Dos.pdf`)** paso a paso para dejar claro **qué va a evaluar en la prueba de la próxima semana y por qué**:

1. **Paso 1 - Reescritura del caso:** Evaluará que tomes el problema y lo redactes de forma ordenada y sin ambigüedades, marcando los verbos clave.
2. **Paso 2 - Nombre del sistema:** Debe ser preciso y englobar todo el alcance (ej. *Sistema para la Gestión de una Feria de Subastas*).
3. **Paso 3 - Lista de verbos y contexto:** Enumerar **todos** los verbos que aparecen en tu reescritura junto a su contexto directo en una tabla.
4. **Paso 4 - Definición de Requerimientos Funcionales (RF):** 
   - **¿Qué evalúa el profe aquí?** Tu criterio de ingeniería para **filtrar**: descartar verbos generales que no son funciones del software (como *"Desarrollar sistema"* o *"Gestionar feria"*) y desglosar acciones compuestas en requerimientos atómicos (del 1 al 13).
5. **Paso 5 - Agrupación de RF (Subsistemas):** Como saldrán más de 5 RF, el profe evaluará que los agrupes con lógica de negocio en **3 a 5 bloques coherentes** (ej. *1. Acceder y registrar, 2. Consultar, 3. Administrar artículos, 4. Realizar ofertas y finalizar*).
6. **Paso 6 - Cuadro de Responsabilidad:** Asignar qué **Actor** ejecuta cada RF.
   - **Criterio clave de evaluación:** Distinguir bien qué hace el humano (*Comprador, Vendedor, Observador*) y qué hace automáticamente el **`Sistema`** (ej. *Registrar oferta, Publicar, Finalizar subasta, Adjudicar*).
7. **Paso 7 - Diagrama General y Diagramas Desagregados ([[UML]]):**
   - Primero el dibujo macro con los grupos del Paso 5, y luego un diagrama individual por cada Subsistema mostrando sus óvalos internos (RF) conectados a los actores exactamente igual que en el Cuadro de Responsabilidad.
8. **Paso 8 - Tablas de Especificación de [[Casos de Uso]]:**
   - Documentar las fichas técnicas cuidando que las **Precondiciones**, **Postcondiciones**, el **Escenario Principal** (paso a paso entre Actor y Sistema) y las **Excepciones** (qué hace el sistema si algo falla o falta un dato) tengan total coherencia con los pasos anteriores.