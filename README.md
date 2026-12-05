# Galería Infinita 3D

Una galería web interactiva e infinita estilo **moodboard**, diseñada como un lienzo continuo en 3D con estética cálida, efecto de lente (ojo de pez), autocentrado magnético y vista ampliada en **Lightbox**. Funciona **100% en local desde un único archivo HTML**, sin instalaciones, sin servidor y sin subir tus fotos a internet.

---

## ¿Para qué sirve?

- **Moodboards e inspiración visual:** organiza referencias de diseño, fotografía, ilustración, paletas o arte en un tablero infinito donde siempre hay contenido alrededor sin cortes ni páginas.
- **Revisión inmersiva de colecciones:** explora decenas o cientos de imágenes de forma fluida, viendo una imagen protagonista ampliada en el centro mientras las demás se adaptan automáticamente a su proporción (vertical, cuadrada u horizontal).
- **Privacidad total:** tus imágenes nunca salen de tu dispositivo; todo el procesamiento ocurre directamente en la memoria de tu navegador.

---

## Cómo empezar

No necesitas instalar nada ni ejecutar comandos:

1. Descarga o clona este repositorio.
2. Abre el archivo [`index.html`](index.html) haciendo doble clic en él (compatible con Chrome, Edge, Firefox y Safari modernos).
3. Sube tus imágenes de cualquiera de estas formas:
   - **Arrastrar y soltar:** arrastra una o varias imágenes desde tu computadora y suéltalas en cualquier parte de la ventana.
   - **Clic / Doble clic:** haz clic en el recuadro inicial (*"Arrastra tus imágenes o haz doble clic"*) o haz **doble clic** sobre cualquier espacio vacío del lienzo (incluso cuando ya tengas imágenes cargadas, para seguir agregando más).

> [!NOTE]
> Al tratarse de una aplicación 100% local sin base de datos, si recargas o cierras la pestaña el lienzo volverá al estado inicial.

---

## Pantalla de carga al subir imágenes

Cuando subes un lote de imágenes, el navegador optimiza localmente las miniaturas para mantener la fluidez del lienzo y muestra una **pantalla de carga** con:

- **Barra de progreso y porcentaje** (`0%` – `100%`).
- **Contador de progreso** (`X de Y imágenes`).
- **Tiempo estimado restante** calculado en tiempo real según el tamaño y velocidad de procesamiento de tus archivos.

---

## Controles y navegación

### Moverse por el lienzo infinito
- **`Ctrl` + mover el cursor:** activa la navegación continua (el puntero cambia a cruz). Cuanto más alejes el cursor del centro de la pantalla, más rápido se desplazará la cámara. Al soltar `Ctrl`, el lienzo desacelera suavemente y centra la imagen bajo el cursor.
- **Arrastrar con el ratón:** haz clic en un espacio libre del fondo y arrastra para moverte libremente con inercia suave.
- **`Ctrl` + rueda del ratón / touchpad:** desplázate en horizontal y vertical de forma controlada (requiere mantener `Ctrl` para evitar movimientos accidentales).

### Autocentrado magnético y efecto 3D
- **Autocentrado:** al detenerte, la cámara se alinea suavemente con la última imagen sobre la que pasaste el cursor (o la más cercana al centro), ampliándola como protagonista.
- **Inclinación interactiva (Hover 3D):** al pasar el cursor sobre cualquier tarjeta, esta se eleva e inclina en 3D siguiendo tu puntero.

### Vista ampliada (Lightbox)
- **Abrir:** haz clic sobre cualquier imagen para verla en su resolución original sobre un fondo oscuro cinematográfico con halo de luz ambiental.
- **Efecto 3D en Lightbox:** mueve el cursor sobre la imagen ampliada para inclinarla suavemente junto con su resplandor.
- **Cerrar:** haz clic en cualquier parte de la pantalla o presiona la tecla `Esc`.

### Efectos de sonido (Web Audio API)
- **Ruleta de scroll:** al desplazarte entre imágenes y cambiar la tarjeta centrada, se reproduce un **toque mecánico sutil** sintetizado en tiempo real (sin archivos de audio externos).
- **Ampliar y cerrar imagen (Lightbox):** al hacer clic en una imagen para agrandarla se escucha un tono suave ascendente, y al cerrarla (clic o `Esc`) un tono distinto descendente.
- **Silenciar / Activar:** puedes activar o silenciar todos los efectos en cualquier momento usando el botón **Sonido / Silencio** ubicado en la esquina superior derecha.

---

## Estructura del proyecto

- [`index.html`](index.html): aplicación completa autocontenida (HTML, CSS y JavaScript).
- [`README.md`](README.md): guía de uso y documentación del proyecto.
