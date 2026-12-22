# App NocheBuenFindeaño

App web para organizar la fiesta NocheBuenFindeaño: un grupo de amigos (11 de momento) celebra una fiesta con tema (se vota junto con la fecha). Hay cena, el juego Furor y mini charlas de 3 minutos sobre hobbies. Todos la usan desde el móvil y el "modo fiesta" se proyecta en la tele.

El dueño del repo (Pablo) la mantiene desde Claude Code en el móvil. Mantén todo simple, comentado en español y fácil de tocar en cambios pequeños.

## Arquitectura (no cambiar sin consultar)

- Un único `index.html` con HTML, CSS y JS inline, sin frameworks, sin build y sin dependencias externas, salvo Google Fonts (Fraunces, Shrikhand y Work Sans, con fuentes de respaldo). Se sirve con GitHub Pages desde este repo. Excepciones: `compartir.jpg` (1200×630, la imagen de la vista previa al compartir el enlace en WhatsApp, puesta con las etiquetas og: del `<head>`) e `icono.png` (180×180, el icono de la pestaña y de la pantalla de inicio). Se quitaron el logo de Papá Noel y las fotos de los gatos con el árbol (v1.62).
- Otra excepción, aprobada por Pablo: el reproductor de YouTube (youtube-nocookie.com, solo se carga al pulsar un vídeo), las miniaturas de i.ytimg.com y el título automático con el oEmbed de youtube.com.
- Los datos viven en otro repo privado, `nochebuen-datos`, en el archivo `datos.json`.
- Lectura y escritura con la API de contenidos de GitHub:
  - GET https://api.github.com/repos/paniaguadediego-bit/nochebuen-datos/contents/datos.json
  - PUT en la misma URL, con message, content (base64) y sha.
  - Cabeceras: Authorization: Bearer <clave>, Accept: application/vnd.github+json. Usar cache: "no-store".
  - Base64 con UTF-8 (hay tildes y eñes): codificar con TextEncoder y decodificar con TextDecoder, nunca con btoa/atob a pelo.
- Constantes al principio del script: USUARIO = "paniaguadediego-bit", REPO_DATOS = "nochebuen-datos", ARCHIVO = "datos.json".

## La clave del grupo

- Es un token fine-grained de GitHub con permiso Contents: Read and write solo sobre `nochebuen-datos`.
- NUNCA va en el código ni en este repo.
- Llega en un enlace: https://paniaguadediego-bit.github.io/{REPO_APP}/#k=CLAVE. Al cargar, la app la guarda en localStorage, la quita de la URL con history.replaceState y sigue.
- Sin clave guardada, la app muestra una pantalla amable: "Abre el enlace que se ha compartido en el grupo de WhatsApp". Desde la v1.69 esa pantalla tiene una caja para pegar el enlace completo (con `#k=`) y un botón "Entrar": guarda la clave y arranca. Desde la v1.71 la caja sale también en "La llave no funciona" (`.pega-clave`), avisa si el enlace está mal copiado, y abrir el enlace nuevo en la misma pestaña también vale (hashchange).
- Si la API responde 401 o 403, avisar de que la clave ha caducado o no es válida y pedir el enlace nuevo. Excepción (v1.70): un 403/429 por exceso de peticiones ("rate limit") NO borra la clave; se avisa y se deja de releer entre 1 y 10 minutos (`revisarRechazo`).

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
- La app relee los datos al abrirse, al volver a la pestaña (visibilitychange) y cada 30 segundos mientras está visible.
- Mostrar "Guardando…" y después "Guardado" en cada cambio.

## Estructura de datos.json

