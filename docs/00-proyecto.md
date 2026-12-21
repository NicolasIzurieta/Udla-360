# 00. El proyecto

## App UDLA 3.0

App Universitaria UDLA (prototipo en Figma Make)[cite: 1, 38].

## El problema
La aplicación: UDLA+ 2.0, presenta varios problemas en su diseño de interfaz y funcionamiento, donde a partir de un diagnostico interno se identifico que:
- El menú se encuentra desordenado dando como consecuente una carga cognitiva por opciones dispersas sin jerarquía clara
- A través de la información que brinda la aplicación se registra cierta dificultad para ubicar específicamente las aulas de clase, subsuelos y laboratorios
- La aplicación no brinda de información sobre las rutas ni ubicación en tiempo real de los Inter campus universiarios
- Una cierta mayoria de opciones funcionan redirigiendo a un explorador web en lugar de realizarse en la misma aplicación, esto no contrasta demasiado con la interfaz principal. 
Estos factores pueden llegar a ser causa de varias molestias al momento de tratar tener una experiencia universitaria confiable, esto empeora al ser de nuevo ingreso, esto se reafirma en previas experiencias de los integrantes del grupo.[cite: 1]

## La interfaz original

- Es una aplicación institucional utilizada por la Universidad de las Americas y que brinda acceso al servicio de desarrollo académico de esta misma.
- Sprint 1 (del lun 7 al dom 13 dic):
  Objetivos: Entregar el seguimiento de deberes, la consulta de calificaciones/PGA y el descubrimiento de eventos universitarios.
  H1 - Seguimiento de deberes
  H5 - Consulta de calificaciones (nota: en el taller ágil figura como H6)
  H8 - Encontrar un evento
- **Captura:** TODO: subir a `docs/figma/Inicio.png` y enlazarla aquí: `![[Interfaz original](figma/Inicio.png)](https://github.com/felipanther/Udla-360/blob/main/docs/figma/Inicio.png)`[cite: 1, 45]

## Qué significa "funcionando" en este proyecto

Los cinco puntos del Progreso 3 (no se cambian):

1. Se abre desde una URL pública en el computador del laboratorio y en un celular (si la app es solo de teléfono, en el computador se ve dentro del marco de celular: `docs/DESIGN.md`, Layout).
2. Las tareas de prueba del P2 se completan de principio a fin con datos que se guardan (`localStorage`).
3. Cada cambio respecto a la interfaz original responde a un hallazgo del P1 o a un dato del P2.
4. Tiene un modo o ajustes de accesibilidad cognitiva (lectura fácil, pasos cortos, texto más grande), según W3C COGA.
5. Repositorio con el código y declaración de cómo usaron la IA (`docs/06-ia.md`).[cite: 1]

## Fuera de alcance

- Inicio de sesión real con credenciales institucionales de la UDLA (se usa flujo simulado o datos locales en `localStorage`).
- Integración en tiempo real con APIs externas de la universidad o GPS real de buses intercampus (se simulan datos/rutas).
- Pagos o trámites financieros.[cite: 1]
