# Finiqa · Sistema visual

Guía para quien diseñe o programe páginas de Finiqa, sea una persona o un agente. Los valores reales viven en [`web/marca.css`](web/marca.css) (marca común) y [`web/calculadora/calculadora.css`](web/calculadora/calculadora.css) (calculadora). Si algo de aquí no coincide con esos archivos, mandan los archivos y se corrige este documento.

## Carácter

Finiqa es una **referencia neutral** para trabajador y empleador: el mismo cálculo y las mismas bases legales para los dos. El diseño tiene que transmitir **claridad y confianza**, no espectáculo.

- **Sobrio y legible.** Nada de degradados, efectos al hacer scroll, animaciones decorativas, fondos 3D ni ilustraciones genéricas.
- **La boleta es el motivo visual.** Los montos se muestran como una boleta: letra monoespaciada, líneas punteadas que unen concepto y monto, borde cortado.
- **Nada que parezca oficial.** No usar escudos, colores ni tipografías de la Dirección del Trabajo o del Gobierno de Chile.
- **No prometer exactitud.** Junto a todo total va el aviso «referencial», a la vista y en un tamaño legible. Se dice «Según la normativa vigente», nunca «cuadra con la ley».
- **Privacidad visible.** Sin recursos de otros sitios: las fuentes, los íconos y el lector de PDF se sirven desde el propio sitio.

## Color

Tokens CSS en `:root`. El modo oscuro sigue la preferencia del sistema y redefine los mismos tokens; también se puede forzar con `data-theme="light"` o `data-theme="dark"` en `<html>`.

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `--bg` | `#EFF2F6` | `#0E141B` | Fondo de página |
| `--surface` | `#FFFFFF` | `#16202B` | Tarjetas, boleta, campos |
| `--ink` | `#14202E` | `#E8EEF5` | Texto principal |
| `--muted` | `#4A5A6B` | `#A3B3C5` | Texto secundario, ayudas |
| `--brand` | `#1D5BA6` | `#86B5F2` | Azul Finiqa: botón principal, enlaces, foco, paso actual |
| `--onBrand` | `#FFFFFF` | `#0E141B` | Texto sobre `--brand` |
| `--soft` | `#D5DDE7` | `#2A3948` | Bordes suaves de tarjetas y separadores |
| `--line2` | `#C5D0DC` | `#3A4A5C` | Bordes de botones y campos, puntos de la boleta |
| `--chip` / `--chipText` | `#E1ECF8` / `#174E92` | `#1B2C40` / `#A9CBF7` | Chips, avisos informativos, lecturas calculadas |
| `--warn` / `--warnText` | `#FCEBD2` / `#8A4B00` | `#3A2A12` / `#F5C97A` | Avisos que piden revisar algo |
| `--good` / `--goodSoft` | `#17714B` / `#E2F2EA` | `#56C792` / `#12291F` | Coincide, está bien |
| `--bad` / `--badSoft` | `#B42318` / `#FBE8E6` | `#F38171` / `#2E1714` | Errores, descuentos, diferencias en contra |
| `--proBg` … `--proBtnInk` | oscuro | claro (invertido) | Solo la tarjeta de Finiqa Pro |

Reglas:
- Un solo color de acción: `--brand`. El rojo solo para errores, descuentos y diferencias; el verde solo para confirmar.
- Todo texto con contraste de 4,5:1 o más sobre su fondo, en claro y en oscuro (hoy se cumple en toda la calculadora).
- Colores nuevos se agregan como token en los dos modos, nunca como valor suelto.

## Tipografía

- **Geist** (`--sans`) para todo el texto. **Geist Mono** (`--mono`) para montos de la boleta, antetítulos y etiquetas en mayúsculas. Ambas en `web/fuentes/` (licencia SIL OFL).
- Montos siempre con `.cifra` (números de ancho fijo), en pesos chilenos con punto de miles: `$1.234.567`.
- Base: 16 px, interlineado 1,5. Los campos usan 16 px o más para que el iPhone no acerque la pantalla al escribir.

