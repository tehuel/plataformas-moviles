---
title: "5.3: Estado, render y eventos dinámicos"
weight: 30
tipo: "apunte"
opcional: false
---

Cuando una aplicación maneja listados que cambian (se agregan, modifican, eliminan, filtran u ordenan ítems), modificar nodos sueltos del DOM a mano se vuelve rápido difícil de mantener. En esos casos conviene separar **los datos** de **lo que se muestra en pantalla**.

## Patrón Estado → Render

La estrategia se organiza en tres partes bien diferenciadas:

1. **Estado en memoria**: guardamos los datos en una variable de JavaScript (por ejemplo, una lista de objetos). El estado es la *única fuente de verdad*.
2. **Función de render**: una función recorre ese estado, limpia el contenedor del DOM y vuelve a dibujar los elementos HTML actualizados.
3. **Eventos**: cada acción del usuario **modifica el estado** en memoria y vuelve a llamar a la función de render.

```goat
.----------------------.      .------------.      .-----------------------------.
| Estado (datos en JS) |----->|  render()  |----->| DOM (lo que ve el usuario)  |
'----------------------'      '------------'      '-----------------------------'
           ^                                                     |
           |                                                     |
           '-------------- Evento (click, submit) ---------------'
```

## Eventos en elementos dinámicos

Cuando dibujamos una lista de elementos con `forEach`, muchas veces cada ítem necesita sus propios botones (por ejemplo, "Marcar favorito", "Eliminar" o "Ver detalle").

Como esos botones no existen en el HTML inicial, **asociamos su `addEventListener` en el mismo momento en que los creamos** dentro de la función de render:

```js
// 1. Estado en memoria
let tareas = [
  { texto: "Repasar HTML y CSS", completada: false },
  { texto: "Practicar DOM", completada: true },
];

// 2. Renderizar el estado en el DOM
function mostrarListado() {
  const contenedor = document.querySelector('#lista-tareas');
  contenedor.innerHTML = "";

  tareas.forEach((tarea, indice) => {
    const li = document.createElement('li');

    const texto = document.createElement('span');
    texto.textContent = tarea.texto;

    // Botón creado dinámicamente para esta tarea puntual
    const btnCompletar = document.createElement('button');
    btnCompletar.textContent = tarea.completada ? "Desmarcar" : "Completar";
    btnCompletar.addEventListener('click', () => {
      tarea.completada = !tarea.completada;
      mostrarListado();
    });

    // Otro botón dinámico usando el índice del ítem
    const btnEliminar = document.createElement('button');
    btnEliminar.textContent = "Eliminar";
    btnEliminar.addEventListener('click', () => {
      tareas.splice(indice, 1);
      mostrarListado();
    });

    li.append(texto, btnCompletar, btnEliminar);
    contenedor.append(li);
  });
}

mostrarListado();
```

Observá que cada botón "recuerda" sobre qué `tarea` (o `indice`) actúa. Cuando el usuario hace clic, solo actualizamos el array `tareas` y llamamos a `mostrarListado()` para que la pantalla vuelva a coincidir con el estado.

## Filtrar sin perder datos

Si queremos mostrar solo una parte del listado (por ejemplo, solo tareas pendientes o resultados que coincidan con una búsqueda), **no borramos elementos del array original**. En cambio, guardamos el criterio de filtro en el estado y usamos `.filter()` dentro del render:

```js
let soloPendientes = false;

function mostrarListado() {
  const tareasVisibles = soloPendientes
    ? tareas.filter((tarea) => !tarea.completada)
    : tareas;

  // ...recorremos tareasVisibles para dibujar el DOM
}
```

De esta forma, al desactivar el filtro, todos los datos originales siguen intactos.

## Demo interactiva

Podemos ver este patrón completo en funcionamiento (agregar, completar, eliminar y filtrar tareas usando Bootstrap) y revisar su código fuente desde DevTools:

[Ver demo: Lista de Tareas](/demos/tareas.html)

---

## Detalles adicionales

<details>
    <summary>Alternativa: delegación de eventos con <code>dataset</code></summary>

En lugar de agregar un `addEventListener` a cada botón creado dentro del `forEach`, también es posible poner **un único listener en el contenedor padre** (por ejemplo, en el `<ul>`) e identificar qué botón se presionó usando `event.target` y atributos `data-*` (`dataset`):

```js
// Al crear el botón, guardamos un dato en data-*
btnEliminar.dataset.accion = "eliminar";
btnEliminar.dataset.indice = indice;

// Un solo listener en el contenedor padre
contenedor.addEventListener('click', (event) => {
  if (event.target.dataset.accion === "eliminar") {
    const indice = Number(event.target.dataset.indice);
    tareas.splice(indice, 1);
    mostrarListado();
  }
});
```

Esta técnica se llama **delegación de eventos** (*event delegation*) y es muy común en aplicaciones con listas muy grandes o código existente en internet.

</details>

## Referencias

- [MDN — Introducción a los eventos](https://developer.mozilla.org/es/docs/Learn/JavaScript/Building_blocks/Events)
- [MDN — HTMLElement.dataset (atributos data-*)](https://developer.mozilla.org/es/docs/Web/API/HTMLElement/dataset)
