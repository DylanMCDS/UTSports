# IDEA · USports

> Challenge: `<pendiente: nombre y número>` · Event: `<pendiente>`, 2026-12-10 → 2026-12-12 23:59 America/Mexico_City.
> Tags: **[Decided]** · **[Recommended]** · **[To validate]**.
> El documento original completo está en el Apéndice A, sin cambios: es la especificación de alcance y **nada de él se recorta**.
> Cada sección de esta plantilla resume y apunta al Apéndice A; si hay diferencia, manda el Apéndice A.

## 0. Name and brand (fixed at T0)
- Name: **USports** [Decided] · repo: `DylanMCDS/UTSports` · tagline: **"Tu cancha, tu avatar, tus números"** [Decided].
- Estética **"Night Court"** [Decided]: fondo oscuro de cancha de noche, reflectores, brillo cálido, **naranja balón** solo para la acción principal; titulares grandes en mayúsculas tipo marcador; el **avatar bajo el reflector con anillo de luz en los pies** es el sello visual en inicio, revelado, resumen, video y tarjeta.
- Look de referencia: Strava (resumen de actividad), transmisiones deportivas nocturnas, videojuegos deportivos premium. [To validate] El humano elige la dirección visual con screenshots en `/uak-design-lock`.

## 1. One line
For **jugadores de básquetbol amateur** (canchas públicas, ligas de barrio, entrenamientos), who **no miden nada de su juego porque los wearables y sistemas profesionales son caros y piden ponerse algo encima**, **USports** lets them **escanear un QR, tomarse una foto, jugar normal y recibir un resumen tipo Strava con su avatar 3D, sus métricas estimadas por visión, su mapa de calor, un video vertical de highlights y una tarjeta para redes**, unlike **wearables y sistemas profesionales** (caros, invasivos, no pensados para la cancha del parque).
Edge over other teams: sin reloj, sin sensores, sin app, sin registro; un QR + una cámara fija convierten cualquier cancha en "cancha inteligente"; el avatar con la ropa real del día es el protagonista de todo el contenido.

## 2. Users
| Persona | Moment | Need | Flow step |
|---|---|---|---|
| Jugador (protagonista) | Llega a la cancha, juega, sale | Sus números sin ponerse nada, su avatar, contenido para redes | Momentos 0–10 |
| Cancha u organizador | Instala pantalla con QR y cámara fija | Convertir la cancha en "cancha inteligente" con poco equipo; comunidad y visibilidad | Momento 0, estación de cámara |
| Público en redes | Ve la tarjeta o video compartido | Entrar al resumen público y descubrir USports | Momento 10 |
| Presentación o demo | Jueces / cualquiera sin ir a la cancha | Vivir la experiencia subiendo foto y video | §7 del Apéndice A |

## 3. Demo case
Experiencia de demo (Apéndice A §7): subir la foto de un jugador → revelado del avatar; subir un video de un partido grabado con cámara fija; ajustar las 4 esquinas de la cancha (ya pre-acomodadas); "Analizar" → progreso contado como historia → resumen. Botón **"Usar ejemplo"** recorre todo en un clic con un video y una foto de ejemplo con licencia verificada (spike de datos de ejemplo). [To validate: fuente del video de ejemplo]

## 4. Demo flow (each step = one vertical task)
| # | User does | Sees on screen | API | Prio |
|---|---|---|---|---|
| 1 | Escanea el QR de la pantalla de la cancha | Página web inmediata con su código `US-1234`, sin registro | `POST /api/players` | P0 |
| 2 | Se toma la foto de cuerpo entero **en la tablet de la cancha o con su celular** (elige) | Silueta guía, "PONTE DE CUERPO ENTERO", 3-2-1 + flash; alternativa: subir de galería | `POST /api/players/{code}/photo-request` · `POST /api/courts/{id}/photo/{code}` · `POST /api/players/{code}/photo` | P0 |
| 3 | Espera unos segundos | **Wow #1:** su ropa real se llena de color pieza por pieza en un avatar 3D bajo el reflector, celebrando | `POST /api/players/{code}/outfit` | P0 |
| 4 | Juega (o en demo: sube video + 4 esquinas + Analizar) | "Estás en cancha" → "Procesando" con etapas contadas como historia | `POST /api/demo/analyze`, `GET /api/sessions/{id}/progress` | P0 |
| 5 | Abre la cancha en vivo | **Wow #2:** halo de luz que lo sigue solo a él, velocidad en vivo sobre su cabeza, minimapa | `GET /api/sessions/{id}/track` | P0 |
| 6 | Abre su resumen y comparte | **Wow #3:** avatar celebrando + números que cuentan hacia arriba + mapa de calor + highlights + insignias + tarjeta | `GET /api/sessions/{id}/summary` | P0 |

