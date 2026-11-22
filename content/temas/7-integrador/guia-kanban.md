---
title: "Tablero Kanban de Tareas"
weight: 20
tipo: "guia"
opcional: true
---

Un **tablero Kanban** es una herramienta visual para organizar el trabajo de un equipo. Divide las tareas en **tarjetas** que se mueven a través de **columnas** según su estado de avance, permitiendo ver en segundos qué falta hacer, quién está trabajando en qué y qué ya está terminado.

## Estructura mínima recomendada

Para el Trabajo Integrador alcanza con un tablero simple de **3 o 4 columnas**:

```goat
+-------------------+  +-------------------+  +-------------------+  +-------------------+
|     Por hacer     |  |    En progreso    |  |    En revisión    |  |       Hecho       |
+-------------------+  +-------------------+  +-------------------+  +-------------------+
| • Mostrar detalle |  | • Conectar fetch  |  | • Grilla de cards |  | • Crear repo y    |
|   en un modal     |  |   de búsqueda     |  |   responsiva      |  |   GitHub Pages    |
| • Manejo de error |  |   (@Ana)          |  |   (@Lucas)        |  | • Estructura HTML |
|   si falla la API |  |                   |  |                   |  |   base            |
+-------------------+  +-------------------+  +-------------------+  +-------------------+
```

- **Por hacer (*To Do*)**: tareas concretas que el equipo acordó resolver.
- **En progreso (*In Progress*)**: tareas que alguien está desarrollando **en este momento**. Cada tarjeta acá debería tener un responsable asignado.
- **En revisión (*Review*, opcional)**: tarea terminada en código, pendiente de probar en móvil/desktop o revisar con el equipo.
- **Hecho (*Done*)**: tarea terminada, probada y subida al repositorio en GitHub.

## Cómo escribir buenas tarjetas

Una tarjeta útil representa un trabajo **concreto y verificable** que se pueda terminar en un par de horas o días, no una meta gigante imposible de medir:

- ❌ *"Hacer el frontend"* o *"Terminar la API"* (demasiado grande y vago).
- ✅ *"Maquetar barra de navegación y buscador con Bootstrap"*.
- ✅ *"Consumir endpoint de listado con `fetch()` y mostrar spinner de carga"*.
- ✅ *"Renderizar cards responsivas con nombre, imagen y botón Ver detalle"*.
- ✅ *"Mostrar alerta en pantalla si la API devuelve error o no hay resultados"*.

Cuando una tarjeta es demasiado grande, conviene partirla en 2 o 3 tarjetas más chicas.

## Cómo usarlo en las iteraciones semanales

1. **Inicio de la iteración**: en clase, revisar qué se necesita para la semana, crear las tarjetas en **Por hacer** y repartir responsables.
2. **Durante la semana**: mover cada tarjeta a **En progreso** al empezar y a **Hecho** al subir el cambio a GitHub. El tablero sirve si refleja la realidad, no si se actualiza 5 minutos antes de la revisión.
3. **Reunión de revisión**: usar el tablero junto con el sitio publicado en GitHub Pages para mostrar avances, detectar bloqueos y planificar la semana siguiente.

## Herramientas sugeridas

Cualquier herramienta de tablero sirve; las más prácticas para este proyecto son:

- **[GitHub Projects](https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)**: viene integrado en el mismo repositorio del proyecto y permite vincular tarjetas con *Issues* y *Commits*.
- **[Trello](https://trello.com/es)**: muy rápido y simple para empezar en minutos.
- **[Notion](https://www.notion.so/)** o **[Jira](https://www.atlassian.com/es/software/jira)**: útiles si el equipo ya los conoce.

---

## Detalles adicionales

<details>
    <summary>Limitar el trabajo en progreso (WIP)</summary>

Uno de los principios centrales de Kanban es **limitar cuántas tareas están "En progreso" al mismo tiempo** (*Work In Progress* o *WIP limit*).

Si cada integrante toma 4 tareas a la vez, todas quedan a medias y nada llega a **Hecho**. Como regla práctica para el Integrador: mantener **1 sola tarjeta en progreso por persona** y terminarla antes de tomar la siguiente.

</details>

<details>
    <summary>Separar el Backlog de la iteración actual</summary>

Si surgen muchas ideas o mejoras opcionales ("modo oscuro", "guardar favoritos", "filtros avanzados"), conviene crear una primera columna llamada **Backlog** (ideas futuras) separada de **Por hacer (esta semana)**. Así no se pierden las ideas pero el foco semanal queda claro.

</details>

---

## Para profundizar

- [Atlassian: ¿Qué es Kanban? (guía completa en español)](https://www.atlassian.com/es/agile/kanban)
- [Atlassian: Tableros Kanban — componentes y buenas prácticas](https://www.atlassian.com/es/agile/kanban/boards)
- [GitHub Docs: Acerca de GitHub Projects (en español)](https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
- [Trello: Guía práctica de tableros Kanban](https://trello.com/es/guide)
