# 💥 EternalBlue (CVE-2017-0144)

> [!abstract] Definición
> Exploit de **ejecución remota** contra el protocolo **SMB de Windows**. Fue desarrollado por la **NSA**, robado y publicado por el grupo *Shadow Brokers*, y permitió la propagación masiva del ransomware **WannaCry** (2017).

## 🧨 Por qué fue tan grave

* **No requería interacción del usuario:** el gusano se propagaba solo por la red.
* **Propagación lateral muy rápida:** un equipo infectado comprometía a los demás.
* **Cifrado masivo:** WannaCry encriptaba archivos y exigía pago en Bitcoin.
* **El parche ya existía:** Microsoft lo había publicado meses antes. Muchos equipos no lo aplicaron.

> [!tip] Lección
> *Un parche disponible no reduce el riesgo si la empresa no lo implementa.* La seguridad no termina en el aviso del proveedor.

## 🧯 Orden de respuesta ante un brote

1. **Aislar** los equipos infectados (frenar la propagación).
2. **Comunicar** y escalar el incidente.
3. **Respaldar** solo si no se comprometen respaldos sanos.
4. **Aplicar el parche** antes de restaurar o reintegrar equipos.

---
**Conexiones para el Grafo:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]] · [[CVE]] · [[OWASP A9]] · [[Plan de Parchado]]

> [!info] Dónde se vio
> **Programación segura:** [[Programación segura Clase 11]] · [[Programación segura Clase 13]]
