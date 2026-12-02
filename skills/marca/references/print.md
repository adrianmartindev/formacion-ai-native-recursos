# Impresión y PDF (HTML → PDF)

Las piezas en PDF (informes, catálogos, flyers) se maquetan en HTML y se renderizan con
**WeasyPrint**. Este archivo casi no cambia entre marcas: ajusta solo los nombres de las
fuentes y los márgenes.

## Motor: WeasyPrint

```bash
weasyprint entrada.html salida.pdf
```

- Respeta `@page`, unidades en mm, sangrado, pies y número de página, y pinta los fondos.
- **No uses reportlab, fpdf, pdfkit ni wkhtmltopdf:** rehacen el PDF desde cero o usan un motor
  antiguo, y la marca se pierde.
- Si WeasyPrint no está instalado: `pip install weasyprint` (en macOS necesita
  `brew install pango`). Si no se puede ejecutar, **para y dilo**: entrega el HTML y explica que
  el PDF no se pudo generar.

## Reglas

1. **Página fija en mm.** Ejemplo A4: `@page { size: A4; margin: [RELLENAR]mm; }`. Flyer con
   sangrado: `@page { size: A5; margin: [RELLENAR]mm; bleed: 3mm; }`.
2. **Fondo en `@page`**, no en `body` (el `body` solo pinta dentro de los márgenes).
3. **Fuentes locales** cargadas en `marca.css` con `@font-face` desde `assets/fonts/` y con un
   nombre propio (p. ej. `"MC Titulares"`) para que no choquen con una versión instalada en el
   sistema.
4. **Tamaños de impresión en pt.**
5. **Columnas con `display: table`.** `grid` y `flex-wrap` no son fiables en WeasyPrint.
6. **Si no cabe a tamaños legibles, pregunta.** No reduzcas tipografía ni márgenes por debajo
   de la guía para meterlo todo.

## Verificación (siempre)

```bash
pdffonts salida.pdf
```

- Deben salir tus familias con los pesos que usa la pieza. Si sale una fuente del sistema, no
  cargaron.
- Número de páginas = el pedido.
- Mira el PDF renderizado antes de darlo por bueno.
