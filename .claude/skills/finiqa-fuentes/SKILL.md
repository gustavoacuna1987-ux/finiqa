---
name: finiqa-fuentes
description: Dónde está cada dato y cada pieza de Finiqa y cuál manda cuando dos no coinciden: v8 de referencia, motor, correcciones, esperados, casos de prueba, PDFs y fotos sintéticas, UF y UTM, sitio.json, resumen PDF, lector, service worker, publicación y documentos privados. Úsala al empezar cualquier tarea de Finiqa que necesite encontrar un archivo, un dato o un documento de respaldo, o cuando dos fuentes digan cosas distintas, antes de buscar a ciegas en el repositorio.
---

# Dónde está cada cosa en Finiqa

El repositorio es público. Lo privado está en `docs/privado/` (ignorado por git) y en el tablero; nunca se copia a archivos que se publican.

## Cuál manda

| Si no coinciden… | Manda | Por qué |
|---|---|---|
| El motor y la v8 | La v8, salvo lo anotado en `pruebas/correcciones.js` | Las únicas diferencias permitidas son las aprobadas por el dueño |
| `DESIGN.md` y los CSS | Los CSS (`web/marca.css`, `web/calculadora/calculadora.css`); se corrige `DESIGN.md` | Lo que se ve es lo que está en el código |
| Los fundamentos de la portada y el motor | El motor; se corrigen los textos | Una prueba los compara |
| `docs/privado/backlog.md` y el tablero | El tablero | `backlog.md` es solo la copia de los viernes |
| Una versión vieja del contexto y `docs/privado/contexto.md` | `contexto.md` | `docs/privado/contexto-anteriores/` no se usa |
| Lo que dice una tarjeta del tablero y el código | El código; avisa al dueño para corregir la tarjeta | Las tarjetas a veces quedan atrasadas |

## Cálculo

| Qué | Dónde |
|---|---|
| Versión original (referencia del comportamiento) | `referencia/calculadora_v8.html` |
| Reglas: causales, topes, impuesto, feriados, ingreso mínimo, tabla de UF/UTM de respaldo | `web/motor/calculo.js` (`CAUSALES`, `TIPOS`, `TRAMOS`…) |
| UF (último día de cada mes) y UTM, al día | `web/datos/indicadores.json`, que actualiza `herramientas/actualizar-indicadores.js` desde mindicador.cl |
| Diferencias aprobadas con la v8 | `pruebas/correcciones.js` |

## Pantallas

| Qué | Dónde |
|---|---|
| Portada y fundamentos | `web/index.html`, `web/portada.css`, `web/portada.js` |
| Calculadora (pasos, boleta en vivo, resultado) | `web/calculadora/index.html`, `interfaz.js`, `calculadora.css` |
| Resumen de tu cálculo (PDF gratis) | `web/calculadora/informe.js` |
| Finiqa Pro, términos, privacidad | `web/pro/`, `web/terminos/`, `web/privacidad/` |
| Colores, letras y componentes comunes | `web/marca.css`; guía en `DESIGN.md` |
| Logo e íconos vigentes | `web/iconos/` (`icono.svg` es el original) |
| Responsable, correo y dirección del sitio | `sitio.json`, que `herramientas/preparar-sitio.py` escribe en las páginas al publicar |
| App sin internet (lista de archivos y número de caché) | `web/sw.js` (`ARCHIVOS`), `web/manifest.webmanifest` |

## Lector de liquidaciones

| Qué | Dónde |
|---|---|
| Reconocer conceptos en el texto de un PDF | `web/motor/lector.js` |
| Ordenar el texto de una imagen (OCR) en filas | `web/motor/ocr.js` |
| Leer PDFs que son imagen y fotos | `web/calculadora/lector-imagen.js` con Tesseract.js (`web/vendor/tesseract/`, origen en `LEEME.txt`) |
| Leer PDFs | pdf.js en `web/vendor/pdfjs/` |

## Pruebas

| Qué | Dónde |
|---|---|
| Casos (formularios llenos) | `pruebas/casos.js` |
| Resultados de la v8 para cada caso (no se editan) | `pruebas/esperados.js`, generado con el botón de `pruebas/index.html` |
| Pruebas por tema | `pruebas/pruebas-motor.js`, `-lector.js`, `-ocr.js`, `-foto.js`, `-app.js`, `-indicadores.js` |
| PDFs inventados (únicos PDFs permitidos en el repo) | `pruebas/pdfs-sinteticos/`, creados por `generar.py` |
| Fotos inventadas y sus lecturas grabadas | `pruebas/fotos-sinteticas/` (`ocr-grabado.js`) |
| Correr en local | `pruebas/servidor-local.py` (puerto 8642) y `pruebas/correr-chrome.py`; Node solo en GitHub (`correr-node.js`) |
| Ver en el celular por wifi | configuración `finiqa-celular` de `.claude/launch.json` (puerto 8643, sitio preparado en `_sitio/`) |

## Publicación

| Qué | Dónde |
|---|---|
| Pruebas en cada cambio | `.github/workflows/pruebas.yml` |
| Publicar en GitHub Pages y UF/UTM diarias | `.github/workflows/publicar.yml` |
| Registro público de publicaciones | `NOVEDADES.md` |

## Privado (no se publica)

| Qué | Dónde |
|---|---|
| Contexto de negocio y estado del proyecto | `docs/privado/contexto.md`; cómo se mantiene: `LEEME-contexto.md` |
| Tablero (lista oficial de pendientes) | Cómo usarlo: `docs/privado/tablero/LEEME.md` |
| Auditoría legal y estado de cada hallazgo | `docs/privado/auditoria-legal-2026-11-10.md` |
| Material para el abogado | `docs/privado/Finiqa-consulta-legal-*.docx/.pptx/.key`, generados desde `docs/privado/consulta-legal/` |
| Revisiones de celular y diseño | `docs/privado/revision-movil-2026-11-07.md`, `revision-diseno-2026-11-30.md` |
| Especificación original | `docs/privado/finiqa_especificacion_claude_code.md` (tiene errores ya corregidos: manda `finiqa-reglas-legales`) |
| Marca en archivos | `docs/privado/finiqa-marca.zip`, presentaciones `.pptx` en la raíz (ignoradas por git) |

Liquidaciones o finiquitos reales nunca van en el repositorio: para probar con uno, se sirve desde una carpeta fuera de él.
