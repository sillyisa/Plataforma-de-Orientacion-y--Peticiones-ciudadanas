# Bitácora Clase 52

## Datos

Nombre:Isabela Castilla Berrío.
Fecha:3/07/2026
Clase: 52
Rama GitHub: clase-52-dashboard-seguimiento

## Comunicaciones

¿Qué tarjeta se trabajó en ClickUp?
HU-09 - Crear dashboard de seguimiento
¿Cuál es la diferencia entre ClickUp y el dashboard?
La diferencia está en la función. ClickUp muestra los avances de un proyecto y las tareas del equipo, el Dashboard es una pantalla que ayuda a gestionar las solicitudes ciudadanas dentro de una plataforma.
¿Qué evidencia demuestra que el dashboard funciona?
Se muestran correctamente los estados y datos de las peticiones.
## Jurídico

¿Qué estados puede tener una petición?
Puede tener: borrador_generado, pendiente_revisión, requiere_ajuste, revisado, listo_para_enviarlo, enviado, cerrado.
¿Por qué un borrador no debe tratarse como documento final?
Porque aún puede contener información o datos inccesarios o sensibles que pueden perjudicar la seguridad de la persona.
¿Qué información no debe mostrarse en el dashboard?
No debe mostarse información sensible como tokens, claves, archivo .env.
## Tecnología

¿Qué archivos se crearon?
src/services/peticiones.service.js
src/routes/dashboard.routes.js
public/dashboard.html
public/js/dashboard.js
README-clase52.md
BITACORA-CLASE52.md
¿Qué ruta protegida se creó?
/peticiones
¿Qué datos se muestran en modo mock?
{
  "ok": true,
  "modo": "mock",
  "total": 3,
  "peticiones": [
    {
      "id": 1,
      "fecha": "2026-06-08",
      "entidad": "Entidad pública de ejemplo",
      "asunto": "Solicitud de información pública",
      "tipoPeticion": "informacion_publica",
      "estado": "pendiente_revision",
      "linkDocumento": null,
      "observaciones": "Documento pendiente de generación en Google Docs."
    }
  ]
}
¿Qué prueba se hizo con login?
curl http://localhost:3000/api/dashboard/peticiones \
  -H "Authorization: Bearer token-practica-3-admin"
¿Qué prueba se hizo sin login?
curl http://localhost:3000/api/dashboard/peticiones
## Debate en clase

Respuesta personal a la pregunta debatida:
Ayuda porque es una herramienta de seguimiento y trazabilidad de peticiones especializada, ese decir, por medio de ella podemos vigilar los procesos, documentarlos, evita que un documento incompleto sea usado antes de tiempo. Permitiendo que las solicitudes no se pierdan más tengan una respuesta, evitando exponer datos personales.
## Evidencia

Commit realizado:
Clase 52 agrega dashboard basico de seguimiento
Estado final de la tarjeta ClickUp:
EN PROGRESO.
Observaciones: