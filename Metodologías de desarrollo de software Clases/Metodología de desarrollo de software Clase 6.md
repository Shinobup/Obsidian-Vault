##### 📅 03/11/2026 - Metodología de Desarrollo de Software: Clase 6 (Taller Práctico para Prueba)

**Objetivo de la clase:** Desarrollo completo de dos prototipos reales aplicando la metodología de pasos del Profe Iván para llegar desde un caso escrito hasta los diagramas de [[Casos de Uso]] en [[UML]] y sus tablas de especificación detallada. ***(Material clave de referencia para la evaluación)***.

---

## 🎯 "Torpedo" de Patrones para la Prueba (Es un chiste profe jajaja)

Al analizar cómo están resueltos ambos prototipos, estas son las reglas exactas que debemos aplicar en la prueba en cada paso:

1. **El filtro del Paso 3 al Paso 4 (De Verbos a Requerimientos Funcionales):**
   - **¡OJO EN LA PRUEBA!** No todos los verbos del texto pasan a ser Requerimientos Funcionales (RF).
   - **En el Caso 1 (Teléfono):** Se eliminaron los verbos *"1. Encender (aparato electrónico)"* y *"2. Comprobar (conexión a internet)"* porque son acciones físicas previas del usuario fuera del software. En cambio, *"Ingresar (credenciales)"* se transformó al nombre técnico **"Iniciar sesión"**.
   - **En el Caso 2 (Subastas):** Se eliminaron *"1. Desarrollar (sistema)"*, *"2. Gestionar (feria)"* y *"4. Participar"* porque describen el objetivo general del proyecto, no acciones dentro del programa. Además, se **desglosaron** acciones implícitas: de *"ingresar y publicar"* salieron 3 RF distintos (*Ingresar dato*, *Registrar artículo* y *Publicar artículo*), y del cierre nació el RF 13 (*Dejar artículo sin adjudicar*).
2. **El "Sistema" como Actor Responsable (Paso 6):**
   - Cuando una acción es un proceso interno o automático (ej. *Validar transacción, Procesar pago, Registrar oferta, Finalizar subasta, Adjudicar artículo*), el responsable en el cuadro y en el dibujo no es el humano, sino el **Sistema** (o *Sistema de pago* / *Compañía*).
3. **Agrupación en Subsistemas (Paso 5 y 7):**
   - Ambos casos tenían 13 y 14 RF. Como superan los 5, se agruparon en **4 o 5 macro-procesos** para el Diagrama General, y luego se hizo un diagrama desagregado (Subsistema) por cada grupo.
4. **Plantilla de Especificación Detallada (Paso Final):**
   - Se debe hacer **una tabla individual por cada Requerimiento Funcional** (13 tablas en Subastas, 15 en Cuenta Telefónica) usando siempre los mismos 8 campos: *Nombre, Descripción, Actor principal, Actor secundario, Precondición, Postcondición, Escenario principal (pasos numerados) y Escenario secundario/excepciones (qué pasa si hay error)*.

---

## 📱 Ejemplo 1: Sistema de Pago de Cuenta Telefónica por Página Web

### 📎 Documento original incrustado
![[Prototipo UNO.pdf]]

### 1.1) Reescritura del Caso
Para pagar la cuenta de un teléfono móvil por página web, el cliente debe encender su aparato electrónico (computador, tablet o celular) y comprobar que tenga conexión a internet. Luego debe acceder a la página web de la compañía telefónica e ingresar a su cuenta. Si el sistema lo solicita, el cliente debe ingresar su identificación (RUT y contraseña). Después debe ubicar la sección de pagos y consultar el saldo pendiente de la cuenta telefónica. A continuación, debe elegir el método de pago disponible (ej. tarjeta de débito o crédito) e ingresar los datos solicitados. El cliente debe confirmar y realizar el pago. El sistema valida la transacción e informa si fue aprobada o rechazada. Si el pago es aprobado, el sistema registra la operación y envía el comprobante al correo electrónico registrado. Finalmente, el cliente puede guardar el comprobante en su dispositivo. Si ocurre un error, el sistema debe informar el motivo y permitir que el cliente reintente o seleccione otro método de pago.

### 1.2) Nombre del Sistema
**`Sistema de pago de cuenta telefónica por página web`**