- Wow in one sentence: "Te tomas una foto, juegas, y sales con un avatar tuyo, tus números y un video vertical listo para redes." · seconds until the wow: ≤45 (foto → avatar revelado).
- Plan B: grabación de video del flujo completo (T−50% y T−2 h); "Usar ejemplo" con datos pre-procesados y respuestas de IA grabadas (`demo_data: true`) para correr sin red ni llaves.

## 5. Technical core
- Método [Recommended]: detección de personas + tracking + pose (modelo elegido en spike) → re-identificación del jugador por apariencia de su ropa (foto + atuendo leído) con umbral de confianza (**si no está seguro, no adivina**) → homografía con las 4 esquinas a coordenadas reales de cancha (m) → métricas cinemáticas (distancia con filtro de quietud, velocidad media/máx suavizada, sprints >18 km/h ≥1 s, tiempo en cancha, intensidad), saltos y altura (pose), tiros estimados (pose), mapa de calor y zonas (pintura, media distancia, triple).
- **El LLM no produce ningún número clave.** El LLM lee la ropa (solo la ropa: nunca identidad, edad u origen; sin marcas ni equipos reales) y escribe el título y el tip del coach usando **solo** las cifras calculadas; un validador rechaza cualquier número que no salga de las métricas.
- Honest validation: métricas presentadas como "estimadas por visión"; tiros como estimación ("sabemos que tiraste, no si entró").

## 6. Data (contract in `app/schemas/`)
| Entity | Key fields | Source (license) |
|---|---|---|
| Player | code `US-NNNN`, owner token (privado), name/alias, court_id, state | generado |
| Outfit | playera (color, tipo, número), short (color, franja), tenis, pelo, accesorios, frase de estilo, full_body ok | LLM visión sobre foto privada |
| Court | id, nombre, esquinas (4 px), dimensiones (m), zonas | config / demo |
| Session | id, player, court, estado, progreso por etapa, errores parciales | pipeline |
| Track | frames: t, bbox, court xy, speed, confidence, reason | visión |
| Metrics | distancia, vel media/máx, sprints, saltos (n, cm), tiros est., tiempo en cancha, intensidad[], heatmap, zonas | cálculo |
| Summary | título, métricas, insignias, tip, highlights[], aviso "estimadas por visión", urls públicas | cálculo + LLM validado |

## 7. AI and external APIs (each = a 30-min spike + a recorded fallback)
| Use | Model/API [To validate] | Key owner | Fallback |
|---|---|---|---|
| Leer ropa de la foto + frase de estilo | Claude con visión (ID fijado en `app/config.py`) | `<pendiente>` | respuesta grabada `demo_data: true` |
| Título de sesión + tip del coach | Claude texto | `<pendiente>` | plantilla determinista con números reales |
| Detección / tracking / pose | modelo local (spike CV) | — | tracks pre-calculados del ejemplo |
| Render de video vertical | ffmpeg | — | el resumen llega sin video (falla secundaria) |
| Avatar 3D | modelo rigged CC0 + three.js (spike avatar) | — | avatar estilizado procedural |

## 8. Rubric → evidence
`<pendiente: rúbrica oficial>` — cada tarea P0 apunta al momento del Apéndice A que cubre.

## 9. Scope
Out: **nada del Apéndice A queda fuera.** · Simulated with `demo_data`: solo como fallback etiquetado · UI language: español · Ethics/data: foto y video privados; solo es público lo que el jugador comparte (resumen, avatar, highlights, tarjeta); la IA mira solo la ropa.

## 10. Citable facts (verified on <date>)
| Fact | Source URL |
|---|---|

## 11. Decisiones del equipo posteriores al documento
- [Decided] Caso de uso ideal: una **cámara fija conectada** (IP/RTSP o USB) apunta a la cancha; el servidor graba, sigue al jugador casi en vivo y cierra su sesión cuando sale. Respaldo: un celular o laptop como cámara.
- [Decided] La **tablet de la cancha es un módulo independiente**: muestra el QR y la vista previa del avatar de cada jugador que lo termina.
- [Decided] La **foto de cuerpo entero tiene dos opciones**: en la tablet de la cancha (el jugador pide turno desde su celular) o con su propio celular (cámara trasera/frontal o galería).

---

## Apéndice A · Documento original (alcance completo, sin cambios)

# USports: tu cancha, tu avatar, tus números

