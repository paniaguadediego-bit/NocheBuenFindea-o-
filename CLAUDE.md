# App FamiliadeATrece

La app se llama **FamiliadeATrece** (constante `NOMBRE_APP`), escrito así, todo junto. Antes era NocheBuenFindeaño: ese nombre solo queda en el repo, en la dirección web y en `evento.nombre` de datos.json, que ya no se usa. No renombrar el repo: cambiaría la dirección y dejarían de valer los enlaces del grupo.

App web para organizar las quedadas del grupo (ahora, la de principio de 2027): un grupo de amigos (11 de momento) celebra una fiesta con tema (se vota junto con la fecha). Hay cena, el juego Furor y mini charlas de 3 minutos sobre hobbies. Todos la usan desde el móvil; el Furor se proyecta en la tele desde el móvil o portátil de Pablo.

El dueño del repo (Pablo) la mantiene desde Claude Code en el móvil. Mantén todo simple, comentado en español y fácil de tocar en cambios pequeños.

## Qué hay en cada archivo

- `index.html`: toda la app.
- `CLAUDE.md` (este): las normas y cómo es la app **hoy**. Si algo no coincide con otro documento, manda este. Sin historia de versiones: para eso está git.
- `HANDOFF.md`: solo el estado, lo último hecho y lo pendiente.
- `prompt.md` y `guia.md`: textos para preparar las charlas, copiados también dentro de la app.
- `compartir.jpg` e `icono.png`: imágenes (ver Arquitectura).

## Arquitectura (no cambiar sin consultar)

- Un único `index.html` con HTML, CSS y JS inline, sin frameworks, sin build y sin dependencias externas, salvo Google Fonts (Cormorant Garamond y Nunito, con fuentes de respaldo). Se sirve con GitHub Pages desde este repo. Excepciones: `compartir.jpg` (1200×630, la imagen de la vista previa al compartir el enlace en WhatsApp, puesta con las etiquetas og: del `<head>`) e `icono.png` (180×180, el icono de la pestaña y de la pantalla de inicio).
- Otra excepción, aprobada por Pablo: el reproductor de YouTube (youtube-nocookie.com, solo se carga al pulsar un vídeo), las miniaturas de i.ytimg.com y el título automático con el oEmbed de youtube.com.
- Los datos viven en otro repo privado, `nochebuen-datos`, en el archivo `datos.json` (y las fotos de los tickets, en su carpeta `tickets/`).
- Lectura y escritura con la API de contenidos de GitHub:
  - GET https://api.github.com/repos/paniaguadediego-bit/nochebuen-datos/contents/datos.json
  - PUT en la misma URL, con message, content (base64) y sha.
  - Cabeceras: Authorization: Bearer <clave>, Accept: application/vnd.github+json. Usar cache: "no-store".
  - Base64 con UTF-8 (hay tildes y eñes): codificar con TextEncoder y decodificar con TextDecoder, nunca con btoa/atob a pelo.
- Constantes al principio del script: USUARIO = "paniaguadediego-bit", REPO_DATOS = "nochebuen-datos", ARCHIVO = "datos.json".

## La clave del grupo

- Es un token fine-grained de GitHub con permiso Contents: Read and write solo sobre `nochebuen-datos`.
- NUNCA va en el código ni en este repo.
- Llega en un enlace: https://paniaguadediego-bit.github.io/NocheBuenFindea-o-/#k=CLAVE. Al cargar, la app la guarda en localStorage, la quita de la URL con history.replaceState y sigue.
- Sin clave guardada, la app muestra una pantalla amable: "Abre el enlace que se ha compartido en el grupo de WhatsApp". Tiene una caja para pegar el enlace completo (`.pega-clave`), que sale también en "La llave no funciona" y avisa si el enlace está mal copiado. Abrir el enlace nuevo en la misma pestaña también vale (hashchange).
- Si la API responde 401 o 403, avisar de que la clave ha caducado o no es válida y pedir el enlace nuevo. Excepción: un 403/429 por exceso de peticiones ("rate limit") NO borra la clave; se avisa y se deja de releer entre 1 y 10 minutos (`revisarRechazo`).
- La clave caduca: tiene que durar hasta después de la fiesta (última fecha posible, 28 de marzo de 2027). Al renovarla hay que mandar el enlace nuevo al grupo.

