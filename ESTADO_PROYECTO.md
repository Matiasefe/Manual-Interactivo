# Estado del proyecto

## Resumen Ejecutivo

Guía en HTML, sin servidor, para aprender a usar la interfaz de efeTEST 1.5 y para ubicar el equipo físico. No simula mediciones ni el bus CAN. Se abre cada archivo con doble clic en Chrome.

## Avances Recientes

`descripcion_guia.html` explica, en una sola página, la idea de la guía: el encendido, la rueda del menú y el modelo 3D con conectores y pines. Desde ahí se abren las dos páginas de práctica.

`guia_carga_y_menu.html` recorre la pantalla de carga y el menú. La rueda es circular: Simulación, Trazador de Curva, ST10 y Configuración. El aro queda fijo y los íconos pasan por debajo. El que entra al centro pasa a violeta a mitad del cruce y el frenado usa la curva `backEaseOut`. El paso entre íconos es 35,6 % del ancho para que no toquen el aro. Referencia de movimiento: `video_menu.mp4`.

`modelo_equipo.html` es el volumen del equipo en CSS 3D, sin pegar las fotos. El frente es bajo, con fichas de colores. La tapa lleva las borneras. El panel de la pantalla, las llaves y las perillas siguen la inclinación de los laterales. La trasera tiene el hueco abierto. El modelo arranca con escala 1,9 para ocupar más el recuadro y el arrastre sigue el dedo.

Cada lateral tiene un conector de ejemplo (un cuadrado). Al tocarlo sale una viñeta desde ese punto, con zoom y una línea que lo señala: nombre del conector y 10 pines numerados. Al tocar un pin se abre otra viñeta, también con zoom y línea: un párrafo que explica qué entra o sale por ese pin, y debajo el diagrama en bloques (fuente, sensor, referencia, salida o masa). Los nombres son de ejemplo.

Las fotos de `modelado` (`frente`, `trasera`, `superior`, `lateral derecho`, `lateral izquierdo`) sirven solo para copiar la forma. No alcanzan para reconstruir una malla.

## Siguiente Paso / Tareas Pendientes

- Reemplazar los pines de ejemplo por el pinout real de cada conector, y el diagrama por el circuito que corresponda.
- Sumar el resto de conectores del equipo sobre el mismo volumen.
- Seguir la guía de uso: selección de señales en Simulación, después Trazador de curva, Configuración y ST10. Enseñar el toque, sin medir ni hablar por CAN.

## Decisiones Técnicas

- La explicación de la guía está en `descripcion_guia.html`. La práctica sigue en un HTML por tramo. La guía de pantalla usa los assets de `efeTEST_1.5/TouchGFX/assets/images/`.
- Pantalla de referencia 800×480. Orden de la rueda: Simulación, Trazador de Curva, ST10, Configuración.
- El modelo físico es CSS 3D, no una malla de fotogrametría. Los conectores y las viñetas viven en `modelo_equipo.html`.
- Diagramas de ejemplo: alimentación (`power`), referencia de 5 V (`vref`), señal de entrada (`signal`), salida (`out`) y masa (`gnd`).
