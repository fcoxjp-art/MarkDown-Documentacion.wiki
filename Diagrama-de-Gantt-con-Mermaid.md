# Se investigo sobre el uso de diagramas con Mermaid en wiki de git hub, existen muchos  que ayudan a organizar la documentacion y el trabajo del proyecto.

Ejemplo un diagrama Gantt

```mermaid
gantt
title Plan del Proyecto
dateFormat YYYY-MM-DD

section Desarrollo
Diseño :a1, 2026-03-13, 5d
Programación :a2, after a1, 10d
Pruebas :a3, after a2, 4d
```