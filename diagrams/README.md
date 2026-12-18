# Diagrams

Editable draw.io sources for the diagrams used in the slides. The exported
SVGs live in `public/images/` and are referenced from the slide Markdown.

To regenerate an SVG after editing a `.drawio` file:

```bash
xvfb-run -a drawio -x -f svg -o public/images/<name>.svg diagrams/<name>.drawio
```

`xvfb-run` is only needed on a headless machine; with a graphical session use
`drawio -x -f svg -o ...` directly.