### 1.3) Lista de Verbos (16 detectados)
1. **Encender** (Aparato electrónico) ❌ *(Se descarta en RF)*
2. **Comprobar** (Conexión a internet) ❌ *(Se descarta en RF)*
3. **Acceder** (Página web de la compañía)
4. **Ingresar** (Credenciales o identificación)
5. **Ubicar** (Sección de pagos)
6. **Consultar** (Saldo pendiente)
7. **Elegir** (Método de pago)
8. **Ingresar** (Datos del medio de pago)
9. **Confirmar** (Pago de la cuenta)
10. **Realizar** (Pago correspondiente)
11. **Validar** (Resultado de la transacción)
12. **Registrar** (Pago aprobado)
13. **Enviar** (Comprobante por correo)
14. **Guardar** (Comprobante en el dispositivo)
15. **Informar** (Error o rechazo del pago)
16. **Reintentar** (Pago o selección de otro método)

### 1.4, 1.5 y 1.6) Matriz Unificada: RF, Agrupación (Subsistemas) y Responsables
*(Resumen de las tablas 1.4, 1.5 y 1.6 para lectura rápida en la prueba)*:

| Grupo (Subsistema) | N.° RF | Requerimiento Funcional (RF) | Contexto | Responsable (Actor) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Acceder al sistema** | 1 | Acceder a la página web | Portal de la compañía | Cliente |
| **1. Acceder al sistema** | 2 | Iniciar sesión | Credenciales del cliente | Cliente / Sistema |
| **2. Consultar cuenta** | 3 | Consultar cuenta | Información de la cuenta | Cliente |
| **2. Consultar cuenta** | 4 | Consultar saldo pendiente | Monto adeudado | Cliente / Sistema |
| **3. Realizar pago** | 5 | Seleccionar método de pago | Medio disponible | Cliente |
| **3. Realizar pago** | 6 | Ingresar datos de pago | Datos solicitados | Cliente |
| **3. Realizar pago** | 7 | Confirmar pago | Autorización de la operación | Cliente |
| **3. Realizar pago** | 8 | Procesar pago | Ejecución de la transacción | Sistema de pago |
| **3. Realizar pago** | 9 | Validar transacción | Aprobación o rechazo | Sistema de pago |
| **3. Realizar pago** | 10 | Registrar pago | Actualizar la cuenta | La compañía (Sistema) |
| **4. Obtener comprobante** | 11 | Enviar comprobante | Correo electrónico registrado | La compañía |
| **4. Obtener comprobante** | 12 | Guardar comprobante | Copia en el dispositivo | Cliente |
| **5. Gestionar errores** | 13 | Informar error | Motivo de rechazo o falla | La compañía |
| **5. Gestionar errores** | 14 | Reintentar pago | Nuevo intento o cambio de medio | Cliente |

### 1.7) Estructura de los Diagramas UML (Ver dibujos en páginas 3 a 5 del PDF)
- **Diagrama General:** Caja principal con los **5 óvalos de los Grupos** conectados a *Cliente*, *Compañía*, *Sistema* y *Sistema de pago*.
- **5 Diagramas Desagregados (Subsistemas):** Un recuadro por cada grupo mostrando adentro sus óvalos individuales (RF) y los actores que participan en ese grupo.

---

## 🔨 Ejemplo 2: Sistema para la Gestión de una Feria de Subastas

### 📎 Documento original incrustado
![[Prototipo Dos.pdf]]

### 1) Reescritura del Caso
Se desea desarrollar un sistema informático para gestionar una feria de subastas donde las personas puedan acceder mediante terminales y participar como compradores, vendedores u observadores. Los compradores y vendedores deberán registrarse en el sistema. Los vendedores podrán ingresar y publicar artículos mediante un formulario, y modificarlos únicamente si aún no han recibido ofertas. Los compradores podrán realizar ofertas por los artículos disponibles, las cuales se deben registrar en el sistema. Al finalizar la subasta, el artículo será adjudicado al comprador con la oferta ganadora si ha recibido ofertas. En caso contrario, quedará sin adjudicar. Los observadores podrán consultar el listado de artículos y revisar sus descripciones y ofertas.

### 2) Nombre del Sistema
**`Sistema para la Gestión de una Feria de Subastas`**

### 3) Lista de Verbos (15 detectados)
1. **Desarrollar** (Sistema informático) ❌ *(Se descarta en RF)*
2. **Gestionar** (Feria de subastas) ❌ *(Se descarta en RF)*
3. **Acceder** (Sistema mediante terminales)
4. **Participar** (Compradores, vendedores y observadores) ❌ *(Se descarta en RF)*
5. **Registrarse** (Compradores y vendedores)
6. **Ingresar** (Artículos mediante formulario)
7. **Publicar** (Artículo en la subasta)
8. **Modificar** (Artículo sin oferta)
9. **Recibir** (Oferta por artículo)
10. **Realizar** (Oferta por artículo disponible)
11. **Registrar** (Ofertas en el sistema)
12. **Finalizar** (Subasta)
13. **Adjudicar** (Artículo al comprador ganador)
14. **Consultar** (Listado de artículos)
15. **Revisar** (Descripciones y ofertas)

### 4, 5 y 6) Matriz Unificada: RF, Agrupación (Subsistemas) y Responsables

| Grupo (Subsistema) | N.° RF | Requerimiento Funcional (RF) | Contexto | Responsable (Actor) |
| :--- | :---: | :--- | :--- | :--- |
| **1. Acceder y registrar participante** | 1 | Acceder al sistema | Terminales de la feria | Comprador / Vendedor |
| **1. Acceder y registrar participante** | 2 | Registrar participantes | Comprador o vendedor | Comprador / Vendedor |
| **2. Consultar artículos** | 3 | Consultar artículos | Listado de artículos | Observador |
| **2. Consultar artículos** | 4 | Revisar información del artículo | Descripción y ofertas | Observador |
| **3. Registrar y administrar artículos** | 5 | Ingresar dato del artículo | Formulario del vendedor | Vendedor |
| **3. Registrar y administrar artículos** | 6 | Registrar artículo | Artículo ofrecido | Sistema |
| **3. Registrar y administrar artículos** | 7 | Publicar artículo | Artículo disponible para ofertas | Sistema |
| **3. Registrar y administrar artículos** | 8 | Modificar artículo | Artículo que no ha recibido ofertas | Vendedor |
| **4. Realizar ofertas y finalizar subasta** | 9 | Realizar oferta | Artículo disponible | Comprador |
| **4. Realizar ofertas y finalizar subasta** | 10 | Registrar oferta | Oferta realizada por un comprador | Sistema |
| **4. Realizar ofertas y finalizar subasta** | 11 | Finalizar subasta | Cierre de recepción de ofertas | Sistema |
| **4. Realizar ofertas y finalizar subasta** | 12 | Adjudicar artículo | Comprador con la oferta ganadora | Sistema |
| **4. Realizar ofertas y finalizar subasta** | 13 | Dejar artículo sin adjudicar | Artículo sin oferta | Sistema |

---

## 📋 Modelo de Ficha de Especificación Detallada (Para copiar en la prueba)

En ambos PDFs, el último paso consiste en hacer esta ficha para **cada uno** de los Requerimientos Funcionales. Aquí quedan 2 ejemplos modelo (uno de usuario y uno automático del sistema) como guía de redacción:

### Ejemplo A: Acción de Usuario (RF 8 - Modificar artículo)
| Campo | Especificación |
| :--- | :--- |
| **Nombre del caso de uso** | Modificar artículo |
| **Descripción** | Permite modificar un artículo sin ofertas. |
| **Actor principal** | Vendedor |
| **Actor secundario** | Sistema |
| **Precondición** | El artículo pertenece al vendedor. |
| **Postcondición** | Los datos quedan actualizados si es válido. |
| **Escenario principal** | 1. El vendedor selecciona su artículo.<br>2. El sistema verifica que no tenga ofertas.<br>3. El vendedor modifica los datos.<br>4. El sistema valida y guarda los cambios.<br>5. El sistema confirma la modificación. |
| **Escenario secundario / excepciones** | • Si ya recibió ofertas, el sistema rechaza los cambios. |

### Ejemplo B: Acción del Sistema (RF 12 - Adjudicar artículo)
| Campo | Especificación |
| :--- | :--- |
| **Nombre del caso de uso** | Adjudicar artículo |
| **Descripción** | Permite asignar el artículo al comprador con la mejor oferta. |
| **Actor principal** | Sistema |
| **Actor secundario** | Comprador ganador |
| **Precondición** | La subasta finalizó y existe al menos una oferta. |
| **Postcondición** | El artículo queda adjudicado. |
| **Escenario principal** | 1. El sistema consulta las ofertas.<br>2. Determina la oferta ganadora.<br>3. Identifica al comprador.<br>4. Registra la adjudicación.<br>5. Informa el resultado. |
| **Escenario secundario / excepciones** | • Si no puede determinarse la oferta ganadora, el sistema informa el error. |