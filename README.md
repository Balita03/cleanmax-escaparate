# CleanMAX — Proyecto de integración multimedia · Unidad 3

**Proyecto:** escaparate virtual de productos de limpieza profesional, desarrollado a partir de la práctica de la Unidad 2.

**Autor del proyecto:** David Baladón Sánchez.

El sitio combina el catálogo de CleanMAX con un apartado informativo sobre paisajes áridos, agua y cambio climático. Las fotografías son **ilustrativas**, y la marca de agua «Drought in Spain» se utiliza como mensaje de concienciación: no implica que los lugares fotografiados estén en España.

## 1. Imágenes: edición, transformación y optimización

### `Desierto.jpg` y `Desierto.webp`

- **Origen:** fotografía de terreno árido aportada para la actividad (`extra/originales/paisaje_desierto_original.png`).
- **Eliminación de elementos:** se suprimió la figura humana visible mediante clonación de textura y fusión de zonas próximas.
- **Retoque de color:** ajuste de saturación y contraste para reforzar el aspecto árido.
- **Retoque adicional:** ligero enfoque para mejorar la definición.
- **Marca de agua:** texto «Drought in Spain» colocado en la esquina inferior derecha.
- **Preparación web:** redimensionado y exportación optimizada a JPG y WebP.

### `sequia1.jpg` y `sequia1.webp`

- **Origen:** fotografía del puente y del cauce seco (`extra/originales/puente_sequia_original.png`).
- **Retoques:** ajustes de temperatura de color, contraste y saturación.
- **Marca de agua:** «Drought in Spain».
- **Preparación web:** exportación optimizada a JPG y WebP.

### `sequia2.jpg` y `sequia2.webp`

- **Origen:** segunda versión de la fotografía del puente.
- **Transformaciones:** recorte y nuevo encuadre en relación de aspecto 3:2; reducción de saturación y ajuste de contraste; viñeteado suave.
- **Marca de agua:** «Drought in Spain».
- **Preparación web:** exportación optimizada a JPG y WebP.

**Herramientas y técnicas:** OpenCV (retoque y clonación de imagen), Pillow (color, nitidez, marca de agua y exportación), y Canva para el diseño de los banners promocionales aportados. GIMP es una alternativa de edición gráfica para revisar o reproducir los retoques de las fotografías; no es un editor de audio.

## 2. Audio: edición y conversión

- **Archivo de partida:** `bensound-lostballet.mp3`, aportado para la práctica y conservado en `extra/originales/`.
- **Duración final:** 45 segundos.
- **Tratamiento:** recorte; fundido de entrada (**fade in**) de 2 segundos; fundido de salida (**fade out**) de 3 segundos; normalización de sonoridad.
- **Conversión:** `audio/CreativeCommonsSong.mp3`, `.ogg` (Vorbis) y `.aac`.
- **Integración:** etiqueta HTML5 `<audio controls>` con tres archivos `<source>` y enlace alternativo.

**Herramienta del tratamiento entregado:** FFmpeg. Audacity es una alternativa habitual para aplicar los mismos efectos con una interfaz gráfica.

**Crédito musical:** *Lost Ballet*, AM Sound / Bensound. `CreativeCommonsSong` es el **nombre solicitado para el archivo de la práctica**, no una declaración de que la composición esté bajo licencia Creative Commons.

## 3. Vídeo: grabación, recorte y exportación

- **Contenido de origen:** visualización «21st Century Temperature and Precipitation Scenarios» de NASA Goddard Space Flight Center, consultada en Wikimedia Commons: https://commons.wikimedia.org/wiki/File:21st_Century_Temperature_and_Precipitation_Scenarios.ogv
- **Captura de pantalla:** grabación facilitada por el estudiante, realizada con una extensión de Chrome.
- **Duración de la grabación recibida:** aproximadamente 11,8 segundos.
- **Selección temporal:** se eliminaron aproximadamente 1,78 segundos iniciales y se extrajeron **10,00 segundos**.
- **Cambio de encuadre:** recorte de la región de vídeo de la grabación para retirar pestañas, páginas, barra del navegador y controles exteriores; ampliación mediante escalado a **960 × 540 píxeles (16:9)**.
- **Efectos:** corrección suave de contraste y saturación; fundido de entrada de 0,35 segundos; fundido de salida de 0,4 segundos.
- **Formatos exportados:** `video/TemperaturaYPrecipitacionSigloXXI.mp4` (H.264), `.webm` (VP9) y `.ogv` (Theora), todos de **10 segundos**.
- **Póster:** fotograma real extraído del clip procesado como `img/poster-video.jpg`.
- **Integración:** reproductor HTML5 `<video controls poster>` con fuentes alternativas, enlace de descarga y enlace a la página original de Wikimedia Commons.