```json
{
  "version": 1,
  "evento": { "nombre": "NocheBuenFindeaño", "fechaOficial": null, "lugar": "", "abierto": false },
  "participantes": ["Ammar", "Pablo"],
  "fechas": [ { "id": "2026-12-12", "etiqueta": "Sáb 12 dic" } ],
  "votos": { "2026-12-12": { "Pablo": "si" } },
  "comida": [ { "id": "c1", "nombre": "Pablo", "plato": "Tortilla", "categoria": "entrante", "notas": "" } ],
  "charlas": [ { "id": "h1", "nombre": "Ammar", "tema": "…", "enlace": "", "remoto": true } ],
  "juegos": [ { "id": "j1", "nombre": "Pablo", "juego": "Dixit", "jugadores": "3-8", "votos": ["Pablo"] } ],
  "sugerencias": [ { "id": "s1", "nombre": "Pablo", "texto": "…", "fecha": "2026-11-05T16:00:00Z" } ],
  "fiesta": { "orden": ["h1"], "actual": 0 },
  "quienlo": { "preguntas": [ { "id": "q1", "texto": "¿Peor regalo?", "autor": "Pablo" } ], "respuestas": { "q1": { "Ammar": "Calcetines" } }, "ronda": { "pid": "q1", "de": "Ammar", "votos": { "Pablo": "Ammar" }, "revelada": false }, "hechas": [] },
  "quiz": { "preguntas": [ { "id": "z1", "texto": "…", "opciones": ["A", "B", "C", "D"], "correcta": 1, "autor": "Ammar" } ], "ronda": { "pid": "z1", "inicio": "ISO", "votos": { "Pablo": 1 }, "revelada": false }, "hechas": [] },
  "premios": { "categorias": [ { "id": "p1", "texto": "El más tardón", "autor": "Pablo" } ], "votos": { "p1": { "Ammar": "Pablo" } }, "reveladas": [] },
  "predicciones": { "lista": [ { "id": "r1", "nombre": "Ammar", "texto": "…", "fecha": "ISO" } ], "reveladas": false },
  "temas": { "lista": [ { "id": "t-magia", "texto": "🧙 Noche de magia", "autor": "Pablo" } ], "votos": { "t-magia": ["Cris"] } },
  "ajustes": { "minutosCharla": 3 }
}
```

- Respuestas de voto: "si", "quizas" (se muestra como "Si hace falta"), "no" y "nsnc". "Veto" y "No" se juntaron en uno solo: el botón es "❌ No" con bola roja, y los "veto" que haya guardados se cuentan y se ven como "No" (tipoVoto / votoDe). Antes había también "veto"; y "nsnc" (NS/NC, No sabe / No contesta: botón ❔ y bola morada; 0 puntos, no anula el día y quien lo vota sigue saliendo en "Faltan por votar"). "No" vale 0 puntos. **Desde la v1.68 un "No" ya NO anula el día** (NOS_PARA_ANULAR = Infinity: no se tacha ni sale del ranking; solo vale 0 puntos). Lo que sigue sobre anular es el comportamiento antiguo, que se recupera poniendo NOS_PARA_ANULAR = 1. Antes, un solo "No" dejaba el día anulado: tachado en el calendario, la gráfica y el ranking (al final, sin posición, corona ni botón de hacer oficial) y fuera de "Faltan por votar". No se borran sus votos: si alguien cambia el suyo, vuelve a contar. Tocar otra vez el voto que ya tienes lo quita.
- Ids nuevos: Date.now().toString(36) más un sufijo aleatorio corto.
- Si falta algún campo (archivo antiguo o editado a mano), la app lo rellena con un valor vacío en vez de romperse.

## Módulos (pestañas inferiores)

