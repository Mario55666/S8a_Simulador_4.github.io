# 🖤 El Amante — Análisis Arquetípico Visual

Este proyecto es una aplicación web interactiva y educativa diseñada para estudiantes de Diseño. Su objetivo es facilitar el análisis visual del arquetipo "El Amante" (ejemplificado en este caso con una pieza publicitaria de Chanel Fine Jewellery) a través de una experiencia inmersiva que incluye la exploración de una imagen, un cuestionario de evaluación y el envío de evidencias.

## 🚀 Características Principales

* **Tema Visual "El Amante" (Minimalista y Sofisticado):** El diseño refleja la esencia del arquetipo y de las marcas de lujo: minimalismo extremo, elegancia, deseo y exclusividad. Utiliza una paleta monocromática sutil con fondos oscuros (negro, carbón, gris profundo), texto claro (blanco, platino) y acentos en dorado. Un efecto de grano ("noise") sutil en el fondo aporta textura y refinamiento.
* **Modal de Registro:** Captura el nombre y correo del estudiante de forma obligatoria antes de iniciar la actividad para personalizar la experiencia y el reporte final.
* **Exploración Interactiva (Hotspots):** Una imagen central con puntos interactivos (`.hotspot`) animados que, al pasar el cursor (hover), despliegan tooltips (`.hs-tooltip`) con efecto *glassmorphism* (desenfoque) informativos sobre elementos de diseño clave (composición, contraste, texturas).
* **Panel de Análisis Visual:** Muestra información detallada sobre el arquetipo, dividiendo la decodificación visual en elementos claramente numerados. Se incluye una etiqueta secundaria indicando la influencia del arquetipo "El Gobernante".
* **Cuestionario Interactivo (Quiz):** Pequeña evaluación de opción múltiple con retroalimentación visual inmediata (colores verde suave/rojo sutil) y una barra de progreso lineal (con un detalle de diamante "◆") que calcula el puntaje final.
* **Generador de Reportes:** Un formulario integrado que recopila los datos del estudiante, su puntaje y sus reflexiones personales, para luego abrir el cliente de correo predeterminado (vía `mailto:`) con un informe pre-formateado listo para enviar al docente.

## 🛠️ Tecnologías Utilizadas

Este proyecto ha sido desarrollado utilizando tecnologías web estándar (Vanilla), garantizando un rendimiento óptimo sin depender de librerías o frameworks externos pesados, lo que permite un control total sobre el diseño y la interactividad:

* **HTML5:** Estructura semántica del contenido.
* **CSS3:** * Variables nativas (`:root`) para mantener la consistencia de la paleta de colores sofisticada ("El Amante").
  * Diseño responsivo utilizando CSS Grid y Flexbox.
  * Efectos visuales avanzados: `backdrop-filter` para el desenfoque en tooltips y modal, gradientes radiales y fondos SVG (ruido) integrados, sombras suaves y animaciones mediante `@keyframes` (fadeUp, float, ring).
* **JavaScript (Vanilla):** Manejo del DOM, validación del modal de registro, lógica del cuestionario, cálculo de puntaje interactivo y codificación de la URI para el envío de correos. *(Nota: El código JS se encuentra dentro del archivo `index.html` provisto)*.
* **Google Fonts:** Uso de *Cormorant Garamond* (para titulares elegantes y clásicos), *Space Mono* (para etiquetas, datos técnicos y UI) y *Raleway* (para la lectura clara de textos).

## 📂 Estructura del Documento

El archivo `index.html` está estructurado de manera semántica en las siguientes secciones principales:

1. **`<header>`:** Título principal ("El Amante") con una línea divisoria elegante y el subtítulo temático.
2. **`.student-bar`:** Tarjeta superior que muestra los datos del estudiante activo tras el registro, con un estilo minimalista.
3. **`#regModal`:** Ventana emergente inicial para el registro obligatorio, con diseño oscuro y translúcido.
4. **`.main-grid`:** Contenedor a dos columnas (en vista de escritorio) utilizando CSS Grid:
   * **Izquierda (`.image-zone`):** Contenedor de la imagen analizada y los puntos interactivos (`.hotspot`).
   * **Derecha (`.analysis-panel`):** Panel de aprendizaje que contiene la tarjeta del arquetipo, los elementos analizados, la evaluación (`.quiz-section`) y el resumen gráfico (`.decode-grid`).
5. **`.send-section`:** Formulario final que compila la información, comentarios y puntaje para enviar el análisis por correo electrónico.

## ⚙️ Instalación y Uso

Dado que es un proyecto estático (Frontend Vanilla), no requiere instalaciones complejas, dependencias de Node.js ni servidores de desarrollo local.

1. Descarga o clona este repositorio.
2. Asegúrate de tener el archivo `index.html` en tu equipo. (La imagen principal está incrustada en formato Base64, por lo que no necesitas recursos gráficos externos para la visualización básica).
3. Haz doble clic en el archivo `index.html` para abrirlo en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).
4. Completa el modal de registro y comienza la interacción.

## 📝 Notas de Desarrollo

* **Responsividad:** El diseño se adapta a pantallas de dispositivos móviles modificando la estructura de Grid a una sola columna mediante Media Queries (`@media (max-width: 920px)` y menores).
* **Privacidad de Datos:** Los datos del estudiante (nombre y correo) se solicitan y manejan exclusivamente a nivel local en el navegador (en tiempo de ejecución). Estos datos no se almacenan en ningún servidor y solo se envían si el usuario decide utilizar el botón final para abrir su cliente de correo.
* **Diseño:** El uso de fondos oscuros, tipografías con serifa (Cormorant Garamond), y un espacio negativo amplio son decisiones de diseño intencionales para emular la estética de las marcas de lujo analizadas bajo el arquetipo de "El Amante".

---
*Desarrollado para la actividad de Análisis Arquetípico Visual - d3magindesign.*