## Identidad (sin cuentas)

- La primera vez, la app muestra un desplegable con los nombres de `participantes` de datos.json.
- Al final del desplegable aparece la opción "Añadirme". Al elegirla, sale un campo para escribir el nombre y un botón "Añadirme a la lista". El nombre nuevo se guarda en `participantes` de datos.json, así que lo ven todos.
- Antes de añadir, comprobar si ya existe un nombre igual, sin distinguir mayúsculas ni tildes ("edu" = "Edu", "Sofia" = "Sofía"). Si existe, preguntar "¿Eres tú?" y usar ese nombre en vez de duplicarlo.
- No admitir nombres vacíos ni de más de 20 caracteres. Quitar espacios al principio y al final.
- El nombre elegido se recuerda en localStorage. En la cabecera hay un botón "Cambiar" para elegir otro.

## Concurrencia (que nadie pise a nadie)

- Cada cambio es una función pequeña que modifica el objeto de datos (por ejemplo, votar(fechaId, nombre, respuesta) o anadirParticipante(nombre)).
- Guardar = leer la versión más reciente → aplicar ese cambio → PUT con su sha.
- Si GitHub responde 409 o 422 (alguien guardó a la vez), se relee, se aplica de nuevo solo ese cambio y se reintenta, hasta 3 veces. Si falla, se avisa: "No se pudo guardar, inténtalo otra vez" y la pantalla vuelve a lo último guardado de verdad (`confirmados`).
- Si datos.json está mal escrito (JSON roto), la app NO lo trata como vacío ni guarda encima: avisa de que está dañado (`ErrorDatos`).
- La app relee los datos al abrirse, al volver a la pestaña (visibilitychange) y cada 30 segundos mientras está visible (cada 10 si hay una pregunta o un tarareo del Furor en marcha).
- Mostrar "Guardando…" y después "Guardado" en cada cambio.

## Estructura de datos.json

```json
{
  "version": 1,
  "evento": { "nombre": "NocheBuenFindeaño", "fechaOficial": null, "lugar": "", "abierto": false },
  "participantes": ["Ammar", "Pablo"],
  "fechas": [ { "id": "2027-01-23", "etiqueta": "Sáb 23 ene" } ],
  "votos": { "2027-01-23": { "Pablo": "si" } },
  "temas": { "lista": [ { "id": "t-magia", "texto": "🧙 Noche de magia", "autor": "Pablo" } ], "votos": { "t-magia": ["Cris"] } },
  "gastos": [ { "id": "g1", "nombre": "Pablo", "pagan": ["Pablo", "Cris"], "concepto": "Cena", "importe": 4590, "entre": ["Pablo", "Cris"], "ticket": "tickets/g1.jpg", "fecha": "ISO" } ],
  "pagos": [ { "id": "b1", "de": "Cris", "para": "Pablo", "importe": 2608, "fecha": "ISO", "apunta": "Cris" } ],
  "charlas": [ { "id": "h1", "nombre": "Cris", "tema": "…", "enlace": "" } ],
  "furor": { "puntos": { "chicos": 0, "chicas": 0 }, "ronda": null, "usados": [] },
  "videos": [ { "id": "v1", "yt": "11 letras", "titulo": "…", "autor": "Pablo", "fecha": "ISO" } ],
  "archivo": { "fiestaDiciembre": { "fechaOficial": null, "lugar": "", "fechas": [], "votos": {} } },
  "ajustes": { "minutosCharla": 3, "rondaEnero": true, "temasIniciales": true, "limpiezaEdu": true, "limpiezaEdu31": true, "cuentasACero": true }
}
```

