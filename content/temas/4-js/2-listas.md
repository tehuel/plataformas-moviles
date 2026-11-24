---
title: "4.2: Listas"
weight: 20
tipo: "apunte"
opcional: false
---

Cuando necesitamos guardar varios valores relacionados (notas, nombres, precios) no sirve crear una variable distinta para cada uno. En JavaScript usamos **listas** (*arrays*) para agruparlos y operar sobre todos ellos.

## Definir listas

Una lista se escribe entre corchetes `[]` con sus elementos separados por comas:

```js
let numeros = [10, 2, 30, 5];
let nombres = ["Mateo", "Sofía", "Valentina"];
let listaVacia = [];
```

También puede mezclar tipos de datos (`[1, "hola", true]`), aunque lo más habitual es que todos los elementos sean del mismo tipo.

## Operaciones básicas

### Acceder a elementos

Las posiciones (índices) empiezan en `0`:

```js
let numeros = [10, 2, 30, 5];

numeros[0];                  // 10 (primer elemento)
numeros.length;              // 4 (cantidad de elementos)
numeros[numeros.length - 1]; // 5 (último elemento)
```

### Agregar y quitar elementos

Usamos `push()` para agregar al final y `pop()` para quitar el último elemento (que además devuelve el valor quitado):

```js
let numeros = [10, 2, 30];

numeros.push(5);             // ahora es [10, 2, 30, 5]
let ultimo = numeros.pop();  // ultimo = 5, la lista vuelve a ser [10, 2, 30]
```

## Recorrer y transformar listas

### Recorrer (`for` y `forEach`)

Si queremos recorrer todos los elementos para hacer algo con cada uno (por ejemplo, sumarlos), podemos usar un bucle `for` o el método `forEach()`:

```js
let numeros = [10, 2, 30, 5];

// Con for
let suma = 0;
for (let i = 0; i < numeros.length; i++) {
    suma += numeros[i];
}
// suma -> 47

// Con forEach()
let suma2 = 0;
numeros.forEach((numero) => {
    suma2 += numero;
});
// suma2 -> 47
```

### Transformar (`map`)

Cuando queremos obtener una **lista nueva** transformando cada elemento (sin modificar la original), usamos `map()`:

```js
let numeros = [10, 2, 30, 5];

// Con for
let por5 = [];
for (let i = 0; i < numeros.length; i++) {
    por5.push(numeros[i] * 5);
}
// por5 -> [50, 10, 150, 25]

// Con map()
let por5v2 = numeros.map((numero) => numero * 5);
// por5v2 -> [50, 10, 150, 25]
```

## Filtrar (`filter`)

`filter()` devuelve una **lista nueva** solo con los elementos para los que la función devuelve `true` (la lista original no cambia):

```js
let springfield = [
    "Homero Simpson",
    "Ned Flanders",
    "Lisa Simpson",
    "Apu Nahasapeemapetilon",
    "Bart Simpson",
];

// Quedarnos solo con los integrantes de la familia Simpson
let simpsons = springfield.filter((persona) => persona.includes("Simpson"));
// simpsons    -> ["Homero Simpson", "Lisa Simpson", "Bart Simpson"]
// springfield -> sigue igual
```

## Ordenar (`sort`)

`sort()` ordena los elementos **modificando la lista original**. Sin parámetros ordena alfabéticamente (como texto):

```js
let verduras = ["zanahoria", "lechuga", "acelga", "tomate"];
verduras.sort();
// verduras -> ["acelga", "lechuga", "tomate", "zanahoria"]
```

Con números (o textos con tildes y `ñ`) conviene pasar una función de comparación que recibe dos elementos `a` y `b`:

- Si devuelve un número **negativo**, `a` va antes que `b`.
- Si devuelve un número **positivo**, `b` va antes que `a`.

```js
let numeros = [10, 2, 30, 5];

numeros.sort();
// numeros -> [10, 2, 30, 5] (sin comparador ordena como texto: "10" va antes que "2")

numeros.sort((a, b) => a - b);
// numeros -> [2, 5, 10, 30] (de menor a mayor)

let nombres = ["Valentina", "Ángel", "Sofía", "Mateo"];
nombres.sort((a, b) => a.localeCompare(b));
// nombres -> ["Ángel", "Mateo", "Sofía", "Valentina"] (respeta tildes y ñ)
```

## Buscar si un elemento existe (`includes`)

Para saber si un valor está en la lista usamos `includes()`, que devuelve `true` o `false`:

```js
let planetas = ["Mercurio", "Venus", "Tierra", "Marte", "Júpiter", "Saturno", "Urano", "Neptuno"];

planetas.includes("Marte");  // true
planetas.includes("Plutón"); // false
```

<details>
    <summary>Cómo se haría la búsqueda manualmente con <code>for</code></summary>

```js
function existeElemento(elemento, lista) {
    for (let i = 0; i < lista.length; i++) {
        if (lista[i] === elemento) {
            return true;
        }
    }
    return false;
}

existeElemento("Marte", planetas);  // true
existeElemento("Plutón", planetas); // false
```

</details>

---

## Detalles adicionales

<details>
    <summary>Agregar o quitar al inicio (<code>unshift</code>/<code>shift</code>) y asignación por índice</summary>

También existen los métodos `unshift()` y `shift()` para trabajar al inicio de la lista:

```js
let nuevoValor = 33;

// agregar elemento al inicio de la lista
listaDeNumeros.unshift(nuevoValor);

// remover el primer elemento
listaDeNumeros.shift();

// remover y obtener el primer elemento
let primerNumero = listaDeNumeros.shift();
```

Existe otra forma de agregar o eliminar elementos usando posiciones directamente, pero puede dejar huecos e inconsistencias en la longitud de la lista:

```js
// agregar un nuevo elemento al final de la lista
let nuevaPosicion = listaDeNumeros.length;
listaDeNumeros[nuevaPosicion] = 42;

// agregar en una posición muy lejana deja posiciones vacías
listaDeNumeros[99] = 42;

// eliminar con delete también deja un hueco sin ajustar length
delete listaDeNumeros[99];
console.log(listaDeNumeros.length);
```

</details>

<details>
    <summary>Intercambiar posiciones con variable temporal</summary>

Para intercambiar 2 posiciones de una lista es necesario usar una variable temporal:

```js
let temporal = nuevaLista[0];
nuevaLista[0] = nuevaLista[1];
nuevaLista[1] = temporal;
```

</details>

<details>
    <summary>Otra forma de pensar operaciones: <code>reduce()</code></summary>

Además de `forEach()`, `map()`, `filter()` y `sort()`, existe [`Array.reduce()`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) para combinar todos los elementos de una lista en un único valor (por ejemplo, una suma total):

```js
let suma = listaDeNumeros.reduce((acumulador, actual) => acumulador + actual, 0);
```

</details>

## Referencias

- [MDN — Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN — Array.prototype.forEach()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [MDN — Array.prototype.map()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN — Array.prototype.filter()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN — Array.prototype.includes()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
