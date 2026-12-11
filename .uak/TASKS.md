# TASKS · USports · backlog v1

State lives on the `claims` branch (`uak status`); this file holds only tasks. Check the graph with `uak graph`.
Alcance: `IDEA.md` Apéndice A completo (el documento original). `A§6 M4` = Apéndice A, sección 6, Momento 4.
Stack: FastAPI + React (`.uak/stacks/fastapi-react/STACK.md`). Registros sin conflicto:
- Endpoints: un archivo por feature en `app/routers/<f>.py` (main.py los descubre solo).
- Etapas del pipeline: un módulo por etapa en `app/stages/<etapa>.py` con `run(ctx) -> ctx` y `ORDER`, `LABEL`, `CRITICAL` (contrato en US-002; el orquestador US-024 los descubre).
- Pantallas: `web/src/features/<f>/index.tsx` con `route` y `order` (App.tsx las descubre).
- Secciones del resumen: `web/src/sections/<s>/index.tsx` con `order` y `public: bool` (el resumen privado y el público las descubren).

## US-001 · Esqueleto que corre y se despliega

- **Type:** setup
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** None
- **Paths:** pyproject.toml, uv.lock, .python-version, app/__init__.py, app/main.py, app/config.py, app/routers/__init__.py, app/services/__init__.py, app/stages/__init__.py, app/tests/__init__.py, app/tests/conftest.py, app/tests/test_health.py, web/package.json, web/package-lock.json, web/index.html, web/vite.config.ts, web/vitest.config.ts, web/tsconfig.json, web/tsconfig.app.json, web/tsconfig.node.json, web/eslint.config.js, web/src/main.tsx, web/src/App.tsx, web/src/index.css, web/src/lib/api.ts, web/src/test/setup.ts, Dockerfile, .dockerignore, render.yaml, .env.example, .github/workflows/, .uak/bin/smoke-project, .uak/bin/.smoke-project.provenance
- **Freeze-Allowed:** no
- **Acceptance:**
  - Backend según STACK.md con TODAS las dependencias previsibles de una vez: fastapi, uvicorn[standard], pydantic-settings, python-multipart, httpx, anthropic, numpy, scipy, opencv-python-headless, ultralytics (o lo que elija US-006), pillow, qrcode, imageio-ffmpeg, tzdata; dev: pytest, ruff, httpx2, playwright.
  - `app/config.py` con todos los ajustes previsibles: `DATA_DIR`, `DEMO_MODE`, `ANTHROPIC_API_KEY`, `MODEL_VISION`, `MODEL_TEXT`, `PUBLIC_BASE_URL`, `CV_MODEL`, `MAX_VIDEO_MB`; `.env.example` los lista sin valores secretos.
  - `app/main.py` descubre routers de `app/routers/` y sirve `web/dist`; ruta comodín para el SPA (rutas profundas como `/s/US-1234` devuelven index.html salvo `/api/*`).
  - Web Vite + React + TS + Tailwind v4 + Motion con dependencias previsibles: react-router-dom, three, @react-three/fiber, @react-three/drei, qrcode, @phosphor-icons/react, vitest, @testing-library/react, @testing-library/user-event, jsdom, @playwright/test, @axe-core/playwright. Script `test` = vitest.
  - `App.tsx` es un registro por `import.meta.glob("./features/*/index.tsx")` con `route` y `order` sobre react-router (agregar pantalla = crear carpeta).
  - Correr (read) `uak deploy --write`: genera Dockerfile (con ffmpeg y dependencias de OpenCV) y Blueprint de Render; un disco persistente para `DATA_DIR`.
  - (read) `uak init-smoke` con el comando del STACK.md; `bash .uak/bin/smoke` exits 0.
  - Es una sola tarea a propósito: son los archivos únicos (lockfiles, entrada, config, deploy) que deben tener un solo dueño para que nadie choque.
- **Rubric / Spec:** IDEA §4 · STACK.md
- **Tests:** health_returns_ok, spa_route_returns_index_html, api_route_is_not_swallowed_by_spa
- **Verify:** `uv run pytest -q app/tests/test_health.py && npm --prefix web run build`
- **Next step:** seguir "Backend setup" de `.uak/stacks/fastapi-react/STACK.md`.

## US-002 · Contrato de datos del backend: esquemas, fixtures y registro de etapas

- **Type:** contract
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** None
- **Paths:** app/schemas/, app/fixtures/, app/stages/contract.py, app/services/store.py, app/tests/test_contract.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Modelos Pydantic: `Player` (code `US-\d{4}`, owner_token, alias, court_id, state ∈ registrado/foto/avatar/en_cancha/procesando/listo/error), `Outfit` (playera color+tipo+número, short color+franja, tenis, pelo, accesorios, frase_estilo, full_body, motivo_rechazo), `Court` (id, nombre, esquinas px, largo/ancho m), `Session` (id, code, court_id, estado, progreso 0–100, etapa, errores parciales), `TrackFrame` (t, bbox, court_xy, speed_kmh, confidence, visible), `Metrics` (distancia_m, vel_media_kmh, vel_max_kmh, sprints, saltos[n, altura_cm], tiros_estimados, tiempo_en_cancha_s, intensidad[], heatmap grid, zonas %), `Highlight` (tipo sprint/salto/tiro_intensidad, t_inicio, t_fin, dato), `Badge`, `Summary` (titulo, metrics, badges, tip_coach, highlights, recognition_reason, aviso "métricas estimadas por visión", urls públicas, demo_data).
  - Una medida no medida es `null`, nunca 0.
  - Contrato de etapa `app/stages/contract.py`: `StageContext` y protocolo `run(ctx) -> ctx`, `ORDER`, `LABEL` (texto de historia), `CRITICAL: bool`.
  - `app/services/store.py`: persistencia en archivos bajo `DATA_DIR` (players, sessions, archivos privados vs públicos separados por carpeta).
  - Fixtures realistas en `app/fixtures/` (outfit, tracks de 60 s, metrics, summary) con `demo_data: true`, que validan contra los esquemas.
- **Rubric / Spec:** IDEA §6 · A§6, A§10
- **Tests:** fixtures_validate_against_schemas, player_code_rejects_bad_format, unmeasured_metric_is_null_not_zero, store_keeps_private_files_apart_from_public
- **Verify:** `PYTHONPATH=. uvx --with pydantic pytest -q app/tests/test_contract.py`
- **Next step:** escribir `app/schemas/session.py` y `app/fixtures/summary.json`.

## US-003 · Contrato web: tipos, cliente de API y mocks

- **Type:** contract
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** web/src/lib/types.ts, web/src/lib/endpoints.ts, web/src/lib/mocks/, web/src/lib/player-session.ts, web/src/lib/contract.test.ts
- **Freeze-Allowed:** no
- **Acceptance:**
  - Tipos TS espejo de US-002; funciones tipadas por endpoint (players, photo, outfit, sessions, progress, summary, track, share, demo, courts, ingest).
  - `VITE_MOCKS=1` responde con mocks de los fixtures, marcados `demo_data: true` y visibles en la UI como "datos de ejemplo".
  - `player-session.ts` guarda código + token del dueño en localStorage.
- **Rubric / Spec:** IDEA §6
- **Tests:** mock_summary_matches_types, owner_token_is_sent_only_on_private_calls, player_session_survives_reload
- **Verify:** `npm --prefix web run test -- --run src/lib/contract.test.ts && npm --prefix web run build`
- **Next step:** copiar `app/fixtures/*.json` a `web/src/lib/mocks/`.

## US-004 · Design lock "Night Court"

- **Type:** design
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Paths:** web/DESIGN.md, web/src/index.css, web/src/lib/ui/, web/src/App.tsx, web/public/design-lock/, web/public/fonts/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Correr `/uak-design-lock`: direcciones con screenshots; el humano elige. Pantallas bloqueadas: revelado del avatar, resumen, cancha en vivo.
  - UI kit en `web/src/lib/ui/`: AppShell, Stepper, Button (acción principal naranja balón), NúmeroGrande con conteo, Spotlight + anillo de luz, estados Skeleton/Error-con-reintento/Vacío, aviso honesto.
  - Es una sola tarea a propósito: el design lock del kit (`/uak-design-lock`) es dueño de tokens, UI kit, shell y pantallas bloqueadas.
  - Tabla de pantallas en DESIGN.md con recipe por pantalla; celular primero y pantallas grandes cuidadas; tokens de `prefers-reduced-motion`, contraste AA y foco visible.
- **Rubric / Spec:** A§9 · A§4
- **Test-First:** no (design lock: screenshots y design-lint)
- **Verify:** `test -s web/DESIGN.md && ls web/public/design-lock/screens/*-1280.png && bash .uak/bin/uak lint`
- **Next step:** `/uak-design-lock` con A§9 como brief.

## US-005 · Spike: IA de visión lee la ropa

- **Type:** spike
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** None
- **Paths:** spikes/llm/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Con 3 fotos de cuerpo entero y 1 de medio cuerpo: el modelo devuelve JSON válido del `Outfit` (playera, número, short y franja, tenis, pelo, accesorios, frase divertida), detecta "no es cuerpo entero", no menciona marcas, equipos, edad, origen ni identidad.
  - IDs de modelo verificados (existen y aceptan imagen); latencia y costo por foto anotados en `spikes/llm/NOTES.md`; prompts y respuestas grabadas guardadas para el Fake.
  - La llave la pone el humano en `.env`; nunca en el repo.
- **Rubric / Spec:** A§6 M3 · IDEA §7
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/llm/NOTES.md && ls spikes/llm/recorded/*.json`
- **Next step:** script `spikes/llm/outfit.py` con una foto.

## US-006 · Spike: detección, tracking y pose en video de cancha

- **Type:** spike
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** None
- **Paths:** spikes/cv/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Elegir modelo (p. ej. YOLO pose + ByteTrack) con licencia anotada; medir fps en CPU de una laptop del equipo y en el plan de deploy; decidir muestreo de frames.
  - Salida de ejemplo de tracks y keypoints en `spikes/cv/out/` para alimentar fixtures.
- **Rubric / Spec:** A§6 M6 · A§10
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/cv/NOTES.md`
- **Next step:** correr detección + tracking sobre 20 s de un video de cancha.

## US-007 · Spike: avatar 3D atlético con ropa por piezas

- **Type:** spike
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** None
- **Paths:** spikes/avatar/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Un modelo 3D rigged con licencia libre (CC0 o similar, anotada), estilo videojuego deportivo, con mallas o materiales separados para playera, short, tenis y pelo, y una animación de celebración.
  - Prueba en three.js: cambiar el color por pieza y poner un número en la playera (textura con canvas); peso del GLB < 5 MB.
- **Rubric / Spec:** A§6 M4 · A§4 wow #1
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/avatar/NOTES.md && ls spikes/avatar/*.glb`
- **Next step:** buscar personajes CC0 rigged con animaciones.

## US-008 · Spike: medios de ejemplo para la demo (foto + video de cámara fija)

- **Type:** spike
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** None
- **Paths:** spikes/media/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Un video de básquet amateur con cámara fija (2–5 min, cancha visible con sus 4 esquinas) y una foto de cuerpo entero de un jugador que aparece en él, con permiso o licencia anotados. Si no hay uno publicable, un humano del equipo lo graba (tarea de humano).
  - Esquinas de la cancha anotadas a mano para el ejemplo.
- **Rubric / Spec:** A§7
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/media/NOTES.md`
- **Next step:** decidir: grabarlo en una cancha o usar un video con licencia.

## US-009 · Spike: render de video vertical y costo de cómputo en deploy

- **Type:** spike
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** None
- **Paths:** spikes/render/
- **Freeze-Allowed:** no
- **Acceptance:**
  - ffmpeg genera un MP4 1080×1920 H.264 con `+faststart` a partir de frames + overlays; tamaño < 15 MB para 30 s; tiempo de render medido.
  - Plan de deploy que no duerme y aguanta el pipeline de visión (RAM, CPU); decisión anotada.
- **Rubric / Spec:** A§6 M9
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/render/NOTES.md`
- **Next step:** render de 3 clips de prueba con imageio-ffmpeg.

## US-039 · Spike: conectar la cámara fija real de la cancha

- **Type:** spike
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** None
- **Paths:** spikes/camera/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Con la cámara que el equipo tenga (IP por RTSP/HTTP, webcam USB, o celular con app de cámara IP): leer el stream con OpenCV/ffmpeg, medir resolución, fps, latencia y cortes; foto del encuadre recomendado (altura, ángulo, cancha completa con sus 4 esquinas).
  - Medir si el tracking del spike CV alcanza tiempo casi real en la máquina que estará en la cancha; decidir muestreo.
  - Credenciales de la cámara solo en `.env`; nunca en el repo.
- **Rubric / Spec:** A§1 · A§3 "un QR y una cámara fija bastan" · A§6 M0, M6
- **Test-First:** no (spike)
- **Verify:** `test -s spikes/camera/NOTES.md`
- **Next step:** abrir el stream con `cv2.VideoCapture(url)` y guardar 30 s.

## US-010 · Código de jugador instantáneo y sesiones

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/routers/players.py, app/services/players.py, app/tests/test_players.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `POST /api/players {court_id}` devuelve al instante código único `US-NNNN` y token de dueño; sin correo, sin registro, sin contraseña.
  - `GET /api/players/{code}` devuelve estado público; transiciones válidas de la máquina de estados (registrado → foto → avatar → en_cancha → procesando → listo/error) y una inválida responde 409 con mensaje humano.
  - `POST /api/players/{code}/session` abre la sesión en cancha.
- **Rubric / Spec:** A§6 M1, M5
- **Tests:** creates_unique_player_code_without_any_personal_data, rejects_invalid_state_transition, private_fields_need_owner_token
- **Verify:** `uv run pytest -q app/tests/test_players.py`
- **Next step:** generador de código sin colisiones en `app/services/players.py`.

## US-011 · Subida de foto privada

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/routers/photos.py, app/services/photos.py, app/tests/test_photos.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `POST /api/players/{code}/photo` (multipart, cámara o galería) con token; acepta JPEG/PNG/HEIC→JPEG, corrige orientación EXIF, limita tamaño.
  - La foto queda en almacenamiento privado; `GET` sin token → 403.
- **Rubric / Spec:** A§6 M2 · A§9 "Tu imagen es tuya"
- **Tests:** stores_photo_in_private_storage, photo_is_forbidden_without_owner_token, rejects_non_image_with_human_message
- **Verify:** `uv run pytest -q app/tests/test_photos.py`
- **Next step:** endpoint multipart con python-multipart.

## US-012 · Puerta de IA: cliente de modelos, Fake y DEMO_MODE

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001, US-005
- **Paths:** app/services/llm.py, app/recorded/, app/tests/test_llm.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Interfaz única `vision_json(image, prompt, schema)` y `text_json(prompt, schema)`; implementación real con los IDs fijados en config; Fake que reproduce las respuestas grabadas del spike.
  - Toda salida se valida contra un esquema antes de usarse; si falla, un reintento y luego error claro.
  - Con `DEMO_MODE` apagado una entrada nueva produce su propia salida; si se usa la grabación, la respuesta lo dice (`demo_data: true`).
- **Rubric / Spec:** IDEA §7
- **Tests:** invalid_model_output_is_rejected_by_schema, demo_mode_returns_recorded_answer_marked_demo_data, new_input_never_returns_recording_when_demo_mode_off
- **Verify:** `uv run pytest -q app/tests/test_llm.py`
- **Next step:** mover prompts y grabaciones de `spikes/llm/` a `app/recorded/`.

## US-013 · Leemos tu estilo (solo la ropa)

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001, US-012
- **Uses contract:** US-002, US-011
- **Paths:** app/routers/outfit.py, app/services/outfit.py, app/tests/test_outfit.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `POST /api/players/{code}/outfit` lee de la foto: color y tipo de playera, número, short y su franja, tenis, pelo, accesorios y una frase divertida de estilo ("Rojo de pies a cabeza").
  - Solo ropa: una salida que mencione marcas, equipos reales, edad, origen o identidad se rechaza y se limpia.
  - Foto que no es de cuerpo entero → 422 con "Aléjate un poco, queremos verte de cuerpo entero" y el estado permite reintentar.
- **Rubric / Spec:** A§6 M3
- **Tests:** reads_outfit_pieces_and_style_phrase, rejects_half_body_photo_with_friendly_message, strips_brands_teams_and_identity_from_output
- **Verify:** `uv run pytest -q app/tests/test_outfit.py`
- **Next step:** prompt con la lista cerrada de piezas y el esquema `Outfit`.

## US-014 · Geometría de cancha: homografía, dentro/fuera y canchas

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/services/court_geometry.py, app/stages/project.py, app/routers/courts.py, app/tests/test_court_geometry.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - 4 esquinas en píxeles → homografía a metros de cancha (FIBA 28 × 15 por defecto, configurable); punto de pies → coordenada de cancha; prueba dentro/fuera de cancha.
  - `GET/POST /api/courts` con una cancha de demo sembrada (id, nombre, esquinas).
  - Etapa `project` (ORDER 15, CRITICAL): proyecta el punto de pies de cada frame a metros de cancha.
- **Rubric / Spec:** A§7 paso 3 · A§10
- **Tests:** maps_corners_to_court_meters, point_outside_polygon_is_off_court, rejects_degenerate_corners
- **Verify:** `uv run pytest -q app/tests/test_court_geometry.py`
- **Next step:** `cv2.getPerspectiveTransform` con orden de esquinas fijo.

## US-015 · Etapa "Buscándote en la cancha": detección, tracking y pose

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001, US-006
- **Uses contract:** US-002
- **Paths:** app/services/vision/__init__.py, app/services/vision/tracker.py, app/stages/track.py, app/tests/test_tracker.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Recorre el video con el muestreo del spike y devuelve por frame: track id, bbox, keypoints de pose, punto de pies; reporta progreso.
  - Etapa `track` (ORDER 10, CRITICAL) según el contrato; pesos del modelo descargados una vez y cacheados.
- **Rubric / Spec:** A§6 M6
- **Tests:** returns_tracks_with_pose_for_each_sampled_frame, reports_monotonic_progress, empty_video_fails_with_human_message
- **Verify:** `uv run pytest -q app/tests/test_tracker.py`
- **Next step:** envolver el código de `spikes/cv/` con una interfaz y un Fake de tracks.

## US-016 · Sabemos cuál eres tú: re-identificación sin adivinar

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-015
- **Paths:** app/services/vision/reid.py, app/stages/identify.py, app/tests/test_reid.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Firma de apariencia desde la foto y el `Outfit` (colores de playera, short, tenis; número si es legible) comparada con cada track; une tracklets cuando el jugador sale un momento o alguien lo tapa (te vuelve a encontrar).
  - Umbral de confianza: debajo del umbral no se asigna ningún frame; si toda la sesión queda debajo, el resultado es "no pudimos confirmar que eras tú" y jamás se entregan estadísticas de otra persona.
  - Razón en lenguaje humano: "Te encontramos por la playera roja #23".
- **Rubric / Spec:** A§6 M6 · A§9 "Si no estamos seguros…"
- **Tests:** picks_target_player_among_several, reacquires_player_after_occlusion, refuses_to_guess_when_confidence_is_low, explains_recognition_in_human_words
- **Verify:** `uv run pytest -q app/tests/test_reid.py`
- **Next step:** histograma HSV por región torso/piernas/pies sobre fixtures de tracks.

## US-017 · Fin de sesión al salir de la cancha

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-014, US-016
- **Paths:** app/services/vision/session_bounds.py, app/stages/bounds.py, app/tests/test_session_bounds.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - La sesión termina cuando el jugador sale del polígono de cancha por más de N s; perderlo de vista un instante (oclusión) no la termina.
- **Rubric / Spec:** A§6 M6 "La sesión termina cuando sales de la cancha"
- **Tests:** brief_occlusion_does_not_end_session, leaving_court_ends_session, time_on_court_excludes_time_outside
- **Verify:** `uv run pytest -q app/tests/test_session_bounds.py`
- **Next step:** máquina de estados sobre la serie dentro/fuera.

## US-018 · Etapa "Midiendo tu velocidad": distancia, velocidad, sprints, tiempo e intensidad

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/services/metrics/__init__.py, app/services/metrics/motion.py, app/stages/motion.py, app/tests/test_motion.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Distancia total en m (estar quieto no suma: filtro de jitter), velocidad media y máxima en km/h con suavizado, sprints (>18 km/h durante ≥1 s), tiempo en cancha real, intensidad en el tiempo (serie por ventana).
- **Rubric / Spec:** A§10
- **Tests:** standing_still_adds_no_distance, counts_sprint_only_above_18_kmh_for_one_second, max_speed_ignores_single_frame_spikes, intensity_series_covers_whole_session
- **Verify:** `uv run pytest -q app/tests/test_motion.py`
- **Next step:** trayectorias sintéticas con velocidad conocida.

## US-019 · Saltos (cuántos y qué tan alto) y tiros estimados

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-015
- **Paths:** app/services/metrics/actions.py, app/stages/actions.py, app/tests/test_actions.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Saltos por despegue de tobillos/cadera respecto al piso local; altura en cm escalada con la estatura del jugador en píxeles; número y altura máxima.
  - Tiros estimados por patrón de pose (brazos sobre la cabeza + extensión, con o sin salto); se reportan como estimación, nunca como anotación.
- **Rubric / Spec:** A§10 · A§9 "Los tiros se cuentan como estimación"
- **Tests:** detects_jump_and_estimates_height_cm, walking_is_not_a_jump, counts_shooting_motion_as_estimated_shot
- **Verify:** `uv run pytest -q app/tests/test_actions.py`
- **Next step:** secuencias de keypoints sintéticas de salto y tiro.

## US-020 · Mapa de calor y zonas (pintura, media distancia, triple)

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-014
- **Paths:** app/services/metrics/spatial.py, app/stages/spatial.py, app/tests/test_spatial.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Rejilla de tiempo por celda en coordenadas de cancha, normalizada y suavizada (para "manchas de luz suaves").
  - Porcentaje del tiempo en pintura, media distancia y triple con la geometría FIBA de ambos aros.
- **Rubric / Spec:** A§6 M8 · A§10
- **Tests:** heatmap_weights_time_spent_per_cell, classifies_paint_midrange_and_three, zone_percentages_sum_to_100
- **Verify:** `uv run pytest -q app/tests/test_spatial.py`
- **Next step:** geometría de zonas en metros.

## US-021 · Etapa "Armando tus mejores jugadas": selección de 3 highlights

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-018, US-019
- **Paths:** app/services/highlights.py, app/stages/highlights.py, app/tests/test_highlights.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Elige el sprint más rápido, el salto más alto y un tiro o jugada de mayor intensidad; ventanas sin traslape; cada uno con su dato ("31.4 km/h").
  - Si falta un tipo (no hubo saltos), elige la siguiente jugada de mayor intensidad sin inventar datos.
- **Rubric / Spec:** A§6 M9
- **Tests:** picks_fastest_sprint_highest_jump_and_top_play, highlight_windows_do_not_overlap, missing_type_falls_back_to_intensity_without_inventing_numbers
- **Verify:** `uv run pytest -q app/tests/test_highlights.py`
- **Next step:** consumir `Metrics` de los fixtures.

## US-022 · Insignias

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/services/badges.py, app/stages/badges.py, app/tests/test_badges.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Turbo (>25 km/h), Resortes (salto >50 cm), Motor (>3 km), Gatillo (≥10 tiros), Incansable (>30 min en cancha), Rayo (≥15 sprints), Volador (≥30 saltos); umbrales exactos en los bordes; una métrica `null` no otorga insignia.
- **Rubric / Spec:** A§6 M8 punto 6
- **Tests:** awards_each_badge_at_its_threshold, does_not_award_just_below_threshold, null_metric_awards_nothing
- **Verify:** `uv run pytest -q app/tests/test_badges.py`
- **Next step:** tabla de reglas declarativa.

## US-023 · Etapa "Escribiendo tu resumen": título y tip del coach con solo tus números reales

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001, US-012
- **Uses contract:** US-002
- **Paths:** app/services/summary_text.py, app/stages/text.py, app/tests/test_summary_text.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Título de sesión en tono deportivo y un tip corto y concreto para el próximo partido, en español.
  - Validador: todo número del texto debe existir en las métricas (con su redondeo); si no, se descarta y se usa una plantilla determinista con números reales.
- **Rubric / Spec:** A§6 M8 · "Regla de oro"
- **Tests:** writes_title_and_tip_from_real_metrics, rejects_text_with_invented_number, falls_back_to_template_when_model_fails
- **Verify:** `uv run pytest -q app/tests/test_summary_text.py`
- **Next step:** extractor de números del texto y comparación con `Metrics`.

## US-024 · Orquestador del procesamiento: etapas como historia, progreso que nunca retrocede, reintento

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/services/pipeline.py, app/routers/processing.py, app/tests/test_pipeline.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Descubre las etapas de `app/stages/` por `ORDER`, las corre en segundo plano y publica `GET /api/sessions/{id}/progress` con etapa ("Buscándote en la cancha…", "Midiendo tu velocidad…", "Armando tus mejores jugadas…", "Escribiendo tu resumen…") y porcentaje monótono.
  - Falla en etapa CRITICAL → estado error con qué pasó y `POST /api/sessions/{id}/retry`; falla en etapa secundaria (video, tarjeta) → resumen listo con esa parte marcada como no disponible.
- **Rubric / Spec:** A§6 M7
- **Tests:** runs_stages_in_order, progress_never_goes_backwards, secondary_failure_still_delivers_numbers, retry_resumes_failed_session
- **Verify:** `uv run pytest -q app/tests/test_pipeline.py`
- **Next step:** descubrimiento de etapas con `pkgutil` como en main.py.

## US-025 · API del resumen: privado completo, público solo lo compartible

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-024
- **Paths:** app/routers/summary.py, app/services/summary.py, app/tests/test_summary_api.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `GET /api/sessions/{id}/summary` arma el `Summary` (avatar, título, métricas, heatmap, intensidad con highlights marcados, video, insignias, tip, razón de reconocimiento, aviso "métricas estimadas por visión").
  - `GET /api/s/{code}` público: resumen, avatar, video de highlights y tarjeta; nunca la foto ni el video original.
  - Sesión sin confirmación del jugador → resumen vacío honesto ("No pudimos confirmar que eras tú"), sin números.
- **Rubric / Spec:** A§6 M8 · A§9 "Tu imagen es tuya"
- **Tests:** owner_gets_full_summary, public_summary_never_exposes_photo_or_original_video, unconfirmed_player_gets_no_numbers
- **Verify:** `uv run pytest -q app/tests/test_summary_api.py`
- **Next step:** ensamblar desde el `StageContext` guardado.

## US-026 · Clips de highlights encuadrados siguiéndote con anillo de luz

- **Type:** feature
- **Priority:** P1
- **Estimate:** 60 min
- **Depends on:** US-001, US-009
- **Uses contract:** US-002, US-021
- **Paths:** app/services/render/__init__.py, app/services/render/follow_crop.py, app/tests/test_follow_crop.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Para cada highlight: recorte 9:16 que sigue al jugador con movimiento suavizado (sin saltos), anillo de luz bajo sus pies proyectado en el piso.
- **Rubric / Spec:** A§6 M9 punto 2
- **Tests:** crop_window_keeps_player_inside_frame, crop_motion_is_smoothed, draws_light_ring_at_player_feet
- **Verify:** `uv run pytest -q app/tests/test_follow_crop.py`
- **Next step:** ventana de recorte a partir de bboxes del fixture.

## US-027 · Video vertical de highlights: intro, tarjetas de dato, cierre

- **Type:** feature
- **Priority:** P1
- **Estimate:** 60 min
- **Depends on:** US-001, US-026
- **Uses contract:** US-002, US-031
- **Paths:** app/services/render/highlights_video.py, app/stages/video.py, app/tests/test_highlights_video.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - 1080×1920: intro con avatar, nombre y código; las 3 jugadas con tarjeta del dato ("31.4 km/h"); cierre con estadísticas y marca USports.
  - H.264 + `+faststart` (arranca al instante), ligero; etapa `video` NO crítica: si falla, el resumen llega sin video.
- **Rubric / Spec:** A§6 M9
- **Tests:** renders_vertical_video_with_intro_plays_and_outro, video_starts_fast_with_moov_atom_first, failure_is_secondary_and_keeps_summary
- **Verify:** `uv run pytest -q app/tests/test_highlights_video.py`
- **Next step:** componer con los clips de US-026 y las imágenes del avatar.

## US-028 · Tarjeta para compartir: historia y cuadrado

- **Type:** feature
- **Priority:** P1
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-031
- **Paths:** app/services/render/share_card.py, app/stages/card.py, app/routers/share.py, app/tests/test_share_card.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - PNG 1080×1920 (historia) y 1080×1080 (cuadrado) con avatar bajo reflector, números y mapa de calor, estética Night Court; `GET /api/s/{code}/card?format=story|square`.
- **Rubric / Spec:** A§6 M10
- **Tests:** renders_story_and_square_sizes, card_shows_only_real_numbers, missing_avatar_uses_silhouette
- **Verify:** `uv run pytest -q app/tests/test_share_card.py`
- **Next step:** layout con Pillow y fuentes del design lock.

## US-029 · Enlace que se ve bien en redes (vista previa)

- **Type:** feature
- **Priority:** P1
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-028
- **Paths:** app/routers/public_page.py, app/tests/test_public_page.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `GET /s/{code}` devuelve el index.html del SPA con meta Open Graph y Twitter (título, descripción, `og:image` = tarjeta cuadrada con URL absoluta).
- **Rubric / Spec:** A§6 M10
- **Tests:** shared_link_has_og_image_of_card, unknown_code_gets_generic_preview
- **Verify:** `uv run pytest -q app/tests/test_public_page.py`
- **Next step:** inyectar meta en `web/dist/index.html`.

## US-030 · Datos de la cancha en vivo y video original privado

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-016
- **Paths:** app/routers/live.py, app/services/live_track.py, app/tests/test_live.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `GET /api/sessions/{id}/track`: por frame la posición en video y en cancha, velocidad en vivo, máximo y distancia acumulados, y la razón de reconocimiento.
  - `GET /api/sessions/{id}/video` con Range (streaming) solo con token del dueño: "tu video es tuyo".
- **Rubric / Spec:** A§8
- **Tests:** track_has_cumulative_distance_and_live_speed, original_video_requires_owner_token, video_supports_range_requests
- **Verify:** `uv run pytest -q app/tests/test_live.py`
- **Next step:** serializar la salida de la etapa identify.

## US-031 · Imágenes del avatar (héroe, celebrando, mini) guardadas en el servidor

- **Type:** feature
- **Priority:** P1
- **Estimate:** 30 min
- **Depends on:** US-001
- **Uses contract:** US-002
- **Paths:** app/routers/avatar.py, app/services/avatar_images.py, app/tests/test_avatar_images.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `PUT /api/players/{code}/avatar/{pose}` (hero, celebrating, mini) con token; PNG con transparencia; públicos para video, tarjeta y resumen.
- **Rubric / Spec:** A§9 sello visual
- **Tests:** stores_avatar_pose_png, rejects_upload_without_owner_token, unknown_pose_is_rejected
- **Verify:** `uv run pytest -q app/tests/test_avatar_images.py`
- **Next step:** validación de PNG y tamaño.

## US-032 · API de la experiencia de demo: video, esquinas sugeridas, Analizar, Usar ejemplo

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-014, US-024
- **Paths:** app/routers/demo.py, app/services/demo.py, app/services/corner_suggest.py, app/tests/test_demo.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `POST /api/demo/video` (privado) devuelve el primer frame y 4 esquinas sugeridas (detección de líneas de cancha, o trapecio por defecto) "ya casi acomodadas".
  - `POST /api/demo/analyze {code, corners}` crea la sesión y arranca el pipeline.
  - `POST /api/demo/example` crea jugador + foto + video + esquinas del ejemplo en un clic.
- **Rubric / Spec:** A§7
- **Tests:** suggests_four_corners_inside_first_frame, analyze_starts_pipeline_with_corners, example_seeds_full_session_in_one_call
- **Verify:** `uv run pytest -q app/tests/test_demo.py`
- **Next step:** extraer primer frame con OpenCV.

## US-033 · Paquete de ejemplo y grabaciones para correr sin red ni llaves

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001, US-008
- **Uses contract:** US-002
- **Paths:** data/example/, app/tests/test_example_bundle.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Foto, video (comprimido, con licencia en `data/example/LICENSE.md`), esquinas, outfit grabado y tracks pre-calculados, todos `demo_data: true`; el modo ejemplo corre completo sin internet.
- **Rubric / Spec:** A§7 "Usar ejemplo" · IDEA §4 plan B
- **Tests:** example_bundle_is_complete_and_valid, example_assets_declare_license
- **Verify:** `uv run pytest -q app/tests/test_example_bundle.py`
- **Next step:** copiar de `spikes/media/` y comprimir el video.

## US-034 · Integración: el ejemplo real recorre todo el pipeline

- **Type:** integration
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001, US-015, US-016, US-017, US-018, US-019, US-020, US-021, US-022, US-023, US-024, US-025, US-033
- **Paths:** app/tests/test_pipeline_example.py, app/services/pipeline_tuning.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - El video de ejemplo produce un resumen con números plausibles (velocidades humanas, distancia acorde a la duración), el jugador correcto identificado y 3 highlights; tiempo de procesamiento medido.
  - Los umbrales afinados quedan en `pipeline_tuning.py`.
- **Rubric / Spec:** A§6 M6–M9 · A§7
- **Tests:** example_video_produces_plausible_summary, example_identifies_the_right_player, processing_time_is_within_budget
- **Verify:** `uv run pytest -q app/tests/test_pipeline_example.py`
- **Next step:** correr el pipeline completo sobre `data/example/`.

## US-035 · Conexión a la cámara fija de la cancha (caso de uso ideal)

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001, US-039
- **Uses contract:** US-002, US-014
- **Paths:** app/services/camera/__init__.py, app/services/camera/connector.py, app/services/ingest.py, app/routers/cameras.py, app/tests/test_camera_connector.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Cada cancha se configura con su fuente de cámara fija (URL RTSP/HTTP o índice USB, desde `.env`/config, nunca en el repo); el servidor se conecta solo, graba continuo en segmentos ordenados por tiempo y se reconecta si la cámara se cae.
  - `GET /api/courts/{id}/camera` informa estado (conectada, fps, último frame, error humano) y una miniatura privada para ajustar el encuadre; `PUT /api/courts/{id}/corners` guarda las 4 esquinas, marcadas una vez por cancha en US-069.
  - El ingreso de segmentos (`app/services/ingest.py`) es el mismo para la cámara fija y para la estación de respaldo (US-037).
- **Rubric / Spec:** A§1 · A§3 · A§6 M0, M6 · A§5 cancha u organizador
- **Tests:** records_ordered_segments_from_camera_source, reconnects_when_camera_drops, camera_status_reports_human_error, camera_credentials_never_leave_config
- **Verify:** `uv run pytest -q app/tests/test_camera_connector.py`
- **Next step:** Fake de fuente de cámara que lee un MP4 como si fuera stream.

## US-037 · Estación de respaldo: un celular o laptop como cámara fija

- **Type:** feature
- **Priority:** P1
- **Estimate:** 45 min
- **Depends on:** US-001, US-004, US-035
- **Uses contract:** US-003
- **Paths:** app/routers/ingest.py, app/tests/test_ingest_upload.py, web/src/features/station/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Página `/cancha/:courtId/camara`: getUserMedia + MediaRecorder en segmentos que se suben a `POST /api/courts/{id}/segments` y entran al mismo ingreso que la cámara fija; reanuda tras perder red.
  - Recipe: flow · Hero: vista de cámara con el polígono de la cancha
- **Rubric / Spec:** A§6 M0 · A§9 "Siempre hay un camino alternativo"
- **Tests:** stores_uploaded_segments_in_order, rejects_segment_for_unknown_court, station_resumes_upload_after_network_error
- **Verify:** `uv run pytest -q app/tests/test_ingest_upload.py && npm --prefix web run test -- --run src/features/station && npm --prefix web run build`
- **Next step:** endpoint de subida que llama a `ingest.add_segment`.

## US-036 · Cancha en uso real: "En cancha" → "Procesando" → "Listo" sin tocar nada

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001, US-024, US-035
- **Uses contract:** US-015, US-016, US-017, US-038
- **Paths:** app/services/presence.py, app/routers/presence.py, app/tests/test_presence.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Con los segmentos de la cámara fija, ubica a los jugadores con sesión abierta en esa cancha (por su foto y su ropa), detecta cuándo cada uno sale y arranca su pipeline solo con su tramo; el estado del jugador cambia sin que haga nada.
  - Varios jugadores a la vez en la misma cancha sin mezclar sus datos; perderlo un instante no cierra la sesión.
- **Rubric / Spec:** A§6 M5, M6
- **Tests:** player_leaving_court_triggers_processing, other_players_sessions_are_not_mixed, brief_absence_keeps_session_open
- **Verify:** `uv run pytest -q app/tests/test_presence.py`
- **Next step:** worker que escucha nuevos segmentos por cancha.

## US-038 · Seguimiento casi en vivo desde la cámara fija

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001, US-035
- **Uses contract:** US-015, US-016, US-030
- **Paths:** app/services/live_feed.py, app/routers/live_feed.py, app/tests/test_live_feed.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Corre tracking + re-identificación sobre el stream de la cámara fija con el muestreo del spike y publica por SSE `GET /api/sessions/{id}/live` la posición, velocidad en vivo, máxima, distancia y rastro del jugador durante el juego.
  - El video en vivo de la sesión solo lo ve su dueño; si el tracking se atrasa, se degrada (menos fps) sin cortarse.
- **Rubric / Spec:** A§8 · A§4 wow #2
- **Tests:** streams_live_position_and_speed_during_play, degrades_rate_when_behind_instead_of_stopping, live_stream_requires_owner_token
- **Verify:** `uv run pytest -q app/tests/test_live_feed.py`
- **Next step:** SSE con `StreamingResponse` alimentado por un Fake de frames.

## US-069 · Ajustes de la cancha: encuadre y esquinas de la cámara fija

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-035, US-059, US-071
- **Paths:** web/src/features/court-setup/
- **Freeze-Allowed:** no
- **Acceptance:**
  - `/cancha/:courtId/ajustes` para el organizador: estado de la cámara fija (conectada, fps, error humano con qué hacer), miniatura en vivo para ajustar el encuadre y el editor de 4 esquinas sobre ella; guarda y muestra el polígono.
  - Emparejar la tablet: genera el código de un solo uso (US-071) y muestra si la tablet está en línea; enlaces a la tablet (`/pantalla`) y a la estación de respaldo (`/camara`).
  - Recipe: map + panel · Hero: miniatura de la cámara con el polígono
- **Rubric / Spec:** A§5 cancha u organizador · A§3
- **Tests:** shows_camera_status_with_human_error, saves_corners_from_editor, shows_pairing_code_and_tablet_status
- **Verify:** `npm --prefix web run test -- --run src/features/court-setup && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** consumir el mock de estado de cámara.

## US-071 · Turnos de foto en la tablet y emparejamiento de la tablet con su cancha

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-010, US-011, US-067
- **Paths:** app/routers/kiosk_photo.py, app/services/kiosk_photo.py, app/routers/kiosk_devices.py, app/services/kiosk_devices.py, app/tests/test_kiosk_photo.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - Emparejamiento: el organizador genera desde ajustes un código de un solo uso; la tablet lo canjea y recibe un token de dispositivo atado a esa cancha; `GET /api/courts/{id}/kiosk` dice si hay tablet en línea (latido).
  - `POST /api/players/{code}/photo-request` pone al jugador en la fila de foto de su cancha y emite `photo_requested`; la fila tiene vencimiento (2 min) y se puede cancelar.
  - `POST /api/courts/{id}/photo/{code}` con token de tablet solo acepta la foto del jugador que está en turno; la guarda con el mismo almacenamiento privado del celular, avanza su estado y emite `photo_taken`.
  - La tablet nunca puede leer fotos guardadas ni subir para un jugador sin turno.
- **Rubric / Spec:** A§6 M2 · A§9 "Tu imagen es tuya" · decisión del equipo
- **Tests:** tablet_pairs_once_with_single_use_code, tablet_uploads_only_for_player_in_turn, expired_turn_is_rejected, tablet_cannot_read_stored_photos
- **Verify:** `uv run pytest -q app/tests/test_kiosk_photo.py`
- **Next step:** fila por cancha en memoria + endpoints con Fake de reloj.

## US-070 · La tablet te toma la foto de cuerpo entero

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-040, US-042
- **Uses contract:** US-067, US-071
- **Paths:** web/src/lib/kiosk-capture/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Cuando llega el turno (`photo_requested`), la tablet pasa del QR a la sesión de fotos con su cámara frontal: "DIEGO · US-0423 · PONTE DE CUERPO ENTERO", silueta guía, 3-2-1 y flash (componente de US-042), y la sube con el token de la tablet.
  - Muestra la foto 2 s para confirmar ("¿Repetir?") y luego la borra de la pantalla; no guarda nada en el dispositivo. Después sigue con el siguiente en fila o regresa al QR.
  - Si la tablet no tiene permiso de cámara, avisa al organizador en la pantalla y el jugador recibe en su celular la opción de usar el suyo.
  - Recipe: flow · Hero: cámara de la tablet con silueta guía
- **Rubric / Spec:** A§6 M0, M2 · decisión del equipo
- **Tests:** starts_capture_when_player_turn_arrives, uploads_with_tablet_token, clears_photo_from_screen_after_upload, camera_denied_tells_player_to_use_phone
- **Verify:** `npm --prefix web run test -- --run src/lib/kiosk-capture && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** escuchar `photo_requested` del EventSource de la cancha.

## US-040 · Módulo tablet de la cancha: app independiente con el QR

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-067, US-071
- **Paths:** web/src/features/kiosk/, web/public/kiosk.webmanifest
- **Freeze-Allowed:** no
- **Acceptance:**
  - `/cancha/:courtId/pantalla` es un módulo independiente para la tablet de la cancha: pantalla completa, instalable (manifest propio, modo standalone), Wake Lock para que no se apague, se reconecta sola si cae la red; se empareja a una cancha con el código de un solo uso (US-071) y manda latido.
  - En reposo: QR grande a `/j/:courtId` con una animación sutil que llama la atención sin distraer; legible de lejos; sin animación con reduced motion.
  - Recipe: detail · Hero: QR bajo el reflector
- **Rubric / Spec:** A§6 M0
- **Tests:** qr_points_to_join_url_of_court, keeps_screen_awake_and_reconnects, no_animation_with_reduced_motion
- **Verify:** `npm --prefix web run test -- --run src/features/kiosk && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** componente QR con la librería `qrcode` y `navigator.wakeLock`.

## US-067 · Eventos de la cancha para la tablet

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001
- **Uses contract:** US-002, US-010, US-031
- **Paths:** app/services/court_events.py, app/routers/court_events.py, app/tests/test_court_events.py
- **Freeze-Allowed:** no
- **Acceptance:**
  - `GET /api/courts/{id}/events` (SSE) emite `player_joined`, `photo_requested` / `photo_taken` (código y alias del turno), `avatar_ready` (código, alias, outfit, URLs públicas de las poses del avatar) y `player_on_court`; con reconexión por `Last-Event-ID`.
  - Solo datos públicos del avatar: nunca la foto ni el token.
- **Rubric / Spec:** A§6 M0, M4
- **Tests:** emits_photo_turn_events_without_photo_data, emits_avatar_ready_with_public_avatar_only, resumes_from_last_event_id, events_are_scoped_to_their_court
- **Verify:** `uv run pytest -q app/tests/test_court_events.py`
- **Next step:** bus de eventos en memoria por cancha + SSE.

## US-068 · La tablet muestra la vista previa de tu avatar

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-040, US-045
- **Uses contract:** US-067
- **Paths:** web/src/lib/kiosk-preview/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Cuando un jugador de esa cancha termina su avatar, la tablet muestra la vista previa en 3D bajo el reflector (revelado corto, celebración, nombre y código) unos segundos y regresa al QR; si llegan varios, hace fila; con reduced motion muestra la imagen final.
  - El QR sigue visible o regresa enseguida para que el siguiente pueda escanear.
  - Recipe: detail · Hero: avatar del jugador bajo el reflector junto al QR
- **Rubric / Spec:** A§6 M0, M4 · A§4 wow #1
- **Tests:** shows_avatar_preview_on_avatar_ready, queues_several_players, returns_to_qr_after_preview
- **Verify:** `npm --prefix web run test -- --run src/lib/kiosk-preview && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** suscribirse a `/api/courts/{id}/events` con EventSource.

## US-041 · Escaneas el QR: tu código al instante y el paso en que vas

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-010
- **Paths:** web/src/features/join/, web/src/lib/flow/
- **Freeze-Allowed:** no
- **Acceptance:**
  - `/j/:courtId` crea el jugador y muestra su código `US-1234` sin pedir nada; el código se conserva al recargar.
  - Stepper del recorrido (foto → estilo → avatar → en cancha → resumen) que siempre dice en qué paso vas y permite regresar.
  - Recipe: flow · Hero: código de jugador
- **Rubric / Spec:** A§6 M1 · A§9 "Rápido y sin fricción"
- **Tests:** shows_player_code_without_asking_anything, keeps_code_after_reload, stepper_allows_going_back
- **Verify:** `npm --prefix web run test -- --run src/features/join src/lib/flow && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** llamada a `createPlayer` y guardado en `player-session`.

## US-042 · Tu foto de cuerpo entero (sesión de fotos, no trámite)

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-011
- **Paths:** web/src/features/capture/, web/src/lib/photo-capture/
- **Freeze-Allowed:** no
- **Acceptance:**
  - El núcleo de la sesión de fotos (cámara, silueta, mensaje, 3-2-1, flash, permiso denegado) vive en `web/src/lib/photo-capture/` como componente reutilizable: lo usan el celular (aquí) y la tablet (US-070).
  - Opción celular: cámara trasera por defecto con cambio a frontal; silueta de cuerpo entero como guía y "PONTE DE CUERPO ENTERO" grande; "Tomar foto" → cuenta 3-2-1 y flash; sube la foto.
  - Sin permiso de cámara: explicación simple de cómo activarlo + "Subir una foto de tu galería"; nunca atorado.
  - Recipe: flow · Hero: cámara con silueta guía
- **Rubric / Spec:** A§6 M2
- **Tests:** countdown_then_flash_then_upload, permission_denied_offers_gallery_upload, can_switch_front_and_back_camera, capture_core_is_reusable_with_any_upload_target
- **Verify:** `npm --prefix web run test -- --run src/features/capture src/lib/photo-capture && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** hook `useCamera` con getUserMedia y su error.

## US-072 · ¿Dónde te tomas la foto? Tablet de la cancha o tu celular

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-071
- **Paths:** web/src/features/photo-choice/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Después del código, el celular pregunta "¿Dónde te tomas la foto?" con dos opciones grandes: **"En la tablet de la cancha"** y **"Con mi celular"** (esta lleva a US-042). La tablet aparece primero solo si la cancha tiene una tablet emparejada y en línea; si no, se va directo al celular.
  - Opción tablet: pide el turno (`POST /api/players/{code}/photo-request`), muestra "Ponte frente a la tablet · eres el siguiente" o "hay 1 persona antes que tú", y avanza solo a "Leemos tu estilo" cuando la tablet sube la foto.
  - Siempre puede cambiar a "Mejor con mi celular"; si el turno vence, se le ofrece pedirlo otra vez o usar su celular. Nunca atorado.
  - Recipe: flow · Hero: las dos opciones de foto
- **Rubric / Spec:** A§6 M2 · decisión del equipo: foto en la tablet o en el celular
- **Tests:** offers_tablet_and_phone_options, hides_tablet_option_when_no_tablet_online, advances_when_tablet_uploads_photo, can_switch_to_phone_while_waiting
- **Verify:** `npm --prefix web run test -- --run src/features/photo-choice && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** consumir el mock del estado del turno de foto.

## US-043 · Pantalla "Leemos tu estilo"

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-013
- **Paths:** web/src/features/style/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Mientras la IA lee: carga con la forma del contenido; después muestra las piezas detectadas y la frase de estilo.
  - Foto no válida: mensaje amable ("Aléjate un poco…") y botón para volver a tomarla.
  - Recipe: flow · Hero: frase de estilo
- **Rubric / Spec:** A§6 M3
- **Tests:** shows_detected_pieces_and_style_phrase, half_body_photo_offers_retake
- **Verify:** `npm --prefix web run test -- --run src/features/style && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** consumir el mock de outfit.

## US-044 · Avatar 3D con tu ropa real

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-004, US-007
- **Uses contract:** US-003
- **Paths:** web/src/lib/avatar/, web/public/models/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Componente `<Avatar outfit pose>` con three.js: playera con su color, tipo y número; short con color y franja; tenis; pelo; accesorios. Atlético, estilo videojuego deportivo premium: "eres tú, versión juego".
  - Mapeo de colores con nombre del outfit a colores reales; carga ligera y con su estado de carga.
- **Rubric / Spec:** A§6 M4 · A§4 wow #1
- **Tests:** maps_outfit_colors_to_each_piece, renders_jersey_number_texture, unknown_color_falls_back_to_neutral
- **Verify:** `npm --prefix web run test -- --run src/lib/avatar && npm --prefix web run build`
- **Next step:** cargar el GLB del spike y exponer materiales por pieza.

## US-045 · Escenario del avatar: reflector, anillo de luz, celebración e imágenes

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-044
- **Uses contract:** US-031
- **Paths:** web/src/lib/avatar-stage/
- **Freeze-Allowed:** no
- **Acceptance:**
  - `<AvatarStage>`: avatar siempre bajo un reflector con anillo de luz en los pies; animación de celebración.
  - Exporta PNG de las poses héroe, celebrando y mini, y las sube (para video, tarjeta, resumen y cancha en vivo).
  - Recipe: detail · Hero: avatar bajo el reflector
- **Rubric / Spec:** A§6 M4 · A§9 sello visual
- **Tests:** stage_always_has_spotlight_and_ring, exports_three_pose_pngs
- **Verify:** `npm --prefix web run test -- --run src/lib/avatar-stage && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** luces y `preserveDrawingBuffer` para el snapshot.

## US-046 · El revelado de tu avatar (wow #1)

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-045
- **Uses contract:** US-003
- **Paths:** web/src/features/reveal/
- **Freeze-Allowed:** no
- **Acceptance:**
  - ~3 s: silueta oscura sobre una línea de cancha que brilla → haz de luz de arriba abajo → la ropa se llena de color pieza por pieza (playera con número, short, tenis, pelo) → avatar celebrando con nombre y código.
  - Botón para saltar; con reduced motion se ve directo el resultado final.
  - Recipe: detail · Hero: avatar revelado bajo el reflector
- **Rubric / Spec:** A§6 M4 · A§4 wow #1
- **Tests:** reveals_pieces_in_order_then_celebrates, skip_jumps_to_final_state, reduced_motion_shows_final_state
- **Verify:** `npm --prefix web run test -- --run src/features/reveal && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** línea de tiempo de Motion con las 4 fases.

## US-047 · "Estás en cancha" y aviso de resumen listo

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-010, US-045
- **Paths:** web/src/features/oncourt/
- **Freeze-Allowed:** no
- **Acceptance:**
  - "Estás en cancha" con avatar y código; "guarda el teléfono y juega normal".
  - El estado cambia solo (consulta periódica): en cancha → procesando → listo; al estar listo avisa (notificación si hay permiso, vibración, título de la pestaña) y lleva al resumen.
  - Recipe: detail · Hero: avatar con el estado
- **Rubric / Spec:** A§6 M5
- **Tests:** status_changes_without_user_action, notifies_when_summary_is_ready
- **Verify:** `npm --prefix web run test -- --run src/features/oncourt && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** hook de polling con backoff.

## US-048 · Mientras procesamos: anillo con etapas contadas como historia

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-024
- **Paths:** web/src/features/processing/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Anillo de progreso con la etapa en texto de historia; el anillo nunca retrocede aunque el servidor mande un valor menor.
  - Error: qué pasó + "Reintentar"; falla secundaria: "Tus números están listos; el video no se pudo armar".
  - Recipe: flow · Hero: anillo de progreso
- **Rubric / Spec:** A§6 M7
- **Tests:** ring_never_goes_backwards, error_shows_retry, secondary_failure_still_links_summary
- **Verify:** `npm --prefix web run test -- --run src/features/processing && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** hook `useProgress` con máximo acumulado.

## US-049 · Tu resumen tipo Strava (wow #3): página, avatar, título y números grandes

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-025, US-045
- **Paths:** web/src/features/summary/, web/src/sections/registry.ts
- **Freeze-Allowed:** no
- **Acceptance:**
  - Página `/r/:sessionId` que compone las secciones de `web/src/sections/*` por `order` (registro: crear carpeta = nueva sección).
  - Arriba: avatar celebrando bajo el reflector + título de la sesión; números grandes que cuentan hacia arriba al aparecer: distancia, velocidad máxima, saltos, sprints, tiempo en cancha; cada número con su fuente (tooltip); "Te encontramos por la playera roja #23".
  - Abajo y discreto: "métricas estimadas por visión". Estados carga/error/vacío; sin confirmación del jugador → vacío honesto sin números.
  - Recipe: dashboard · Hero: avatar celebrando con los números
- **Rubric / Spec:** A§6 M8 · A§4 wow #3
- **Tests:** numbers_count_up_to_real_values, shows_honest_estimated_notice, unconfirmed_player_shows_empty_state_without_numbers, sections_render_in_order
- **Verify:** `npm --prefix web run test -- --run src/features/summary && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** registro de secciones con `import.meta.glob("../sections/*/index.tsx")`.

## US-050 · Sección: tu mapa de calor y tus zonas

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-020
- **Paths:** web/src/sections/heatmap/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Cancha dibujada con el mapa de calor como manchas de luz suaves con brillo cálido (no tabla); reparto pintura / media distancia / triple.
  - Recipe: dashboard · Hero: mapa de calor sobre la cancha
- **Rubric / Spec:** A§6 M8 punto 3 · A§10 zonas
- **Tests:** renders_glow_blobs_from_heatmap_grid, shows_zone_percentages
- **Verify:** `npm --prefix web run test -- --run src/sections/heatmap && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** canvas con gradientes radiales por celda.

## US-051 · Sección: tu intensidad en el tiempo con tus mejores jugadas marcadas

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-018, US-021
- **Paths:** web/src/sections/intensity/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Curva de intensidad de toda la sesión con las 3 jugadas marcadas; tocar una marca salta a ese momento del video de highlights.
  - Recipe: dashboard · Hero: curva de intensidad
- **Rubric / Spec:** A§6 M8 punto 4
- **Tests:** marks_each_highlight_on_timeline, selecting_marker_emits_seek
- **Verify:** `npm --prefix web run test -- --run src/sections/intensity && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** SVG con la serie del fixture.

## US-052 · Sección: insignias, tip del coach y velocidad media

- **Type:** feature
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-022, US-023
- **Paths:** web/src/sections/badges/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Insignias ganadas con su regla explicada (Turbo, Resortes, Motor, Gatillo, Incansable, Rayo, Volador); tip del coach; métricas secundarias: velocidad media y tiros (estimados), con "sabemos que tiraste, no si entró".
  - Recipe: dashboard · Hero: insignias ganadas
- **Rubric / Spec:** A§6 M8 puntos 6–7 · A§10
- **Tests:** shows_only_earned_badges_with_rule, shots_are_labeled_as_estimated
- **Verify:** `npm --prefix web run test -- --run src/sections/badges && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** iconos de insignia desde el UI kit.

## US-053 · Sección: tu video de highlights

- **Type:** feature
- **Priority:** P1
- **Estimate:** 30 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-027
- **Paths:** web/src/sections/highlights/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Reproductor vertical con póster del avatar que arranca al instante; si el video no está disponible, mensaje claro y el resto del resumen sigue.
  - Recipe: detail · Hero: video vertical
- **Rubric / Spec:** A§6 M8 punto 5, M9
- **Tests:** plays_vertical_video_with_avatar_poster, missing_video_shows_message_not_error
- **Verify:** `npm --prefix web run test -- --run src/sections/highlights && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** `<video playsInline preload="metadata">`.

