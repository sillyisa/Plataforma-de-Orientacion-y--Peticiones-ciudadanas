# Clase 55 - Cierre del módulo: exportación Word y evidencias finales

## Objetivo

Cerrar el módulo con una demo completa de la plataforma, integrando la exportación de borradores en formato Word y dejando evidencia final para la entrega del proyecto.

## Temas trabajados

- Cierre del flujo completo de la plataforma.
- Generación de borrador editable para la petición ciudadana.
- Exportación del documento en formato Word `.docx`.
- Preparación de evidencia final para mostrar el proyecto.
- Seguridad y buenas prácticas en el manejo de información.

## Tarjeta ClickUp

- HU-12 - Crear README final, demo, exportación Word y evidencia del proyecto.

## Evidencias entregadas

- Demo funcional de la plataforma.
- README final del proyecto.
- Documento editable preparado para revisión.
- Exportación en Word para descarga.
- Evidencia de uso del flujo completo desde la interfaz hasta la descarga.

## Funcionalidades destacadas

- Login con usuarios de práctica.
- Formulario de derecho de petición.
- Orientación sobre rutas territoriales.
- Dashboard de seguimiento de peticiones.
- Preparación de documento editable.
- Descarga de Word `.docx`.
- Notificación Telegram sin exponer datos sensibles.

## Archivos principales relacionados

- [public/peticion.html](public/peticion.html)
- [public/js/peticion.js](public/js/peticion.js)
- [src/services/documento.service.js](src/services/documento.service.js)
- [src/services/word.service.js](src/services/word.service.js)
- [src/routes/documentos.routes.js](src/routes/documentos.routes.js)
- [docs/preparacion-google-docs-word.md](docs/preparacion-google-docs-word.md)
- [docs/documento-editable-google-docs-word.md](docs/documento-editable-google-docs-word.md)

## Instalación y ejecución

```bash
npm install
npm start
```

## Prueba rápida

- Ingresar con un usuario de prueba.
- Crear una petición desde la interfaz.
- Revisar el borrador generado.
- Descargar el documento en formato Word.

## Advertencia

Esta plataforma es pedagógica. No debe usarse con datos reales ni para radicar documentos de forma oficial. El Word generado debe entenderse como un borrador editable y revisable antes de enviarlo a una entidad.
