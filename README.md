# EnglishNK

Profesor personal de inglés americano por voz para preparar el B1 Preliminary. Es una PWA que se instala en el móvil y usa tu clave de Gemini.

## Archivos
- `index.html`: la app completa, con el prompt del profesor incluido.
- `prompt_profesor.md`: copia del prompt para leerlo o editarlo. La app no lo lee; si lo cambias, hay que volver a meterlo en `index.html`.
- `sw.js`: permite instalarla y abrirla sin conexión (para la clase hace falta internet).
- `manifest.json` e iconos `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.

## Subir a GitHub
1. En github.com: **+ → New repository**, nombre `EnglishNK`, **Public**, **Create repository**.
2. **uploading an existing file**: arrastra todos los archivos sueltos (no la carpeta) y pulsa **Commit changes**.
3. **Settings → Pages**: en *Branch* elige `main` y `/ (root)`, **Save**.
4. Espera 1-2 minutos y abre en Chrome del móvil: `https://inkarancibiotic-rgb.github.io/EnglishNK/`
5. Pulsa **Instalar EnglishNK** (o menú ⋮ → **Instalar aplicación**).

## Primer uso
1. **Ajustes**: pega tu clave de Gemini, elige una voz en inglés de EE. UU. y la velocidad. Pulsa **Probar voz** y **Guardar ajustes**.
2. **Empezar clase**. El profesor te pregunta si empiezas el curso.
3. Toca la cara para hablar. Cuando termines de hablar, se envía solo. También puedes escribir abajo.
4. La línea amarilla **YOUR ANSWER** es una respuesta que puedes leer en voz alta. Di «stop suggestions» para quitarla.
5. **Terminar clase** (o di «end class»): el profesor se despide y guarda el progreso. **Guardar** lo guarda a mitad de clase.

## Memoria y copia de seguridad
- El progreso del curso (sesiones, vocabulario, errores, temario pendiente, informes) se guarda solo en este móvil.
- Si borras los datos de Chrome o desinstalas la app, se pierde. Usa **Ajustes → Descargar copia** cada semana y guarda el archivo.
- Para recuperarlo: **Ajustes → Importar copia**.
- Si cierras la app a mitad de clase, la clase se recupera durante 3 horas.

## Avisos
- La clave de Gemini se guarda solo en el móvil y no va en GitHub.
- Si no hay voz en inglés, instálala en el móvil: Ajustes → Administración general → Texto a voz [NO VERIFICADO: la ruta exacta cambia según el modelo].
- El dictado y las respuestas pasan por Google. No digas datos reales de pacientes.