## US-054 · Compartir: tarjeta historia/cuadrado, apps, descargar, copiar enlace

- **Type:** feature
- **Priority:** P1
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-028
- **Paths:** web/src/sections/share/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Vista previa de la tarjeta en historia y cuadrado; en celular comparte directo a apps con Web Share (archivo + enlace); si no se puede, descargar o copiar enlace con confirmación.
  - Recipe: detail · Hero: tarjeta para compartir
- **Rubric / Spec:** A§6 M10
- **Tests:** uses_native_share_with_card_file_when_available, falls_back_to_download_and_copy_link
- **Verify:** `npm --prefix web run test -- --run src/sections/share && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** `navigator.canShare({ files })`.

## US-055 · Resumen público para quien abre el enlace

- **Type:** feature
- **Priority:** P1
- **Estimate:** 30 min
- **Depends on:** US-049
- **Uses contract:** US-025
- **Paths:** web/src/features/public-summary/
- **Freeze-Allowed:** no
- **Acceptance:**
  - `/s/:code`: las secciones con `public: true` (avatar, números, mapa de calor, highlights, insignias), nunca foto ni video original; llamada a la acción para descubrir USports y jugar.
  - Recipe: dashboard · Hero: avatar celebrando con los números
- **Rubric / Spec:** A§6 M10 · A§5 público en redes
- **Tests:** public_view_hides_private_sections, shows_discover_usports_call_to_action
- **Verify:** `npm --prefix web run test -- --run src/features/public-summary && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** reutilizar el registro de secciones con filtro `public`.