1. **Fechas** (lo más importante). **Votación de la nueva fiesta (desde v1.59)**: se vota la fecha de la próxima fiesta, solo **sábados y domingos del 23 de enero al 28 de marzo de 2027** (desde la v1.67; calendario seguido del lunes 18 de enero al domingo 28 de marzo; de lunes a viernes salen apagados, `esEntreSemana`). **Desde la v1.64 los votos de los DÍAS son públicos** (calendario, ranking, gráfica, "Faltan por votar", banner con la fecha que va ganando y "Hacer oficial", como en la primera votación). Desde la v1.66 el calendario tiene columnas estrechas de lunes a viernes (no se vota) y anchas el sábado y el domingo (`.cal-rejilla`). Desde la v1.65 el **ranking** (las tarjetas con los botones de voto y "Hacer oficial") va plegado en "🏆 Ranking de fechas" (`#ranking-det`, cerrado por defecto; se recuerda abierto mientras la app esté abierta); el resto (calendario, gráfica, faltan) se ve como siempre. Los días que ya han pasado se ven en el calendario pero no se votan ni salen en ranking, gráfica, "Faltan" o banner (salvo la oficial; v1.71). Solo el **TEMA** es secreto mientras `evento.abierto` sea false, aunque ya haya fecha oficial (v1.71; `votacionSecreta()`, que ahora solo afecta al tema): cada uno ve solo sus marcas y no hay contadores ni 👑. Bajo el banner de la fecha hay un **regalo** (`#regalo`, `pintarRegalo`): caja con lazo y "?", barra de progreso "N/total" (total = participantes sin Ammar; cuenta como "ha elegido tema" quien ha marcado al menos un tema), bolas verdes de quien ya eligió y huecas de quien falta (se ve quién votó, no qué), "Casi, casi…" cuando faltan 2 o menos y "Tema: ¡sorpresa! ❓". Solo Pablo ve el botón "🎁 Abrir el regalo" (pide confirmación y avisa de quién falta): pone `evento.abierto = true` y desde entonces se ven los contadores del tema, 👑 y el banner dice "🎭 Tema: …". "El plan de la noche" solo sale cuando hay fecha oficial. La votación de la fiesta de diciembre se guardó (una sola vez, `ajustes.rondaEnero`, función `nuevaRonda`) en `archivo.fiestaDiciembre` de datos.json ({fechaOficial, lugar, fechas, votos}) y ya no se ve; `fechas`, `votos` y `evento.fechaOficial` empezaron de cero. **Se vota también el tema** (desde v1.60): tarjeta "🎭 ¿Qué tema?" bajo la votación, con varios votos por persona (cada uno marca todos los que le gusten; se desmarca tocando otra vez). Temas iniciales (una sola vez, `ajustes.temasIniciales`, autor Pablo): 🎭 Carnaval Adoce, 🧙 Noche de magia, 🎤 Noche noventera, 🎬 Gala de los Oscar; cualquiera propone más (máx. 40 caracteres, sin repetir) y borra los suyos (Pablo, cualquiera). Los votos de tema son secretos hasta abrir el regalo (no se ven contadores). Al abrir el regalo salen los contadores, 👑 en el tema (o temas, si empatan) con más marcas y el banner dice "🎭 Tema: …". Datos: `temas` = { lista: [ { id, texto, autor } ], votos: { idTema: [nombres] } }. Icono de la pestaña: hoja "2027 ?". El resto de esta descripción (calendario de noviembre-diciembre, lunes a jueves, "DIC 20") es de la primera votación; lo que no choca con lo de arriba (opciones Sí/Si hace falta/No/NS/NC, anulación con un "No", bolas, parejas, Ammar/Edu) sigue valiendo. Descripción de la primera votación:  añadir fecha candidata, votar cada fecha con Sí / Si hace falta / No, ranking ordenado por votos con su posición (sí = 2 puntos, si hace falta = 1; la que más puntos tiene lleva corona 👑, y si hay empate, todas las empatadas); un selector "🏆 Votos / 📅 Fecha" permite verlo en orden cronológico (se recuerda en cada móvil, `nb_orden`), lista de quién falta por votar (sin los nombres de NO_CUENTAN_EN_FALTAN: Ammar, que es una broma del grupo). Ammar está en OCULTOS: nunca sale en las bolas ni suma puntos, y no aparece en el desplegable de nombres. Edu se puso Ammar por error: PASAR_VOTOS hace que, al abrir la app, los votos de Ammar pasen a Edu (respetando el voto de Edu si ya tenía uno ese día) y que un móvil que entró como Ammar pase a ser Edu. Limpieza de una sola vez (limpiarVotosEdu, marcada con ajustes.limpiezaEdu): se quitaron los votos de Edu de lunes a jueves; y otra (quitarVotoEdu31, ajustes.limpiezaEdu31) quitó su voto del 31 de diciembre. (El sello de broma "AQUÍ NO SE VOTA, EDU" del calendario se quitó en la v1.61.) De lunes a jueves no se puede votar: esos días salen apagados y desactivados en el calendario, y no salen en el ranking ni en la gráfica (salvo la fecha oficial) y botón para marcar la fecha oficial (solo Pablo, y pide confirmación), que se muestra en la cabecera de todas las pestañas. Portada de Fechas: lo primero, un banner grande con la foto de los gatos y el árbol de fondo (fondo-gatos.jpg, con un velo de color abajo para leer el texto; al tocar el banner se abre la foto entera, gatos-completa.jpg, que se cierra tocándola, con ✕ o con atrás) y la fecha de la fiesta, la oficial ("🎉 ¡Fecha confirmada!", en rojo, con cuenta atrás: "Faltan N días", "¡Es mañana!", "¡ES HOY!") o, si no hay, "⏳ Fecha por decidir" con la que va ganando (en verde). Debajo, el gancho "🎉 El plan de la noche" (cena, charlas, Furor, preguntas y respuestas, premios, predicciones y campanadas, cada uno con un dato vivo; al tocarlo lleva a su pestaña). Con fecha oficial, el calendario, la leyenda, la gráfica, el ranking y "Faltan por votar" quedan plegados en "📅 Ver cómo fue la votación"; sin fecha oficial se ven como siempre. Calendario seguido del lunes 16 de noviembre al domingo 20 de diciembre de 2026 (CAL_INICIO / CAL_FIN; se quitaron las semanas del 21 y del 28 de diciembre, y los días fuera del calendario no salen en el ranking ni en la gráfica, salvo la fecha oficial), sin flechas, con "DIC" en el día 1 de diciembre: al tocar un día se abre una ventana para votarlo (Sí / Si hace falta / No / NS/NC) o dejarlo en blanco; si no era candidata, se añade al votar. Cada fecha lleva puntos con la inicial de quien vota (o 2+ letras si se repite la inicial): verde = sí, amarillo = si hace falta, rojo = no, morado = NS/NC. Si la fecha ya tiene algún voto, detrás van "en negativo" (bolas huecas con borde gris discontinuo) los que aún no la han votado (sin los de NO_CUENTAN_EN_FALTAN); quien vota "No" ya cuenta como votado; también salen en los días anulados (aunque esos días no cuentan en la lista "Faltan por votar"). En el ranking y en la ventana del día, las bolas van en rejilla de parejas (PAREJAS): en horizontal, 2 filas × 6 columnas, una columna por pareja con el chico arriba y la chica abajo (Pablo/Cris, Fran/Sofi, Edu/Ari, Gabri/Estefi, Kike/Patri y Unai solo, con el hueco de abajo vacío; en PAREJAS, null = hueco vacío), emparejando por el principio del nombre; quien no esté en las parejas sale debajo; en el calendario siguen en fila. Iniciales fijas: Pablo = PP, Patri = PF. (Desactivado por ahora con USAR_AROS = false:) si varias iniciales empiezan por la misma letra (PP/PF, Ed/Es), cada una de esas bolas lleva un aro interior de un color distinto (por orden alfabético: dorado, azul, rosa, blanco, naranja, morado) por dentro, para que todas las bolas midan lo mismo. Las iniciales van en círculos lisos del mismo tamaño y con la letra de los títulos. Las fechas se proponen tocando el calendario. Justo encima de la gráfica, un banner verde con cinta dorada "🎯 ¿Cómo se puntúa?": una bola de cada tipo con sus puntos (Sí +2, Si hace falta +1, No ✕ "Anula", NS/NC 0, hueca = falta) y la nota de que un solo "No" anula el día. Gráfica de barras por fecha (sí, si hace falta, no, NS/NC). Una fecha sin votos no se muestra, y al quitar el último voto se borra de datos.json (salvo la oficial).
2. **Comida** = "💶 Bote de la cena" (como Tricount). ("🧺 Qué voy a llevar" se quitó de la app; la lista `comida` y sus datos se conservan en datos.json.) Cada uno apunta lo que pagó (quién pagó, qué es, cuánto y entre quiénes se reparte). "¿Quién pagó?" y "¿Entre quiénes se reparte?" son pastillas marcables: pueden pagar varias personas (p. ej. una pareja) y ponen el importe a partes iguales; por defecto paga solo quien apunta y se reparte entre todos (botones Todos / Nadie). Quien apunta tiene que estar entre los que pagaron (Pablo puede apuntar a nombre de otros). Cualquiera de los que pagaron edita o borra el gasto, y Pablo puede corregir cualquiera. Reparto por persona (los céntimos sueltos van uno a uno por orden alfabético). Arriba, el total y tu saldo ("Te deben" / "Debes" / "Estás en paz"); luego "🤝 Para quedar en paz" con el mínimo de Bizums ("Cris → Pablo 26,08 €") y botón "✅ Hecho" (lo pueden marcar quien paga, quien cobra o Pablo; se puede deshacer; si dos lo marcan a la vez solo se apunta uno, v1.72); la lista de gastos, "📊 Cómo va cada uno" y "✅ Bizums hechos". Importes en céntimos. `gastos` = [ { id, nombre (quien lo apuntó), pagan: [quienes pagaron; si falta, solo `nombre`], concepto, importe, entre: [nombres], ticket (ruta de la foto, "" si no hay), fecha } ], `pagos` = [ { id, de, para, importe, fecha, apunta } ]. Ticket: cada gasto puede llevar UNA foto del ticket (campo de archivo `accept=image/*`, galería o cámara), al apuntar o después con el botón 📷 de la lista (quien paga o Pablo). La foto se reduce a 1400 px y se comprime a JPEG (~0,72), y se guarda en `nochebuen-datos/tickets/<idGasto>.jpg`; el gasto guarda la ruta en `ticket`. Todos la ven con el botón 🧾 (pantalla completa, se cierra tocando, con ✕ o con atrás; quien puede tocar el gasto tiene "Quitar ticket"). Al borrar el gasto o quitar el ticket se borra también el archivo.
3. **Charlas**: apuntarse con tema y enlace opcional (se quitó "por videollamada"). El formulario "🎤 Apúntate a dar una charla" sale abierto por defecto, con un micrófono bajo un foco para animar. Arriba, los botones de prompt y guía (sin la leyenda "Charlas de 3 minutos"). Debajo, el "🎭 Programa de charlas": cada charla numerada, con la bola de quien presenta y el tema en grande. Botón "Copiar prompt" con el contenido de prompt.md incrustado en la app y botón "Ver la guía" con el contenido de guia.md.
4. **Juegos**: solo los juegos en vivo (ver abajo). La parte de juegos de mesa se quitó; el campo `juegos` de datos.json se conserva pero no se usa.
5. **(Quitada en v1.63)** La pestaña Fiesta / modo tele: sorteo de charlas, cronómetro, campanadas y uvas, "¡Feliz 2027!", usuario Tele y presentaciones. Sus datos (`fiesta`, `quienlo`, `premios`, `predicciones`, `quiz`) se conservan en datos.json pero la app no los usa.