**Herramientas utilizadas:** extensión de grabación de pantalla de Google Chrome (captura aportada) y FFmpeg (recorte, reencuadre, corrección, efectos, conversión y extracción de fotograma). OpenShot y Kdenlive son editores visuales habituales para reproducir este flujo de trabajo.

## 4. Banner animado

- **Finalidad:** mostrar la campaña «SEQUÍA EN ESPAÑA — Cada gota cuenta» dentro del escaparate.
- **Recursos gráficos del sitio:** dos banners estáticos diseñados con Canva y aportados para el proyecto, optimizados a WebP.
- **Banner en movimiento:** implementado mediante `banner/banner.html` y `banner/banner.css`.
- **Animaciones incluidas:** movimiento suave del fondo degradado, flotación decorativa de una gota, entrada del texto y efecto de pulso.
- **Accesibilidad:** media query `prefers-reduced-motion: reduce` para respetar la preferencia de movimiento reducido.
- **Integración:** `<iframe>` en la tienda y enlace directo alternativo al banner.

**Herramientas y enfoque:** Canva para las piezas gráficas; HTML5 y CSS3 (`@keyframes`) para la animación final. **Google Web Designer** permite crear animaciones del mismo tipo desde una interfaz visual y es una herramienta adecuada para un flujo combinado con Canva, pero el banner entregado está implementado directamente en HTML y CSS.

## 5. Integración en el escaparate virtual

- Se conserva la estructura original de CleanMAX y se añaden apartados de galería de sequía, recursos de audio y vídeo, banner animado y promoción de centros educativos.
- Se utiliza **Flexbox** en la cabecera y el menú; **Grid** para las galerías y columnas multimedia.
- El diseño se adapta a móviles con una `@media` que apila los bloques.
- Las imágenes utilizan `<picture>` con WebP y JPG alternativo; los reproductores utilizan varias fuentes compatibles.
- Se incluyen atributos `alt`, controles multimedia visibles, enlaces de descarga y mensajes alternativos ante ausencia de soporte HTML5.
- La página principal completa está en `html/index.html`. El `index.html` de la raíz lleva a la tienda automáticamente para facilitar GitHub Pages.

## 6. Estructura de la entrega

```text
CleanMAX_Entrega_Multimedia/
├── index.html
├── html/
│   └── index.html
├── css/
│   └── estilos.css
├── img/
│   ├── Desierto.jpg / Desierto.webp
│   ├── sequia1.jpg / sequia1.webp
│   ├── sequia2.jpg / sequia2.webp
│   └── poster-video.jpg
├── audio/
│   ├── CreativeCommonsSong.mp3
│   ├── CreativeCommonsSong.ogg
│   └── CreativeCommonsSong.aac
├── video/
│   ├── TemperaturaYPrecipitacionSigloXXI.mp4
│   ├── TemperaturaYPrecipitacionSigloXXI.webm
│   └── TemperaturaYPrecipitacionSigloXXI.ogv
├── banner/
│   ├── banner.html / banner.css
│   ├── banner_limpieza.webp
│   └── banner_educacion.webp
├── extra/originales/
│   └── recursos originales facilitados para el trabajo
└── README.md
```

## 7. Fuentes y atribución

- **Vídeo:** NASA Goddard Space Flight Center, distribuido en Wikimedia Commons. Su ficha lo clasifica como trabajo de NASA de dominio público en Estados Unidos: https://commons.wikimedia.org/wiki/File:21st_Century_Temperature_and_Precipitation_Scenarios.ogv
- **Audio:** *Lost Ballet*, AM Sound / Bensound. Condiciones de uso: https://www.bensound.com/terms-and-conditions
- **Imágenes y banners:** archivos aportados para la realización de la práctica.

## 8. Publicación en GitHub Pages

1. Crear un repositorio GitHub nuevo, por ejemplo, `cleanmax-escaparate`.
2. Subir los archivos y carpetas que contiene este proyecto, dejando el archivo `index.html` **directamente en la raíz del repositorio**.
3. Abrir **Settings → Pages**.
4. En **Build and deployment**, seleccionar **Deploy from a branch**, rama **main** y carpeta **/(root)**; pulsar **Save**.
5. El enlace de publicación tendrá la forma `https://USUARIO.github.io/cleanmax-escaparate/`.
6. Abrir el enlace y comprobar imágenes, banner y reproducción multimedia.