## US-056 · La cancha en vivo (wow #2): halo que te sigue y velocidad sobre tu cabeza

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-030, US-038, US-045
- **Paths:** web/src/features/live/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Video del partido con todo un poco más oscuro menos el jugador: halo de luz que lo sigue, mini avatar y velocidad en vivo encima de su cabeza; interpolación entre frames para verse fluido (60 fps), como transmisión profesional.
  - Dos modos: **en vivo** durante el juego con la cámara fija (`/api/sessions/{id}/live`) y **repetición** de la sesión procesada; para pantalla grande o para el propio jugador.
  - Solo el dueño ve el video original; sin token, mensaje y camino al resumen público.
  - Recipe: map + panel · Hero: video con halo
- **Rubric / Spec:** A§8 · A§4 wow #2
- **Tests:** halo_follows_interpolated_player_position, live_speed_label_matches_track, live_mode_follows_sse_feed, original_video_hidden_without_owner_token
- **Verify:** `npm --prefix web run test -- --run src/features/live && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** canvas sobre `<video>` sincronizado con `requestVideoFrameCallback`.

## US-057 · Panel "Siguiendo a [tu nombre]" y minimapa con tu rastro

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-030
- **Paths:** web/src/lib/live-panel/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Panel lateral: "Siguiendo a [nombre]", velocidad ahora, velocidad máxima, distancia, razón de reconocimiento y minimapa de la cancha con el rastro de los últimos segundos; legible en pantalla grande y apilado en celular.
  - Recipe: map + panel · Hero: minimapa con rastro
- **Rubric / Spec:** A§8
- **Tests:** trail_keeps_only_last_seconds, panel_values_follow_current_time
- **Verify:** `npm --prefix web run test -- --run src/lib/live-panel && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** componente minimapa SVG en metros de cancha.

