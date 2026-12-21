# 03. Prototipo Interactivo (HTML y Figma)

- **Prototipos interactivos en HTML** (carpeta `prototypes/`):
  - [Prototipo Unificado Base](prototypes/app_udla_unificada%20(5).html) — Portal estudiantil con 14 pantallas, horarios, asistencia QR/código, tareas, reservas 3 en 1, evaluación docente, eventos/clubs, ubicación y bus en vivo.
  - [Prototipo Barra Inferior y Tareas](prototypes/barrainferior-tareas.html) — Navegación persistente, panel desplegable en Inicio, menú de clase, compañeros, Aula Virtual, tareas, cronograma y notificaciones.
  - [Prototipo Integral Encuesta](prototypes/union%20encuesta.html) — Flujo completo con tutorías (Docente y AAA), reserva de canchas, clubs, eventos, ubicación, rastreador de bus y asistencia QR/código.
- **Ejecución local:** Abre cualquiera de los archivos `.html` directamente en un navegador (Google Chrome, Edge, etc.).
- **Enlace al archivo de Figma** (respaldo visual, con permiso de vista): https://www.figma.com/make/oW2j8S9rtYNiQRghl9B37W/App-Universitaria-UDLA?t=W2YOHBCQVJETJOj0-1
- **Flujo principal** (en orden): Inicio → Menú → Horario y tareas → Detalle de clase → Ubicación de clase y ruta → Rastreador de bus
```[cite: 2, 3, 4, 5]

*(Dejé `%20` en los espacios de los nombres de archivo para que los enlaces funcionen sin romperse en GitHub.)*

El resto del archivo (`## Pantallas` con tus 52 capturas y la tabla `## Cambios del P2 respecto a la interfaz original`) **déjalo exactamente igual**[cite: 2].

<FollowUp label="¿Quieres que agregue también una tabla rápida comparando qué pantallas cubre cada HTML?" query="Agrega una tabla compacta comparando qué pantallas y módulos incluye cada uno de los tres archivos HTML para ponerla en 03-figma.md."/>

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

### Pantalla 10: Inicio con accesos rápidos
![Inicio con accesos rápidos](figma/Inicio-2.png)

- **Para qué sirve:** Mostrar el acceso rápido a la asignatura activa, registro de asistencia y horario desde la portada.
- **Textos exactos:** "MIRA DE NUEVO", "Programación II", "Registrar asistencia", "Horario".
- **Qué pasa al tocar cada botón:** Abre el flujo de asistencia o el horario del día; la barra inferior navega a Inicio, Acceso QR, Menú, Perfil y Alertas.

### Pantalla 11: Registro de asistencia (QR y código manual)
![Registro de asistencia](figma/Asistencia.png)

- **Para qué sirve:** Ofrecer escaneo de QR o entrada manual de 6 dígitos para registrar asistencia en clase.
- **Textos exactos:** "Escanear código QR", "Escanea el QR del aula para registrar tu asistencia automáticamente", "Ingresar código manualmente", "Introduce el código de 6 dígitos", "Registrar asistencia".
- **Qué pasa al tocar cada botón:** Activa la cámara para escanear o valida el código numérico ingresado.

### Pantalla 12: Modal de ingreso de código de asistencia
![Modal ingreso de código](figma/Asistencia_codigo.png)

- **Para qué sirve:** Permitir escribir el código numérico entregado por el docente en un diálogo modal.
- **Textos exactos:** "Ingrese el código", "Escribe el código numérico proporcionado por tu docente en el aula.", "Ej. 482910", "Cancelar", "Confirmar".
- **Qué pasa al tocar cada botón:** Cierra el modal sin guardar ("Cancelar") o envía el código para registrar asistencia ("Confirmar").

### Pantalla 13: Asistencia confirmada
![Asistencia confirmada](figma/Asistencia_codigo_2.png)

- **Para qué sirve:** Confirmar visualmente que el código de asistencia fue verificado y guardado.
- **Textos exactos:** "Acceso QR", "Ingresar código", "Escanear código QR", "Ingresar código manualmente", "254678", "Registrar asistencia", "Asistencia registrada", "Código 254678 verificado • Hoy, 02:37 a. m.", "Asistencia confirmada (254678)".
- **Qué pasa al tocar cada botón:** Permite reabrir el modal de código, escanear otro QR o cambiar de pestaña en la barra inferior.

