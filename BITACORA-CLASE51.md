# Bitácora Clase 51

## Datos

Nombre:Isabela Castilla Berrío
Fecha:2/07/2026
Clase: 51
Rama GitHub: clase-51-login-roles

## Comunicaciones

¿Qué tarjeta se trabajó en ClickUp?
HU-08 - Crear login simple
¿Qué significa iniciar una nueva iteración Scrumban?
Significa que se comienza un nuevo período de trabajo en donde los miembros del equipo organiza que tareas va a realizar.
¿Qué roles tendrá el sistema?
Ciudadano, revisor, admin.
## Jurídico

¿Por qué es importante controlar el acceso?
Es importante porque nos ayuda a proteger la información limitando los permisos de edición, para que así no ocurra errores y al mismo tiempo se asignen responsabilidades.
¿Qué diferencia hay entre ruta pública y ruta protegida?

¿Qué límites tiene este login de práctica?
Las personas tienen distintos permisos.
## Tecnología

¿Qué archivos se crearon?
src/data/users.json
src/routes/auth.routes.js
src/middleware/auth.middleware.js
public/login.html
public/js/login.js
public/zona-protegida.html
public/js/zona-protegida.js
README-clase51.md
BITACORA-CLASE51.md
¿Qué usuarios de práctica existen?
Ciudadano, revisor, admin.
¿Qué ruta valida credenciales?
/zona-protegida
¿Qué prueba se hizo con credenciales correctas?
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "123456"
  }'
¿Qué prueba se hizo con credenciales incorrectas?
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@example.com",
    "password": "incorrecta"
  }'
## Debate en clase

Respuesta personal a la pregunta debatida:
Necesita de rutas protegidas y roles aun estando en fase de practica para que así simulemos como sería la pagina en un estado final, para que nos protega de cometer futuros errores y fomentar la responsabilidad entre los miembros détras de la plataforma.
## Evidencia

Commit realizado:
Clase 51 agrega login simple y roles de practica
Estado final de la tarjeta ClickUp:
EN PROGRESO.
Observaciones: