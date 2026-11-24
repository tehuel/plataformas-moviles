---
title: "4.3: Objetos"
weight: 30
tipo: "apunte"
opcional: false
---

Una lista guarda valores por posición, pero cuando queremos describir una misma entidad con varios datos distintos (por ejemplo, nombre, apellido y edad) conviene identificar cada dato por nombre. Para eso usamos **objetos**.

Un objeto agrupa pares de **propiedad** (clave) y **valor** entre llaves `{}`.

## Crear un objeto

```js
let personaje = {
    nombre: "Mario",
    oficio: "Fontanero",
    vidas: 3,
    tieneEstrella: false,
};

let objetoVacio = {};
```

Cada propiedad puede guardar distintos tipos de datos primitivos: texto (`string`), números (`number`) o valores lógicos (`boolean`).

## Leer propiedades

Para acceder al valor de una propiedad usamos la **sintaxis de punto** (`objeto.propiedad`):

```js
personaje.nombre;        // "Mario"
personaje.vidas;         // 3
personaje.tieneEstrella; // false
personaje.hermano;       // undefined (la propiedad no existe todavía)
```

## Modificar y agregar propiedades

Con la misma sintaxis de punto podemos **cambiar** el valor de una propiedad existente o **agregar** una nueva:

```js
// Modificar una propiedad existente
personaje.vidas = 4;

// Agregar una propiedad nueva
personaje.hermano = "Luigi";

personaje.vidas;   // 4
personaje.hermano; // "Luigi"
```

---

## Detalles adicionales

<details>
    <summary>Acceso con corchetes (<code>[]</code>) y claves dinámicas</summary>

También se puede leer o escribir una propiedad usando corchetes con el nombre entre comillas. Es útil cuando el nombre de la propiedad viene guardado en una variable o contiene espacios/caracteres especiales:

```js
personaje["nombre"]; // "Mario"

// Usando el nombre de la propiedad desde una variable
let campo = "oficio";
personaje[campo]; // "Fontanero"

// Claves con espacios o puntos (solo se pueden acceder con corchetes)
let ficha = {
    "nombre completo": "Mario Bros",
};
ficha["nombre completo"]; // "Mario Bros"
```

</details>

<details>
    <summary>Eliminar una propiedad (<code>delete</code>)</summary>

Si necesitamos quitar una propiedad de un objeto, podemos usar el operador `delete`:

```js
delete personaje.hermano;
personaje.hermano; // undefined
```

</details>

## Referencias

- [MDN — Fundamentos de objetos en JavaScript](https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/Basics)
- [MDN — Trabajando con objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Working_with_objects)