| Uso | Tamaño | Peso |
|---|---|---|
| Título de portada (`.titulo-portada`) | 40–80 px, fluido | 700, letras muy juntas (−0,045em) |
| Título de página (`.titulo`) | 34–52 px (28 px en celular) | 700 |
| Título de paso / sección | 28 px | 700 |
| Bajada (`.bajada`) | 19 px | 400, `--muted` |
| Texto, botones | 15–17 px | 400 / 600 |
| Etiqueta de campo (`.label`) | 15 px | 600 |
| Ayuda (`.hint`), pie | 13–14 px | 400, `--muted` |
| Antetítulo (`.antetitulo`) | 13 px mono, mayúsculas, espaciado 0,1em | 500, `--brand` |

Mínimo: **12 px** para cualquier texto, y **13 px** para el aviso «referencial».

## Forma y espacio

- Radios: tarjetas 24 px (22 px de relleno en celular, 32 px en computador); botones y campos 12 px; botón grande 14 px; zona para soltar archivos 18 px; chips y píldoras redondos (999 px).
- Bordes: 1 px `--soft` en tarjetas; 1,5 px `--line2` en botones y campos.
- Sombra: solo la boleta (`drop-shadow` con `--shadow`). Las tarjetas no llevan sombra.
- Ancho máximo del contenido: 1160 px, con márgenes laterales de 24 px que respetan el notch.
- Puntos de quiebre: 640 px (celular), 760 px (pasos compactos), 1000 px (la boleta pasa al costado del formulario), 360 px (pantallas muy angostas).

## Componentes

- **Botón** (`.boton`): alto mínimo 44 px. `.primario` (fondo azul) para una sola acción principal por vista; los demás, borde gris. Tamaños `.mediano` (48 px) y `.grande` (52 px).
- **Enlace-botón** (`.enlace`): azul y subrayado; debe dejar un área para tocar de 44 px de alto como mínimo.
- **Chip** (`.chip`): píldora azul clara para datos cortos («Gratis · Sin registro»).
- **Tarjeta** (`.tarjeta`): agrupa un paso o una sección del resultado.
- **Opciones** (`.seg`): elegir una entre pocas, como botones (alto 44 px); la elegida se rellena de azul.
- **Campo** (`.field` = `.label` + control + `.hint`): la ayuda dice dónde encontrar el dato en la liquidación.
- **Lectura calculada** (`.readout`): caja azul clara que confirma lo que se calculó a partir de lo ingresado; en rojo si hay un error.
- **Zona de archivo** (`.drop`): borde punteado, un botón «Elegir archivo» y el texto de privacidad.
- **Boleta** (`.boleta`): monoespaciada, concepto · puntos · monto, total al pie y la nota «referencial».
- **Indicador de pasos**: círculos 1-2-3 que son botones; el paso hecho lleva ✓ y el actual, borde azul grueso.
- **Barra inferior en celular**: total estimado y «Ver detalle»; se esconde en el resultado.

## Accesibilidad

- Áreas para tocar de 44 × 44 px o más.
- Foco visible: contorno de 3 px `--brand` (en los campos, borde azul y halo).
- Cada campo con su etiqueta; ayudas y errores unidos al campo (`aria-describedby`) para que el lector de pantalla los lea.
- Mensajes en vivo (`aria-live`) solo para lo esencial y breve, como el total o el avance del lector. No para listas completas.
- Respeta «reducir movimiento» del sistema: sin transiciones.
- Idioma `es-CL`.

## Al cambiar el diseño

- Probar en celular (375 px y 320 px), en claro y en oscuro, antes de dar algo por listo.
- Mantener visibles el aviso «referencial» y las bases legales en el resultado.
- El paso a paso es solo presentación: los campos y sus `id` no se renombran ni se quitan (las pruebas los usan).
