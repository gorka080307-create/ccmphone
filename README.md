# Teléfono · simulador de llamadas del Grupo CCM

App web (PWA) con aspecto de la app Teléfono del iPhone y cristal líquido. Sincroniza los contactos del juego por Firebase.

## Subirla a GitHub Pages
1. En el mismo repositorio del juego, crea una carpeta `llamadas` y sube estos archivos: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
2. Ábrela en Safari del iPhone: `https://TU-USUARIO.github.io/TU-REPO/llamadas/`.
3. Compartir → «Añadir a pantalla de inicio».

Al estar en el mismo sitio web que el juego, coge sola la configuración de Firebase (si ya la tienes puesta en el juego) y descarga los contactos.

## Uso
- **Simulador** (arriba a la izquierda): sincronizar con el juego, importar una copia `.json`, programar una llamada entrante, llamadas aleatorias, sonido, vibración y voz.
- **Llamar:** desde Contactos, Recientes, Favoritos o el Teclado. Suena el tono de llamada de línea, tarda en contestar (3-6 tonos) y a veces no contesta o rechaza.
- **Recibir:** programa una llamada y deja la app abierta con la pantalla encendida.

## Contactos y sincronización
- Los contactos salen del juego con su **cargo** y empresa, y el teléfono es el mismo que ves en el juego. Cada minuto se actualizan: si contratas o despides gente o creas puestos, cambian solos (aviso «N contactos nuevos · M bajas»).
- **Editar:** en la ficha de un contacto → «Editar» (nombre, cargo, teléfono). «+» en Contactos añade uno manual. «Restaurar» vuelve al original. El nombre, el cargo y el teléfono que cambies se envían a Firebase (`/ccmx/ren` y `/ccmx/phones`) y el juego los aplica en su próxima sincronización (el nombre se cambia en todo el juego: correos, directivos, negocios…). El correo electrónico solo cambia en la app.
- **Llamadas del juego:** de vez en cuando (no siempre) un correo importante o tu jefe de gabinete te llaman; la app lo consulta cada 40 s mientras está abierta.
- En las reglas de Firebase añade también la ruta `ccmx` (el juego te las muestra en Ajustes → Sincronización).

## Límites de iOS
Una web no puede sonar en segundo plano ni con el móvil bloqueado. El sonido necesita que hayas tocado la pantalla al menos una vez.
