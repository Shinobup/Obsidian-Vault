##### 📅 17/11/2026 - Programación Segura: Vulnerabilidades, CVE, Parchado y Autenticación

**Objetivo de la clase:** Comprender la gestión de componentes vulnerables, el ciclo de vida de un CVE, análisis de casos históricos (EternalBlue y Heartbleed), el plan de parchado de 6 pasos y estrategias de autenticación robusta (incluyendo CAPTCHA).

## 1. El Riesgo en las Dependencias y Gestión de CVE

Una aplicación puede estar programada a la perfección, pero si utiliza una biblioteca desactualizada, **sí tiene un problema de seguridad**. Las dependencias de terceros forman parte de la superficie de ataque, aunque el riesgo real dependerá de la exposición y el uso del componente en el sistema.

### ¿Qué es un CVE (Common Vulnerabilities and Exposures)?

Es un identificador único estandarizado (ej. `CVE-2019-1214`) para una vulnerabilidad o exposición conocida.

- **Para qué sirve:** Permite nombrar un mismo problema a nivel global, romper barreras de idioma, buscar información precisa y coordinar la resolución en la industria.
    
- **El ciclo de vida de un CVE (Cómo nace):**
    
    1. **Reporte:** Se informa el problema. _(Nota de clase: Vimos la página `cve.org/ReportRequest/ReportRequestForNonCNAs` para reportar vulnerabilidades directamente, aunque el proceso es bastante más complicado y burocrático que hacerlo en el portal nacional del CSIRT)._
        
    2. **Evaluación:** Expertos revisan el hallazgo.
        
    3. **Identificación:** Se asigna el código CVE oficial.
        
    4. **Publicación:** Se actualizan las bases de datos de ciberseguridad.
        
- 💡 **Idea Clave:** El CVE no corrige el problema, solo lo hace visible y rastreable.
    

> **Debate de clase:** ¿Una vulnerabilidad vieja (de hace años) significa que es irrelevante? **No.** La antigüedad en realidad puede aumentar el riesgo porque existen más herramientas y técnicas públicas para explotarla. La prioridad siempre dependerá del contexto actual y la exposición del sistema.

## 2. Casos de Estudio Históricos: EternalBlue vs. Heartbleed

Ambos casos requieren actualizar el sistema, pero su naturaleza y las decisiones posteriores son totalmente distintas:

### A. Caso EternalBlue (WannaCry) - Propagación

- **Vulnerabilidad:** Fallo en el protocolo SMB de Windows (`CVE-2017-0144`). Fue desarrollada por la NSA, robada y publicada por el grupo _Shadow Brokers_.
    
- **El Ataque:** Permitió la propagación masiva del ransomware **WannaCry**, el cual encriptaba archivos y exigía pagos en Bitcoin.
    
- **Lección:** Un parche disponible no reduce el riesgo si la empresa no lo implementa.
    
- **Decisiones ante el brote (Orden lógico):** Aislar equipos infectados (reducir propagación) →\rightarrow→ Respaldar →\rightarrow→ Parchar →\rightarrow→ Comunicar.
    

### B. Caso Heartbleed - Exposición de Memoria

- **Vulnerabilidad:** Fallo en OpenSSL (`CVE-2014-0160`).
    
- **El Ataque:** Un atacante enviaba una petición _Heartbeat_ manipulada y el servidor devolvía más datos de los que correspondían, filtrando fragmentos de la memoria (exponiendo claves privadas, usuarios y contraseñas).
    
- **Decisiones (Orden de respuesta estricto):**
    
    1. **Actualizar OpenSSL** (parchar el agujero).
        
    2. **Regenerar claves** (asumir que las claves privadas del servidor fueron robadas).
        
    3. **Cambiar credenciales** (invalidar las contraseñas de los usuarios potencialmente expuestas).
        
    4. **Monitorear** (buscar señales de uso indebido).
        

## 3. OWASP A9: Uso de Componentes con Vulnerabilidades Conocidas

Mantener software seguro requiere aplicar **6 Buenas Prácticas** para evitar que componentes de terceros comprometan el sistema:

1. **Inventario de componentes:** Saber exactamente qué bibliotecas y frameworks usa cada app.
    
2. **Monitoreo de vulnerabilidades:** Recibir alertas y cruzarlas con el inventario real.
    
3. **Actualizaciones y parches:** Aplicar las correcciones del proveedor definiendo prioridades.
    
4. **Revisión de código:** Detectar fallos antes del despliegue (revisión humana y automatizada).
    
5. **Versiones oficiales:** Evitar versiones obsoletas o sin soporte técnico (_abandonware_).
    
6. **Pruebas automatizadas:** Integrar controles de seguridad directamente en el ciclo de desarrollo (SCA).
    

> **¿Basta con automatizar?** No. La automatización detecta y reduce tiempos, pero sin responsables asignados, prioridades claras y seguimiento, las alertas quedan abiertas y nadie aplica el parche.

## 4. El Plan de Parchado (Los 6 Movimientos)

Este es el procedimiento estructurado para gestionar actualizaciones críticas sin romper el entorno de producción (apoyado por una capa transversal de _comunicación, respaldos y documentación_):

1. **Inventariar:** Identificar frameworks, módulos y responsables.
    
2. **Evaluar:** Analizar la gravedad de la vulnerabilidad y la exposición del sistema.
    
3. **Priorizar:** Crear una cola de parches ordenada. _(Decisión: equilibrar la urgencia de seguridad con el impacto operacional en el calendario de la empresa)._
    
4. **Probar:** Validar la compatibilidad en un entorno de pruebas (Test/Staging).
    
5. **Desplegar:** Implementación gradual para reducir el radio de impacto, siempre con una ruta de recuperación (respaldo) lista.
    
6. **Validar:** Monitoreo continuo post-despliegue, comprobar que el riesgo bajó, documentar el cambio y aprender lecciones.
    

## 5. Autenticación Robusta y Sesiones

### Las 4 Capas de la Autenticación

1. **Identidad centralizada:** Credenciales administradas de forma consistente.
    
2. **Doble factor (2FA/MFA):** Una segunda evidencia reduce drásticamente el riesgo de robo de contraseñas.
    
3. **SSO (Single Sign-On):** Un acceso centralizado y controlado para múltiples servicios.
    
4. **Políticas de contraseña:** Requisitos claros, coherentes y exigibles.
    

### Protección posterior al Login (La Sesión)

No basta con proteger el inicio de sesión; la sesión activa debe controlarse mediante:

- **Caducidad:** Tokens de sesión con expiración y renovación controlada.
    
- **Registro:** Trazabilidad de todas las actividades.
    
- **Monitoreo:** Detección de patrones inusuales o intentos repetidos.
    

### Gestión del CAPTCHA (Decisiones de Fricción vs. Experiencia)

- **Regla de oro:** Aplicar el desafío _solo_ cuando el riesgo lo justifique. Un CAPTCHA muy frecuente arruina la experiencia del usuario, pero uno tardío compromete la seguridad.
    
- **Caso de análisis (Airbnb):** ¿Dónde ubicar el CAPTCHA para frenar bots?
    
    - **En la Cuenta:** Para evitar creación masiva de cuentas falsas (alta fricción temprana).
        
    - **En el Contacto:** Para evitar spam masivo a los anfitriones.
        
    - **En la Reserva:** Para evitar fraudes transaccionales automatizados.
        
    - _Decisión:_ Se debe aplicar de forma adaptativa, disparándolo solo cuando el sistema detecte señales de riesgo o comportamiento anómalo.
        
        Clase_4.pptx.pdf