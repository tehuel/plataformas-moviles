---
title: "4.1: Entornos, Sintaxis y Funciones"
weight: 10
tipo: "apunte"
opcional: false
---

Para que una página deje de ser un documento estático y pueda calcular, decidir y manejar datos necesitamos un lenguaje de programación. **JavaScript** es el único lenguaje que corre de forma nativa en el navegador.

## Entornos de JavaScript

### Stack de aplicaciones

- **Frontend:** código que se ejecuta en el navegador del usuario (interfaz e interacción).
- **Backend:** código que se ejecuta en un servidor (lógica de negocio, base de datos, autenticación).
- **Fullstack:** desarrollo que abarca tanto frontend como backend.

### Ejecución

- **Compilado:** el código fuente se traduce antes de ejecutarse a un archivo binario (ej. C, C++, Go).
- **Interpretado:** un motor lee y ejecuta el código en tiempo de ejecución, como hace el navegador con JavaScript.

### Tipado

- **Tipado estático:** cada variable tiene un tipo fijo declarado de antemano (ej. Java, C#).
- **Tipado dinámico:** una misma variable puede guardar valores de distintos tipos a lo largo del programa (como en JavaScript).

## Tipos de Datos (Primitivos)

- números (enteros y de punto flotante)
- strings
- booleanos

```js
let miVariable;
miVariable = 1;
miVariable = 1.234;
miVariable = "Hola";
miVariable = true;
```

## Condicionales

```js
if (condicion) {

} else {

}
```

## Bucles

```js
while (condicion) {}

do {} while (condicion);

for (inicio; condicion; incremento) {}
```

## Funciones

```js
// expresión de función
function MiPrimeraFuncionSuma(a, b) {
    return a + b;
}
let primerResultado = MiPrimeraFuncionSuma(10, 20);

// función anónima
let MiSegundaFuncionSuma = function (a, b) {
    return a + b;
}
let segundoResultado = MiSegundaFuncionSuma(10,20);

// expresión de función flecha (arrow function)
let MiTercerFuncionSuma = (a, b) => {
    return a + b;
}
let tercerResultado = MiTercerFuncionSuma(10,20);
```

### Concepto de Funciones

Una función (en programación) se puede pensar como una máquina que toma una entrada, realiza un conjunto de operaciones definidas en su interior y produce una salida.

La podemos imaginar como una caja negra con una entrada y una salida, donde el proceso de transformación dentro de la caja (o máquina) está oculto pero produce un resultado predecible basado en la entrada dada.

A su vez, dentro de la caja solo deberíamos preocuparnos por procesar y transformar la entrada para producir la salida.

![Diagrama de una función representada como máquina que transforma una entrada en una salida](/img/FunctionMachine.svg "Pensamos la función como una máquina")

![Diagrama de composición de funciones encadenadas](/img/FunctionMachinesComposition.svg "La salida de una máquina puede ser la entrada de otra")

## Referencias

- [MDN — Gramática y tipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Grammar_and_types)
- [MDN — Bucles e iteración](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [MDN — Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Functions)
