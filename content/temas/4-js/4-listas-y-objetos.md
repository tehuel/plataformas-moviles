---
title: "4.4: Listas y objetos"
weight: 40
tipo: "apunte"
opcional: false
---

Tanto las listas como los objetos permiten guardar varios valores en una misma variable. ¿Cuándo conviene usar una y cuándo el otro?

Supongamos que queremos guardar un **listado de alumnos** (con nombre, apellido y edad) para después agregar nuevos, eliminar, buscar o recorrer el curso entero. Evaluamos distintas opciones:

### Opción 1: Listas separadas

```js
// La posición indica a qué alumno corresponde cada dato
let nombres = ["Lionel", "Sahid"];
let apellidos = ["Gómez", "Pérez"];
let edades = [18, 19, 20];
```

Funciona, pero...
- ¿Qué pasa si elimino a un alumno de `nombres` y me olvido de borrarlo de `edades`? *(De hecho acá ya quedaron desfasadas.)*
- ¿Cómo hago para pasar "un alumno" completo a una función?

### Opción 2: Un solo objeto con todos los alumnos

```js
let alumnos = {
    nombre_1: "Lionel",
    apellido_1: "Gómez",
    edad_1: 18,

    nombre_2: "Sahid",
    apellido_2: "Pérez",
    edad_2: 19,
};
```

Funciona, pero...
- ¿Cómo agrego un alumno nuevo sin inventar claves (`nombre_3`, `apellido_3`, `edad_3`) a mano?
- ¿Cómo recorro todos los alumnos con un bucle? ¿Cómo sé cuántos hay?

### Opción 3: Un objeto por alumno, dentro de otro objeto

```js
let alumnos = {
    alumno_1: {
        nombre: "Lionel",
        apellido: "Gómez",
        edad: 18,
    },
    alumno_2: {
        nombre: "Sahid",
        apellido: "Pérez",
        edad: 19,
    },
};
```

Funciona, pero...
- Cada alumno ya está agrupado, pero ¿cómo agrego o elimino sin llevar la cuenta de `alumno_3`, `alumno_4`?
- ¿Cómo uso `push()`, `filter()`, `map()` o `.length` si no es una lista?

### Opción 4: Una lista de objetos

```js
let alumnos = [
    {
        nombre: "Lionel",
        apellido: "Gómez",
        edad: 18,
    },
    {
        nombre: "Sahid",
        apellido: "Pérez",
        edad: 19,
    },
];
```

Esta combinación resuelve todos los problemas anteriores y marca la regla general:

- **Objeto `{}`** para representar **una entidad** con sus propiedades con nombre (un alumno).
- **Lista `[]`** para representar **una colección** de entidades del mismo tipo (el listado de alumnos).

## Acceder a valores

Primero elegimos la posición en la lista (`[indice]`) y después la propiedad del objeto (`.propiedad`):

```js
alumnos[0].nombre;   // "Lionel"
alumnos[1].apellido; // "Pérez"
alumnos[1].edad;     // 19
```

## Agregar nuevos elementos

Como el contenedor es una lista, usamos `push()` pasando un objeto:

```js
// Directamente dentro de push()
alumnos.push({
    nombre: "Agustín",
    apellido: "Ríos",
    edad: 19,
});

// O guardándolo primero en una variable
let nuevaAlumna = {
    nombre: "Camila",
    apellido: "Díaz",
    edad: 17,
};
alumnos.push(nuevaAlumna);
```

## Recorrer, filtrar y buscar

Podemos usar los mismos métodos de [4.2: Listas](/temas/4-js/2-listas/), ahora accediendo a las propiedades de cada objeto:

```js
// Obtener solo los nombres
let soloNombres = alumnos.map((alumno) => alumno.nombre);
// ["Lionel", "Sahid", "Agustín", "Camila"]

// Filtrar mayores de edad
let mayores = alumnos.filter((alumno) => alumno.edad >= 18);

// Buscar el primer alumno que cumpla una condición
let camila = alumnos.find((alumno) => alumno.nombre === "Camila");
```

## Otras combinaciones posibles

Además de una **lista de objetos**, las estructuras se pueden anidar de otras formas según lo que necesitemos representar:

- **Lista dentro de un objeto:** cuando una entidad tiene varios valores del mismo tipo (por ejemplo, las materias de un alumno).
- **Objeto dentro de un objeto:** cuando una propiedad agrupa sus propios sub-datos (por ejemplo, una dirección).
- **Lista dentro de una lista:** útil para grillas o tablas con filas y columnas (por ejemplo, un tablero).

```js
// Lista dentro de un objeto + objeto dentro de un objeto
let alumno = {
    nombre: "Lionel",
    apellido: "Gómez",
    materias: ["HTML", "CSS", "JavaScript"],
    direccion: {
        calle: "Av. Siempreviva",
        numero: 742,
    },
};

alumno.materias[0];     // "HTML"
alumno.direccion.calle; // "Av. Siempreviva"

// Lista dentro de una lista (tablero de ta-te-ti)
let tablero = [
    ["X", "O", "X"],
    ["O", "X", ""],
    ["",  "O", "X"],
];

tablero[0][1]; // "O" (primera fila, segunda columna)
```

## Referencias

- [MDN — Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN — Fundamentos de objetos en JavaScript](https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/Basics)
- [MDN — Trabajando con objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Working_with_objects)
