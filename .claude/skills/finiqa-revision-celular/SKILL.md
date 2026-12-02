---
name: finiqa-revision-celular
description: Revisión de diseño y accesibilidad de Finiqa en el celular (375 × 812, claro y oscuro, iPhone en el simulador): qué medir, cómo medirlo, cómo priorizar y cómo entregar el informe al dueño. Úsala cuando el dueño pida revisar cómo se ve o se usa Finiqa en el teléfono, antes de publicar un cambio grande de pantalla, después de agregar algo al paso 1 o al resultado, o cuando aparezcan quejas de que algo no se lee, no se toca o confunde en el celular.
---

# Revisión de Finiqa en el celular

La mayoría de las personas abre Finiqa en el teléfono, nerviosa y con el finiquito en la mano. La revisión busca lo que les impide entender o usar la calculadora, no gustos de diseño. Lo que no se negocia (aviso «referencial», contraste, 44 px para tocar, nada que parezca oficial) está en `DESIGN.md` y en la skill `finiqa-voz`.

## Dónde probar

1. **Medir en el navegador integrado** a 375 × 812, con `http://localhost:8642/web/calculadora/` (servidor: `python3 pruebas/servidor-local.py`). Ahí se puede medir con JavaScript: contraste, tamaños, posiciones y lo que anuncia un lector de pantalla.
2. **Confirmar en Safari, en el simulador de iPhone** de la app. El dueño pidió validar en Safari/iPhone, no solo en el motor de Chrome: Safari tiene diferencias reales (los campos de fecha se salían de la tarjeta hasta el PR #9).
   - El simulador a veces se queda pegado en el logo de Apple. Si pasa, no pierdas tiempo: mide en el navegador integrado y deja la confirmación en Safari para el dueño.
   - Al deslizar, usa una duración de ~1,2 s (los deslizamientos rápidos siguen moviendo la página) y espera 2–3 s antes de cada captura.
   - No pidas acceso para mirar el Safari del Mac con capturas: el dueño ya dijo que no.
3. **La pasada final es del dueño, en su iPhone** (configuración `finiqa-celular`, puerto 8643; ver skill `finiqa-probar`).

Recorre siempre: los 3 pasos vacíos y con el ejemplo cargado, el resultado completo, la comparación con la propuesta, y modo claro y oscuro.

## Qué medir

| Tema | Cómo | Umbral |
|---|---|---|
| Primera pantalla del paso 1 | Posición vertical de «Elegir archivo», del primer campo y de «Continuar» | «Elegir archivo» en la primera pantalla; «Continuar» a menos de 2 pantallas |
| Áreas para tocar | Alto y ancho de cada botón, enlace y casilla | 44 px como mínimo |
| Letra | Tamaño de cada texto visible | 12 px mínimo; 13 px el aviso «referencial» |
| Contraste | Cada texto contra su fondo, en claro y en oscuro | 4,5:1 |
| Lector de pantalla | Qué zonas se anuncian solas al cambiar (`aria-live`) y si las ayudas y errores están unidos a su campo | Que anuncie solo el total y una vez; ayudas leídas al entrar al campo |
| Recorrido | Que la página no salte al cambiar de paso, que la barra inferior no tape campos, que se entienda dónde está el resultado | — |
| Textos que se cortan | Opciones y etiquetas a 375 px y a 360 px | — |

## Cómo entregar

Un informe en `docs/privado/revision-<tema>-AAAA-MM-DD.md` (privado), como `revision-movil-2026-11-07.md` y `revision-diseno-2026-11-30.md`, que sirven de ejemplo:

1. **Dónde y cómo se probó**, y qué faltó (por ejemplo, la pasada en el iPhone del dueño).
2. **Pendientes anteriores:** cómo están hoy los de la última revisión (resuelto, pendiente o volvió atrás).
3. **Propuestas en orden de importancia** (P1, P2…), cada una con el número medido, la propuesta y su tipo: diseño, accesibilidad o **texto**.
4. **Lo que está bien** y no hay que tocar.
5. **Propuesta de alcance:** qué hace Code ahora y qué va a Chat.

Las propuestas de **texto** no las decide Code: van a Chat (y al abogado si rozan lo legal). Las de diseño y accesibilidad pueden ir a un PR para un viernes, sin cambiar montos. Al aplicarlas, agrega al informe una sección «Aplicado» con el PR y las mediciones nuevas.