## US-058 · Experiencia de demo: foto, video, Analizar y "Usar ejemplo"

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-004
- **Uses contract:** US-003, US-032, US-059
- **Paths:** web/src/features/demo/
- **Freeze-Allowed:** no
- **Acceptance:**
  - `/demo`: subir foto de un jugador → mismo revelado del avatar; subir video de cámara fija; marcar esquinas; "Analizar" → progreso contado como historia → resumen.
  - "Usar ejemplo" recorre todo en un clic.
  - Recipe: flow · Hero: los 4 pasos de la demo
- **Rubric / Spec:** A§7
- **Tests:** demo_flow_goes_from_photo_to_summary, use_example_runs_everything_in_one_click
- **Verify:** `npm --prefix web run test -- --run src/features/demo && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** máquina de pasos reutilizando `lib/flow`.

## US-059 · Editor de las 4 esquinas de la cancha

- **Type:** feature
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-004
- **Uses contract:** US-003
- **Paths:** web/src/lib/corner-editor/
- **Freeze-Allowed:** no
- **Acceptance:**
  - Sobre el primer frame, 4 puntos pre-acomodados que se arrastran con dedo, mouse y teclado (flechas); polígono de la cancha visible; devuelve esquinas en píxeles del video original.
  - Recipe: map + panel · Hero: primer frame con el polígono
- **Rubric / Spec:** A§7 paso 3
- **Tests:** starts_with_suggested_corners, drag_updates_corner_in_video_pixels, arrow_keys_move_focused_corner
- **Verify:** `npm --prefix web run test -- --run src/lib/corner-editor && npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** escalar coordenadas pantalla ↔ video.

