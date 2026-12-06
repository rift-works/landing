<!-- RW-T-01 -->
# Plantillas de documentos comerciales

**RiftWorks v2 · `brand/v2/templates/`**

Plantillas HTML autocontenidas listas para exportar a PDF tamaño Carta (`8.5in × 11in`), construidas sobre el sistema visual ([03-visual-system-es.md](../03-visual-system-es.md)) y las reglas de voz ([02-voice-and-messaging-es.md](../02-voice-and-messaging-es.md)) de RiftWorks v2.

## Plantillas disponibles

- **`retainer-proposal-es.html`**: propuesta económica de desarrollo continuo (retainer mensual, 5 páginas Carta) con resumen ejecutivo, unidades cubiertas, pilares de servicio, backlog inicial, metodología, hoja de ruta a 6 meses, 3 modalidades de inversión, política de horas y hoja de aceptación/firmas.

## Uso

1. Copiar la plantilla a una carpeta local fuera del historial del repositorio (no subir datos confidenciales de clientes a git).
2. Reemplazar los marcadores enmascarados (`RW-P-2026-000`, `00 · 00 · 2026`, `USD 0,000`, `[Nombre del Cliente]`, etc.) por cifras y datos reales verificados.
3. Exportar a PDF desde el navegador (`Imprimir` -> `Guardar como PDF`, tamaño `Carta`, márgenes `Ninguno`, activar gráficos de fondo) o con Chrome headless:

```bash
google-chrome-stable --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=propuesta-cliente.pdf \
  file:///ruta/absoluta/propuesta-cliente.html
```