### Pantalla 14: Eventos universitarios
![Eventos universitarios](figma/Eventos.jpg)

- **Para qué sirve:** Listar actividades, talleres y conferencias con fecha y auditorio.
- **Textos exactos:** "Nombre: Taller de Liderazgo", "Fecha: Viernes, 27 de Octubre", "Lugar: Auditorio 1", "Nombre: Feria de Emprendimiento", "Fecha: Miércoles, 25 de Octubre", "Lugar: Auditorio 1", "Nombre: Conferencia Magistral - IA", "Fecha: Jueves, 26 de Octubre", "Lugar: Auditorio Principal".
- **Qué pasa al tocar cada botón:** Abre el detalle del evento o permite agregar/consultar información en la vista.

### Pantalla 15: Clubes estudiantiles
![Clubes estudiantiles](figma/Clubs.jpg)

- **Para qué sirve:** Gestionar inscripciones a clubes y bloquear opciones con cruce de horario.
- **Textos exactos:** "Club de Lectura", "Cancelar inscripción", "Club de Fútbol", "Inscribirse", "Club de Debate", "Inscribirse", "Club de Música", "Martes (CONFLICTO)", "No compatible por horario".
- **Qué pasa al tocar cada botón:** Cancela o registra inscripción en clubes disponibles; el botón en conflicto queda deshabilitado.

### Pantalla 16: Menú de reservas del campus
![Menú de reservas](figma/menu_reservas.png)

- **Para qué sirve:** Centralizar la reserva de canchas deportivas, salas de estudio y citas médicas.
- **Textos exactos:** "Reservas", "SERVICIOS DEL CAMPUS", "¿Qué deseas reservar hoy?", "CANCHAS DEPORTIVAS", "Reservar cancha", "SALAS DE ESTUDIO", "Reservar sala", "CITAS MÉDICAS", "Agendar cita".
- **Qué pasa al tocar cada botón:** Abre el formulario correspondiente a canchas, salas o citas médicas.

### Pantalla 17: Reservar cancha (selección y fecha)
![Reservar cancha paso 1](figma/reserva_cancha_1.png)

- **Para qué sirve:** Elegir la cancha, fecha en calendario, intervalo horario y cantidad de personas.
- **Textos exactos:** "RESERVAR CANCHA", "Espacios Deportivos Universitarios", "Seleccionar cancha", "Noviembre 2026", "02:00 - 03:00", "INTERVALO", "Número de personas", "10".
- **Qué pasa al tocar cada botón:** Cambia mes/día, ajusta hora o cantidad de asistentes, o regresa con la flecha superior.

### Pantalla 18: Reservar cancha (motivo y confirmación)
![Reservar cancha paso 2](figma/reserva_cancha_2.png)

- **Para qué sirve:** Completar el motivo de la reserva y confirmar la solicitud de cancha.
- **Textos exactos:** "02:00 - 03:00", "INTERVALO", "Número de personas", "10", "Motivo de la reserva", "Reservar cancha".
- **Qué pasa al tocar cada botón:** Guarda la reserva en el flujo/estado local y muestra confirmación (revisar el bug del botón rojo persistente detectado en pruebas).

### Pantalla 19: Beneficios UDLA
![Beneficios UDLA](figma/beneficios_2.png)

- **Para qué sirve:** Buscar convenios, descuentos y categorías de beneficios estudiantiles.
- **Textos exactos:** "Beneficios UDLA", "Buscar convenio, marca o categoría...", "EMPRESAS MÁS VISITADAS", "McDonald's", "15% DCTO", "Cinemark", "Entradas $3.50", "CATEGORÍAS DE BENEFICIOS", "Gastronomía", "Educación", "Tu comunidad, más beneficios", "Ver beneficio".
- **Qué pasa al tocar cada botón:** Filtra convenios o abre el detalle del descuento seleccionado.

### Pantalla 20: Calendario académico (agosto – octubre 2026)
![Calendario académico 1](figma/calendario.jpg)

- **Para qué sirve:** Consultar fechas clave del período 2027-10 (progresos, feriados, matrículas y evaluaciones) junto con la leyenda de colores.
- **Textos exactos:** "08 AGOSTO", "09 SEPTIEMBRE", "10 OCTUBRE", "2026", "CALENDARIO ACADÉMICO 2027-10", "MAPA DE COLORES".
- **Qué pasa al tocar cada botón:** Permite desplazarse entre meses del calendario institucional.

### Pantalla 21: Calendario académico (octubre – diciembre 2026)
![Calendario académico 2](figma/calendario_2.png)

- **Para qué sirve:** Revisar retroalimentación de progresos, feriados (Difuntos, Fundación de Quito) y cierre/asentamiento de notas.
- **Textos exactos:** "10 OCTUBRE", "11 NOVIEMBRE", "12 DICIEMBRE", "2026", "CALENDARIO ACADÉMICO 2027-10", "MAPA DE COLORES".
- **Qué pasa al tocar cada botón:** Permite avanzar o retroceder por los meses del semestre.

### Pantalla 22: Malla curricular y avance académico
![Malla curricular](figma/Malla_curicular.png)

- **Para qué sirve:** Visualizar las asignaturas por semestre y el avance del plan de estudios.
- **Textos exactos:** "Malla Curricular", "Avance Académico", "Semestre No 1", "APRENDIZ ESTRATEGIC Y LIDERAZGO", "MATEMATICAS DISCRETAS I", "CALCULO I", "ALGORITMOS", "INT. INGENIERIA DE SOFTWARE", "COMUNICACION EFECTIVA", "Semestre No 2", "Actualizado el 29/07/2026".
- **Qué pasa al tocar cada botón:** Desplaza horizontalmente entre semestres o regresa con la flecha superior.

### Pantalla 23: Prácticas preprofesionales (inicio)
![Prácticas preprofesionales](figma/registro_empresas.png)

- **Para qué sirve:** Iniciar el registro de una empresa para prácticas preprofesionales.
- **Textos exactos:** "Prácticas Preprofesionales", "Registrar empresa", "Agregar Empresa", "Actualizado el 22/11/2026".
- **Qué pasa al tocar cada botón:** Abre el formulario de registro de empresa ("Agregar Empresa") o navega por la barra inferior.

### Pantalla 24: Formulario de registro de empresa (parte 1)
![Registro de empresa 1](figma/registro_empresas_2.png)

- **Para qué sirve:** Capturar datos generales de la empresa y del responsable de contacto.
- **Textos exactos:** "Registrar empresa", "Formulario de registro", "*Campos obligatorios", "Nombre de la empresa*", "RUC*", "País*", "Provincia*", "Teléfono*", "Dirección*", "Area de trabajo*", "Persona encargada:", "Nombre y Apellido*", "Cargo*", "Teléfono de contacto*".
- **Qué pasa al tocar cada botón:** Permite completar campos obligatorios y continuar desplazándose por el formulario.

### Pantalla 25: Formulario de registro de empresa (parte 2 y adjunto)
![Registro de empresa 2](figma/registro_empresas_3.png)

- **Para qué sirve:** Completar datos de contacto, adjuntar un PDF opcional y enviar la solicitud de empresa.
- **Textos exactos:** "Registrar empresa", "Dirección*", "Autocompletar", "Persona encargada:", "Nombre y Apellido*", "Cargo*", "Teléfono de contacto*", "Correo electrónico*", "En este espacio puedes cargar un archivo PDF adjunto (opcional) donde podrás colocar información relevante que solicite tu coordinador.", "Archivo", "Enviar".
- **Qué pasa al tocar cada botón:** Aplica autocompletar, adjunta un archivo PDF ("Archivo") o envía el registro ("Enviar").

### Pantalla 26: Beneficios UDLA (convenios gastronómicos)
![Beneficios UDLA 2](figma/beneficios.png)

- **Para qué sirve:** Explorar convenios destacados adicionales (Kobe, KFC) y categorías de descuentos.
- **Textos exactos:** "Beneficios UDLA", "Buscar convenio, marca o categoría...", "EMPRESAS MÁS VISITADAS", "Kobe", "Sushi & Teppanyaki", "20% DCTO", "KFC", "Comida rápida", "2×1 en Combos", "CATEGORÍAS DE BENEFICIOS", "Gastronomía", "Educación", "Tu comunidad, más beneficios", "Ver beneficio".
- **Qué pasa al tocar cada botón:** Filtra convenios o abre el detalle de descuento de la marca seleccionada.

### Pantalla 27: Solicitudes estudiantiles
![Solicitudes académicas](figma/Solicitudes_academicas.png)

