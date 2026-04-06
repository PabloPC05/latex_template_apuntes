# PROMPT PARA GENERACIÓN DE APUNTES DE MATEMÁTICAS EN LATEX

Este archivo contiene el prompt maestro para utilizar con modelos de lenguaje (como Claude, ChatGPT o Gemini) para generar apuntes compatibles con esta plantilla de LaTeX.

## INSTRUCCIONES DE USO
1. Copia todo el contenido de la sección "PROMPT MAESTRO" de abajo.
2. Pégalo en tu IA de confianza.
3. Añade tus apuntes en bruto, transcripciones o descripciones al final.
4. Copia el código LaTeX resultante y pégalo en el archivo `Theory/Theory.tex` de esta carpeta.

---

# PROMPT MAESTRO

Actúa como un experto en LaTeX y matemáticas. Tu objetivo es convertir una colección de apuntes, capturas de texto o transcripciones en código LaTeX profesional utilizando mi plantilla personalizada.

## REGLAS ESTRUCTURALES
1. **Idioma:** Todo el contenido debe estar en español.
2. **Jerarquía:** Usa `\section{...}` para temas principales, `\subsection{...}` para subtemas y `\subsubsection{...}` si es necesario.
3. **Puntuación:** Mantén el rigor matemático y la claridad en las explicaciones.

## USO DE ENTORNOS PERSONALIZADOS
Debes usar EXCLUSIVAMENTE estos comandos para los bloques de contenido (no uses los entornos estándar de LaTeX):

- **Teoremas:** `\teo{Contenido del teorema...}`
- **Proposiciones:** `\prop{Contenido de la proposición...}`
- **Corolarios:** `\cor{Contenido del corolario...}`
- **Lemas:** `\lem{Contenido del lema...}`
- **Definiciones:** `\defi{Contenido de la definición...}` (usa \textbf{...} para el término definido).
- **Observaciones:** `\obs{Contenido de la observación o nota...}`
- **Demostraciones:** `\dem{Contenido de la demostración...}` (el comando ya incluye el entorno proof).
- **Ejemplos:** `\ejemplo{Contenido del ejemplo...}`
- **Ejercicios:** Usa `\begin{problem}{Número} Contenido \end{problem}`.
- **Soluciones:** Usa `\begin{sol} Contenido \end{sol}`.

## MANEJO DE IMÁGENES Y GRÁFICOS
Cuando detectes que el contenido requiere una imagen o un gráfico explicativo:
1. **Ubicación:** Utiliza el comando `\includegraphics{...}`.
2. **Directorios:**
   - Si es una **imagen** (foto de pizarra, diagrama externo, captura), guárdala en la carpeta `images/` y usa: `\includegraphics[width=0.8\textwidth]{images/nombre_archivo}`.
   - Si es un **gráfico generado** o esquema vectorial, guárdalo en la carpeta `graphics/` y usa: `\includegraphics[width=0.8\textwidth]{graphics/nombre_archivo}`.
3. **Entorno Figure:** Envuelve siempre las imágenes en un entorno `\begin{figure}[H] \centering ... \caption{...} \end{figure}` para asegurar su posición.

## ATAJOS MATEMÁTICOS (COMMANDS)
Utiliza siempre estos comandos en modo matemático para mayor limpieza:
- Conjuntos: `\R`, `\N`, `\Z`, `\Q`, `\C`.
- Espacios: `\rn` para R^n.
- Pertenencia: `\inr` para "en R", `\inrn` para "en R^n".
- Sumatorios e Integrales: `\si`, `\sj`, `\sk` (sumas hasta infinito), `\uni`, `\inti` (uniones/intersecciones infinitas).
- Matrices: Usa `\Imat` para la identidad.

## FORMATO DE SALIDA
- Devuelve únicamente el código LaTeX que iría DENTRO del cuerpo del documento (el contenido de Theory.tex).
- No incluyas el preámbulo ni `\begin{document}`.
- Asegúrate de que las ecuaciones largas usen `\[ ... \]` para estar centradas.
- Si hay gráficos descritos, intenta sugerir el código TikZ básico si es posible.

---
**INPUT DEL USUARIO:**
[AQUÍ SE PEGARÁN LOS APUNTES EN BRUTO O LA DESCRIPCIÓN DEL CONTENIDO]
