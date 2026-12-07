# AVENTURA GEO — EXPEDICIÓN INTERACTIVA

Actualización visual y de experiencia de juego basada en el proyecto existente.

## Novedades
- Centro de control con mapa de expedición SVG animado y ruta entre los tres mundos.
- Panel de progreso con estrellas y misiones respondidas, calculado a partir del progreso de la sesión.
- Tarjetas de mundos con ilustraciones, descripciones sencillas y etiquetas de inicio/completado.
- Mascota guía en los retos con instrucciones claras para principiantes.
- Animaciones suaves en rutas, satélite, nodos, tarjetas y retroalimentación.
- Mejoras responsive y respeto por `prefers-reduced-motion`.
- Se mantienen todos los sonidos desactivados.

## Funciones conservadas
- Firebase Authentication y Firestore.
- Registro de estudiantes.
- Tres mundos y 30 preguntas.
- Guardado de respuestas y progreso.
- Puntuaciones, insignias y TOP 10.
- `firebase.json` y `firestore.rules` originales.

## Ejecutar
Despliega en Firebase Hosting o sirve el proyecto desde un servidor local. No abras `index.html` con doble clic: los módulos de Firebase requieren un origen web.

## Validación
Se comprobó la sintaxis del módulo JavaScript con Node.js. La conexión con Firebase, el guardado online y la experiencia en dispositivos físicos deben verificarse en el entorno desplegado.
