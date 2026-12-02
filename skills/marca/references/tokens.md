# Tokens de marca (fuente única)

Valores canónicos de color, tipografía, formas y cifras. Salen de [RELLENAR: la guía de marca,
con su versión y fecha]. Cuando la guía no da un valor, se indica de dónde sale y queda marcado
como punto abierto.

`assets/css/marca.css` refleja este fichero: si un valor cambia, cámbialo aquí y allí. Nunca
inventes ni aproximes un valor.

## Paleta principal

| Nombre | Id en código | Hex | Uso |
|---|---|---|---|
| [Primario] | `PRIMARIO` | `#______` | [RELLENAR: dónde se usa, p. ej. logo, botones, titulares destacados] |
| [Secundario] | `SECUNDARIO` | `#______` | [RELLENAR] |
| [Acento] | `ACENTO` | `#______` | [RELLENAR] |

## Neutros y fondos

| Nombre | Id en código | Hex | Uso |
|---|---|---|---|
| [Texto principal] | `TEXTO` | `#______` | Texto principal y fondos oscuros |
| [Texto secundario] | `TEXTO_SUAVE` | `#______` | Pies de foto, notas, etiquetas |
| [Fondo] | `FONDO` | `#______` | Fondo principal |
| [Borde] | `BORDE` | `#______` | Bordes y separadores |

Si la guía da CMYK o Pantone para imprenta, añade las columnas.

**Proporción:** [RELLENAR: p. ej. 60 % fondo · 25 % texto · 10 % primario · 5 % acentos.]

**Combinaciones de texto y fondo:**

| Texto | Fondo | Uso |
|---|---|---|
| [color] | [color] | [RELLENAR: p. ej. texto general] |
| [color] | [color] | [RELLENAR: p. ej. botones] |

Prohibidas: [RELLENAR: las que la guía dice que no, normalmente por falta de contraste.]

## Tipografía

| Uso | Familia | Pesos | Notas |
|---|---|---|---|
| Titulares | [RELLENAR] | [p. ej. 600] | [p. ej. nunca en párrafos largos] |
| Texto | [RELLENAR] | [p. ej. 400 y 600] | |
| [Datos, citas u otro uso] | [RELLENAR] | | |

Sustituto si un programa no admite estas fuentes: [RELLENAR: p. ej. Georgia y Arial].

Escala (pantalla):

| Nivel | Familia y peso | Tamaño | Interlineado |
|---|---|---|---|
| Título grande | [RELLENAR] | [px] | |
| Título de sección | [RELLENAR] | [px] | |
| Texto | [RELLENAR] | [px] | [p. ej. 1,5] |
| Nota o pie de foto | [RELLENAR] | [px] | |

Si la marca imprime, añade la columna de tamaños en pt.

## Formas y sombras

| Token | Valor | Uso |
|---|---|---|
| Radio | [px] | Tarjetas y bloques |
| Radio pequeño | [px] | Elementos pequeños |
| Botones | [p. ej. píldora, 9999px] | |
| Sombra | [valor o "ninguna"] | |

## Formato de cifras

- Miles con punto y decimales con coma: `12.480` · `3,5 %`.
- Porcentajes y euros con espacio antes del símbolo: `3,5 %`, `11,50 €`.
- Variaciones siempre con signo: `+12 %` / `−4 %`.
- [RELLENAR: reglas propias, p. ej. precios con IVA incluido para particulares.]

## Puntos abiertos (la guía no lo resuelve; no decidas tú)

Aquí va todo lo que la guía no define, o donde dos fuentes no coinciden. Para cada uno: qué
pasa y qué hace la skill mientras nadie decide. Un punto abierto bien anotado evita que Claude
se invente la respuesta.

| # | Punto | Qué hace esta skill hoy |
|---|---|---|
| A1 | [RELLENAR: p. ej. "Los tokens de la web dicen un primario distinto al de la guía"] | [p. ej. "Manda la guía hasta que [persona] decida."] |