- **Para qué sirve:** Acceder a los trámites de confirmación de pagos y convalidación de idiomas.
- **Textos exactos:** "Menú", "Solicitudes estudiantes", "Confirmación de pagos", "Convalidación de idiomas".
- **Qué pasa al tocar cada botón:** Abre el módulo de confirmación de pagos o el de convalidación de idiomas.

### Pantalla 28: Confirmación de pago
![Confirmación de pago](figma/confirmacion_de_pagos.png)

- **Para qué sirve:** Iniciar o consultar una solicitud de confirmación de pago (vista base/en construcción).
- **Textos exactos:** "Confirmación de Pago", "Nueva solicitud".
- **Qué pasa al tocar cada botón:** Inicia una nueva solicitud de confirmación de pago o vuelve atrás.

### Pantalla 29: Convalidación de idiomas
![Convalidación de idiomas](figma/convalidacion_de_idiomas.png)

- **Para qué sirve:** Iniciar o consultar una solicitud de convalidación de idiomas (vista base/en construcción).
- **Textos exactos:** "Convalidación de Idiomas", "Nueva solicitud".
- **Qué pasa al tocar cada botón:** Inicia una nueva solicitud de convalidación de idiomas o vuelve atrás.

### Pantalla 30: Mi Carrera (accesos principales)
![Mi Carrera](figma/mi_carrera.png)

- **Para qué sirve:** Acceder directamente a la malla curricular y al módulo de prácticas preprofesionales.
- **Textos exactos:** "Mi Carrera", "Malla Curricular", "Prácticas pre profesoionales".
- **Qué pasa al tocar cada botón:** Abre la malla curricular o el menú de prácticas preprofesionales; la barra inferior navega entre Inicio, Acceso QR, Menú, Perfil y Alertas.

### Pantalla 31: Prácticas Preprofesionales (preaprobación)
![Prácticas Preprofesionales](figma/Practicas.png)

- **Para qué sirve:** Mostrar el acceso informativo a la preaprobación de prácticas profesionales.
- **Textos exactos:** "Mi Carrera", "Prácticas Preprofesionales", "Registra tus prácticas profesionales", "Preaprobación de prácticas".
- **Qué pasa al tocar cada botón:** Muestra información de preaprobación o permite volver con la flecha superior.

### Pantalla 32: Seguro Estudiantil (resumen y coberturas)
![Seguro Estudiantil - Coberturas](figma/seguro.png)

- **Para qué sirve:** Consultar el estado de la póliza estudiantil y los montos asegurados por accidente.
- **Textos exactos:** "Seguro Estudiantil", "SOS 24/7", "Resumen de la Póliza", "Activa", "DP Seguros Broker • Zurich Seguros", "Vigencia y Uso:", "24/7 • 365 días", "Solo Accidentes", "Beneficios", "¿Qué Hacer?", "Reembolso", "Contactos", "Ver Todo", "Coberturas por Accidente", "MUERTE ACCIDENTAL", "$5,000.00", "DESMEMBRACIÓN ACCIDENTAL", "INCAPACIDAD TOTAL Y PERMANENTE", "GASTOS MÉDICOS POR ACCIDENTE", "$2,000.00", "GASTOS DENTALES POR ACCIDENTE", "$1,000.00", "RENTA DIARIA HOSPITALARIA", "$50.00 / día".
- **Qué pasa al tocar cada botón:** Cambia entre las pestañas de la póliza o activa la línea de emergencia SOS 24/7.

### Pantalla 33: Seguro Estudiantil (coberturas adicionales y beneficios)
![Seguro Estudiantil - Beneficios adicionales](figma/seguro-2.png)

- **Para qué sirve:** Detallar asistencia en viajes y beneficios sin costo extra incluidos en la póliza.
- **Textos exactos:** "ASISTENCIA EN VIAJES", "$15,000.00", "Beneficios Adicionales", "Sin costo extra", "PLAN DENTAL", "DP Seguros", "TELEMEDICINA", "Incluida", "BENEFICIO EXTRA", "Póliza UDLA".
- **Qué pasa al tocar cada botón:** Permite revisar coberturas adicionales o cambiar de pestaña en la barra inferior.

### Pantalla 34: Seguro Estudiantil (qué hacer en caso de accidente)
![Seguro Estudiantil - Qué hacer](figma/seguro-3.png)