## Juegos

- Pestaña Juegos: solo el **Furor** (tarjeta plegable). Desde la v1.63 se quitaron Preguntas y respuestas, Premios Adoce, Predicciones 2027, la pestaña Fiesta, el modo tele, el usuario "📺 Tele", las campanadas y uvas, "¡Feliz 2027!" y las presentaciones de las charlas (🔎 "Mi presentación"). Sus datos siguen en datos.json.
- Charlas: solo apuntarse y ver el programa; el prompt (`prompt.md`, incrustado en la app) y la guía (`guia.md`) ayudan a preparar un guion de 3 minutos para la fiesta nueva.
- Barra inferior: 4 pestañas (Fechas, Comida, Charlas, Juegos). Si un móvil tenía guardada la pestaña Fiesta, abre Fechas.
- Se relee cada 10 s mientras hay una pregunta o un tarareo del Furor en marcha.

## Furor (chicos contra chicas)

- Como el programa de la tele. Equipos sacados de PAREJAS: chicos (los de arriba) contra chicas (las de abajo); quien no está en las parejas no tiene equipo.
- Lo dirige **solo Pablo**, desde Juegos → 🎶 Furor (para la tele, se proyecta esa misma pantalla), con un marcador grande (+1 / −1 con bocina) y 4 pruebas: 🔤 la palabra Furor (sale una palabra y los equipos se turnan cantando, cuenta atrás de 10 s), 🎵 tararea si puedes (a alguien al azar del equipo elegido le llega la canción en secreto al móvil; 30 s; Pablo no entra en el sorteo porque su pantalla se ve en la tele), 🎤 canta el estribillo (sale el título de una canción, el equipo canta el estribillo y se revela artista y año; sin letras en el código) y ❓ pregunta musical (4 opciones; en el móvil sale un botón "¡PULSA!" y vale el primer equipo que pulsa; "✅ Acierto" da +1). Solo Pablo dirige.
- En el móvil: Juegos → 🎶 Furor (marcador, tu equipo, el pulsador y la canción secreta si te toca). Se quitó "➕ Añadir al Furor": nadie del grupo añade contenido, para que nadie haga trampas.
- Todo el contenido lo crea Claude (64 palabras, 42 canciones, 40 estribillos y 42 preguntas, sobre todo de mediados de los 90 en adelante) y va codificado en FUROR_CIFRADO (XOR con "nochebuen" + base64) para que no se lea a simple vista en el código; para cambiarlo, pedírselo a Claude, que lo regenera. Lo que el grupo añadió antes (`furor.extra`) se ignora, pero se conserva en datos.json. No se repite nada hasta que salen todos.
- `furor` = { puntos: { chicos, chicas }, ronda: { prueba, item, equipo, quien, revelada, pulsado }, usados: [], extra: { … } } (extra ya no se usa; la prueba "letra" es el estribillo). Con una pregunta o un tarareo en marcha, se relee cada 10 s.

