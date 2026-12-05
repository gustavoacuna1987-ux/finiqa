---
name: finiqa-reglas-legales
description: Cómo aplica Finiqa cada regla del finiquito chileno (años de servicio, tope de 90 UF y 11 años, fracción de 6 meses y un día, mes de aviso, vacaciones en días corridos, fin de obra por fecha de ingreso, seguro de cesantía con tope de 132 meses, casa particular 1,11 %, recargos judiciales) y qué hacer antes de tocar una. Úsala siempre que una tarea toque el motor de cálculo, una causal, un monto, un texto legal, los fundamentos de la portada, «Antes de firmar», la auditoría legal o una pregunta para el abogado, aunque el pedido parezca solo de texto o de diseño.
---

# Reglas legales de Finiqa

Esto es lo que Finiqa **ya decidió** sobre cada regla. Varias difieren de lo que dice la especificación original o de lo que respondería un modelo de memoria: aquí manda lo que está escrito, porque cada punto se revisó contra la ley y lo aprobó el dueño.

## Antes de tocar una regla

Un cambio de regla cambia el número que ve alguien antes de firmar su finiquito. Por eso:
1. Avisar al dueño y esperar su aprobación. Si el cambio depende de una interpretación legal, va a la lista del abogado, no al código.
2. Escribir primero la prueba que fija el comportamiento nuevo.
3. Anotar la diferencia con la v8 en `pruebas/correcciones.js` (caso, ruta del resultado, lo que mostraba la v8 y lo que muestra ahora). `pruebas/esperados.js` no se toca: sigue siendo la v8.
4. Si la regla aparece en los fundamentos de la portada (`web/index.html`, «¿De dónde sale cada número?»), actualizarlos: una prueba los compara con el motor.
5. Antes de publicar, comparar contra lo publicado.

Si solo cambia un texto que explica una regla (sin cambiar montos), igual se avisa al dueño: los textos legales esperan la revisión del abogado.

## Reglas como las aplica Finiqa

| Regla | Cómo se aplica | Norma |
|---|---|---|
| Años de servicio | 30 días de remuneración por año. Requiere al menos 1 año. La fracción cuenta como año desde **6 meses y un día**; 6 meses exactos no suman. Solo en necesidades de la empresa, desahucio, liquidación de la empresa y autodespido. | Art. 163 |
| Topes | Base con tope de **90 UF** (UF del último día del mes anterior al pago). Máximo **11 años**, salvo contratos iniciados antes del 14-08-1981. | Arts. 163, 172 y 7° transitorio |
| Base de cálculo | Sueldo, pagos fijos, gratificación mensual y promedio de variables de los últimos 3 meses (incluye semana corrida). Sin horas extra ni pagos ocasionales. | Art. 172 |
| Mes de aviso | Un mes de remuneración (tope 90 UF) si en necesidades de la empresa o desahucio no hubo 30 días de aviso por escrito. En liquidación de la empresa y autodespido, siempre. | Arts. 161 y 162 |
| Vacaciones | 15 días hábiles al año (1,25 por mes) más feriado progresivo. Los hábiles se convierten a **corridos** sumando sábados, domingos y feriados chilenos del período. Día = (sueldo base + pagos fijos + promedio de variables) / 30, sin gratificación ni colación. | Arts. 67, 69, 71 y 73 |
| Fin de obra | Solo contratos desde 2019. Días por mes según **fecha de ingreso**, no 2,5 fijo: 1 día antes de julio de 2020; 1,5 hasta junio de 2021; 2 en el segundo semestre de 2021; 2,5 desde 2022. La fracción de más de 15 días cuenta como mes. | Ley 21.122 |
| Seguro de cesantía | En necesidades de la empresa, desahucio y fin de obra, el empleador puede descontar su aporte, estimado con **máximo 132 meses** (11 años). Nunca mayor que la indemnización. En liquidación de la empresa no se descuenta. | Art. 13, Ley 19.728 |
| Casa particular | Sin indemnización por años de servicio en el finiquito: el empleador aporta **1,11 %** a la AFP desde octubre de 2020 (4,11 % antes), a todo evento, más 3 % al seguro de cesantía. | Ley 21.269 |
| Recargos judiciales | 30 % necesidades de la empresa; 50 % plazo, obra y caso fortuito; 80 % (hasta 100 %) falta. Autodespido: 50 % o hasta 80 %. Solo en el escenario judicial, nunca en el total al firmar. | Arts. 168 y 171 |
| Descuentos | AFP 10 % + comisión, salud 7 %, cesantía 0,6 % solo en indefinido, impuesto único si corresponde. Indemnizaciones y vacaciones sin impuesto ni cotizaciones. | DL 3.500, Ley 19.728, art. 178 |
| Gratificación legal | 25 % con tope de 4,75 ingresos mínimos al año (usa el ingreso mínimo histórico de cada fecha). | Art. 50 |

## Correcciones ya aplicadas

Diferencias aprobadas con la v8 (detalle en `pruebas/correcciones.js` y en las pruebas «Correcciones legales» de `pruebas/pruebas-motor.js`):
- **A1** Seguro de cesantía estimado con tope de 11 años de aporte.
- **A3** 17 de septiembre feriado cuando cae viernes.
- **A4** Ingreso mínimo histórico corregido (2023 y enero–abril de 2025: $510.636).
- **B1** Casa particular: 1,11 % a la AFP, a todo evento.
- **B2** La nota de «Conclusión de la obra» explica la escala por fecha de ingreso.
- Aviso para ingresos anteriores a octubre de 2002.

## Lo que está pendiente

Los demás hallazgos (A2, A5, B3–B11, casos no cubiertos C1–C8) y su estado están en archivos privados: `docs/privado/auditoria-legal-2026-11-10.md` y la sección «Auditoría legal» de `docs/privado/contexto.md`. Léelos antes de tocar una regla o un texto legal: varios esperan al abogado y no se tocan sin él. No copies su contenido a archivos del repositorio, que es público.

## Cambios legales en estudio

La indemnización «a todo evento» y el proyecto para eliminar el tope de 11 años (Boletín 17.394-13) **no son ley**. No se aplican; si alguien los menciona, se trata como noticia, no como regla.