- **Para qué sirve:** Guiar en 5 pasos la atención médica, autorización y copago de deducible ante un accidente.
- **Textos exactos:** "¿Qué Hacer en Caso de Accidente?", "5 Pasos", "1 Llamar a la central de asistencia", "Llamar 02-2973130", "2 Acudir al hospital de la red más cercano", "Ingresar / Red", "3 Identificar tu póliza estudiantil", "4 Autorización hospitalaria", "5 Copago de deducible", "Deducible de $60.00".
- **Qué pasa al tocar cada botón:** Inicia la llamada a la central o abre la red de hospitales afiliados.

### Pantalla 35: Seguro Estudiantil (procedimiento de reembolso)
![Seguro Estudiantil - Reembolso](figma/seguro-4.png)

- **Para qué sirve:** Listar los documentos requeridos y enviar una solicitud de reembolso médico.
- **Textos exactos:** "Reembolso", "Procedimiento de Reembolso", "Documentos", "Factura original de honorarios médicos.", "Órdenes de laboratorio, resultados y facturas.", "Facturas originales de farmacia con órdenes médicas.", "En caso de fracturas, placas de rayos X.", "Entregar en Servicios Estudiantiles UDLA.", "Enviar reembolso".
- **Qué pasa al tocar cada botón:** Abre el flujo para enviar reembolso o navega a otra sección de la póliza.

### Pantalla 36: Seguro Estudiantil (exclusiones de la póliza)
![Seguro Estudiantil - Exclusiones](figma/seguro-5.png)

- **Para qué sirve:** Informar con claridad qué eventos y atenciones no están cubiertos por el seguro.
- **Textos exactos:** "Exclusiones de la Póliza", "No cubierto", "Cirugías no relacionadas con accidentes.", "Intento de suicidio.", "Enfermedades preexistentes o lesiones relacionadas.", "Accidentes en conmociones civiles o motines.", "Uso de aeronaves no comerciales.".
- **Qué pasa al tocar cada botón:** Permite volver a la vista anterior o cambiar de pestaña en la barra inferior.

### Pantalla 37: Seguro Estudiantil (contactos de emergencia)
![Seguro Estudiantil - Contactos](figma/seguro-6.png)

- **Para qué sirve:** Concentrar teléfonos, WhatsApp y sitio oficial de asistencia del seguro.
- **Textos exactos:** "Contactos", "Central de Asistencia (Emergencias 24/7)", "02-2973130", "Teléfono Asesor DP Seguros", "+593 999 946 047", "Whatsapp • ¿Cómo puedo ayudarte?", "Sitio web oficial", "https://www.dpseguros.com.ec/".
- **Qué pasa al tocar cada botón:** Marca el número, abre WhatsApp o navega al sitio web oficial.

### Pantalla 38: Recalificación (nota y proceso)
![Recalificación - Nota y proceso](figma/recalificacion.png)

- **Para qué sirve:** Especificar el alcance de la recalificación y los primeros pasos del trámite académico.
- **Textos exactos:** "Nota:", "Examen de 3er Progreso", "Tesis", "Proceso", "1. El estudiante deberá acercarse a su “Mentor/a” asignado...", "7. La nota es cambiada en el sistema Banner.", "IMPORTANTE:".
- **Qué pasa al tocar cada botón:** Permite desplazarse por los pasos del procedimiento.

### Pantalla 39: Recalificación (proceso completo y advertencia)
![Recalificación - Proceso completo](figma/recalificacion-2.png)

- **Para qué sirve:** Completar la lectura del proceso de recalificación y advertir sobre el reemplazo definitivo de la nota.
- **Textos exactos:** "Proceso", "IMPORTANTE:", "Una vez que la nueva calificación está realizada, el estudiante no tendrá oportunidad de refutar o cuestionar la nota.", "UDLA".
- **Qué pasa al tocar cada botón:** Cierra o regresa desde el pie de página institucional.

### Pantalla 40: Consulta de notas (menú principal)
![Consulta de notas](figma/consultar-notas.jpg)

- **Para qué sirve:** Centralizar el acceso a las calificaciones del semestre actual, el historial académico y el trámite de recalificación.
- **Textos exactos:** "Inicio", "Consulta de notas", "Calificaciones del semestre actual", "Historial de calificaciones", "Proceso de recalificación".
- **Qué pasa al tocar cada botón:** Abre el desglose del semestre actual, el historial por períodos o la guía de recalificación; la barra inferior navega a Inicio, Acceso QR, Menú, Perfil y Alertas.

