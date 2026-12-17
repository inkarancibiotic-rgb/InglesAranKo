# EnglishNK v2

Profesor personal de inglés por voz para preparar el B1 Preliminary y el B2 First. Es una PWA que se instala en el móvil y usa tu clave de Gemini.

## Novedades de la v2
- Escucha continua: el micrófono se abre solo y vuelve a abrirse cuando el profesor termina de hablar. Toca la cara para pausar o reanudar.
- Cara fija arriba y la conversación debajo, con su propio scroll.
- Tres profesores: Liam (irlandés de 50 años, inglés de EE. UU.), Emma (EE. UU.) y Oliver (Reino Unido), con cuatro gestos: en espera, escuchando, pensando y hablando.
- Correcciones en tarjeta con el botón «¿Por qué?».
- Nota al terminar cada clase (corrección, complejidad y vocabulario, de 1 a 5) e historial en «Progreso».
- Repaso de vocabulario: las palabras de cada clase vuelven a salir a los 1, 3, 7, 14 y 30 días.
- Vocabulario de trabajo (urgencias y toxicología, 60 palabras): el profesor usa 5 en cada clase. Pendiente de que lo valides.
- Ajustes: tipo de clase (conversación, vocabulario, examen B1, examen B2), longitud de las respuestas, correcciones sobre la marcha o al final, explicaciones en español o en inglés.
- Racha de días y recordatorio diario para el calendario.

## Actualizar desde la v1
En el repositorio `EnglishNK`: **Add file → Upload files**, sube todos los archivos y pulsa **Commit changes** (se sustituyen los antiguos). Cierra la app y ábrela dos veces, hasta que ponga **v2**. El progreso del curso se conserva.

## Instalar desde cero
1. En github.com: **+ → New repository**, nombre `EnglishNK`, **Public**.
2. Sube todos los archivos sueltos (no la carpeta) y pulsa **Commit changes**.
3. **Settings → Pages**: `main` y `/ (root)`, **Save**.
4. Abre `https://inkarancibiotic-rgb.github.io/EnglishNK/` en Chrome y pulsa **Instalar EnglishNK**.
5. **Ajustes**: pega tu clave de Gemini, elige profesor, voz y tipo de clase, y pulsa **Guardar ajustes**.

## Uso
- **Empezar clase**: el profesor saluda y se abre el micrófono. Habla cuando se ponga el piloto rojo.
- La línea amarilla **YOUR ANSWER** es una respuesta que puedes leer. Di «stop suggestions» para quitarla.
- **Guardar** guarda el progreso a mitad de clase. **Terminar clase** (o di «end class») cierra con nota, palabras nuevas y progreso.
- Si pasan unos segundos de silencio seguidos, la escucha se pausa: toca la cara para seguir.

## Copia de seguridad
Todo (curso, notas, repaso, racha) está solo en el móvil. **Ajustes → Descargar copia** de vez en cuando; para recuperarlo, **Importar copia**.

## Avisos
- La clave de Gemini se guarda solo en el móvil y no va en GitHub.
- En algunos móviles, Android pita cada vez que se abre el micrófono [NO VERIFICADO en el A53].
- El recordatorio es un archivo de calendario: ábrelo tras descargarlo. Que Google Calendar lo importe desde el móvil está [NO VERIFICADO].
- No digas datos reales de pacientes: el dictado y las respuestas pasan por Google.