## Música y vídeos (YouTube)

- Botón 📻 en la cabecera: lista compartida de vídeos de YouTube (los especiales de Manolo Vieira, villancicos…). Cualquiera pega un enlace (youtu.be, watch?v=, shorts, live) con título opcional (si no, se intenta sacar de YouTube); no se repiten; cada uno quita los suyos.
- `videos` = [ { id, yt, titulo, autor, fecha } ] (`yt` es el código de 11 letras).
- Al pulsar uno sale un mini-reproductor flotante abajo a la derecha (⤢ agrandar, ☰ lista, ✕ cerrar) que sigue sonando al cambiar de pestaña y en el modo tele; detrás suenan el resto de vídeos de la lista. Con el móvil bloqueado o la app cerrada no sigue (YouTube no lo permite fuera de su app).

## Calendario de Adviento (quitado)

- Se quitó de la app (tarjeta, pantalla y puertas). Sus datos (`adviento` en datos.json y las fotos de `nochebuen-datos/adviento/`) se conservan por si se quiere recuperar.

## Cartas, Reyes Magos y decoración navideña (quitados)

- Desde la v1.62 se quitó de la app todo lo navideño: la pestaña y el código de **Cartas**, la estrella de Oriente, la caravana de los Reyes, la guirnalda de bombillas, la nieve dorada, la bola de Navidad de la barra inferior, el logo de Papá Noel (`logo.jpg`), las fotos de los gatos con el árbol, las bolas de Navidad de las iniciales (ahora círculos lisos) y los colores rojo y verde de marca. Se conservan sus datos en datos.json (`sugerencias`, `reyes`, `carbon`, `roscon`, `adviento`); si un móvil tenía guardada la pestaña Cartas, abre Fechas.
- Las campanadas, las uvas, "¡Feliz 2027!" y las Predicciones 2027 se quitaron después, en la v1.63.

