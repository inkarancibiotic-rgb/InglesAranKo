# B1 Reading Coach

Profesor de inglés (PWA) para preparar el B1 Preliminary y avanzar hacia B2. Te pone un párrafo, te escucha mientras lo lees en voz alta, compara palabra por palabra sin interrumpirte y te da el feedback al final de la clase o cada 5, 10 o 15 minutos. Los textos y el feedback los genera Gemini con tu propia clave.

## Archivos

```
index.html             la app
manifest.webmanifest   datos para instalarla como app
sw.js                  service worker (funciona sin conexión la parte local)
icons/                 iconos de la app
```

## Publicarla en GitHub Pages

1. En GitHub, crea un repositorio nuevo (por ejemplo `b1-coach`). Debe ser público: con una cuenta gratuita, GitHub Pages solo publica repositorios públicos. Tu clave de Gemini no va en el repositorio, así que no queda expuesta.
2. Pulsa **Add file → Upload files**, arrastra todo el contenido de esta carpeta (incluida la carpeta `icons`) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos tendrás la dirección: `https://TU-USUARIO.github.io/b1-coach/`.

## Instalarla

- **Android (Chrome):** abre la dirección, menú ⋮ → **Instalar aplicación** (o «Añadir a pantalla de inicio»).
- **Ordenador (Chrome o Edge):** abre la dirección y pulsa el icono de instalar en la barra de direcciones.

## Clave de Gemini

1. Entra en Google AI Studio (aistudio.google.com) y crea una clave en **Get API key**.
2. En la app: **Ajustes → Clave de API de Gemini**, pégala y pulsa **Probar clave**.

La clave se guarda solo en tu dispositivo (no está en GitHub). Si dejas vacío el campo «Modelo», la app elige sola el modelo Flash más reciente disponible para tu clave; si un día falla o te dice que has llegado al límite, escribe ahí el nombre de otro modelo de la lista de Google AI Studio.

## Limitaciones

- El reconocimiento de voz es el del navegador: funciona bien en Chrome (Android y ordenador) y necesita internet. En iPhone es menos fiable.
- La app analiza la transcripción, no el audio: detecta palabras cambiadas, omitidas o añadidas, pero no puede juzgar con certeza tu acento ni tu entonación.
- La voz modelo es la del sistema. Con el acento «Irlandés» usa una voz en-IE si el dispositivo la tiene; si no, una británica.

## Actualizar

Sube los archivos nuevos al repositorio. La app carga la versión nueva de `index.html` la siguiente vez que la abras con conexión (GitHub puede tardar unos minutos en publicarla). Si cambias `sw.js`, `manifest.webmanifest` o los iconos, sube también el número de `CACHE` en `sw.js` (por ejemplo `b1coach-v2`).
