---
title: "Unidad 5: DOM y eventos"
weight: 50
memes:
  - src: "/img/dom-toretto.jpg"
    alt: "Meme de Dominic Toretto: Cuando te dicen que el DOM es un árbol de nodos padre, hijos y hermanos — En el DOM, lo más importante es la familia"
---

Ya podemos programar lógica y manejar datos en JavaScript, pero todo ocurre aislado en la consola: la página HTML sigue quieta.

- ¿Cómo lee y modifica JavaScript el documento HTML que ya dibujó el navegador?
- ¿Cómo reaccionamos a lo que hace el usuario (clics, escritura, formularios)?
- Cuando la página tiene muchos elementos dinámicos, ¿cómo evitamos que cambiar el HTML a mano se vuelva un caos?

A través del **DOM** y los **eventos** conectamos JavaScript con la página para volverla interactiva, y con el patrón **Estado → Render** mantenemos la interfaz ordenada.

<details>
<summary>Esquema de la unidad</summary>

- **DOM y Eventos básicos**
  - El DOM como API del navegador y organización en árbol
  - Búsqueda y modificación de elementos
  - Eventos básicos (`click` y `addEventListener`)
- **DOM Dinámico y Formularios**
  - Creación, inserción y eliminación de elementos
  - Eventos de formularios (`input`, `submit`, `preventDefault`)
- **Estado, Render y Eventos Dinámicos**
  - Patrón Estado → Render
  - Eventos en elementos dinámicos y filtrado sin perder datos
  - Guía opcional: modales con Bootstrap

</details>