> Concepto y enfoque del producto: qué es, para quién es, qué vive el usuario en cada momento y qué sensación debe dejar.

---

## 1. La idea en una frase

Llegas a una cancha de básquetbol, escaneas un QR y te tomas una foto. USports convierte esa foto en un **avatar 3D con la ropa que traes puesta**, una cámara fija te sigue mientras juegas y, cuando sales de la cancha, recibes un **resumen tipo Strava**: cuánto corriste, qué tan rápido fuiste, cuánto saltaste, dónde jugaste, tus mejores jugadas en un video vertical protagonizado por tu avatar y una tarjeta lista para compartir en redes.

**Juegas como siempre.** Sin reloj, sin sensores, sin app que instalar.

## 2. El problema

- En el básquet amateur (canchas públicas, ligas de barrio, entrenamientos) nadie mide nada. El jugador no sabe cuánto corrió, qué tan rápido fue ni desde dónde juega.
- Lo que hoy mide el rendimiento (wearables, sistemas profesionales) es caro, pide ponerse algo encima y no está pensado para la cancha del parque.
- Strava demostró que la gente quiere **ver y presumir** su actividad. El básquet amateur no tiene su "Strava".

## 3. La propuesta

- **Para el jugador:** métricas de su juego sin ponerse nada, un avatar propio que se parece a él ese día y contenido listo para redes.
- **Para la cancha o el organizador:** un QR y una cámara fija bastan para convertir cualquier cancha en una "cancha inteligente". Cada jugador que comparte su resumen trae comunidad y visibilidad.
- **Para quien lo ve en redes:** una tarjeta y un video llamativos que dan ganas de ir a jugar y probarlo.

## 4. El enfoque: experiencia primero y efecto "wow"

El producto se juzga por cómo se siente, no por la tecnología que tiene detrás. Hay tres momentos "wow" que tienen que salir perfectos:

1. **Verte convertido en avatar.** Tu ropa real (color de playera, número, short, tenis, pelo) aparece en un personaje 3D que se revela con luz frente a ti.
2. **Verte destacado en la cancha.** En el video del partido, una luz te sigue solo a ti aunque haya más jugadores, con tu velocidad en vivo sobre tu cabeza.
3. **Ver tu partido en números.** Tu avatar celebrando junto a tus estadísticas, tu mapa de calor y tus mejores jugadas, listo para compartir.

Todo lo demás existe para llegar a esos tres momentos sin fricción.

## 5. Para quién es

- **Jugador:** es el protagonista. Escanea, se toma la foto, juega y recibe su resumen.
- **Cancha u organizador:** pone una pantalla con el QR y una cámara fija apuntando a la cancha.
- **Público en redes:** ve la tarjeta o el video que comparte el jugador y entra a su resumen.
- **Presentación o demo:** cualquiera puede vivir la experiencia subiendo una foto y un video, sin ir a una cancha.

---

## 6. El recorrido del jugador

### Momento 0 · La cancha te invita

- Al llegar a la cancha hay una **pantalla con un QR grande** y una animación sutil que llama la atención sin distraer.
- Una cámara fija ve la cancha. El jugador no tiene que hacer nada con ella.

### Momento 1 · Escaneas el QR

- Apuntas tu celular al QR y se abre una página web. **No instalas nada, no te registras, no das tu correo.**
- Recibes al instante tu **código de jugador** (tipo `US-1234`). Es tu identidad dentro de USports y te acompaña en todo: tu avatar, tu resumen y tu video.
- Siempre sabes en qué paso vas y puedes regresar.

### Momento 2 · Tu foto de cuerpo entero

- La pantalla muestra la cámara con una **silueta de cuerpo entero** como guía y un mensaje grande: **"PONTE DE CUERPO ENTERO"**.
- Normalmente otra persona te toma la foto con la cámara trasera, pero puedes usar la frontal.
- Al tocar "Tomar foto" hay una **cuenta regresiva 3-2-1** y un **flash**. Se siente como una sesión de fotos, no como un trámite.
- Si no das permiso de cámara, te explicamos en palabras simples cómo activarlo y te ofrecemos **subir una foto de tu galería**. Nunca te quedas atorado.

### Momento 3 · Leemos tu estilo

- La inteligencia artificial mira tu foto y entiende **qué traes puesto**: color y tipo de playera, número, short y su franja, tenis, pelo y accesorios. Además escribe una frase divertida de tu estilo (ej. "Rojo de pies a cabeza").
- **Solo mira la ropa.** Nunca juzga quién eres, tu edad ni tu origen, y no usa marcas ni equipos reales.
- Si la foto no sirve (no te ves completo), te lo dice con amabilidad ("Aléjate un poco, queremos verte de cuerpo entero") y vuelves a intentarlo.