## Diseño

- Cabecera: "NocheBuenFindeaño" con "2027" al lado y el subtítulo "Familia de Adoce". El nombre de la persona va en el botón "Cambiar".
- Todo compacto: los formularios de Comida, Charlas y los juegos van plegados hasta que se pulsan.
- Icono de Fechas: hoja de calendario dibujada con "2027 ?" (en vez del emoji 📅).
- Botones con relieve (filo dorado, se hunden al pulsar) y tarjetas-botón grandes ("hero") para las acciones importantes (Copiar prompt, Ver la guía). La barra inferior marca la pestaña activa con el icono en un círculo dorado liso.
- Animaciones básicas (aparecer al cambiar de pestaña, barras que crecen, botones que se hunden al pulsar) y se desactivan si el móvil pide menos movimiento.

- Estilo limpio de fiesta, sin decoración navideña. Colores de marca: índigo #4B4FB3 (cabecera, botones principales y títulos), azul noche #1F2A55 (barra inferior y fondos oscuros), crema #F6EEDC de fondo, dorado #C9A227 (detalles) y #F3C969 (texto sobre oscuro), texto #2A1E17, tarjetas #FFFDF7 con borde #E2D3B5. Los colores de los votos no son de marca y no cambian: Sí verde (--bien), Si hace falta amarillo, No rojo (--peligro), NS/NC morado. Los círculos con la inicial son lisos.
- Títulos en Fraunces (serif retro, legible), el nombre de la fiesta en la cabecera en Shrikhand y el texto en Work Sans.
- Cabecera índigo con el nombre de la fiesta y filo dorado. Pestañas inferiores azul noche, con la activa en dorado.
- Primero para móvil y compacto: botones de unos 36-40 px, texto normal de 15 px (mínimo 12 px en etiquetas pequeñas) y buen contraste. Los campos de texto se quedan en 16 px para que el iPhone no haga zoom.
- Confirmar antes de borrar cualquier cosa.
- Respetar la zona segura del móvil (env(safe-area-inset-*)).

