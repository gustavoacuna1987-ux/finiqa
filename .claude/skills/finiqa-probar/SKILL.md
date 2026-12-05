---
name: finiqa-probar
description: Cómo probar Finiqa en este Mac igual que en GitHub: servidor local sin caché, página de pruebas, comparación en vivo con la v8, pruebas completas en Chrome sin ventana, resultados esperados, PDFs y fotos sintéticas, y ver la página en el celular o en el simulador. Úsala antes de dar por terminado cualquier cambio en web/ o en pruebas/, cuando una prueba falle en GitHub, cuando haya que regenerar esperados o PDFs de ejemplo, o cuando el dueño pida «pruébalo» o quiera verlo en su teléfono.
---

# Probar Finiqa

Este Mac **no tiene Node.js**. Las pruebas corren en el navegador (Chrome) aquí, y en GitHub Actions corren en Node y en Chrome. No instales Node para probar: lo de Node lo cubre GitHub en cada PR.

## Pruebas completas (como en GitHub)

1. Servidor local: `python3 pruebas/servidor-local.py` (puerto 8642). Usa siempre este y no `python3 -m http.server`: el normal deja que el navegador guarde copias viejas y las pruebas pasan o fallan con archivos que ya no existen. En el panel del navegador de la app está como `finiqa` en `.claude/launch.json`.
2. Con el servidor andando: `python3 pruebas/correr-chrome.py`. Abre `pruebas/index.html?vivo=1` en Chrome sin ventana y espera hasta que la página diga `CI:OK` o `CI:FALLA` (puede tardar varios minutos).
   - No uses `--virtual-time-budget` ni nada que acelere el reloj de Chrome: el lector de imágenes (Tesseract) trabaja en segundo plano y la prueba terminaría antes de que lea.

## Mirar las pruebas en el navegador

`http://localhost:8642/pruebas/` muestra cada prueba en verde o rojo. Botones:
- **Comparar con la v8 original:** abre la v8 y la pantalla nueva sin mostrarlas y compara caso por caso. Las diferencias permitidas son solo las de `pruebas/correcciones.js`.
- **Generar resultados esperados desde la v8:** rehace `pruebas/esperados.js`. Úsalo solo si cambiaron los casos (`casos.js`), nunca para que una prueba pase: `esperados.js` siempre refleja la v8 y no se edita a mano.

## Si una prueba falla

- **Diferencia con la v8 que no está en `correcciones.js`:** algo cambió un monto. Es justo lo que las pruebas cuidan. No la anotes como corrección para que pase: averigua qué la causó. Solo el dueño aprueba una corrección legal (skill `finiqa-reglas-legales`).
- **Archivo nuevo que falta en `ARCHIVOS` de `web/sw.js`:** súmalo; la app sin internet lo necesita.
- **Fundamentos de la portada distintos del motor:** si cambió una regla, actualiza los textos de «¿De dónde sale cada número?».
- **Lector o fotos:** las pruebas usan solo datos inventados.

## Datos de prueba

- PDFs inventados: `pruebas/pdfs-sinteticos/`, creados con `python3 pruebas/pdfs-sinteticos/generar.py` (el que es imagen necesita Google Chrome). Son los únicos PDFs permitidos en el repositorio.
- Fotos inventadas y sus lecturas grabadas: `pruebas/fotos-sinteticas/`.
- Liquidaciones o finiquitos reales: nunca dentro del repositorio. Si el dueño quiere probar con uno, sírvelo desde una carpeta fuera del repo y no lo copies, ni lo menciones en commits o PR.

## Verlo en el celular

- **Simulador de iPhone en el Mac:** para revisar pantallas antes de molestar al dueño (ver la skill `finiqa-revision-celular` para la revisión completa).
- **El iPhone del dueño, por wifi:** configuración `finiqa-celular` de `.claude/launch.json`. Prepara el sitio en `_sitio/` (con los datos de `sitio.json`) y lo sirve en el puerto 8643 para toda la red local. Dale al dueño la dirección `http://<IP del Mac>:8643/`.
- **La pasada del dueño en su iPhone es la prueba final** antes de publicar: con un PDF de ejemplo, mirando que se vean el aviso «referencial» y las bases legales.

## Antes de decir «listo»

Pruebas completas en verde aquí, y después en GitHub en el PR (`~/.local/bin/gh pr checks <n>`). Si no pudiste correr algo, dilo.