### Pantalla 41: Calificaciones del semestre actual (por progreso)
![Semestre actual](figma/semestre-actual.jpg)

- **Para qué sirve:** Mostrar las notas parciales (PROG1, PROG2, PROG3) de cada asignatura en curso.
- **Textos exactos:** "Consulta de notas", "Semestre Actual", "D-FUNDAMENTOS DE TI", "PROG1", "PROG2", "PROG3", "D-INTERAC. HOMBRE COMPUTADOR", "D-ALGEBRA LINEAL", "D-PROBABILIDADES Y ESTADISTICA", "D-PROGRAMACION II", "D-ECUACIONES DIFERENCIALES", "Actualizado el 22/11/2026".
- **Qué pasa al tocar cada botón:** Expande o abre el detalle de actividades y evaluaciones de la asignatura seleccionada.

### Pantalla 42: Detalle de notas del semestre actual (actividades)
![Detalle de notas semestre actual](figma/semestre-actual-2.png)

- **Para qué sirve:** Desglosar cada tarea, cuestionario y evaluación de Progreso 1 y Progreso 2 sobre 10.
- **Textos exactos:** "Consulta de notas semestre actual", "Progreso 1", "S1-Lectura de artículo", "EP1 Evaluación progreso 1", "Progreso 2", "S7: Cuestionario de colecciones", "S8 Cuestionario de Herencia", "EP2 Evaluación progreso 2".
- **Qué pasa al tocar cada botón:** Permite revisar el desglose por progreso o volver a la vista de materias.

### Pantalla 43: Historial de calificaciones (promedio general)
![Historial de calificaciones](figma/historial-notas.png)

- **Para qué sirve:** Consultar el promedio general acumulado y filtrar materias por período académico.
- **Textos exactos:** "Consulta de notas", "Historial de calificaciones", "Promedio general:", "9,3", "Todos", "Periodo 202620", "D-FISICA GENERAL", "Periodo 202610".
- **Qué pasa al tocar cada botón:** Filtra los períodos mostrados desde el selector desplegable o vuelve con la flecha superior.

### Pantalla 44: Historial de calificaciones (continuación por período)
![Historial de calificaciones detalle](figma/historial-notas-2.png)

- **Para qué sirve:** Completar la revisión de asignaturas y clubes cursados en períodos anteriores.
- **Textos exactos:** "Consulta de notas", "D-PROGRAMACION I", "V-INTERAC EFECT EN SISTEMAS SO", "D-CALCULO II", "Periodo 202610", "C-CLUB DE ITALIANO", "C-CLUB DE CHINO MANDARIN", "Actualizado el 22/11/2026".
- **Qué pasa al tocar cada botón:** Permite desplazarse por el historial o navegar por la barra inferior.

### Pantalla 45: Cálculo de progreso
![Cálculo de progreso](figma/calculo-progreso.png)

- **Para qué sirve:** Simular la nota necesaria en el Progreso 3 (40%) a partir de la meta del curso y las notas de Progreso 1 (25%) y Progreso 2 (35%).
- **Textos exactos:** "Menú", "Cálculo de progreso", "Este cálculo es únicamente referencial y no debe considerarse como la calificación final.", "Nota final del curso", "Nota progreso N°1", "Equivale al 25% de la nota final", "Nota progreso N°2", "Equivale al 35% de la nota final", "Calcular", "Nota Progreso N°3", "Equivale al 40% de la nota final".
- **Qué pasa al tocar cada botón:** Calcula y muestra la calificación referencial requerida en Progreso 3.

### Pantalla 46: Evaluación docente (inicio)
![Evaluación docente inicio](figma/evaluacion-docente-5.png)

- **Para qué sirve:** Iniciar la encuesta de evaluación docente seleccionando una asignatura.
- **Textos exactos:** "Evaluación docente", "SELECCIONAR MATERIA", "Selecciona una materia...", "Tu opinión mejora la enseñanza", "Selecciona una materia para evaluar la experiencia con tu docente.", "Seleccionar materia", "Responde las 5 preguntas del cuestionario. Puedes cambiar tus respuestas antes de enviar.".
- **Qué pasa al tocar cada botón:** Abre el selector de materias disponibles para evaluar.

### Pantalla 47: Evaluación docente (selector de materia)
![Selector de materia evaluación](figma/evaluacion-docente-2.png)

