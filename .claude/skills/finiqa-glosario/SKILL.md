---
name: finiqa-glosario
description: Qué significa cada término propio de Finiqa y cómo se nombra cada cosa (v8, corrección legal y códigos A1–B11/C1–C8, referencial, urgencia, publicación, al firmar vs. escenario judicial, boleta en vivo, resumen PDF vs. Finiqa Pro, liquidación vs. finiquito, Code/Chat/Tú, «Para Code») y los nombres cortos y completos de las 10 causales y los 4 contratos. Úsala siempre que en Finiqa aparezca uno de estos términos y haya que interpretarlo bien, o cuando haya que nombrar algo en pantalla, en NOVEDADES.md, en una tarjeta del tablero o al explicarle algo al dueño, aunque nadie pida «el glosario».
---

# Glosario de Finiqa

Términos con un significado propio en este proyecto. Si una palabra de aquí aparece en un pedido, vale este significado, no el general. Si el dueño usa un término que no está aquí y no es obvio, pregúntale y propón agregarlo.

## Producto

| Término | Qué significa en Finiqa |
|---|---|
| **Finiqa** | El nombre, siempre así. Nunca «FiniQA» (confunde la pronunciación) ni «Finiquito Claro» (descartado). |
| **Finiqa Pro** | La parte de pago, aún no existe: herramientas para empleadores MIPYME y sindicatos (documentos de finiquito, varios casos, informe para el expediente). Lo gratis sigue gratis. Se describe en tres lugares que deben decir lo mismo: la tarjeta «Soy empresa o sindicato» de la portada, la tarjeta Pro del resultado de la calculadora y `/pro/`. |
| **Resumen de tu cálculo** (resumen PDF) | Lo que sale al imprimir o guardar en PDF el resultado. Es **gratis**. No confundir con el «informe de cálculo para empresas», que sería Pro. |
| **Liquidación** | La **liquidación de sueldo** mensual que la persona sube para llenar los campos. |
| **Finiquito** | El documento de término del contrato. Finiqa estima lo que debería decir. |
| **Liquidación de la empresa** | Otra cosa: la causal 163 bis (la empresa en quiebra). En pantalla, «Liquidación o quiebra». |
| **Propuesta** | Lo que ofrece el empleador. «Comparar con la propuesta» se abre desde el resultado. |
| **Al firmar** | Lo que la persona recibiría al firmar el finiquito, ya restados los descuentos. Es el total principal. |
| **Escenario judicial** («Si reclamas y ganas») | Lo que se sumaría si demanda y el tribunal le da la razón (recargos del art. 168 o 171). Va aparte del total al firmar; nunca se suma a él. |
| **Boleta en vivo** | El detalle que se actualiza mientras se llenan los pasos, con forma de boleta. Líneas: Por antigüedad · Mes de aviso · Vacaciones · Último sueldo · Pago adicional · Descuentos. |
| **Referencial** | El aviso de que el resultado es una estimación y no reemplaza a la Dirección del Trabajo ni a un abogado. Siempre visible junto al total. |
| **Fundamentos** | Los 5 textos de «¿De dónde sale cada número?» en la portada. Salen del motor y esperan revisión legal. |
| **Revisa esto** / **Antes de firmar** | Secciones del resultado: avisos sobre los datos y los pasos legales antes de firmar. |
| **Lector** | La parte que lee la liquidación (PDF con texto, PDF escaneado o foto). La foto está **«en prueba»**. |
| **Motor** | `web/motor/calculo.js`: todas las reglas, sin pantalla. |

## Las 10 causales

El paso 2 usa el nombre corto; el resultado y el resumen PDF usan el nombre completo (en `CAUSALES` de `web/motor/calculo.js`).

| Código | Nombre corto (paso 2) | Nombre completo |
|---|---|---|
| `161` | Necesidades de la empresa | Necesidades de la empresa (art. 161) |
| `161d` | Desahucio (gerentes) | Desahucio (art. 161 inc. 2) |
| `160` | Despido por una falta | Falta del trabajador (art. 160) |
| `163bis` | Liquidación o quiebra | Liquidación de la empresa (art. 163 bis) |
| `159_2` | Renuncia voluntaria | Renuncia (art. 159 N°2) |
| `159_1` | Mutuo acuerdo | Mutuo acuerdo (art. 159 N°1) |
| `159_4` | Venció el plazo fijo | Vencimiento del plazo (art. 159 N°4) |
| `159_5` | Terminó la obra o faena | Conclusión de la obra (art. 159 N°5) |
| `159_6` | Fuerza mayor | Caso fortuito (art. 159 N°6) |
| `171` | Autodespido | Autodespido (art. 171) |

Contratos (`tipo`): `indefinido` Indefinido · `plazo` Plazo fijo · `obra` Por obra o faena · `casa` Trabajador/a de casa particular.

## Reglas y pruebas

| Término | Qué significa |
|---|---|
| **v8** | `referencia/calculadora_v8.html`, la calculadora original. Define el comportamiento. |
| **Corrección legal** | Una diferencia **aprobada por el dueño** entre el motor y la v8, anotada en `pruebas/correcciones.js`. Sin aprobación no hay corrección. |
| **A1–A5, B1–B11, C1–C8** | Hallazgos de la auditoría legal del 10-11-2026: A = pueden cambiar el número; B = textos imprecisos; C = casos no cubiertos. Su estado está en la skill `finiqa-reglas-legales`. |
| **Esperados** | `pruebas/esperados.js`: lo que muestra la v8 en cada caso. Se genera desde la v8, no se edita. |

## Trabajo y publicación

| Término | Qué significa |
|---|---|
| **El dueño** | Quien decide. No programa: se le explica en simple. |
| **Publicar** | Unir un PR a `main`: sale a finiqa.cl en minutos. Normalmente los viernes desde las 19:00 (hora de Chile), con su sí. |
| **Urgencia** | Solo tres cosas: un monto mal calculado, algo que impide usar la calculadora, o un problema legal o de privacidad. Sale el mismo día, avisando al dueño. Nada más es urgente. |
| **Novedades** | `NOVEDADES.md`: cada publicación en lenguaje simple. La UF y la UTM diarias no cuentan. |
| **Tablero** | La única lista de pendientes (privada). Columnas: Esta semana (máx. 3) · Siguiente · En pausa (con su rama) · Algún día · Hecho. |
| **Code / Chat / Tú** | Quién hace una tarjeta: Code (Claude Code construye), Chat (claude.ai: negocio, abogado, precios, textos) o Tú (el dueño, fuera de Claude). |
| **«Para Code»** | Bloque que Chat escribe al final de una conversación con lo que cambió. El dueño lo pega en Code, que lo suma al contexto y al tablero. |
| **Contexto** | `docs/privado/contexto.md`, el contexto único de Chat y Code. Privado. |
| **Cierre del viernes** | La sesión programada de los viernes a las 19:00 que prepara la publicación y deja el tablero y el contexto al día. Nada se mueve sin el sí del dueño. |
