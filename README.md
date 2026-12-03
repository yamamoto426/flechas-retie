# Flechas · Cambio de estado · RETIE

App web instalable (PWA) para calcular flechas, cambio de estado y verificación RETIE de líneas de transmisión. Funciona sin internet una vez instalada.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (ej. `flechas-retie`).
2. Sube todos los archivos de esta carpeta a la raíz del repositorio.
3. Ve a **Settings → Pages**, en *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
4. En 1–2 minutos tendrás la app en `https://TU-USUARIO.github.io/flechas-retie/`.

## Instalar como app
- **Android (Chrome):** abre el enlace y pulsa **⬇ Instalar app** (o menú ⋮ → *Instalar aplicación*).
- **iPhone (Safari):** Compartir → *Añadir a pantalla de inicio*.
- **PC (Chrome/Edge):** icono de instalar en la barra de direcciones.

## Actualizar
Al cambiar `index.html`, sube también un nuevo número en `CACHE` dentro de `sw.js` (`flechas-retie-v2`, etc.) para que los celulares reciban la versión nueva.

## Icono
El icono de la app está en raíz del repo (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-48.png`). Para cambiarlo, reemplaza esos PNG manteniendo los nombres y sube un nuevo número de versión en `sw.js`.
