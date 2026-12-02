# Formación AI Native · Recursos

Material de referencia de la Formación AI Native para montar las piezas de tu company brain.
No se clona dentro del brain: se le pasa a Claude como modelo para que cree la tuya con la
información de tu empresa.

| Recurso | Qué es |
|---|---|
| [`skills/marca/`](skills/marca/) | Plantilla de skill de branding: reglas de marca, tokens, tono de voz, formatos, componentes y assets |

## Cómo usar la plantilla de branding

Abre Claude Code en tu brain y pega:

```
Crea mi skill de branding en .claude/skills/ tomando como modelo la plantilla de
https://github.com/adrianmartindev/formacion-ai-native-recursos/tree/main/skills/marca
Mantén su estructura (SKILL.md, references/ y assets/) y rellénala solo con lo que hay en
el brain, sobre todo en 07-Marca-y-Diseno. Copia los logos y los tokens a assets/.
Cada dato, con el documento del que sale. Lo que no esté en el brain no se inventa: se queda
como [PENDIENTE] o como punto abierto en tokens.md.
Si dos documentos se contradicen, no elijas tú: pregúntame.
Antes de escribir, enséñame qué vas a poner en cada archivo.
```

**Lo tienes bien si:** la skill aparece en `/skills`, cada valor de `tokens.md` cita su fuente
y, al pedir "escríbeme un post de Instagram", Claude la usa sin que se lo digas.

## Cómo está hecha una skill

```
marca-tu-empresa/
  SKILL.md         ← se carga cuando la skill se activa: reglas, enrutado y checklist
  references/      ← detalle que se lee solo cuando hace falta
  assets/          ← logos, fuentes, CSS, plantillas y ejemplos
  scripts/         ← (opcional) código que genera o comprueba piezas
```

La `description` del `SKILL.md` es lo que Claude lee para decidir si la usa: di qué hace,
cuándo usarla y cuándo no.
