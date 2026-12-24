# HANDOFF — FamiliadeATrece

Solo estado y pendientes. Las normas y cómo es la app están en `CLAUDE.md`.

## 1. Estado
Versión publicada: **1.81** (24 dic 2026), todo fusionado en `main`. Tarea cerrada: rediseño "Noche de velas" y cambio de nombre. Nada a medias.

## 2. Hecho en esta sesión
- 1.74: el banner muestra los empates; normas aclaradas; `PLAN.md` borrado (`index.html`, `CLAUDE.md`).
- 1.75: la imagen de WhatsApp dice "Vota la fecha y el tema" (`compartir.jpg`).
- 1.76: rediseño "Noche de velas" en toda la app; la portada es la mesa con el voto de cada uno. El bote solo cambió de aspecto (`index.html`).
- 1.77: imagen de WhatsApp e icono en estilo velas (`compartir.jpg`, `icono.png`).
- 1.78: cuentas a cero y charlas vacías para la próxima quedada, con copia en `archivo.quedadaDiciembre` (`empezarDeCero`).
- 1.79: la app pasa a llamarse FamiliadeATrece, con el subtítulo "Nuestras quedadas" (`index.html`, `prompt.md`, `compartir.jpg`).
- 1.80: el tema "Carnaval Adoce" pasa a "Carnaval ATrece" con sus votos (`renombrarCarnaval`).
- 1.81: mesa más redondeada y plato misterioso "?" al lado de Unai (`dibujoMesa`, `compartir.jpg`).

Los cambios de datos de la 1.78 y la 1.80 los hace el primer móvil que abra la app. Se probaron con datos inventados; falta que Pablo confirme que salieron bien con los reales.

## 3. Siguiente paso exacto
Partir de lo último de `main`, recordar a Pablo lo de la clave (ver 4) y preguntarle si en su móvil salen Cuentas a 0,00 €, Charlas vacías y el tema "Carnaval ATrece". Después, lo que pida.

## 4. Decisiones abiertas (pendiente de Pablo)
- **Recordárselo en cada sesión:** comprobar que la clave del grupo no caduque antes del 28 de marzo de 2027 (el plan inicial era de 90 días).
- Ideas para la fiesta: se le propuso "Vas de otro" con 11 misiones secretas; sin decidir.

## 5. Restricciones activas
- La clave nunca se escribe en ningún archivo; las pruebas, siempre con datos inventados.
- No tocar el bote sin que Pablo lo pida expresamente.
- No renombrar el repo: cambiaría la dirección y dejarían de valer los enlaces del grupo.
- No borrar las marcas de `ajustes` (`cuentasACero` y las demás): se repetiría el cambio.
- Pablo no quiere artefactos: las maquetas y capturas se le envían como imágenes. Nada de pixel art.
- Si cambia `compartir.jpg` o `icono.png`, subir su `?v=` en el `<head>`.

## 6. Verificación
- En el móvil: recargar y ver "Versión 1.81" al final de cada pestaña; en Mesa, votar "Sí" lanza una onda dorada en tu plato.
- En el código: `git show origin/main:index.html | grep -m1 "const VERSION ="` y que `git status` salga limpio.
- Las pruebas de Playwright estaban en el scratchpad y no se conservan: hay que escribirlas de nuevo (ver "Cómo probar" en `CLAUDE.md`).
