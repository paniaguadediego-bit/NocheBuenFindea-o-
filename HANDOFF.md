# HANDOFF — NocheBuenFindeaño

## 1. Estado
App web de un solo `index.html` (GitHub Pages) para la fiesta NocheBuenFindeaño de Pablo. Versión: **1.71** (VERSION_FECHA "22 dic 2026"), todo fusionado en `main`.

## 2. Hecho en esta sesión (v1.57 → v1.68)
- 1.57: foto del ticket por gasto en el bote (`index.html`).
- 1.58: quitado "🧺 Qué voy a llevar".
- 1.59: nueva votación de fecha (sábados/domingos, regalo, `nuevaRonda`).
- 1.60: votación de temas (`temas`, `sembrarTemas`).
- 1.61: quitado el sello de Edu.
- 1.62: quitada la decoración navideña y paleta nueva (`icono.png`, `compartir.jpg`, `CLAUDE.md`).
- 1.63: quitados Fiesta/modo tele, campanadas, uvas, "¡Feliz 2027!", Predicciones, Preguntas y respuestas, Premios, presentaciones y usuario Tele. El Furor lo dirige Pablo desde Juegos. Prompt y guía de charlas reescritos (`index.html`, `prompt.md`, `guia.md`, `CLAUDE.md`).
- 1.64: votos de los días públicos; solo el tema es secreto hasta "Abrir el regalo".
- 1.65: ranking de fechas plegado (`#ranking-det`).
- 1.66: calendario con columnas estrechas L–V y anchas S–D.
- 1.67: calendario desde el lunes 18 de enero (se vota 23 y 24 ene).
- 1.68: un "No" ya no anula el día (`NOS_PARA_ANULAR = Infinity`).
- Comprobado que la compra de Unai (28,47 €) ya estaba apuntada en el bote.

- 1.69: caja para pegar el enlace con la clave.
- 1.70 (auditoría): datos.json dañado no se sobrescribe; un "rate limit" no borra la clave; si falla un guardado se deshace en pantalla.
- 1.71 (auditoría): el tema sigue secreto con fecha oficial; las fechas pasadas no compiten; Pablo fuera del sorteo de Tararea; tema con Intro se ve; vídeo cerrado no revive con "atrás"; caja de clave también en "La llave no funciona".

## 3. Siguiente paso exacto
Esperar la próxima petición de Pablo. Antes de tocar nada: `git fetch -q origin main && git checkout -q -B claude/new-session-tw4g22 origin/main`, resumir el plan en pocas líneas y subir VERSION a 1.72 en el cambio que toque.

## 4. Decisiones abiertas (esperan a Pablo)
- Fallos del bote encontrados en la auditoría y SIN arreglar (Pablo pidió no tocar el bote): (a) si dos personas pulsan "✅ Hecho" casi a la vez, el Bizum se apunta dos veces; (b) al cambiar de nombre, "¿Quién pagó?" sigue marcando a la persona anterior, y quien se añade nuevo no sale marcado.
- Limpieza de estilos sin uso (~37 clases) y de partes antiguas de CLAUDE.md.

## 5. Restricciones activas
- **No tocar el bote de la cena** (Comida: reparto, Bizums, tickets) salvo petición expresa de Pablo.
- La clave del grupo (`#k=` / token de GitHub) NUNCA va en archivos ni en servicios externos.
- **Fusionar siempre en `main`** (orden de Pablo): también los cambios que solo tocan documentos, como este HANDOFF.md.
- Cada cambio: subir VERSION y VERSION_FECHA, actualizar CLAUDE.md, probar, commit, push a `claude/new-session-tw4g22`, PR y fusión con `gh api` (GraphQL no funciona). Pablo autoriza commit, push y fusionar sin pedir permiso.
- Acabar cada respuesta con "📌 Versión X — resumen" y explicar cómo probarlo desde el móvil.
- Pablo prefiere preguntas aclaratorias antes de programar y analogías.
- Confirmar antes de borrar cosas de la app. Un único `index.html`, sin frameworks ni dependencias.
- Los datos viejos (`fiesta`, `quienlo`, `premios`, `predicciones`, `quiz`, `sugerencias`, `adviento`…) se conservan en datos.json aunque la app no los use.
- Al probar con Playwright, ejecutar desde el scratchpad, nunca desde el repo (se colaron capturas PNG).

## 6. Verificación
- Sintaxis y comportamiento: scripts Playwright en `/tmp/claude-0/s/184278485063/scratchpad/` (`t62.js` sin errores, `t56.js` bote, `t57.js` tickets, `t60.js` temas, `t63.js` Furor, `t64.js` tema secreto, `t65.js` ranking). Pueden haberse borrado; si no existen, comprobar a mano.
- Desde el móvil: abrir el enlace de la app, recargar y ver "Versión 1.68" al final; Fechas con calendario desde el 18 de enero y ranking plegado; Juegos con solo Furor; 4 pestañas abajo.
