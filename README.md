# 3 en línea — multijugador online

Juego web responsive de tres en línea. El anfitrión crea una sala y comparte el enlace; el segundo jugador abre ese enlace para unirse.

## Ejecutar localmente
Abre `index.html` en un navegador moderno. Para jugar online, ambos jugadores necesitan internet y el navegador debe poder acceder a PeerJS y al servidor público de señalización PeerJS.

## Publicar gratis en GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube `index.html` y este `README.md` a la raíz del repositorio.
3. En el repositorio entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique la web. Abre la URL HTTPS que te proporciona.
7. Comparte el enlace de la página; el anfitrión pulsa **Nueva partida** y luego **Copiar enlace**.

## Cómo funciona el modo online
La comunicación entre jugadores usa PeerJS/WebRTC y el servicio público de señalización `0.peerjs.com`. No requiere un servidor propio ni una base de datos. El servicio de señalización y la conectividad WebRTC dependen de terceros y de la red de ambos jugadores; no se garantiza disponibilidad permanente. El juego no almacena cuentas ni historial.

## Nota
Para producción o uso frecuente, conviene configurar un servidor PeerJS propio o un servicio de backend/realtime administrado. GitHub Pages solo aloja archivos estáticos; no ejecuta un servidor de juego.
