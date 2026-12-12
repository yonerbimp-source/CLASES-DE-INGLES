# INGLÉS PASO A PASO — LIBRO COMPLETO

Esta versión **nueva** incluye 40 lecciones en 8 unidades, 240 entradas de vocabulario, 40 escenas animadas con Emma y Daniel y 400 ejercicios escritos que se autocorrigen.

## Qué encontrarás

- **Libro digital:** regla, objetivo, vocabulario con traducción y conversación en cada una de las 40 lecciones.
- **Video animado en cada lección:** gráficos originales en canvas, personajes en movimiento, subtítulos en inglés y español y controles de reproducción.
- **Dos modos de audio:** «Audio completo» usa grabaciones humanas verificadas de Wikimedia Commons cuando existe una grabación exacta de esa frase y, de lo contrario, la voz instalada en el navegador; «Solo grabaciones humanas» omite la voz sintética y muestra el resto del diálogo por escrito. La app **no incluye** 40 MP4 exportados ni 161 grabaciones humanas completas.
- **Cuaderno digital:** 10 ejercicios de traducción de oraciones por lección; corrige en el momento, almacena el progreso localmente y otorga un trofeo al resolver los diez.
- **Libro para imprimir:** `libro_para_imprimir.html` con todas las lecciones y las respuestas modelo en secciones desplegables (ocultas al imprimir).
- **PDF descargables:** `Libro_completo.pdf` y `Cuaderno_completo.pdf` (incluye el solucionario al final).

## Uso

1. Para probar sin instalar, abre `index.html` (debes abrir la carpeta completa, no solo ese archivo). En la entrega también está disponible un archivo HTML independiente con todo el código incluido.
2. En el menú de la izquierda elige una lección. En móvil el índice aparece arriba.
3. Lee la pestaña **Libro**, mira **Video animado** y completa los diez ejercicios de **Cuaderno**.
4. El progreso se guarda en el navegador mediante `localStorage` (no se sincroniza entre dispositivos). Usa «Reiniciar mi progreso» para empezar de cero.

## Publicar gratis con GitHub Pages

1. Crea un repositorio y sube el contenido de esta carpeta a la raíz (no subas la carpeta contenedora como una sola carpeta).
2. Abre el repositorio en GitHub → **Settings → Pages**.
3. En **Build and deployment** selecciona **Deploy from a branch**, rama `main`, carpeta `/(root)` y guarda.
4. Abre la URL que te entregue GitHub Pages para usar la app.

Los clips humanos de Wikimedia Commons se transmiten por internet; la app del libro y los ejercicios están disponibles incluso sin internet si fueron almacenados por el navegador (service worker). La voz del dispositivo también depende de las voces disponibles localmente.

## Licencias, precisión y límites

Los diálogos, ejercicios y dibujos son nuevos, diseñados para esta edición. **No se encontró entre los archivos disponibles el PDF íntegro del libro original** de conversaciones anteriores: esta edición es un temario completo nuevo, no una transcripción exacta de aquel libro.

Los clips de voz son de distintos autores y licencias. Consulta `CREDITOS_MULTIMEDIA.md`. Por ejemplo, algunos de los audios de Dvortygirl son CC BY-SA 3.0; los videos que los usan quedan bajo CC BY-SA 3.0 como adaptaciones, conservando la atribución. Los audios no se redistribuyen dentro del ZIP; se enlazan desde Wikimedia.

Las respuestas de los ejercicios aceptan la respuesta modelo y contracciones frecuentes, pero el corrector no es un evaluador semántico; puede rechazar otras traducciones gramaticalmente válidas.

Para un lanzamiento comercial o distribución externa, revisa nuevamente las licencias por archivo y comprueba que cada URL de audio sigue activa.

## Gramática explicada a fondo (edición diciembre 2026)

Las 40 lecciones añaden: cuándo y por qué usar la gramática, construcción de oraciones, análisis palabra por palabra de un ejemplo, comparaciones y errores típicos. Todo aparece en la sección **Libro** de la app y en **Libro_completo.pdf**. El cuaderno conserva sus 400 ejercicios, progreso y trofeos. También se mantienen las 40 escenas animadas y créditos multimedia existentes.

Publicación: extrae el ZIP en la raíz del repositorio de GitHub Pages. La versión autónoma `abrir_sin_instalar.html` puede abrirse en un navegador, pero los enlaces al PDF funcionan mejor con todos los archivos juntos. Audio humano alojado en Wikimedia Commons: requiere Internet; TTS depende del dispositivo.