- `importe` va en céntimos (números enteros).
- `ajustes` guarda también las marcas de los cambios de una sola vez (`rondaEnero`, `temasIniciales`, `limpiezaEdu`, `limpiezaEdu31`, `cuentasACero`): no borrarlas, o se repetirían (`rondaEnero` vaciaría la votación).
- `archivo.quedadaDiciembre` guarda los gastos, Bizums y charlas de la quedada anterior (los tickets siguen en su carpeta).
- Datos antiguos que la app ya no usa, pero que **se conservan** en datos.json: `comida`, `juegos`, `sugerencias`, `fiesta`, `quienlo`, `quiz`, `premios`, `predicciones`, `adviento` (y sus fotos en `nochebuen-datos/adviento/`), `reyes`, `carbon`, `roscon`, `furor.extra` y `archivo`.
- Ids nuevos: Date.now().toString(36) más un sufijo aleatorio corto.
- Si falta algún campo (archivo antiguo o editado a mano), la app lo rellena con un valor vacío (`completar`) en vez de romperse.

## Módulos (4 pestañas inferiores: Mesa, Cuentas, Charlas, Juegos)

Por dentro, Mesa se llama `fechas` y Cuentas `comida` (ids `#t-fechas`, `#t-comida`).

Si un móvil tenía guardada una pestaña que ya no existe (Fiesta, Cartas), abre Mesa.

### 1. Mesa (las fechas: lo más importante)

De arriba abajo: título con la fecha que va ganando, la mesa, plan de la noche, votación ("Todas las fechas", puntuación, gráfica, ranking, faltan por votar), regalo y temas.

**La mesa** (`#mesa`, `pintarMesa`, `dibujoMesa`)
- Mesa larga de extremos redondeados en SVG vista desde arriba, para una fecha: un plato con la inicial de cada persona y el color de su voto; sin votar, plato claro de borde discontinuo; con "No", apagado. Cada pareja de `PAREJAS` va frente a frente (chico a la izquierda, chica a la derecha), después el resto de dos en dos y, si queda alguien suelto (Unai), preside con un plato misterioso "?" al lado, que es solo un adorno: no vota ni cuenta (`sitiosMesa`, `platoMisterio`). Tocar un plato dice de quién es y qué ha votado.
- Una vela por persona: se encienden tantas como "Sí" y la sala brilla más. Cuando alguien pasa a "Sí", su plato lanza una onda dorada.
- El regalo "Tema" lleva al regalo o a los temas, y se agita si te falta elegir.
- Debajo: resumen, los 4 botones de voto, la fila de fechas con votos y "Más" (baja a "Todas las fechas").
- Enseña la fecha oficial o la que va ganando, salvo que elijas otra; sin votos, el primer día votable. Si ya han pasado todos los días, no sale.

**Calendario**
- "Todas las fechas": solo **sábados y domingos**, una fila por fin de semana con el mes a la izquierda, del 23 de enero al 28 de marzo de 2027 (`CAL_INICIO` / `CAL_FIN`, `esEntreSemana`). Cada día con votos lleva sus puntos y sus bolas; la que gana va en dorado.
- Al tocar un día se abre una ventana para votarlo o dejarlo en blanco. Si no era candidata, se añade al votar.
- Los días que ya han pasado se ven, pero no se votan ni salen en ranking, gráfica, "Faltan" o banner (salvo la oficial).
- Una fecha sin votos no se muestra, y al quitar el último voto se borra de datos.json (salvo la oficial).

**Votos de los días** (públicos)
- "si" (✅ Sí, 2 puntos, verde), "quizas" (🤷 Si hace falta, 1 punto, amarillo), "no" (❌ No, 0 puntos, rojo) y "nsnc" (❔ NS/NC, 0 puntos, morado; quien lo vota sigue saliendo en "Faltan por votar"). Los "veto" antiguos cuentan como "no" (`tipoVoto` / `votoDe`).
- Tocar otra vez el voto que ya tienes lo quita.
- Un "No" no anula el día (`NOS_PARA_ANULAR = Infinity`). Con otro número, los días con esos "No" salen tachados, al final y sin posición, corona ni botón de oficial; el código sigue preparado para eso.

**Bolas con la inicial**
- Círculos lisos del mismo tamaño. Si se repite la inicial se usan 2+ letras; fijas: Pablo = PP, Patri = PF.
- Si la fecha ya tiene algún voto, quien falta sale con una bola hueca de borde discontinuo.
- En el calendario van en fila, primero los votos y después quien falta. En el ranking y en la ventana del día, en rejilla de parejas (`PAREJAS`): 2 filas × 6 columnas, el chico arriba y la chica abajo (Pablo/Cris, Fran/Sofi, Edu/Ari, Gabri/Estefi, Kike/Patri y Unai solo; null = hueco vacío). Se empareja por el principio del nombre; quien no esté en las parejas sale debajo.
- Aros de color para iniciales parecidas: desactivados (`USAR_AROS = false`).

**Ranking**: plegado en "🏆 Ranking de fechas" (`#ranking-det`), con los botones de voto y "⭐ Hacer oficial" (solo Pablo, pide confirmación). Ordenado por puntos, con 👑 para la primera o las empatadas; el selector "🏆 Votos / 📅 Fecha" se recuerda en cada móvil (`nb_orden`).

**Fecha oficial**: se ve en la cabecera de todas las pestañas y en el banner, con cuenta atrás. Entonces la votación se pliega en "📅 Ver cómo fue la votación" y aparece "🎉 El plan de la noche" (cena, charlas y Furor, cada uno con un dato vivo y enlace a su pestaña). Sin fecha oficial, el banner dice "⏳ Fecha por decidir" y cuál va ganando; si hay empate, "Empate: 23 de enero y 6 de febrero" (hasta 3 fechas).

**Tema** (🎭 ¿Qué tema?)
- Cada uno marca todos los que le gusten. Cualquiera propone más (máx. 40 caracteres, sin repetir) y borra los suyos (Pablo, cualquiera).
- Los votos de tema son **secretos** mientras `evento.abierto` sea false, aunque ya haya fecha oficial (`votacionSecreta()`): no hay contadores ni 👑, y cada uno ve solo sus marcas.
- El **regalo** (`#regalo`, `pintarRegalo`) enseña cuántos han elegido tema y quiénes faltan (no qué han marcado). Solo Pablo ve "🎁 Abrir el regalo" (pide confirmación): pone `evento.abierto = true` y salen los contadores, 👑 en el más votado (o empatados) y el tema en el banner.

**Ammar y Edu**
- Ammar es una broma del grupo: está en `OCULTOS` y `NO_CUENTAN_EN_FALTAN`, así que no sale en las bolas, ni suma puntos, ni en el desplegable de nombres, ni en "Faltan por votar".
- Edu se puso Ammar por error: `PASAR_VOTOS` pasa a Edu los votos de Ammar (sin pisar los suyos), y un móvil que entró como Ammar pasa a ser Edu.

### 2. Cuentas = "💶 Bote de la cena" (como Tricount)

- **No tocar el bote sin que Pablo lo pida expresamente.**
- Cada uno apunta quién pagó, qué es, cuánto y entre quiénes se reparte. Pueden pagar varias personas (a partes iguales); por defecto paga quien apunta y se reparte entre todos (botones Todos / Nadie). Quien apunta tiene que estar entre los que pagaron (Pablo puede apuntar por otros).
- Editan o borran un gasto quienes lo pagaron, quien lo apuntó o Pablo.
- Reparto por persona; los céntimos sueltos van uno a uno por orden alfabético.
- Se ve: total y tu saldo; "🤝 Para quedar en paz", con los Bizums pendientes y "✅ Hecho" (lo marcan quien paga, quien cobra o Pablo; se puede deshacer; si dos lo marcan a la vez solo se apunta uno); la lista de gastos; "📊 Cómo va cada uno" y "✅ Bizums hechos".
- En `gastos`, `nombre` es quien lo apuntó y `pagan`, quienes pagaron (si falta, solo `nombre`).
- **Ticket**: una foto por gasto, al apuntarlo o después con 📷. Se reduce a 1400 px, se comprime a JPEG (~0,72) y se guarda en `nochebuen-datos/tickets/<idGasto>.jpg`; el gasto guarda la ruta en `ticket`. Todos la ven con 🧾 y quien puede tocar el gasto puede quitarla. Al borrar el gasto o quitar el ticket se borra también el archivo.

### 3. Charlas

- Botones "Copiar prompt" (contenido de `prompt.md`, incrustado en la app) y "Ver la guía" (contenido de `guia.md`). Si cambia uno de esos archivos, hay que cambiarlo también en la app.
- Formulario "🎤 Apúntate a dar una charla", abierto por defecto: tema y enlace opcional, una charla por persona.
- "🎭 Programa de charlas": cada charla numerada, con la bola de quien presenta y el tema en grande.

### 4. Juegos: Furor (chicos contra chicas)

- Como el programa de la tele. Equipos sacados de `PAREJAS`; quien no está en las parejas no tiene equipo.
- Lo dirige **solo Pablo**, desde Juegos → 🎶 Furor (se proyecta esa misma pantalla), con un marcador (+1 / −1 con bocina) y 4 pruebas:
  - 🔤 **Palabra**: sale una palabra y los equipos se turnan cantando; 10 s.
  - 🎵 **Tararea**: a alguien al azar del equipo le llega la canción en secreto al móvil; 30 s. Pablo no entra en el sorteo porque su pantalla se ve en la tele.
  - 🎤 **Estribillo** (prueba "letra"): sale el título, el equipo canta el estribillo y se revelan artista y año. Sin letras en el código.
  - ❓ **Pregunta**: 4 opciones; en el móvil sale "¡PULSA!" y vale el primer equipo que pulsa; "✅ Acierto" da +1.
- Los demás ven en su móvil el marcador, su equipo, el pulsador y la canción secreta si les toca.
- Todo el contenido lo crea Claude (64 palabras, 42 canciones, 40 estribillos y 42 preguntas, sobre todo de mediados de los 90 en adelante) y va codificado en `FUROR_CIFRADO` (XOR con "nochebuen" + base64) para que no se lea a simple vista. Para cambiarlo, pedírselo a Claude. Nadie del grupo añade contenido, para que no haya trampas. No se repite nada hasta que salen todos.
- `furor.ronda` = { prueba, item, equipo, quien, revelada, pulsado }. Con una pregunta o un tarareo en marcha se relee cada 10 s.

## Música y vídeos (YouTube)

- Botón 📻 en la cabecera: lista compartida de vídeos. Cualquiera pega un enlace (youtu.be, watch?v=, shorts, live) con título opcional (si no, se intenta sacar de YouTube); no se repiten; cada uno quita los suyos.
- Al pulsar uno sale un mini-reproductor flotante abajo a la derecha (⤢ agrandar, ☰ lista, ✕ cerrar) que sigue sonando al cambiar de pestaña; detrás suenan el resto de vídeos de la lista. Con el móvil bloqueado o la app cerrada no sigue (YouTube no lo permite fuera de su app).

## Lo que se quitó (no volver a ponerlo sin que lo pida Pablo)

- La pestaña Fiesta y el modo tele (sorteo de charlas, cronómetro, campanadas, uvas, "¡Feliz 2027!", usuario Tele y presentaciones).
- Preguntas y respuestas, Premios, Predicciones y juegos de mesa.
- "🧺 Qué voy a llevar", Cartas a los Reyes y Calendario de Adviento.
- Toda la decoración navideña: colores rojo y verde de marca, Papá Noel, fotos de los gatos, nieve y bombillas.
- El sello de broma de Edu en el calendario.

## Diseño

- Estilo "Noche de velas" (elegido por Pablo): cena elegante de noche, verde muy oscuro, oro, velas y tarjetas crema. La mesa es la protagonista; el resto, más sencillo. Nada de pixel art.
- Cabecera oscura con filo dorado: "FamiliadeATrece" con "2027" al lado y el subtítulo "Nuestras quedadas". El nombre de la persona va en el botón "Cambiar". Cuentas, Charlas y Juegos empiezan con su título y una vela (`.titulo-tab`).
- Colores: fondo `--noche` #0B2621 con un degradado hacia #1F5A4C, tarjetas `--tarjeta` #FBF3E2 con texto #2A1E17, títulos sobre claro `--marca` #1F6B50, letra sobre la noche `--luz` #FFE6A6, botón principal `--oro` (degradado dorado con letra oscura) y barra inferior #061614. El texto que va fuera de una tarjeta tiene que ser claro.
- El aspecto actual está en el bloque "NOCHE DE VELAS", al final del CSS, que manda sobre lo anterior.
- Los colores de los votos no son de marca y no cambian: Sí verde (`--bien`), Si hace falta amarillo, No rojo (`--peligro`), NS/NC morado.
- Títulos en Cormorant Garamond y texto en Nunito. Los números, siempre rectos (`lining-nums`).
- Tarjetas-botón grandes ("hero") para Copiar prompt y Ver la guía. La barra inferior lleva iconos de línea en SVG y marca la pestaña activa con una pastilla dorada suave.
- Todo compacto: los formularios y los juegos van plegados hasta que se pulsan (menos el de Charlas y el Furor).
- Primero para móvil: botones de unos 36-40 px (30-32 en los secundarios), texto normal de 15 px (mínimo 12 en etiquetas) y buen contraste. Solo pueden ir más pequeñas las letras de las bolas, y la leyenda de puntos. Los campos de texto se quedan en 16 px para que el iPhone no haga zoom.
- Animaciones básicas, que se desactivan si el móvil pide menos movimiento.
- Confirmar antes de borrar lo que no se recupera con un toque: gastos, tickets, charlas, temas, vídeos, la fecha oficial o el marcador del Furor. Quitar un voto no se confirma.
- Respetar la zona segura del móvil (env(safe-area-inset-*)).

## Forma de trabajar

**Cuándo preguntar**
- Al empezar cada sesión, leer este archivo y `HANDOFF.md`, y hacer solo lo que pida esa sesión.
- En la primera respuesta de cada sesión, recordar a Pablo que compruebe que la clave del grupo no caduca antes del 28 de marzo de 2027 (lo ha pedido él). Cuando diga que ya está comprobado, borrar esta línea y la de `HANDOFF.md`.
- Si el cambio es pequeño y está claro: resumir el plan en una o dos líneas y hacerlo.
- Preguntar antes si hay varias formas de hacerlo, si se borra o se quita algo, si se añade una función que no está aquí o si se toca el bote de la cena.
- Una vez claro qué hacer, Pablo autoriza el commit, el push y la fusión sin pedir permiso, salvo que diga lo contrario.

**Al programar**
- Nunca escribir la clave ni ningún token en ningún archivo.
- Este repo es el de la página pública: no poner en los documentos importes ni datos personales del grupo.
- El botón "atrás" del móvil cierra la ventana abierta (día del calendario, guía, música, ticket) como la ✕: cada ventana se apunta en el historial con abrirCapa/cerrarCapa. Sin ventanas abiertas, desde cualquier pestaña el botón "atrás" lleva a Mesa (la portada); desde Mesa, sale como siempre.

**Cómo probar**
- Con Playwright y la API de GitHub simulada: siempre con datos inventados, nunca con la clave ni los datos reales.
- Ejecutar las pruebas y guardar las capturas en el scratchpad, nunca en el repo.
- Comprobar que no hay errores de JavaScript y que nada se sale de la pantalla a 320 y 390 px de ancho.

**Cómo publicar**
- Subir VERSION (y VERSION_FECHA) al principio del script: +0.01 en cada cambio de la app. Se ve al final de cada pestaña. Si solo cambian documentos, no se sube. (No tiene por qué coincidir con el número del PR.)
- Actualizar `CLAUDE.md` si cambia cómo es la app, y `HANDOFF.md`.
- Commit, push a la rama de la sesión, PR y fusión en `main` con `gh api`. También los cambios que solo tocan documentos: nada se queda a medias en la rama.
- GitHub Pages tarda 1-2 minutos en publicar.

**Al responder a Pablo**
- Explicar cómo probarlo desde el móvil.
- Acabar con una línea de la versión, por ejemplo: "📌 Versión 1.30 — bolas en horizontal por parejas". Si solo cambian documentos, decir que la versión sigue igual.

## Si algo falla

- **"La llave no funciona"**: el token ha caducado o no tiene permiso Contents en `nochebuen-datos`. Pablo lo renueva en GitHub y manda el enlace nuevo.
- **El enlace se ha filtrado**: borrar el token en GitHub (deja de funcionar al instante), crear otro y mandar el enlace nuevo.
- **Datos raros o dañados**: en `nochebuen-datos` → `datos.json` → History se recupera cualquier versión anterior.
- **La página no se actualiza**: esperar 1-2 minutos, recargar y mirar Settings → Pages.