## US-060 · Landing: USports en 5 segundos

- **Type:** feature
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-046, US-049, US-056
- **Paths:** web/src/features/landing/
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Con la skill `landing-story`: la idea en una frase, los 3 wows como pantallas reales del producto, los 3 pasos (escanea, juega, comparte), "Juegas como siempre", botones "Probar la demo" y "Usar ejemplo".
  - Screenshots a 1280×720 y 390×844.
  - Recipe: detail · Hero: avatar bajo el reflector con números
- **Rubric / Spec:** IDEA §1 · A§1–A§3, A§11
- **Test-First:** no (landing: screenshots y design-lint)
- **Verify:** `npm --prefix web run build && bash .uak/bin/design-lint`
- **Next step:** `/landing-story` con IDEA.md.

## US-061 · Recorrido completo de punta a punta, accesibilidad y "menos de un minuto"

- **Type:** integration
- **Priority:** P0
- **Estimate:** 60 min
- **Depends on:** US-041, US-042, US-043, US-046, US-047, US-048, US-049, US-058, US-068, US-070, US-072
- **Paths:** web/e2e/, web/playwright.config.ts
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Las dos opciones de foto: en la tablet (el celular pide turno, la tablet toma la foto y el celular avanza solo) y con el celular.
  - Tablet (1024×768): al terminar el avatar en el celular, la tablet de la cancha muestra su vista previa y regresa al QR.
  - Playwright en 390×844 y 1280×720: QR → código → foto (de galería) → estilo → revelado → "Estás en cancha" en < 60 s; demo con "Usar ejemplo" hasta el resumen.
  - axe sin violaciones serias en el camino de demo; navegable con teclado; con reduced motion no hay animaciones.
  - Cada pantalla del camino tiene sus estados de carga, error con reintento y vacío.
- **Rubric / Spec:** A§9 "Para todos", "Rápido y sin fricción", "Nunca te deja atorado"
- **Tests:** photo_taken_on_tablet_advances_phone, tablet_shows_avatar_preview_after_reveal, qr_to_on_court_under_one_minute, example_demo_reaches_summary, demo_path_has_no_serious_axe_violations, reduced_motion_disables_animations
- **Verify:** `npx --prefix web playwright test -c web/playwright.config.ts`
- **Next step:** levantar la app en modo demo dentro de la config de Playwright.

## US-062 · Pruebas de privacidad: tu imagen es tuya

- **Type:** integration
- **Priority:** P0
- **Estimate:** 30 min
- **Depends on:** US-001, US-011, US-025, US-030, US-071
- **Paths:** app/tests/test_privacy.py
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Recorre todos los endpoints: foto y video original nunca accesibles sin token; la tablet solo sube para el jugador en turno y no puede leer fotos; lo público solo es resumen, avatar, highlights y tarjeta; ningún dato de otro jugador en un resumen.
- **Rubric / Spec:** A§9 "Tu imagen es tuya"
- **Tests:** private_media_is_never_public, public_endpoints_expose_only_shareable_assets, a_summary_never_contains_another_players_data
- **Verify:** `uv run pytest -q app/tests/test_privacy.py`
- **Next step:** listar rutas de `app.routes` y clasificarlas.

## US-063 · Demo desplegada en vivo

- **Type:** demo
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-001, US-009
- **Paths:** docs/deploy.md
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Un humano con la cuenta conecta el Blueprint, pone las llaves en el panel (nunca en el repo) y `Live-URL` queda en PROJECT.md; plan que no duerme; disco persistente para `DATA_DIR`.
  - "Usar ejemplo" funciona en la URL pública; tras cada merge se redepliega.
- **Rubric / Spec:** checklist de entrega
- **Test-First:** no (deploy config)
- **Verify:** `test -s docs/deploy.md`
- **Next step:** `bash .uak/bin/uak deploy` y anotar la URL.

## US-064 · Video plan B del flujo completo

- **Type:** demo
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-058
- **Paths:** docs/demo/
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Mostrar el caso de uso ideal: cámara fija apuntando a la cancha + tablet con QR y vista previa del avatar + celular del jugador.
  - v1 antes del viernes 23:48 (aunque sea con mocks etiquetados) y versión final a T−2 h: QR → foto → revelado → cancha en vivo → resumen → compartir, dentro del límite de duración del evento.
- **Rubric / Spec:** IDEA §4 plan B
- **Test-First:** no (grabación)
- **Verify:** `test -s docs/demo/README.md`
- **Next step:** `/uak-demo` y guion de 3 minutos.

## US-065 · README, licencias y entrega en todas las plataformas

- **Type:** docs
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-033
- **Paths:** README.md, docs/LICENSES.md
- **Freeze-Allowed:** yes
- **Acceptance:**
  - README en inglés con screenshots reales, setup (`uv sync`, `npm ci`), variables de `.env.example`, cómo correr la demo sin llaves, qué métricas son estimadas.
  - Licencias de modelo de visión, modelo 3D, fuentes, video y foto de ejemplo; reglas de descalificación revisadas contra la fuente oficial; entrega con comprobante en cada plataforma.
- **Rubric / Spec:** checklist de entrega
- **Test-First:** no (docs)
- **Verify:** `test -s README.md && test -s docs/LICENSES.md`
- **Next step:** juntar licencias de los NOTES.md de los spikes.

## US-066 · Pitch y ensayo limpio

- **Type:** demo
- **Priority:** P0
- **Estimate:** 45 min
- **Depends on:** US-060, US-061
- **Paths:** docs/pitch/
- **Freeze-Allowed:** yes
- **Acceptance:**
  - Guion dentro del límite del evento: problema, los 3 wows en vivo, lo que siente el usuario (A§11), honestidad de las métricas y privacidad; ensayo limpio a las 21:59 del sábado desde un clon limpio y en la URL en vivo, con el montaje real (cámara fija + tablet) y la demo por subida como respaldo.
- **Rubric / Spec:** A§11 · rúbrica oficial
- **Test-First:** no (pitch)
- **Verify:** `test -s docs/pitch/script.md`
- **Next step:** `/uak-demo`.
