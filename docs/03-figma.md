# 03. Prototipo de Figma

- **Enlace al archivo de Figma** (con permiso de vista): https://www.figma.com/make/oW2j8S9rtYNiQRghl9B37W/App-Universitaria-UDLA?t=W2YOHBCQVJETJOj0-1
- **Flujo principal** (en orden): Inicio → Menú → Horario y tareas → Detalle de clase → Ubicación de clase y ruta → Rastreador de bus

## Pantallas

### Pantalla 1: Menú principal (colapsado)
![Menú inicial](figma/Menu1.png)

- **Para qué sirve:** Agrupar los módulos de la app en categorías sin saturar la navegación principal.
- **Textos exactos:** "Menú", "ACADÉMICO", "Cálculo de progreso", "Evaluación docente", "Mi carrera", "VIDA UNIVERSITARIA", "Eventos", "Clubs", "Beneficios UDLA", "TRÁMITES Y SERVICIOS", "Solicitud estudiante", "Reservas", "Tutorías", "MOVILIDAD Y CAMPUS".
- **Qué pasa al tocar cada botón:** Despliega las secciones colapsadas o abre el módulo seleccionado; la barra inferior lleva a Inicio, Acceso QR, Menú, Perfil y Alertas.

### Pantalla 2: Menú expandido (con Consulta de notas)
![Menú expandido con notas](figma/Menu2.png)

- **Para qué sirve:** Mostrar el acceso directo a calificaciones y calendario académico dentro de Académico.
- **Textos exactos:** "Menú", "ACADÉMICO", "Cálculo de progreso", "Evaluación docente", "Mi carrera", "Calendario académico", "Consulta de notas", "Eventos", "Clubs", "Beneficios UDLA".
- **Qué pasa al tocar cada botón:** Abre la vista de consulta de notas/PGA o el calendario académico; mantiene los mismos accesos inferiores.

### Pantalla 3: Horario y tareas
![Horario y tareas](figma/horario-tareas.png)

- **Para qué sirve:** Consultar la clase programada del día, el aula y la modalidad.
- **Textos exactos:** "Inicio", "Horario y tareas", "Noviembre", "Horario", "Tareas", "Cronograma", "D-PROGRAMACION II", "09:10 11:15", "UPO|106", "BERNARDA SANDOVAL", "Presencial".
- **Qué pasa al tocar cada botón:** Cambia entre las pestañas Horario, Tareas y Cronograma o desplaza el día en el calendario.

### Pantalla 4: Tareas y seguimiento
![Tareas pendientes](figma/tareas.png)

- **Para qué sirve:** Revisar entregas urgentes, pendientes y el porcentaje de avance diario.
- **Textos exactos:** "Tareas", "Cronograma", "75% Del Día", "Por Hacer:", "Trabajo Grupal – Vida001", "Entrega: HOY", "Pendientes:", "Taller #1 – Cálculo I", "Investigación bytes – Algoritmos", "Invs. Jerarquias – Int.Software", "+ Tarea Nueva".
- **Qué pasa al tocar cada botón:** Abre el detalle de cada entrega o el formulario para crear una tarea guardada en `localStorage`.

### Pantalla 5: Cronograma semanal
![Cronograma semanal](figma/cronograma.png)

- **Para qué sirve:** Visualizar bloques de estudio, talleres y avisos distribuidos en la semana.
- **Textos exactos:** "Tareas", "Cronograma", "75% Del Día", "Seguimiento Semanal", "17 oct, 2026", "Taller #1", "Aviso tempr.", "Invs.", "+ Tarea Nueva".
- **Qué pasa al tocar cada botón:** Alterna con Tareas o abre la creación de una nueva tarea.

### Pantalla 6: Detalle de asignatura y faltas
![Programación de clase](figma/Clase.png)

- **Para qué sirve:** Mostrar las sesiones restantes, la advertencia del límite de faltas y los accesos del curso.
- **Textos exactos:** "PROGRAMACIÓN", "36 sesiones restantes de 48", "Recuerda que si superas el 20% de faltas en una materia no podrás acceder al examen de recuperación.", "D-PROBABILIDADES Y ESTADISTICA", "13,64%", "Compañeros", "Aula Virtual".
- **Qué pasa al tocar cada botón:** Abre la lista de compañeros del curso o redirige al aula virtual.

### Pantalla 7: Compañeros de curso
![Compañeros de curso](figma/compañeros.jpg)

- **Para qué sirve:** Consultar los correos institucionales del docente y compañeros y abrir contacto en Teams.
- **Textos exactos:** "D-PROGRAMACION II", "Docente", "Buscar", "Estudiantes".
- **Qué pasa al tocar cada botón:** Filtra por nombre en el buscador o abre el chat/contacto en Microsoft Teams.

### Pantalla 8: Ubicación de clase y ruta
![Ubicación de clase y ruta](figma/ubicacion-clase.png)

- **Para qué sirve:** Guiar al estudiante hasta aulas en subsuelos con advertencias de acceso y tiempo estimado.
- **Textos exactos:** "Ubicación de Clase y Ruta", "Información de la Clase", "Materia: Química Orgánica II (14:00 - 15:30)", "Destino: Aula -320 (Subsuelo 3)", "Estado: Comienza en 45 minutos", "Guía de Ruta", "Tiempo estimado de llegada: 4 minutos.".
- **Qué pasa al tocar cada botón:** Vuelve a la pantalla anterior o cambia de sección desde la barra inferior.

### Pantalla 9: Rastreador de bus
![Rastreador de bus](figma/bus.jpg)

- **Para qué sirve:** Consultar la ruta activa del bus intercampus y el tiempo estimado de llegada.
- **Textos exactos:** "Rastreador de Bus", "Ruta bus a granados", "Llegando en 5 min", "Estacionamiento de busetas en universidad".
- **Qué pasa al tocar cada botón:** Cambia entre Inicio, Acceso QR, Menú, Perfil y Alertas en la barra inferior.

## Cambios del P2 respecto a la interfaz original

| Cambio | Dato que lo justifica (con su n) | Pantalla |
|---|---|---|
| Inclusión de **Consulta de notas** y **Calendario académico** en el menú | Entrevista E1 (no se podían ver notas) y requerimiento del módulo Académico | `figma/Menu2.png` |
| Separación de **Tareas** y **Cronograma** con porcentaje diario | Encuesta deberes (n=35): 54,3% en 2 clics y 97,1% sin sobrecarga mental | `figma/tareas.png` y `figma/cronograma.png` |
| Guía explícita a subsuelos con advertencia de escaleras | Diagnóstico interno de ubicación de aulas/subsuelos y flujo de clase | `figma/ubicacion-clase.png` |
| Seguimiento de bus con ETA visible en mapa | Diagnóstico de rutas intercampus y prueba de prototipo (n=2): 12,0 s promedio | `figma/bus.jpg` |
```[cite: 4, 11, 25, 38, 39, 43, 52, 53, 54, 55, 56, 57, 58, 60, 61]

Recuerda que en `docs/figma/` conviene mantener los nombres en minúsculas y sin espacios (`horario-tareas.png` y `ubicacion-clase.png`) para que las rutas funcionen bien en GitHub.
