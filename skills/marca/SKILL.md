---
name: marca-tu-empresa
description: >-
  [RELLENAR: una o dos frases. Qué hace y cuándo se activa. Ejemplo de forma: "Aplica la
  identidad de marca de [EMPRESA] (paleta, tipografías, logotipo y tono de voz de su guía de
  marca) a cualquier pieza visual o de texto: posts, emails, newsletters, fichas de producto,
  presentaciones, PDF y páginas HTML. Úsala SIEMPRE que se pida crear o rediseñar una pieza
  para [EMPRESA], aunque no se mencione la marca." Añade cuándo NO usarla.]
metadata:
  author: [RELLENAR: empresa o persona]
---

# Marca [EMPRESA]

Aplica la identidad de [EMPRESA] a cualquier pieza. La fuente de verdad es [RELLENAR: la guía
de marca y dónde está; en un company brain, por ejemplo `07-Marca-y-Diseno/`]. Todo lo que hay
aquí sale de ella; lo que la guía no define está marcado como punto abierto y **no se inventa**.

> Idea de marca: [RELLENAR: la frase que resume qué tiene que transmitir cualquier pieza.]

## Innegociables

Las reglas que, si se rompen, la pieza deja de ser de la marca. Entre 6 y 10, concretas y
comprobables. Las de abajo son las que casi todas las marcas necesitan: adáptalas y añade las
tuyas.

1. **Solo valores de la guía.** Colores, tipografías, tamaños y radios de
   `references/tokens.md`. Nada de hex "parecidos". Si hace falta un valor que no está, pregunta.
2. **Logotipo real, nunca texto.** [RELLENAR: qué versión sobre claro, cuál sobre oscuro,
   tamaño mínimo y espacio libre.]
3. **Legibilidad:** [RELLENAR: combinaciones de texto y fondo permitidas y prohibidas.]
4. **Tipografía:** [RELLENAR: qué familia para titulares, cuál para texto y qué no se hace
   nunca, por ejemplo cursivas o mayúsculas completas.]
5. **Tono de voz:** todo texto que escribas sigue `references/tone.md`.
6. **Cifras y precios en formato español:** `12.480` · `3,5 %` · `11,50 €`.
7. **No inventes datos, precios ni fotos.** Si falta algo, pídelo o deja el hueco marcado
   (`[IMAGEN: descripción]`, `[DATO: qué falta]`) y dilo al entregar.
8. **Revisión antes de entregar**, también después de cada cambio: ver "Revisión obligatoria".

## Estructura

```
marca-tu-empresa/
  SKILL.md                 ← este fichero: reglas, enrutado y cómo empezar
  references/
    tokens.md              ← FUENTE DE VERDAD: color, tipografía, formas, cifras, puntos abiertos
    tone.md                ← tono de voz, vocabulario y ejemplos de sí y no
    formats.md             ← pautas por soporte (post, email, presentación, PDF...)
    components.md          ← botones, tarjetas, etiquetas, tablas, gráficas
    assets.md              ← qué logos, fuentes y plantillas hay, y qué NO hay
    print.md               ← cómo pasar de HTML a PDF sin perder la marca
  assets/
    logos/                 ← logotipos oficiales (SVG o PNG)
    fonts/                 ← fuentes, si no están en Google Fonts
    css/marca.css          ← variables y clases de marca para HTML y PDF
    templates/             ← plantillas de las piezas que más se repiten
    examples/              ← la guía de marca y piezas buenas de referencia
  scripts/                 ← (opcional) ayudas para generar piezas, p. ej. presentaciones
```

`SKILL.md` se carga cuando la skill se activa; las `references/` solo cuando hacen falta. Por
eso aquí van las reglas y el enrutado, y el detalle vive en su archivo.

## Antes de crear: deduce o pregunta

Pregunta solo lo que no puedas deducir del mensaje:

1. **Soporte:** [RELLENAR: los soportes que usa tu empresa, p. ej. post de Instagram, email,
   ficha de producto, presentación, PDF.]
2. **Destinatario:** [RELLENAR: p. ej. cliente final, empresa, equipo interno.]
3. **Entrega:** se deduce del soporte (texto, HTML, PDF, imagen).
4. **Contenido real:** datos, precios, fotos, enlaces. Si falta algo, pídelo; no lo inventes.

## Enrutado

| Vas a generar | Lee | Parte de |
|---|---|---|
| Texto (post, email, ficha, respuesta a cliente) | `tone.md` | ejemplos de `tone.md` |
| [RELLENAR: pieza visual 1, p. ej. post de Instagram] | `formats.md` → `components.md` | [plantilla o `marca.css`] |
| [RELLENAR: pieza visual 2, p. ej. presentación] | `formats.md` → `components.md` | [plantilla o script] |
| PDF (informe, catálogo, flyer) | `formats.md` → `print.md` | `assets/templates/` |
| Página HTML, landing, email HTML | `components.md` → Quick start HTML | `assets/css/marca.css` |
| [RELLENAR: lo que NO cubre esta skill] | **No aplica.** [Qué usar en su lugar.] | |

Siempre: `references/tokens.md` primero. Si la pieza lleva texto que escribes tú,
`references/tone.md`. Y **todas las rutas terminan en la revisión obligatoria**.

## Quick start: HTML y PDF

### HTML autónomo (página, landing, email de navegador)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="[RELLENAR: URL de Google Fonts con las familias y pesos de tokens.md]" rel="stylesheet">
```

Copia en un `<style>` las variables y clases de `assets/css/marca.css` que uses. Logotipo:
SVG en línea o PNG en base64, fijando solo la altura:

```bash
base64 -i "<skill>/assets/logos/[logo-sobre-claro].png"
```

Si no puedes leer el fichero del logotipo, no escribas el nombre de la marca con una fuente:
deja `[LOGOTIPO]` y dilo al entregar.

### PDF

Copia la plantilla de `assets/templates/` junto con `assets/css`, `assets/fonts` y
`assets/logos` (las rutas son relativas), rellénala y renderiza con WeasyPrint:

```bash
weasyprint pieza.html pieza.pdf
```

Lee `references/print.md` antes.

## Qué no hacer

[RELLENAR: la lista de errores típicos de tu marca, agrupada. Sale de la sección "usos
incorrectos" de la guía y de lo que el equipo corrige una y otra vez.]

**Color**
- [p. ej. combinaciones de texto y fondo prohibidas]
- [p. ej. un color que no pase de cierta proporción]

**Tipografía**
- [p. ej. la fuente de titulares en párrafos largos]

**Logotipo**
- Escribir el nombre de la marca en lugar del logotipo, deformarlo, rotarlo, recolorearlo o
  ponerle sombra.
- [RELLENAR: los usos incorrectos de tu guía]

**Texto**
- [RELLENAR: palabras prohibidas, emojis, urgencias, lo que la marca no dice nunca]

## Revisión obligatoria antes de entregar

Aplica a cada versión que entregues, también tras un cambio pedido.

1. **Lanza el agente revisor de marca** sobre la pieza. Mira el resultado renderizado (no el
   código), lo compara con la guía, corrige en el origen y repite hasta que pase. Si no puedes
   lanzar un subagente, haz tú el ciclo con este checklist.
2. No digas que la pieza está terminada o en marca sin haber mirado el resultado.

### Checklist

**Marca aplicada de verdad**
- [ ] Logotipo real, variante correcta según el fondo, tamaño mínimo y espacio libre.
- [ ] El patrón del soporte de `formats.md` seguido.

**Color**
- [ ] Solo hex de `tokens.md`, en la proporción de la guía.
- [ ] Ninguna combinación de texto y fondo prohibida.

**Tipografía**
- [ ] Cada familia en su uso y con sus pesos; las fuentes cargan de verdad en el resultado.

**Texto**
- [ ] Tono, vocabulario y emojis de `tone.md`.
- [ ] Cifras y precios en formato español.
- [ ] Ningún dato inventado; ningún `[IMAGEN]`, `[DATO]` o `[LOGOTIPO]` sin explicar.

**Maquetación**
- [ ] Márgenes del soporte; nada solapado, desbordado ni recortado; ninguna imagen deformada.