## Forma de trabajar

- Al empezar cada sesión, leer este archivo y hacer solo lo que pida esa sesión.
- Antes de programar, resumir el plan en pocas líneas y preguntar si hay dudas.
- Al terminar, explicar cómo probarlo desde el móvil.
- No añadir funciones que no estén aquí sin preguntar.
- Nunca escribir la clave ni ningún token en ningún archivo.
- El botón "atrás" del móvil cierra la ventana abierta (día del calendario, guía, música, presentación, ticket) como la ✕: cada ventana se apunta en el historial con abrirCapa/cerrarCapa. Sin ventanas abiertas, desde cualquier pestaña el botón "atrás" lleva a Fechas (la portada); desde Fechas, sale como siempre.
- En cada cambio, subir VERSION (y VERSION_FECHA) al principio del script: es la versión que se ve al final de cada pestaña (1.27 = cambio fusionado n.º 27).
- Al terminar cada cambio, acabar la respuesta a Pablo con una línea breve de la versión, por ejemplo: "📌 Versión 1.30 — bolas en horizontal por parejas". Si solo cambian documentos y no la app, decir que la versión sigue igual.
- Pablo autoriza a hacer commit, push y fusionar PRs en este repo sin pedir permiso, salvo que diga lo contrario.
- Fusionar siempre en `main` cada cambio (también los que solo tocan documentos, como HANDOFF.md), sin dejarlo a medias en la rama.
