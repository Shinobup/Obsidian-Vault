Herramienta de notas basada en Markdown y almacenamiento local que funciona como un 'segundo cerebro'. Su enfoque principal es relacionar información mediante enlaces internos (`[[ ]]`), permitiendo organizar el estudio, documentar código y visualizar el conocimiento acumulado como un gráfico interactivo.

**Texto y Formato**

- **Negrita:** `**texto**`
    
- **Cursiva:** `*texto*` o `_texto_`
    
- **Resaltado:** `==texto==` (Se ilumina como con destacador)
    
- **Tachado:** `~~texto~~`
    

**Títulos (Encabezados)**

- **H1 (Principal):** `# Título 1`
    
- **H2 (Secundario):** `## Título 2`
    
- **H3 al H6:** `### Título 3`, `#### Título 4` (y así sucesivamente agregando `#`)
    

**Enlaces e Imágenes**

- **Enlace interno a otra nota:** `[[Nombre de la nota]]`
    
- **Enlace a un subtítulo específico dentro de una nota:** `[[Nombre de la nota#Nombre del subtítulo]]`
    
- **Enlace web externo:** `[Texto visible](https://www.enlace.com)`
    
- **Mostrar imagen o adjunto:** `![[nombre_de_la_imagen.png]]`
    
- **Cambiar tamaño de imagen:** `![[nombre_de_la_imagen.png|300]]` (300 es el ancho en píxeles)
    

**Listas y Tareas**

- **Viñetas:** `- Elemento` o `* Elemento` (seguido de un espacio)
    
- **Lista numerada:** `1. Elemento`, `2. Elemento`
    
- **Casilla de tarea pendiente:** `- [ ] Tarea por hacer`
    
- **Casilla de tarea completada:** `- [x] Tarea terminada`
    

**Bloques, Citas y Código**

- **Separador horizontal:** `---` (en una línea nueva)
    
- **Cita en bloque:** `> Texto de la cita`
    
- **Código en la misma línea:** `código breve` (encerrado en acentos graves)
    
- **Bloque de código (ideal para programar):**
    
    Plaintext
    
    ````
    ```csharp
    Console.WriteLine("Hola");
    ````
    
- **Callouts (Cajas de información exclusivas de Obsidian):**
    
    Plaintext
    
    ```
    > [!info] Título de la caja
    > Aquí va el texto explicativo.
    ```


> [!info] Dónde se vio
> **Metodología:** [[Metodología de desarrollo de software Clase 1]]
