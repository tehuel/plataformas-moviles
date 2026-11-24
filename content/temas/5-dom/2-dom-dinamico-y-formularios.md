---
title: "5.2: DOM Dinámico y Formularios"
weight: 20
tipo: "apunte"
opcional: false
---

Hasta acá modificamos elementos que ya existían en el HTML. Cuando el contenido depende de datos o de lo que escribe el usuario en un formulario, necesitamos crear, insertar y eliminar elementos desde JavaScript.

## Crear, Mostrar y Eliminar Elementos

### Crear elementos

```js
const nuevoElemento = document.createElement('etiqueta');

// por ejemplo para crear un párrafo
const nuevoParrafo = document.createElement('p');
nuevoParrafo.textContent = "Este es el contenido del nuevo párrafo.";
```

### Mostrar elementos

Luego de crear elementos, tenemos que decidir en qué parte del árbol del DOM los vamos a mostrar. Para agregar un nuevo elemento como hijo de otro ya existente en el DOM usamos `.append()` y `.prepend()`:

```js
// agregar como primer hijo
elementoPadre.prepend(elementoHijo);

// agregar como último hijo
elementoPadre.append(elementoHijo);
```

### Eliminar elementos

```js
const elemento = document.querySelector('div.padre');
elemento.remove();
```

## Eventos de Formularios

### `input` en un campo de texto

```html
<input type="text" id="nombre" placeholder="Escribí tu nombre">
<p id="saludo"></p>

<script>
  const campoTexto = document.querySelector('#nombre');
  const parrafoSaludo = document.querySelector('#saludo');

  // puedo definir la función handler directamente
  campoTexto.addEventListener("input", () => {
    parrafoSaludo.textContent = "Hola, " + campoTexto.value;
  });
</script>
```

### `submit` en un formulario

Las funciones que se usan como manejadoras de eventos reciben como parámetro un objeto `Event` con detalles del evento que se ejecutó. En formularios usamos `preventDefault()` para evitar que el navegador recargue la página al enviarse, y leemos los campos con `.value`:

```html
<form id="miFormulario">
  <input type="text" id="input-nombre" placeholder="Nombre" required>
  <input type="email" id="input-correo" placeholder="Correo">
  <button type="submit">Enviar</button>
</form>

<script>
  const form = document.querySelector('#miFormulario');
  const inputNombre = document.querySelector('#input-nombre');
  const inputCorreo = document.querySelector('#input-correo');

  function handlerFormulario(event) {
    event.preventDefault(); // Evitar recargar la página

    console.log("Nombre:", inputNombre.value);
    console.log("Correo:", inputCorreo.value);
  }

  form.addEventListener('submit', handlerFormulario);
</script>
```

---

- [Referencia de Eventos en MDN](https://developer.mozilla.org/es/docs/Web/API/Document_Object_Model/Events)
- [`addEventListener()` en MDN](https://developer.mozilla.org/es/docs/Web/API/EventTarget/addEventListener)

---

## Detalles adicionales

<details>
    <summary>Leer formularios con <code>FormData</code></summary>

Cuando un formulario tiene muchos campos con atributo `name`, una alternativa a seleccionar cada `<input>` por separado es usar el objeto `FormData`:

```html
<form id="miFormulario">
  <input type="text" name="nombre" placeholder="Nombre" required>
  <input type="email" name="correo" placeholder="Correo">
  <button type="submit">Enviar</button>
</form>

<script>
  const form = document.querySelector('#miFormulario');

  form.addEventListener('submit', (event) => {
    event.preventDefault();
    const datos = new FormData(form);
    console.log("Nombre:", datos.get("nombre"));
    console.log("Correo:", datos.get("correo"));
  });
</script>
```

</details>

<details>
    <summary>Clonar elementos con <code>cloneNode()</code></summary>

Una forma alternativa de crear elementos nuevos es hacerlo a partir de otros ya existentes en el DOM usando `.cloneNode()`.

Si le pasamos como parámetro el valor `true`, hace una *clonación profunda* (copia todos los elementos internos también); de otra manera hace una *clonación superficial* donde solo se copia el elemento más externo.

```html
<!-- Estructura en HTML -->
<div class="padre">
	<p class="hijo">Elemento Hijo</p>
</div>
```

```js
const elementoPadre = document.querySelector('div.padre');

// hacemos una *clonación superficial* de elementoPadre en copiaSuperficial
const copiaSuperficial = elementoPadre.cloneNode();

// hacemos una *clonación profunda* de elementoPadre (y todo su contenido) en copiaProfunda
const copiaProfunda = elementoPadre.cloneNode(true);
```

</details>

## Referencias

- [MDN — document.createElement()](https://developer.mozilla.org/es/docs/Web/API/Document/createElement)
- [MDN — Element.append()](https://developer.mozilla.org/es/docs/Web/API/Element/append)
- [MDN — EventTarget.addEventListener()](https://developer.mozilla.org/es/docs/Web/API/EventTarget/addEventListener)
- [MDN — Event.preventDefault()](https://developer.mozilla.org/es/docs/Web/API/Event/preventDefault)
