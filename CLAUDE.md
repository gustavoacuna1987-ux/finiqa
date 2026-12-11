# Finiqa: instrucciones para Claude

Calculadora de finiquito para Chile (finiqa.cl), para personas no expertas. El dueño no programa: Claude construye, prueba y mantiene; el dueño decide. Explica las decisiones en lenguaje simple y en español de Chile.

## Seguridad (el repositorio es público)
- Nunca subir liquidaciones reales, PDFs con datos personales, claves ni tokens (ya pasó una vez). Solo hay PDFs en `pruebas/pdfs-sinteticos/`; los documentos reales se sirven desde fuera del repositorio.
- `docs/privado/` y `CLAUDE.local.md` no se publican.
- Los datos de la persona se procesan solo en el navegador: sin servidores, cuentas, analítica ni recursos de otros sitios.
- Commits con el correo privado de GitHub ya configurado en el repo.

## Producto
- `referencia/calculadora_v8.html` define el comportamiento. Las únicas diferencias son las correcciones legales aprobadas por el dueño, anotadas una por una en `pruebas/correcciones.js`. `pruebas/esperados.js` siempre refleja la v8: se genera desde ella, no se edita a mano.
- Ninguna regla de cálculo cambia sin avisar al dueño; primero se escribe su prueba.
- El aviso «referencial» y las bases legales siempre a la vista en el resultado.
- El paso a paso es solo presentación: todos los campos y sus `id` siguen en la página (la comparación en vivo con la v8 los usa).
- Los textos de «¿De dónde sale cada número?» (portada) salen del motor y esperan revisión legal; si cambia una regla, se actualizan (una prueba los compara).
- Términos y privacidad solo se publican si `sitio.json` tiene responsable y correo: sus enlaces van entre `<!-- legal -->` y `<!-- /legal -->` (en `sw.js`, `// legal`).

## Publicación
- `main` es lo publicado: lo que entra sale a finiqa.cl en minutos. Cada cambio va en una rama con PR.
- Se publica los viernes desde las 19:00 (hora de Chile), con el sí del dueño. Durante la semana los PR quedan listos y sin unir.
- Urgencia (sale el mismo día, avisando al dueño): un monto mal calculado, algo que impide usar la calculadora, o un problema legal o de privacidad. Lo demás espera al viernes.
- Antes de unir: pruebas en verde y la pasada del dueño en su iPhone. Si salen varios PR juntos, la caché de `web/sw.js` sube un solo número. Cada publicación se anota en `NOVEDADES.md`, en lenguaje simple.

## Orden del trabajo
- La lista oficial de pendientes es el tablero (`docs/privado/tablero/LEEME.md`). Al empezar, ubicar la tarea; al terminar, pasarla a «Hecho».
- Las ideas nuevas llegan conversando: Claude las anota en «Algún día», ya revisadas. Si surgen en medio de otra tarea, se anotan y se sigue con la tarea.
- Cada sesión va en su sección de la barra lateral: «Finiqa · Esta semana», «Finiqa · En pausa» o «Finiqa · Terminadas».
- Chat (claude.ai) es para pensar: negocio, abogado, precios, textos. Code construye. El contexto único de los dos es `docs/privado/contexto.md`; un bloque «Para Code» que viene de Chat se suma ahí y al tablero (`docs/privado/LEEME-contexto.md`).

## Entorno
- Sin Node.js en el Mac: las pruebas corren en GitHub Actions y en Chrome.
- Servidor local: `python3 pruebas/servidor-local.py` (puerto 8642, sin caché; con `http.server` normal el navegador guarda copias viejas). Pruebas completas: `python3 pruebas/correr-chrome.py`, sin `--virtual-time-budget` (no espera a Tesseract).
- GitHub CLI en `~/.local/bin/gh`, sesión de `gustavoacuna1987-ux`.
