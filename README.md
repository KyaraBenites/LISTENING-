# Listening Lab — Road to Band 9

Sitio web estático independiente. No es una aplicación oficial de IELTS. No necesita servidor de aplicaciones, claves API ni instalación de dependencias.

## Publicar en GitHub Pages
1. Descomprime `Listening_Lab_GitHub.zip`.
2. Crea un repositorio en GitHub. Sube los archivos de la raíz del ZIP (index.html, style.css, app.js, bank.js, audio-meta.js, bank.json, README.md y .nojekyll).
3. Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
4. Abre la URL que GitHub Pages indique. No es necesario instalar nada.

## Audio
El ZIP de la web es ligero. El ZIP incluye la primera pista de demostración. La voz inglesa del navegador puede funcionar sin archivos, dependiendo del dispositivo. Para garantizar una alternativa reproducible, usa el paquete separado `Listening_Lab_Audio.zip`: descomprímelo y sube la carpeta `audio/` junto a index.html, o utiliza un alojamiento estático de tu cuenta. Las 48 pistas son MP3 originales sintetizadas con eSpeak; son inteligibles pero de timbre robótico, no grabaciones humanas ni oficiales. No se han subido a ninguna nube. Si alojas archivos en otro sitio, configura la URL base de la carpeta (sin nombre de archivo) en Audio y datos. El navegador debe poder reproducir archivos directos HTTPS; no uses enlaces a pantallas de Drive que requieran autenticación. También puedes cargar archivos locales sin subirlos. En modo estudio se puede saltar por fragmento, repetir y cambiar la velocidad. En modo examen se reproduce una vez y las partes avanzan automáticamente. La voz del navegador y la reproducción automática dependen del dispositivo. Si el audio no empieza, prueba MP3 o Chrome/Edge, y pulsa reproducir.

## Qué hay y qué no hay
- 12 mocks originales abreviados de 4 partes y 40 preguntas cada uno. 480 preguntas con clave propia, evidencia en inglés y explicación en español. No son exámenes oficiales ni tienen duración equivalente a la prueba real. Las pistas duran en conjunto unos 92 minutos. El cronómetro de simulación no convierte el audio abreviado en una prueba auténtica.
- 48 fichas bibliográficas Cambridge IELTS 10–21 (2015–2026, cuatro tests por edición), con hoja de respuestas y reproductor para tus archivos legítimos. No incluyen el contenido, el audio ni las claves del editor. Introduce tu propia clave de 40 líneas, con variantes separadas por `|`.
- Enlace a 30 pruebas independientes adicionales, y enlaces a recursos oficiales.
- Corrección literal por variantes explícitas, sin aproximaciones ni autocorrección. Mayúsculas/minúsculas no afectan; espacios y apóstrofos se normalizan. Las claves de los originales son propias y no están validadas por IELTS. No se intenta simular todas las excepciones de evaluación de IELTS.
- El modo estudio muestra pistas, permite revelar evidencia y repetir. La revisión de errores y el historial se guardan localmente, y pueden exportarse a JSON. El modo examen no muestra explicaciones hasta entregar.
- La equivalencia de band es estimada; un 39/40 en este material no demuestra una puntuación oficial de 9.

## Rutina sugerida
1. Estudia Part 1 y 2 hasta lograr 10/10 a primera escucha.
2. En Part 3 y 4, identifica contrastes y paráfrasis. Lee evidencia solo después de responder.
3. Abre Mis errores, escucha el fragmento y corrige sin copiar la clave. Repite en días distintos.
4. Haz una prueba auténtica de la biblioteca oficial con una sola reproducción y compara tu resultado. Usa los recursos IDP/British Council para familiarizarte con la interfaz real.

## Fuentes
- https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-listening
- https://ielts.org/take-a-test/your-results/ielts-scoring-in-detail
- https://ielts.idp.com/prepare/article-avoid-scoring-zero-ielts-reading-listening
- https://ielts.idp.com/ielts-community/preparation-topics/reading?page=3
- https://takeielts.britishcouncil.org/prepare/ielts-free-practice-mock-tests/academic/listening
- https://ielts.idp.com/about/ielts-familiarisation-tests
- https://shop.cambridge.org/english/exam/ielts
- https://mycampusway.com/practice/ielts-tests/ (inspiración temática y recurso externo; las preguntas, textos y claves del banco integrado son originales.)
