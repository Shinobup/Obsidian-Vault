# 🔢 Módulo 11 (RUN chileno)

> [!abstract] Definición
> Algoritmo que calcula el **dígito verificador (DV)** del RUN/RUT chileno para detectar errores de digitación. No es una medida de seguridad: es una **validación de integridad** de la entrada.

## 🧮 Cómo se calcula

1. Tomar el número **sin puntos y sin dígito verificador**.
2. Recorrerlo **de derecha a izquierda**.
3. Multiplicar cada dígito por la secuencia `2, 3, 4, 5, 6, 7` y repetirla.
4. Sumar todos los productos.
5. Calcular `11 - (suma % 11)`.
6. Convertir el resultado:
   * `11` → `0`
   * `10` → `K`
   * cualquier otro → el número tal cual.

## ✍️ Ejemplo: `12.345.678-5`

| Concepto | Valores |
| :--- | :--- |
| Dígitos (de derecha a izquierda) | `8` `7` `6` `5` `4` `3` `2` `1` |
| Multiplicadores | `2` `3` `4` `5` `6` `7` `2` `3` |
| Productos | `16` `21` `24` `25` `24` `21` `4` `3` |

* **Suma:** `16 + 21 + 24 + 25 + 24 + 21 + 4 + 3 = 138`
* **Resto:** `138 % 11 = 6`
* **Dígito:** `11 - 6 = 5` → el RUN es **`12.345.678-5`** ✅

## 💻 Pseudocódigo

```text
funcion calcularDV(numero):
    suma = 0
    multiplicador = 2

    para digito desde el final hasta el inicio:
        suma = suma + digito * multiplicador
        multiplicador = multiplicador + 1
        si multiplicador > 7:
            multiplicador = 2

    resto = suma % 11
    resultado = 11 - resto

    si resultado == 11: retornar "0"
    si resultado == 10: retornar "K"
    retornar texto(resultado)
```

## ⚠️ Errores típicos

* **No invertir** el número: el algoritmo avanza de derecha a izquierda.
* **No reiniciar** la secuencia en `2` después del `7`.
* Olvidar que `10` se representa con `K` y `11` con `0`.
* Rechazar `k` minúscula: el formato debe aceptar ambas.
* Validar solo en el cliente: en un sistema real se **revalida en el servidor**.

> [!warning] Los ejemplos del Word son de formato, no de dígito verificador
> `12.345.678-9` y `1.234.567-K` aparecen en el material como ejemplos de **cómo se escribe** un RUN, pero no pasan Módulo 11: el DV de `12.345.678` es `5` y el de `1.234.567` es `4`. Para probar el algoritmo usa `12.345.678-5`.

## 🔗 Conexión con la clase

El RUN fue el caso estrella de [[SDD]]: la [[Especificación]] no podía decir solo "RUN válido", tenía que definir **formato con puntos, guion, Módulo 11 y aceptación de `k`/`K`**. Sin esa precisión, la IA habría inventado una validación más débil.

---

**Conexiones para el Grafo:** [[Metodología de desarrollo de software Clase 16]] · [[SDD]] · [[Especificación]] · [[Criterios de Aceptación]] · [[Programación Segura]]

> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 16]]
