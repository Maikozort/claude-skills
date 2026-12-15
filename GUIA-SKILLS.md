# Guía fácil de mis skills de Claude Code

Una **skill** es como un manual que Claude lee antes de hacer un trabajo. Le dice paso a paso cómo hacerlo bien.

**No tienes que llamarlas por su nombre.** Si pides algo que una skill cubre ("hazme el copy de este video"), Claude la usa sola. Si quieres forzarla, escribe `/nombre-de-la-skill` (por ejemplo `/publicar`).

Cada skill viene explicada así:

- **Qué hace:** en una frase, sin tecnicismos.
- **Úsala cuando:** la situación en la que te sirve.
- **Dile algo como:** un ejemplo de lo que le puedes escribir.

---

## Índice

1. [Publicar videos en redes](#1-publicar-videos-en-redes) — publicar, analizar-video, copy, portada, ficha-*
2. [Ver y entender videos](#2-ver-y-entender-videos) — watch
3. [Instagram](#3-instagram) — ig-*
4. [YouTube](#4-youtube) — yt-*
5. [Hacer videos con código: HyperFrames](#5-hacer-videos-con-código-hyperframes)
6. [Hacer videos con código: Remotion](#6-hacer-videos-con-código-remotion)
7. [Voz y audio](#7-voz-y-audio) — voicestudio
8. [Diseño web](#8-diseño-web) — design-taste-frontend, web-design-guidelines
9. [Programar y revisar código](#9-programar-y-revisar-código) — ponytail, security-audit, graphify, playwright-cli
10. [Mejorar Claude Code](#10-mejorar-claude-code) — find-skills, claude-automation-recommender
11. [Flujos recomendados](#11-flujos-recomendados-combinar-skills)
12. [Skills que llegan con plugins](#12-skills-que-llegan-con-plugins-no-están-en-este-repo)

---

## 1. Publicar videos en redes

Estas skills trabajan en equipo. **`publicar` es la jefa** y llama a las demás. Las demás también se pueden usar solas.

### `publicar` ⭐ (la más importante)
- **Qué hace:** te deja listo todo para subir un video: título, descripción, hashtags, qué poner en cada casilla de cada red y el prompt de la portada.
- **Úsala cuando:** tienes un video terminado y vas a subirlo a YouTube, Shorts, TikTok, Instagram Reels o Facebook Reels.
- **Cómo funciona:** primero te hace unas preguntas (de qué trata, en qué redes, qué idioma). Luego analiza el video, escribe el copy, llena las fichas y arma la portada.
- **Dile algo como:** *"Voy a subir este video a TikTok y YouTube Shorts: C:\...\clip.mp4"*

### `analizar-video`
- **Qué hace:** "mira" tu video en tu computador. Saca fotos de varios momentos y lo transcribe (con ffmpeg y Whisper). Luego te dice de qué trata, cuál es el mejor momento para el gancho y la portada, qué capítulos tiene y si le falta algo.
- **Úsala cuando:** quieres un resumen o revisión de un video antes de publicarlo.
- **Dile algo como:** *"Revisa este video y dime qué le falta antes de subirlo"*

### `copy`
- **Qué hace:** escribe los textos del video con SEO: títulos, descripciones, gancho (hook), llamado a la acción, hashtags, bloque de redes sociales y comentario fijado. Lo adapta a cada red y puede hacerlo en varios idiomas.
- **Úsala cuando:** solo necesitas los textos, no todo el paquete.
- **Dile algo como:** *"Dame título, descripción y hashtags para un short del tráiler de GTA 6, en español e inglés"*

### `portada`
- **Qué hace:** te escribe un prompt muy detallado para generar la miniatura o portada en ChatGPT, Gemini, Midjourney, Firefly, Ideogram u otro. Incluye el texto grande, la composición, los colores y las zonas seguras (para que la interfaz de la red no tape nada).
- **Úsala cuando:** necesitas miniatura de YouTube (16:9) o portada vertical (9:16) para Shorts, TikTok o Reels.
- **Dile algo como:** *"Hazme el prompt de la miniatura para este video"*

### `ficha-youtube`
- **Qué hace:** te dice qué poner en **cada casilla** de YouTube Studio: título, descripción, miniatura, playlists, si es para niños (COPPA), restricción de edad, promoción pagada, uso de IA, capítulos, tags, idioma, licencia, categoría, juego, comentarios, pantalla final y visibilidad.
- **Úsala cuando:** estás en YouTube Studio y no sabes qué marcar.

### `ficha-tiktok`
- **Qué hace:** lo mismo, pero para TikTok: descripción, hashtags, menciones, portada, ubicación, enlace, privacidad, comentarios, dúos y stitch, contenido de marca, etiqueta de IA, derechos del sonido, calidad, idioma y restricción de edad.

### `ficha-instagram`
- **Qué hace:** lo mismo, pero para Instagram Reels: portada, descripción, hashtags, encuesta, colaboradores, ubicación, nombre del audio, etiqueta de IA, productos, programación, calidad, traducción, likes y comentarios.

### `ficha-facebook`
- **Qué hace:** lo mismo, pero para "Crear reel" de Facebook: descripción, personas, ubicación, sentimiento, portada, audio, subtítulos (.srt), audiodescripción, quién lo ve, remixes, etiqueta de IA, grupos, historia, lista de reproducción y promoción.

> **Truco:** con cualquiera de las `ficha-*` le puedes preguntar por una casilla suelta, por ejemplo *"¿qué pongo en 'Contenido de marca' en TikTok?"*

---

## 2. Ver y entender videos

### `watch`
- **Qué hace:** le permite a Claude "ver" un video, sea un **link** (YouTube, TikTok, etc.) o un archivo de tu PC. Lo descarga, saca fotos de varios momentos y consigue la transcripción. Así puedes hacerle preguntas sobre el video.
- **Úsala cuando:** quieres saber de qué trata el video de otro creador, sacar ideas o resumirlo.
- **Dile algo como:** *"Mira este video y dime qué gancho usa en los primeros 5 segundos: https://..."*
- **Diferencia con `analizar-video`:** `watch` sirve para **cualquier** video, incluidos links. `analizar-video` está pensada para **tu** video antes de publicarlo.

---

## 3. Instagram

Todas empiezan por `ig-`. Sirven para crecer en Instagram con contenido que suene a persona y no a robot.

| Skill | Qué hace (fácil) | Dile algo como |
|---|---|---|
| `ig-reel` | Convierte una idea en un guion de Reel: varias opciones de gancho (de 26 fórmulas), lo que dices, el texto en pantalla y los tiempos. Las califica antes de que grabes. | *"Hazme un reel sobre los 5 detalles del tráiler de GTA 6"* |
| `ig-caption` | Escribe la descripción del post: la primera línea (la que se ve antes del "...más"), el cuerpo, una sola petición al público, palabras de búsqueda y 3 hashtags. | *"Escríbeme el caption de este reel"* |
| `ig-carousel` | Arma un carrusel: una portada que dé ganas de deslizar, el texto de cada slide y las imágenes en 1080x1350 listas para subir. | *"Convierte esta lista en un carrusel"* |
| `ig-story` | Planea las historias del día: qué va en cada pantalla, qué sticker usar (encuesta, pregunta…) y cuál lleva a la gente a escribirte por DM. | *"¿Qué subo hoy a historias?"* |
| `ig-plan` | Arma tu semana en Instagram: qué publicar, en qué formato, a qué hora y con quién interactuar. | *"Planéame la semana en Instagram"* |
| `ig-viral` | Busca los reels que están funcionando **ahora** en tu nicho, los ordena según cuánto superaron lo normal de su cuenta y te dice qué fórmula de gancho usó cada uno. | *"¿Qué está pegando ahora en reels de gaming?"* |
| `ig-audit` | Revisa lo que **ya** publicaste: qué funcionó, por qué y qué dejar de hacer. Le pegas tus estadísticas. | *"Lee mis estadísticas y dime qué está funcionando"* |
| `ig-profile` | Califica tu perfil de 0 a 100 con 12 criterios (nombre, bio, link, destacadas, posts fijados, feed) y te reescribe lo que esté flojo. | *"Califica mi perfil de Instagram"* |
| `ig-repurpose` | Toma algo largo (video de YouTube, podcast, directo, blog) y lo convierte en una semana de reels y carruseles. | *"Convierte este video largo en reels"* |
| `ig-comment` | Escribe comentarios para los posts de **otros**, que suenen a persona con opinión y no a bot. | *"Dame un comentario para este reel"* |
| `ig-reply` | Responde los comentarios de **tus** posts y te dice cuáles vale la pena contestar (incluye haters y posibles clientes). | *"Ayúdame a responder estos comentarios"* |
| `ig-dm` | Escribe mensajes directos que sí reciben respuesta: primer mensaje, propuesta de colaboración a una marca y los seguimientos. | *"¿Qué le escribo a esta marca para una colab?"* |
| `ig-human` | Le quita a cualquier texto la "huella de IA": guiones largos (—), palabras típicas de ChatGPT y caracteres invisibles. Luego lo pasa por 5 chequeos. | *"¿Esto suena a IA? Humanízalo"* |

> **Tip:** `ig-human` sirve para **cualquier** texto, no solo de Instagram. Úsala antes de publicar algo escrito con IA.

---

## 4. YouTube

Todas empiezan por `yt-`.

| Skill | Qué hace (fácil) | Dile algo como |
|---|---|---|
| `yt-script` | Convierte una idea en guion: opciones de gancho (de 21 fórmulas) con puntaje y el guion completo con los momentos de retención marcados. | *"Escríbeme el guion de mi próximo video"* |
| `yt-package` | Crea el **título y el texto de la miniatura juntos**, como pareja, y revisa que no se corten, no se repitan y no sean vagos. | *"Dame ideas de título, mi CTR está bajo"* |
| `yt-seo` | Escribe la descripción, los tags y el texto para búsquedas, pensando en lo que una persona real escribe en el buscador. | *"Escríbeme la descripción y los tags"* |
| `yt-chapters` | Saca los capítulos (marcas de tiempo) desde la transcripción y revisa que cumplan las reglas de YouTube para que aparezcan. | *"Ponle capítulos a este video"* |
| `yt-shorts` | Encuentra dentro de un video largo los momentos que funcionan solos como Short y los escribe. | *"¿Qué partes de este video sirven como shorts?"* |
| `yt-edit` | Lee la transcripción de una grabación cruda y te da una lista de cortes con tiempos exactos: silencios, muletillas ("eh…") y tomas repetidas. | *"Dime qué cortar, me enredé mucho"* |
| `yt-retention` | Lee el reporte de retención de YouTube Studio, encuentra dónde se va la gente y te dice qué cambiar. | *"¿Por qué la gente deja de ver en el minuto 2?"* |
| `yt-audit` | Revisa tu canal completo: miniaturas y títulos, constancia, los primeros 15 segundos y qué arreglar primero. | *"Audita mi canal, ¿por qué no crece?"* |
| `yt-viral` | Busca qué está funcionando en tu nicho, lo ordena según cuánto superó lo normal de su canal y te dice la fórmula. | *"¿Qué videos de gaming están explotando?"* |
| `yt-plan` | Planea la semana o el mes de subidas según el tiempo que de verdad tienes. | *"Planéame el mes en YouTube"* |
| `yt-comment` | Responde comentarios con tu estilo y te dice cuáles vale la pena contestar. | *"Responde estos comentarios"* |

---

## 5. Hacer videos con código: HyperFrames

**HyperFrames** crea videos escribiendo una página web (HTML) que luego se convierte en video. Sirve para intros, explicativos, gráficos animados, títulos, subtítulos, clips verticales, etc. **`hyperframes` es la principal** y siempre se lee primero.

### `hyperframes` ⭐
- **Qué hace:** es el manual base para crear, editar, animar o exportar cualquier video con HyperFrames: tráileres de lanzamiento, explicativos, videos musicales, gráficos, mapas, clips verticales, títulos, subtítulos y overlays.
- **Dile algo como:** *"Hazme una intro animada de 5 segundos para Mogameson"*

### `hyperframes-cli`
- **Qué hace:** explica los comandos de la herramienta: crear proyecto, revisar, ver fotogramas, editar la línea de tiempo, previsualizar, exportar (en tu PC o en la nube) y publicar. También ayuda cuando algo falla al exportar.

### `hyperframes-registry`
- **Qué hace:** un catálogo de unos **450 efectos y piezas listas**: transiciones, overlays, títulos, texto animado, subtítulos, gráficos, mapas, 3D, movimientos de cámara, glitch, grano de película, líneas tipo TV vieja…
- **Por qué importa:** antes de hacer un efecto a mano, Claude busca aquí si ya existe.

### `media-use`
- **Qué hace:** consigue o crea los materiales del video: música, efectos de sonido, imágenes, íconos, logos, voz en off, avatar, video generado, transcripción, recortes de fondo y corrección de color. También arregla clips oscuros o apagados y mezcla el audio.

### `figma`
- **Qué hace:** trae diseños de Figma a un video de HyperFrames: logos, colores de marca, componentes y storyboards convertidos en animación.
- **Úsala cuando:** pegas un link de figma.com.

### `slideshow`
- **Qué hace:** hace **presentaciones para exponer en vivo** (no un video): diapositivas, elementos que aparecen uno por uno, modo presentador con notas.

### `reverse-any-video`
- **Qué hace:** toma un video que ya existe y lo **reconstruye como proyecto editable**, comparándolo cuadro por cuadro con el original.
- **Úsala cuando:** quieres recrear el estilo de un video que viste. Ojo: úsala para tu propio contenido o como referencia de estilo, no para copiar trabajos ajenos tal cual.

### `style-sampling`
- **Qué hace:** hace un episodio nuevo **sobre tu tema** en un estilo ya probado: Collage Explainer, Finance Explainer, explicativo científico animado, explicativo 3D de marca o True Crime 3D.
- **Diferencia con `reverse-any-video`:** esta copia un **estilo**; aquella recrea **un video concreto**.

### `remotion-to-hyperframes`
- **Qué hace:** pasa animaciones hechas con otras herramientas (Remotion, Lottie, Three.js, After Effects, Blender…) a HyperFrames y verifica que queden iguales.

### `lemo-opuscar`
- **Qué hace:** dirige y produce un cortometraje hecho solo con código, en estilos artísticos de su biblioteca: pintura al óleo, acuarela, ukiyo-e (grabado japonés), informe satelital, despiece de producto, etc. También ayuda a escoger estilo o crear uno propio.
- **Dile algo como:** *"Hazme un corto estilo acuarela sobre la historia de Vice City"*

---

## 6. Hacer videos con código: Remotion

**Remotion** es otra forma de hacer videos con código (con React). Es una alternativa a HyperFrames. **`remotion-best-practices` es la puerta de entrada** y manda a las demás.

| Skill | Qué hace (fácil) |
|---|---|
| `remotion-best-practices` ⭐ | La puerta de entrada: decide qué otra skill de Remotion hace falta. |
| `remotion-create` | Crea un proyecto de video nuevo desde cero. |
| `remotion-studio` | Abre la vista previa para ver el video mientras se trabaja. |
| `remotion-render` | Exporta el video final (MP4, etc.). |
| `remotion-captions` | Transcribe el audio y pone subtítulos animados (tipo TikTok). |
| `remotion-markup` | Buenas prácticas de contenido, animaciones y efectos. |
| `remotion-maps` | Animaciones de mapas (rutas, zoom a ciudades…). |
| `remotion-multimedia` | Manejo de archivos de audio y video dentro del proyecto. |
| `remotion-interactivity` | Prepara el video para que tenga partes interactivas. |
| `remotion-saas` | Construir una app o servicio que genere videos con Remotion. |
| `remotion-docs` | Busca en la documentación oficial de Remotion. |
| `remotion-upgrade` | Actualiza Remotion y sus paquetes a la última versión. |

> **¿HyperFrames o Remotion?** Para videos nuevos, HyperFrames tiene más piezas listas (catálogo, media-use, estilos). Usa Remotion si el proyecto ya está hecho en Remotion.

---

## 7. Voz y audio

### `voicestudio`
- **Qué hace:** genera voz en tu computador con voces guardadas o diseñadas, transcribe audio y automatiza doblajes o narraciones con VoiceStudio.
- **Úsala cuando:** necesitas una voz en off, doblar un video a otro idioma o pasar un audio a texto.
- **Dile algo como:** *"Narra este guion con mi voz guardada"*

---

## 8. Diseño web

### `design-taste-frontend`
- **Qué hace:** dirección de arte para páginas web, basada en el estudio de 247 sitios premiados. Propone idea, composición, tipografía, colores y secciones. Revisa el resultado en un navegador real y corrige con capturas hasta que no parezca "hecho con IA".
- **Úsala cuando:** haces o mejoras una landing, portafolio, página de producto o cualquier web pública. **No** sirve para dashboards ni pantallas de app.
- **Dile algo como:** *"Esta landing se ve genérica, hazla ver premium"*

### `web-design-guidelines`
- **Qué hace:** revisa el código de tu interfaz contra las guías de diseño web de Vercel: accesibilidad, usabilidad y buenas prácticas.
- **Dile algo como:** *"Revisa la accesibilidad de mi página"*

---

## 9. Programar y revisar código

### `ponytail` (y su familia)
"Modo dev senior perezoso": hace **el cambio más pequeño que resuelve el problema**, sin complicarse, y explica en palabras simples.

| Skill | Qué hace (fácil) |
|---|---|
| `ponytail` | Activa el modo. Niveles: `lite`, `full` (normal) y `ultra`. Ejemplo: `/ponytail ultra` |
| `ponytail-review` | Revisa un cambio o commit: si la lógica está bien, si es seguro, si aguanta carga, si tiene pruebas y si sobra código. |
| `ponytail-audit` | Revisa **todo** el repositorio: bugs, huecos de seguridad, partes lentas y qué borrar o unir. Solo reporta, no cambia nada. |
| `ponytail-debt` | Lista todos los "atajos" (`shortcut:`) que quedaron pendientes en el código, como una lista de deudas. |
| `ponytail-gain` | Muestra cuánto ahorra ponytail (código, costo y velocidad). |
| `ponytail-help` | Guía rápida de niveles y comandos. |

### `security-audit`
- **Qué hace:** revisa la seguridad de tu código, APIs o servicios y busca vulnerabilidades. Puede hacer una auditoría completa con reporte.
- **Dile algo como:** *"¿Esta API de Vortyx tiene huecos de seguridad?"*

### `graphify`
- **Qué hace:** convierte un proyecto (código, documentos, imágenes, videos) en un **mapa de conocimiento**. Muestra qué archivo se conecta con cuál y cuáles son las piezas centrales, y permite hacerle preguntas.
- **Úsala cuando:** llegas a un proyecto grande y quieres entender cómo está armado.

### `playwright-cli`
- **Qué hace:** controla un navegador automáticamente para probar páginas web: hace clic, llena formularios, toma capturas y corre pruebas.
- **Dile algo como:** *"Prueba que el login de mi app funcione"*

---

## 10. Mejorar Claude Code

### `find-skills`
- **Qué hace:** busca e instala skills nuevas cuando quieres hacer algo y no sabes si ya existe una.
- **Dile algo como:** *"¿Hay alguna skill para editar podcasts?"*

### `claude-automation-recommender`
- **Qué hace:** analiza un proyecto y te recomienda qué automatizar en Claude Code: hooks, subagentes, skills, plugins y servidores MCP.
- **Dile algo como:** *"¿Qué automatizaciones me recomiendas para este proyecto?"*

---

## 11. Flujos recomendados (combinar skills)

**🎮 Subir un clip de gaming a todas las redes**
1. `publicar`: te hace las preguntas y coordina todo.
2. Por dentro usa `analizar-video`, `copy`, las `ficha-*` y `portada`.
3. `ig-human` para que los textos no suenen a IA.

**📹 Video largo de YouTube, de la idea a los shorts**
1. `yt-viral`: qué está funcionando.
2. `yt-script`: el guion.
3. *(grabas)*
4. `yt-edit`: qué cortar.
5. `yt-package`: título y miniatura, más `portada` para el prompt de la imagen.
6. `yt-seo` + `yt-chapters`.
7. `yt-shorts` o `ig-repurpose`: sacar clips verticales.
8. Días después: `yt-retention` para ver dónde se fue la gente.

**📱 Semana en Instagram**
1. `ig-plan`
2. `ig-reel`, `ig-carousel` e `ig-story` para cada pieza.
3. `ig-caption`
4. `ig-reply` e `ig-comment` para la interacción.
5. Fin de mes: `ig-audit`.

**🎬 Intro o motion graphic**
1. `hyperframes`
2. `hyperframes-registry`: efectos listos.
3. `media-use`: música, sonidos y voz (o `voicestudio`).
4. Exportar con `hyperframes-cli`.

---

## 12. Skills que llegan con plugins (no están en este repo)

Estas no viven en esta carpeta. Llegan sincronizadas desde tu cuenta de claude.ai o con plugins, así que no hay que subirlas a git. Igual las tienes disponibles:

| Grupo | Para qué sirve |
|---|---|
| **marketing:** (`campaign-plan`, `content-creation`, `draft-content`, `email-sequence`, `seo-audit`, `brand-review`, `competitive-brief`, `performance-report`) | Planear campañas, escribir contenido de marketing, secuencias de correos, auditorías SEO, revisar que algo cuadre con la marca, analizar competencia y hacer reportes de resultados. |
| **data:** (`analyze`, `build-dashboard`, `create-viz`, `explore-data`, `sql-queries`, `statistical-analysis`…) | Analizar datos, hacer dashboards, gráficos y consultas SQL. |
| **design:** (`design-critique`, `accessibility-review`, `ux-copy`, `design-system`, `user-research`…) | Críticas de diseño, accesibilidad, textos de interfaz e investigación de usuarios. |
| **productivity:** (`task-management`, `memory-management`, `start`, `update`) | Manejar tareas y memoria de trabajo. |
| **adobe-for-creativity:** (`adobe-create-social-variations`, `adobe-resize-photos-and-videos`, `adobe-edit-quick-cut`, `adobe-design-from-template`, `adobe-fonts`…) | Usar herramientas de Adobe: redimensionar para cada red, cortes rápidos de video, plantillas de Express, fuentes y PDFs. |
| **anthropic-skills:** (`pdf`, `docx`, `xlsx`, `pptx`, `canvas-design`, `skill-creator`, `deep-research`…) | Crear y editar PDF, Word, Excel y PowerPoint, diseño visual, crear skills nuevas e investigación profunda. |
| **postiz** | Programar posts en más de 28 redes. |
| **discord:** (`access`, `configure`) | Configurar el canal de Discord con Claude. |

---

*Para actualizar esta guía cuando instales una skill nueva, pídele a Claude: "actualiza la guía de skills y súbela a git".*
