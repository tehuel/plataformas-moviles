---
title: "5.1: DOM y eventos básicos"
weight: 10
tipo: "apunte"
opcional: false
---

Para que nuestro código JavaScript pueda leer, modificar y reaccionar a lo que pasa en la página HTML necesitamos conectarnos con el *Modelo de Objetos del Documento* (**DOM**). [Referencia en MDN](https://developer.mozilla.org/es/docs/Web/API/Document_object_model/Using_the_Document_Object_Model)

## El DOM como API del navegador

Una **API** (*Application Programming Interface*) es un conjunto de reglas y funciones que permite que un programa se comunique con otro. El navegador expone varias APIs para que nuestro código JavaScript interactúe con la página; una de las más importantes es el **DOM** (*Document Object Model*).

A través del DOM, el navegador representa el documento HTML como objetos y métodos que podemos leer y modificar desde JavaScript.

## Organización en árbol

Al igual que la [jerarquía en árbol de HTML](/temas/2-html/1-estructura-y-semantica/#jerarquía-en-árbol), el DOM representa el documento como un árbol de nodos (raíz, padres, hijos y hojas) que JavaScript puede recorrer y modificar en tiempo real.

![Representación en árbol de los nodos de un documento HTML en el DOM](/img/dom-tree.png)

Fuente: [Wikipedia](https://en.wikipedia.org/wiki/Document_Object_Model)

## Buscar y modificar elementos

Para buscar y seleccionar elementos dentro del DOM con [selectores de CSS](/temas/3-css/1-sintaxis-y-selectores/) podemos usar `document.querySelector()` y `document.querySelectorAll()`.

```js
// buscar elementos dentro del documento
document.querySelector(); // nos devuelve el primer elemento
document.querySelectorAll(); // nos devuelve una lista de elementos

let primerParrafo = document.querySelector('p');
let todosLosParrafos = document.querySelectorAll('p');

// podemos usar selectores de CSS con todas las condiciones que necesitemos
let elementoConCondiciones = document.querySelector('div#id > p.clase');
```

Las búsquedas pueden funcionar para encontrar elementos dentro de otros elementos:

```html
<!-- Estructura en HTML -->
<div class="padre">
	<p class="hijo">Elemento Hijo</p>
</div>
```

```js
// podemos buscar un elemento inicial
let elementoPadre = document.querySelector('div.padre');

// y luego buscamos el elemento hijo solo dentro del elemento padre
let elementoHijo = elementoPadre.querySelector('p.hijo');
```

Una vez seleccionado un elemento, podemos leer o modificar sus propiedades y contenido. Para conocer todos los atributos y métodos disponibles, se puede consultar la [documentación de `Element` en MDN](https://developer.mozilla.org/es/docs/Web/API/Element).

Algunas posibilidades frecuentes:
- `textContent`: texto del elemento (preferido para leer y escribir texto plano).
- `classList`: agregar, quitar o alternar clases CSS (`add`, `remove`, `toggle`).
- `style`: modificar estilos inline desde JavaScript.
- `disabled`: habilitar o deshabilitar botones y controles de formulario.
- `dataset`: leer o escribir atributos `data-*`.
- `innerHTML`: contenido HTML interno (usar con cuidado).

## Eventos básicos

En JavaScript, los eventos son acciones que ocurren en la página web y a las que podemos responder con código, como un clic en un botón, el envío de un formulario o escribir en un campo de texto.

Para reaccionar a un evento asociamos una función —llamada **_manejador de eventos_ (event handler)**— a un elemento del DOM usando `addEventListener(tipoDeEvento, funcion)`:

```html
<button id="boton">Hacé click</button>

<script>
  // 1. Definimos la función que se ejecuta al hacer click
  function clickHandler() {
    alert("Hiciste click en el botón!");
  }

  // 2. Seleccionamos el elemento y asociamos el evento desde JS
  const boton = document.querySelector('#boton');
  boton.addEventListener("click", clickHandler);
</script>
```

> Notá que a `addEventListener` le pasamos la **referencia** a la función (`clickHandler`, sin paréntesis), no el resultado de llamarla (`clickHandler()`).

---

## Detalles adicionales

<details>
    <summary>Eventos inline en HTML (<code>onclick</code>)</summary>

También es posible asociar un evento directamente en la etiqueta HTML mediante atributos como `onclick`:

```html
<button onclick="miFuncion()">
	Hacer Algo
</button>

<script>
	function miFuncion() {
		console.log("Hice Algo!");
	}
</script>
```

En este curso preferimos `addEventListener()` para mantener separados el HTML y el JavaScript y poder asociar múltiples manejadores a un mismo elemento.

</details>

<details>
    <summary>Métodos alternativos de búsqueda en el DOM</summary>

Además de `querySelector()` y `querySelectorAll()`, existen métodos específicos más antiguos que también pueden encontrarse en documentación o código existente:

```js
document.getElementById('id');
document.getElementsByClassName('clase');
document.getElementsByTagName('tag');
document.getElementsByName('nombre');
```

</details>

## Referencias

- [MDN — Uso del Modelo de Objetos del Documento (DOM)](https://developer.mozilla.org/es/docs/Web/API/Document_object_model/Using_the_Document_Object_Model)
- [MDN — document.querySelector()](https://developer.mozilla.org/es/docs/Web/API/Document/querySelector)
- [MDN — Node.textContent](https://developer.mozilla.org/es/docs/Web/API/Node/textContent)
- [MDN — Element.classList](https://developer.mozilla.org/es/docs/Web/API/Element/classList)
