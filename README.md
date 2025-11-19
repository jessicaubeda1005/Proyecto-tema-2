# Proyecto: Desarrollo de una aplicación web para gestionar reservas en un pequeño centro deportivo.

## 1. Conversación simulada:
Cliente: “Tengo un centro deportivo pequeño, y quiero que mis clientes puedan reservar pistas sin tener que llamarme. Me gustaría que la aplicación permitiera ver las pistas disponibles, reservar horario y que yo pueda ver todas las reservas del día. También quiero que solo mis empleados puedan acceder al panel de administración.”

Yo: “Perfecto. Entonces necesitaremos una aplicación web con dos partes: una para tus clientes, sencilla y visual, y otra para ti y tus empleados. ¿Quieres que la reserva se confirme por correo?”

Cliente: “Sí, si es posible. Y sería genial si en el futuro pudiera añadir pagos online.”

## 2. Metodología elegida y justificación
Metodología elegida: SCRUM (Ágil).

### Justificación:

El proyecto puede evolucionar con nuevas funcionalidades (pagos, notificaciones, etc.).

El cliente quiere resultados visibles en poco tiempo.

Permite entregar versiones funcionales de forma frecuente.

Es ideal para trabajo individual o en grupo pequeño (1–4 personas).

Favorece reuniones cortas y control del progreso.

## 3. Etapas del ciclo de vida del proyecto según SCRUM
SCRUM organiza el trabajo en sprints (iteraciones cortas de 1–2 semanas).

### Roles del proyecto

(Adaptados si es un grupo pequeño o trabajo individual)

### Product Owner: Representa al cliente. Define qué se hace y prioriza el backlog.

### Scrum Master: Asegura que se sigue SCRUM correctamente.

### Development Team: Desarrolla el proyecto.

Si trabajas solo:

Una persona asumirá los tres roles. Si sois varios:

Reparto sugerido:

PO: 1 persona

SM: 1 persona

Dev Team: todos

## Etapas y reuniones SCRUM

### Product Backlog
Lista completa de requisitos del proyecto.

### Sprint Planning
Reunión para elegir qué tareas del backlog se harán en el próximo sprint.

### Sprint
Desarrollo (1–2 semanas). Incluye:

### Diseño

### Implementación

### Pruebas

### Documentación

### Daily Scrum
Reunión diaria de 10–15 minutos:

Qué hice ayer

Qué haré hoy

Qué problemas tengo

(Si trabajas solo, basta con anotaciones personales.)

### Sprint Review
Entrega de la funcionalidad al cliente.

### Sprint Retrospective
Evaluación del sprint para mejorar el siguiente.

### Incremento
Versión funcional del producto que crece en cada sprint.

## 4. Requisitos funcionales y no funcionales
### Requisitos funcionales (RF)

RF1. El usuario podrá ver el calendario de disponibilidad de pistas. RF2. El usuario podrá registrarse e iniciar sesión. RF3. El usuario podrá realizar una reserva indicando pista, día y hora. RF4. El sistema enviará un correo de confirmación. RF5. El administrador podrá gestionar pistas (crear, editar, eliminar). RF6. El administrador podrá ver todas las reservas del día. RF7. El administrador podrá cancelar reservas. RF8. El sistema evitará reservas duplicadas en el mismo horario.

### Requisitos no funcionales (RNF)

RNF1. La aplicación debe ser accesible desde móvil y ordenador (responsive). RNF2. El tiempo de respuesta debe ser inferior a 2 segundos por operación. RNF3. La base de datos debe permitir al menos 5.000 registros de reservas. RNF4. El acceso al panel de administración debe estar protegido con roles. RNF5. El sistema debe ser seguro frente a inyección SQL y XSS. RNF6. El proyecto debe estar versionado con Git.

## 5. Herramientas necesarias
### Fase de análisis y diseño

#### Herramientas de documentación:

Markdown (para el README)

Draw.io / diagrams.net (diagramas UML)

### Fase de desarrollo

IDE: Visual Studio Code

Lenguaje de programación:

Backend: JavaScript (Node.js + Express), o Python (Django/Flask)

Frontend: HTML, CSS, JavaScript

Base de datos: MySQL / SQLite / PostgreSQL

### Fase de pruebas

Herramientas: Jest (si usas Node.js) Postman (pruebas de APIs) Control de versiones Git + GitHub Uso de ramas: main (estable) dev (desarrollo) feature/* (nuevas funcionalidades) Fase de despliegue Plataforma sugerida: Render, Railway, GitHub Pages (solo frontend)

## 6. Resumen de cómo se llevará a cabo el proyecto
Creación del repositorio y documentación inicial (este documento).

Reunión con el cliente → definición del Product Backlog.

Sprint Planning: seleccionar qué requisitos se desarrollarán primero.

Desarrollo iterativo por sprints: Sprint 1: estructura básica, login, base de datos. Sprint 2: reservas y calendario. Sprint 3: panel de administración. Sprint 4: correos y mejoras visuales. Daily (o notas personales) para controlar el progreso. Sprint Review tras cada iteración para mostrar avances al cliente. Sprint Retrospective para mejorar el siguiente sprint. Despliegue del producto final en servidor. Entrega y documentación final.
