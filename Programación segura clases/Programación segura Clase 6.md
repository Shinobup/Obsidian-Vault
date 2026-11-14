##### 📅 03/11/2026 - Programación Segura: Ingeniería Social, OWASP Top 10 y JSON

## 🧠 [[Ingeniería Social]]

- **Concepto:** Técnica de manipulación psicológica donde el atacante utiliza la **forma de comunicación** e interacción humana para provocar una reacción en la víctima (urgencia, miedo, confianza o curiosidad) y lograr que entregue datos confidenciales o accesos por su propia cuenta.
- **Enfoque:** A diferencia de un ataque puramente técnico al código, aquí se explota el **"factor humano"** (el eslabón más débil de la seguridad).
- **Recurso de clase:** [Artículo de IBM sobre Ingeniería Social](https://www.ibm.com/mx-es/think/topics/social-engineering)

---

## 🛡️ [[OWASP Top 10]]: Aplicabilidad en Programación Segura

El **[[OWASP Top 10]]** es un informe elaborado periódicamente por la comunidad *Open Web Application Security Project (OWASP)* que enumera las **diez vulnerabilidades más críticas y comunes en aplicaciones web**. 
- **Importancia:** Proporciona una guía de las principales amenazas a las que se enfrentan las aplicaciones web y cómo mitigarlas desde la escritura del código[cite: 100].

### 💉 1. Inyección (Injection)
Se refiere a la introducción de código malicioso o no válido dentro de una aplicación. 
- **¿Cómo prevenirla?** Los desarrolladores deben evitar y filtrar la entrada de datos no validados en las consultas de bases de datos, llamadas al sistema u otros lugares donde el código pueda ejecutarse[cite: 101].
- **⚠️ Caso de Estudio: TalkTalk (2015) - [[Inyección SQL]]**
	- **¿Qué pasó?** Esta importante compañía de telecomunicaciones del Reino Unido sufrió un ataque donde dos jóvenes británicos inyectaron comandos SQL maliciosos a través de campos de entrada no asegurados en su sitio web[cite: 101, 102].
	- **Impacto:** Expuso datos personales (nombres, direcciones, fechas de nacimiento, correos, teléfonos) de aproximadamente **160.000 personas**, el robo de credenciales bancarias de 16.000 víctimas y le costó a la empresa **77 millones de libras**[cite: 102].
	- **Referencia:** [Noticia en WeLiveSecurity](https://www.welivesecurity.com/la-es/2018/11/21/dos-britanicos-condenados-prision-ataque-compania-talktalk/)[cite: 101, 102].

### 🔑 2. Autenticación Rota (Broken Authentication)
La falta de una validación de identidad adecuada permite a los atacantes asumir y suplantar identidades de usuarios legítimos[cite: 103].
- **¿Cómo prevenirla?** Implementar una autenticación sólida y segura, exigiendo contraseñas seguras y **autenticación de dos factores (2FA)**[cite: 103].
- **⚠️ Caso de Estudio: Facebook (Septiembre 2018)**
	- **¿Qué pasó?** Aproximadamente **50 millones de cuentas** se vieron afectadas debido a un fallo en la herramienta *"Ver como"* (que permite ver el perfil como si fueras otra persona)[cite: 103, 104].
	- **Impacto:** La vulnerabilidad permitía a los atacantes robar **tokens de acceso** (una llave digital que mantiene a los usuarios conectados a sus cuentas sin pedir contraseña en cada clic)[cite: 103].
	- **Referencia:** [Noticia en BBC Mundo](https://www.bbc.com/mundo/noticias-45685066)[cite: 104].

### 🔓 3. Exposición de Datos Sensibles (Sensitive Data Exposure)
Ocurre cuando los datos confidenciales se exponen sin protección y pueden ser accedidos por atacantes[cite: 105].
- **¿Cómo prevenirla?** La programación segura implica **cifrar (encriptar)** los datos sensibles y restringir estrictamente el acceso a ellos[cite: 105].
- **⚠️ Caso de Estudio: Equifax (Septiembre 2017)**
	- **¿Qué pasó?** Una de las principales agencias de informes de crédito de EE. UU. fue hackeada cuando los atacantes explotaron una vulnerabilidad en un entorno *open source* llamado **Apache Struts** que utilizaban en su plataforma web de disputas[cite: 105, 106].
	- **Impacto:** Divulgación no autorizada de información crítica e identificable (PII: nombres, direcciones, fechas de nacimiento) de entre **140 y 147 millones de personas** por falta de medidas de protección adecuadas[cite: 105, 106].
	- **Referencia:** [Caso de estudio en Magazcitum](https://www.magazcitum.com.mx/index.php/archivos/5222)[cite: 106].

### 📄 4. XML External Entities ([[XXE]])
Las aplicaciones pueden ser vulnerables a ataques XXE si procesan documentos **XML** no confiables.
- **¿Cómo prevenirla?** Validar y restringir las entradas XML para evitar esta vulnerabilidad[cite: 107].
- **⚠️ Caso de Estudio: Uber (2016)**
	- **¿Qué pasó?** Un punto de entrada en la plataforma aceptaba datos XML sin validación adecuada[cite: 107]. Mediante la manipulación del XML enviado, se insertó una referencia a una entidad externa que apuntaba a un archivo en el sistema, permitiendo la lectura y exfiltración de archivos del servidor[cite: 107].
	- **Impacto:** A finales de 2016 quedaron expuestos los datos personales de **57 millones de usuarios** (incluyendo 600.000 números de licencias de conducir en EE. UU.), incidente que Uber ocultó durante un año antes de reportarlo[cite: 108].
	- **Referencia:** [Noticia en CNN Español](https://cnnespanol.cnn.com/2017/11/22/uber-hackeo-2016-secreto-datos-usuarios-millones)[cite: 108].

### 🚧 5. Control de Acceso Roto (Broken Access Control)
Permite a los atacantes acceder a recursos privados a los que no deberían tener acceso[cite: 109].
- **¿Cómo prevenirla?** Implementar controles de acceso adecuados y **verificar la autorización en cada solicitud**[cite: 109].
- **⚠️ Caso de Estudio: GitLab (2020)**
	- **¿Qué pasó?** Un error de configuración y lógica en la **API de GitLab** generó fallas en la implementación de los controles de acceso[cite: 109].
	- **Impacto:** Permitía a usuarios sin los permisos adecuados acceder a proyectos privados y visualizar información confidencial como código fuente y archivos de proyectos[cite: 109].

### ⚙️ 6. Configuración de Seguridad Incorrecta (Security Misconfiguration)
La configuración incorrecta de la seguridad puede exponer vulnerabilidades críticas[cite: 110].
- **¿Cómo prevenirla?** Asegurarse de que las configuraciones sean **seguras por defecto** y minimizar la información de depuración (*debug*) expuesta[cite: 110].
- **⚠️ Caso de Estudio: Accenture (2017 y 2021)**
	- **Exposición en la nube (2017):** Una de las mayores empresas de consultoría del mundo dejó expuestos **cuatro servidores en la nube de AWS** (Amazon Web Services) sin configuración de seguridad[cite: 110]. Contenían contraseñas, claves de acceso a la API, datos de clientes y documentación interna[cite: 110].
	- **Ataque de Ransomware LockBit 2.0 (Agosto 2021):** Posteriormente, la consultora fue víctima de ransomware donde los actores de amenazas aseguraron haber robado **6 TB de información** y solicitaron un rescate por **50 millones de dólares**[cite: 111].
	- **Referencia:** [Noticia en WeLiveSecurity](https://www.welivesecurity.com/la-es/2021/08/12/accenture-es-victima-de-ataque-del-ransomware-lockbit-2-0/)[cite: 111].

### 🌐 7. Cross-Site Scripting ([[XSS]])
Los ataques XSS permiten a los atacantes ejecutar código (scripts) directamente en el navegador de un usuario[cite: 112].
- **¿Cómo prevenirla?** Validar y **escapar correctamente** los datos que se muestran en la interfaz de usuario[cite: 112].
- **⚠️ Caso de Estudio: Twitter (2011) - XSS Persistente**
	- **¿Qué pasó?** Un atacante aprovechó una vulnerabilidad en el acortador de URLs propio de Twitter para inyectar código malicioso en los perfiles de los usuarios.
	- **Impacto:** Al pasar el puntero del mouse por encima (*`onmouseover`*) de un tweet armado, se ejecutaba un script que mostraba letras gigantes, manchas de colores, abría ventanas emergentes maliciosas o hacía que el vínculo se **retwitteara automáticamente** a todos los contactos[cite: 113].
	- **Referencia:** [Artículo en Ontinet](https://ontinet.com/blog/protegerse-6/vulnerabilidad-xss-en-twitter-3942)[cite: 113].

### 📦 8. Deserialización Insegura (Insecure Deserialization)
Ocurre cuando una aplicación reconstruye datos serializados (como [[JSON]] o XML) sin validarlos, lo que puede llevar a ataques de **ejecución remota de código malicioso**[cite: 114].
- **¿Cómo prevenirla?** Usar bibliotecas seguras y **validar los datos antes de deserializarlos**[cite: 114].
- **⚠️ Caso de Estudio: Atlassian Jira Data Center (2019)**
	- **¿Qué pasó?** Versiones de *Atlassian Jira* presentaban un fallo de deserialización insegura de plantillas del lado del servidor[cite: 114, 115].
	- **Impacto:** Permitía a un atacante con acceso a la red enviar datos maliciosos al servidor para ejecutar código arbitrario remoto, comprometer el sistema, acceder a información sensible o alterar su funcionamiento[cite: 114, 115].
	- **Referencia:** [Reporte crítico en Tenable](https://www.tenable.com/plugins/was/113699)[cite: 115].

### 👁️ 9. Registro y Monitorización Insuficientes (Insufficient Logging and Monitoring)
La falta de registros (*logs*) y monitorización adecuados dificulta la detección de actividades sospechosas[cite: 118].
- **¿Cómo prevenirla?** Implementar un sistema de registro y monitorización eficiente para **rastrear las actividades y las intrusiones**[cite: 118].
- **⚠️ Caso de Estudio: Target (Diciembre 2013)**
	- **¿Qué pasó?** Los atacantes comprometieron el sistema de la cadena de tiendas norteamericana sin ser detectados a tiempo[cite: 118, 119].
	- **Impacto:** Sustrajeron datos de tarjetas de crédito y débito de unos **40 millones de clientes** e información personal (correos y direcciones postales) de hasta **70 millones de personas adicionales**[cite: 118, 119]. Target fue condenada a pagar una multa de **18,5 millones de dólares** y a reforzar su seguridad y cifrado[cite: 119].
	- **Referencia:** [Bitácora de seguridad en INCIBE](https://www.incibe.es/incibe-cert/publicaciones/bitacora-de-seguridad/target-condenado-pagar-185-millones-brecha-seguridad)[cite: 119].

---

## 📡 Formato de Intercambio de Datos: [[JSON]]

- **Definición:** Acrónimo de *JavaScript Object Notation* («notación de objeto de JavaScript»)[cite: 116]. Es un formato de texto ligero y sencillo diseñado para el **intercambio de datos**[cite: 116].
- **Recurso oficial:** [Guía de Oracle: ¿Qué es JSON?](https://www.oracle.com/latam/database/what-is-json/)

### 💡 Puntos clave comentados en clase (Gregory y Sara)
- **Protocolo y acuerdo entre programas:** Como los programas no entienden lenguaje natural, utilizan formatos estandarizados (como **[[JSON]]** o **XML**) como un acuerdo para que dos sistemas puedan entenderse a través de internet.
- **Relación con Objetos (C# / Java):** Es básicamente **un Objeto** (como los trabajados en C# o Java), pero representado como un **`String` (texto plano)**, lo que lo hace muy liviano para viajar por internet[cite: 117].
- **Uso en APIs y Backoffice:** 
	- En comunicaciones web, una **API** suele esperar un JSON como cuerpo de una petición `POST` y responde también con un JSON[cite: 117].
	- En entornos reales (ej. sistemas académicos), plataformas como *Banner* se comunican con el *Backoffice* mediante JSON para alimentar planes y códigos de carreras[cite: 116, 117].
- **Vínculo con la Seguridad:** El proceso de convertir este texto JSON de vuelta a un Objeto en memoria se llama **Deserialización**; si no se valida antes de procesarlo, se genera la vulnerabilidad #8 (*Insecure Deserialization*)[cite: 114, 117].

### 💻 Ejemplo de estructura JSON
```json
{
  "nombre": "Ana",
  "edad": 28,
  "activo": true,
  "hobbies": ["leer", "viajar", "fotografía"],
  "direccion": {
    "calle": "Av. Principal 123",
    "ciudad": "Santiago"
  }
}
```