- **Para qué sirve:** Elegir la asignatura y docente a evaluar dentro de un modal.
- **Textos exactos:** "Seleccionar materia", "Elige la materia que deseas evaluar.", "Programación Orientada a Objetos", "Redes de Computadoras", "Interacción Humano-Computador", "Estadística Inferencial", "Cancelar".
- **Qué pasa al tocar cada botón:** Carga el cuestionario de la materia elegida o cierra el modal con "Cancelar".

### Pantalla 48: Evaluación docente (cuestionario inicial)
![Evaluación docente preguntas](figma/evaluacion-docente-1.png)

- **Para qué sirve:** Responder las preguntas en escala del 1 al 5 sobre el dominio y claridad del docente.
- **Textos exactos:** "Evaluación docente", "Programación Orientada a Objetos", "Ing. Carlos Mendoza", "Pendiente", "Tu experiencia en clase", "01 Demuestra dominio de la materia.", "02 Explica los temas de forma clara.", "Deficiente", "Excelente".
- **Qué pasa al tocar cada botón:** Selecciona el puntaje de cada ítem o cambia la materia en el selector superior.

### Pantalla 49: Evaluación docente (cierre y envío)
![Evaluación docente envío](figma/evaluacion-docente-4.png)

- **Para qué sirve:** Completar la última pregunta, añadir un comentario opcional y enviar la evaluación.
- **Textos exactos:** "05 Brinda retroalimentación útil en las evaluaciones.", "Comentarios adicionales para el docente", "Opcional", "Añadir comentario de ejemplo", "Toca para probar el campo en el prototipo.", "Enviar evaluación".
- **Qué pasa al tocar cada botón:** Registra el comentario de prueba y envía la evaluación docente.

### Pantalla 50: Perfil de usuario
![Perfil](figma/perfil.png)

- **Para qué sirve:** Consultar y editar los datos de contacto del estudiante, acceder al QR de servicios, soporte, información general y cerrar sesión.
- **Textos exactos:** "Estudiante", "Datos de contacto:", "QR de servicios", "Ayuda y soporte", "Información general", "Cerrar sesión", "Ambiente: PROD", "Versión: 1.2.3 (167)".
- **Qué pasa al tocar cada botón:** Permite editar los datos de contacto, abrir el QR de servicios, soporte, información general o cerrar sesión; la barra inferior navega a Inicio, Acceso QR, Menú, Perfil y Alertas.

### Pantalla 51: Acceso QR (credencial digital dinámica)
![Acceso QR](figma/acceso-qr.jpg)

- **Para qué sirve:** Mostrar el código QR temporal del estudiante para acceso al campus y servicios, con actualización por deslizamiento y barra de expiración.
- **Textos exactos:** "Desliza para actualizar el QR", "29 s".
- **Qué pasa al tocar cada botón:** Al deslizar hacia abajo se regenera el código QR y reinicia el contador de tiempo; la barra inferior mantiene la navegación principal.

### Pantalla 52: Calendario académico (enero – marzo 2027)
![Calendario académico 3](figma/calendario-3.png)

- **Para qué sirve:** Consultar las fechas de cierre del período 2027-10 (receso, evaluación docente, Progreso 3, exámenes de recuperación, Carnaval) e inicio de matrículas y clases del período 2027-20.
- **Textos exactos:** "01 ENERO", "02 FEBRERO", "03 MARZO", "2027", "CALENDARIO ACADÉMICO 2027-10", "MAPA DE COLORES".
- **Qué pasa al tocar cada botón:** Permite desplazarse por los meses del calendario institucional.

## Cambios del P2 respecto a la interfaz original

| Cambio | Dato que lo justifica (con su n) | Pantalla |
|---|---|---|
| Inclusión de **Consulta de notas** y **Calendario académico** en el menú | Entrevista E1 (no se podían ver notas) y requerimiento del módulo Académico | `figma/Menu2.png` |
| Separación de **Tareas** y **Cronograma** con porcentaje diario | Encuesta deberes (n=35): 54,3% en 2 clics y 97,1% sin sobrecarga mental | `figma/tareas.png` y `figma/cronograma.png` |
| Guía explícita a subsuelos con advertencia de escaleras | Diagnóstico interno de ubicación de aulas/subsuelos y flujo de clase | `figma/ubicacion-clase.png` |
| Seguimiento de bus con ETA visible en mapa | Diagnóstico de rutas intercampus y prueba de prototipo (n=2): 12,0 s promedio | `figma/bus.jpg` |


