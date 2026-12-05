---
name: finiqa-voz
description: Cómo escribe Finiqa: español de Chile simple, tú para el trabajador y usted para empleadores y sindicatos, neutral entre las dos partes, sin prometer exactitud legal ni parecer oficial, con las frases ya aprobadas y las prohibidas. Úsala siempre que escribas o cambies cualquier texto que alguien vaya a leer en Finiqa (pantallas, avisos, errores, ayudas de campos, resumen PDF, /pro/, portada, NOVEDADES.md, presentaciones o documentos), aunque el pedido sea de código o de diseño y el texto parezca un detalle.
---

# Voz de Finiqa

Finiqa es una **referencia neutral**: el mismo cálculo y las mismas bases legales para el trabajador y para el empleador. Quien la lee suele estar nervioso, a punto de firmar algo que no entiende del todo. Los textos tienen que dar claridad y confianza sin prometer más de lo que una calculadora puede prometer.

## A quién se le habla

| Lector | Trato | Dónde |
|---|---|---|
| Trabajador o trabajadora | **Tú** («lo que recibirías», «revisa tu liquidación») | Calculadora, resultado, resumen PDF, portada (camino «Soy trabajador») |
| Empleador MIPYME, sindicato, contador, abogado | **Usted**, nunca tú | `/pro/`, camino «Soy empresa o sindicato» de la portada, presentaciones y documentos para ellos |

El trato de usted para empresas y sindicatos se decidió el 02-12-2026. Hoy `/pro/` y la tarjeta de empresas de la portada todavía tutean: si te toca un texto ahí, avisa al dueño en vez de corregirlo de paso. Cambiarlo es una tarea de texto propia que se publica un viernes.

## Cómo se escribe

- **Español de Chile, simple.** Frases cortas, palabras comunes. Si hace falta un término legal (desahucio, autodespido, feriado progresivo), se explica en la misma frase o en la ayuda.
- **Concreto.** Dónde encontrar el dato («en tu liquidación, línea Sueldo base»), qué hacer después y por qué.
- **Neutral.** No tomar partido por el trabajador ni por el empleador. Nada de «te están estafando» ni «defiéndete».
- **Montos** en pesos con punto de miles: `$1.234.567`. Fechas como `28-11-2026`.
- **Los errores dicen qué pasó y qué hacer**, sin culpar a la persona («No pudimos leer la foto. Prueba otra vez o escanea la hoja con el teléfono.»).

## Lo que no se negocia

| Sí | No | Por qué |
|---|---|---|
| «Según la normativa vigente», sin ✓ | «Cuadra con la normativa», «cálculo exacto», un ✓ junto al total | Un ✓ o una promesa de exactitud se lee como garantía legal |
| El aviso «referencial» junto a todo total | Esconderlo o achicarlo | Es la condición para publicar un cálculo sin revisión de un abogado |
| «Finiqa» | «FiniQA», «Finiquito Claro» | Pronunciación; posible choque con la marca Claro |
| Nombrar a la Dirección del Trabajo o a un abogado como dónde pedir ayuda | Escudos, colores, sellos o tono de la Dirección del Trabajo o del Gobierno | Finiqa no es oficial y no debe parecerlo |
| Separar «al firmar» del «escenario judicial» | Sumar al total lo que solo se ganaría demandando | Es lo que distingue a Finiqa de otras calculadoras |

Los ✓ de «Antes de firmar» sí se mantienen: ahí marcan pasos, no garantizan montos.

## Frases ya aprobadas

Úsalas tal cual; si una tarea pide cambiarlas, consulta al dueño (se deciden en Chat).

- Título de la portada: **«Un solo número para las dos partes»**. Lema: **«Que el finiquito cuadre.»**
- Bajo el total: **«Estimación de lo que recibirías al firmar el finiquito, ya restados los descuentos.»**
- Píldora junto al total: **«Según la normativa vigente»**; en el resumen PDF, **«Según la normativa vigente, con los datos ingresados»**.
- Líneas de la boleta en vivo y nombres de las causales: en la skill `finiqa-glosario`. «Último sueldo» se mantuvo en vez de «Días por pagar» porque esa línea también suma gratificación, colación, comisiones, horas extra, bonos y reembolsos de esos días.

## NOVEDADES.md

Para cualquier persona que use Finiqa, no para programadores. Una viñeta por cambio visible, diciendo qué cambia para quien usa la calculadora; al final, si es cierto, «No cambió ningún cálculo». Número de PR entre paréntesis. Nada de negocio, del abogado ni de datos de personas: el repositorio es público.

Ejemplo bueno (20-11-2026):
> - El lector de fotos explica mejor qué pasó cuando algo falla: pide internet solo si de verdad falta, y si no pudo leer sugiere reintentar o escanear la hoja con el teléfono.
> - No cambió ninguna regla de cálculo. (PR #22)

## Al hablarle al dueño

No programa: explica decisiones en simple, sin jerga técnica, y dile qué cambia para la persona que usa Finiqa. Las preguntas que necesitan su decisión van claras y al final.