### Momento 4 · El revelado de tu avatar (wow #1)

Una secuencia corta de unos 3 segundos:
1. Aparece una **silueta oscura** sobre una línea de cancha que brilla.
2. Un **haz de luz** la recorre de arriba abajo.
3. Tu ropa **se llena de color pieza por pieza**: playera con tu número, short, tenis y pelo.
4. Tu avatar termina **celebrando**, con tu nombre y tu código de jugador.

- El avatar es un personaje 3D atlético y con estilo de videojuego deportivo premium. **Eres tú, versión juego.**
- Siempre aparece **bajo un reflector**, con un anillo de luz en los pies. Es el sello visual de USports.
- Puedes saltarte el revelado si tienes prisa.

### Momento 5 · "Estás en cancha"

- La pantalla confirma **"Estás en cancha"** con tu avatar y tu código.
- Guardas el teléfono y **juegas normal**. No hay nada más que hacer.
- El estado cambia solo: cuando sales de la cancha pasa a **"Procesando"** y luego te avisa que tu resumen está listo.

### Momento 6 · La cámara te sigue (sin que lo notes)

- La cámara ve a todos los jugadores, pero **sabe cuál eres tú** gracias a tu foto y a la ropa que traes.
- Si sales un momento o alguien te tapa, te vuelve a encontrar.
- Te dice cómo te reconoció, en lenguaje humano: **"Te encontramos por la playera roja #23"**.
- **Regla de confianza: si no está seguro de que eres tú, no adivina.** Jamás te entrega las estadísticas de otra persona.
- La sesión termina cuando **sales de la cancha**, no cuando te pierde de vista un instante.

### Momento 7 · Mientras procesamos

- Un anillo de progreso con **etapas contadas como historia**:
  - "Buscándote en la cancha…"
  - "Midiendo tu velocidad…"
  - "Armando tus mejores jugadas…"
  - "Escribiendo tu resumen…"
- El progreso siempre avanza y nunca retrocede.
- Si algo falla, te decimos qué pasó y puedes reintentar. Si falla una parte secundaria (como el video), igual recibes tus números.

### Momento 8 · Tu resumen tipo Strava (wow #3)

Tu página personal del partido, de arriba hacia abajo:
1. **Tu avatar celebrando** bajo el reflector, con un **título para tu sesión** escrito en tono deportivo.
2. **Tus números grandes**, que cuentan hacia arriba al aparecer: **distancia**, **velocidad máxima**, **saltos**, **sprints** y **tiempo en cancha**.
3. **Tu mapa de calor** sobre la cancha: dónde pasaste más tiempo, con un brillo cálido.
4. **Tu intensidad en el tiempo**, con tus mejores jugadas marcadas.
5. **Tu video de highlights** (Momento 9).
6. **Tus insignias**, por ejemplo:
   - **Turbo:** pasaste de 25 km/h.
   - **Resortes:** saltaste más de 50 cm.
   - **Motor:** corriste más de 3 km.
   - **Gatillo:** tiraste 10 veces o más.
   - **Incansable:** más de 30 minutos en cancha.
   - **Rayo:** 15 sprints o más.
   - **Volador:** 30 saltos o más.
7. **Un tip del coach**: un consejo corto y concreto para tu próximo partido.
8. **Un aviso honesto y discreto**: "métricas estimadas por visión".

**Regla de oro:** todo lo que se escribe sobre tu partido usa **solo tus números reales**. Nunca se inventa una cifra para que suene mejor.

### Momento 9 · Tu video de highlights

- Un **video vertical**, hecho para historias de Instagram o TikTok.
- Elige tus **3 mejores momentos**: tu sprint más rápido, tu salto más alto y un tiro o una jugada de mucha intensidad.
- Estructura:
  1. **Intro** con tu avatar, tu nombre y tu código.
  2. Cada jugada **encuadrada siguiéndote**, con un **anillo de luz bajo tus pies**.
  3. **Una tarjeta con el dato** de cada jugada (ej. "31.4 km/h").
  4. **Cierre** con tus estadísticas y la marca.
- Ligero y listo para subir: arranca al instante.

### Momento 10 · Compartir

- Una **tarjeta visual** con tu avatar, tus números y tu mapa de calor, en formato **historia** y **cuadrado**.
- Desde el celular se comparte directo a tus apps (Instagram, WhatsApp…). Si no se puede, la descargas o copias el enlace.
- El enlace se ve bien al pegarlo en redes: muestra la tarjeta como vista previa.
- Quien abre tu enlace ve tu resumen público y descubre USports.

