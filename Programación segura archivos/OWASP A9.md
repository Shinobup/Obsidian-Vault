# 📦 OWASP A9: Uso de Componentes con Vulnerabilidades Conocidas

> [!abstract] Definición
> Riesgo que aparece cuando una aplicación usa **bibliotecas, frameworks o dependencias desactualizadas** con fallas conocidas. El código propio puede estar perfecto, pero si una dependencia de terceros está vulnerable, **toda la app lo está**.

> [!warning] Dependencia = superficie de ataque
> El riesgo real depende de la **exposición** (¿está en Internet?), del **uso real** del componente y de su **criticidad**. Una librería vieja no es automáticamente explotable, pero sí es un candidato a revisar.

## ✅ Las 6 buenas prácticas

1. **Inventario de componentes:** saber qué bibliotecas y versiones usa cada app.
2. **Monitoreo de vulnerabilidades:** cruzar alertas con el inventario real.
3. **Actualizaciones y parches:** aplicar correcciones del proveedor con prioridades.
4. **Revisión de código:** detectar fallos antes del despliegue (humana y automatizada).
5. **Versiones oficiales:** evitar software obsoleto o sin soporte (*abandonware*).
6. **Pruebas automatizadas:** integrar controles de seguridad en el ciclo (SCA).

> [!danger] Automatizar no basta
> Sin **responsable, prioridad y seguimiento**, las alertas quedan abiertas y el parche nunca se aplica. *Detectar no es corregir.*

## 💥 Casos

* [[EternalBlue]] → SMB de Windows sin parchear.
* [[Heartbleed]] → OpenSSL vulnerable.
* **Equifax (2017)** → Apache Struts sin actualizar, 147 millones de afectados.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[OWASP]] · [[CVE]] · [[Plan de Parchado]] · [[EternalBlue]] · [[Heartbleed]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]]