---

## 7. La experiencia de demo

Para presentar el proyecto sin ir a una cancha:
1. **Subes la foto de un jugador** → vives el mismo revelado del avatar.
2. **Subes un video de un partido** grabado con cámara fija.
3. **Marcas las 4 esquinas de la cancha** sobre la primera imagen del video. Ya vienen casi acomodadas y solo las ajustas.
4. Tocas **"Analizar"**, ves el progreso contado como historia y llegas a **tu resumen**.

También hay un botón **"Usar ejemplo"** para recorrerlo todo en un clic.

## 8. La cancha en vivo (wow #2)

Una vista para pantallas grandes o para el propio jugador:
- **El video del partido** con todo un poco más oscuro, menos tú: a ti te sigue un **halo de luz**, con tu mini avatar y tu **velocidad en vivo** encima.
- Al lado: **"Siguiendo a [tu nombre]"**, tu velocidad ahora, tu velocidad máxima, tu distancia y un **minimapa** de la cancha con tu rastro de los últimos segundos.
- Se ve fluido, como una transmisión deportiva profesional.
- **Tu video es tuyo:** solo tú puedes ver la grabación original de tu sesión.

---

## 9. Principios de la experiencia

### Se siente como una transmisión deportiva de noche
- Estética **"Night Court"**: fondo oscuro como una cancha de noche, **reflectores**, brillo cálido y un **naranja balón** solo para la acción principal de cada pantalla.
- Titulares grandes en mayúsculas, como un marcador, y números que se leen de lejos.
- El **avatar bajo el reflector** es el elemento que hace reconocible a USports en todas partes: inicio, revelado, resumen, video y tarjeta.
- El mapa de calor se ve como **manchas de luz suaves**, no como una tabla.

### Habla como un compañero de equipo
- Todo en español, con lenguaje humano y deportivo. Nada de términos técnicos.
- Los errores dicen qué pasó y qué hacer, y siempre hay un botón para seguir.

### Nunca te deja atorado
- Cada pantalla tiene su versión **cargando** (con la forma del contenido, sin saltos), **error** (con reintento) y **vacía** (qué falta y cómo conseguirlo).
- Siempre hay un camino alternativo: si no hay cámara, subes una foto; si falla algo secundario, igual recibes lo principal.

### Rápido y sin fricción
- Sin registro, sin descargas y sin contraseñas. Del QR a "Estás en cancha" en menos de un minuto.
- Primero pensado para celular. Cuidado también en pantallas grandes.

### Para todos
- Si tu teléfono pide **menos movimiento**, no hay animaciones: ves directo el resultado final.
- Buen contraste, textos legibles y navegable con lector de pantalla.

### Honesto
- Las métricas se presentan como **"estimadas por visión"**. No prometemos precisión de laboratorio.
- Los tiros se cuentan como estimación: sabemos que tiraste, no si entró.
- Nunca se inventa un número para que el resumen suene mejor.

### Tu imagen es tuya
- Tu foto y tu video son **privados**. Solo es público lo que tú decides compartir: tu resumen, tu avatar, tu video de highlights y tu tarjeta.
- La IA solo mira tu ropa, nunca tu identidad.
- Si no estamos seguros de que eres tú, preferimos no darte datos antes que darte los de otra persona.

---

## 10. Qué medimos (en palabras simples)

| Métrica | Qué significa para el jugador |
|---|---|
| **Distancia** | Cuánto recorriste en total; si estás quieto, no suma |
| **Velocidad media y máxima** | Qué tan rápido te moviste, en km/h |
| **Sprints** | Cuántas veces corriste a fondo (más de 18 km/h durante al menos 1 s) |
| **Saltos** | Cuántas veces saltaste y qué tan alto (en cm) |
| **Tiros (estimados)** | Cuántas veces lanzaste al aro |
| **Tiempo en cancha** | Cuánto tiempo jugaste de verdad |
| **Intensidad** | Cómo subió y bajó tu ritmo durante el partido |
| **Mapa de calor** | Dónde pasaste más tiempo en la cancha |
| **Zonas** | Qué parte jugaste en la pintura, en media distancia y en el triple |

## 11. Lo que debe sentir el usuario

- **Al escanear:** "qué fácil".
- **Al ver su avatar:** "¡soy yo!".
- **Al ver la cancha en vivo:** "me están siguiendo como a un profesional".
- **Al ver su resumen:** "corrí más de lo que pensaba".
- **Al compartir:** "esto lo tienen que ver mis amigos".
- **Al irse:** "quiero volver a jugar para mejorar mis números".
