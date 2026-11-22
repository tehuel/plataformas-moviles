---
title: "Persistencia en el Navegador (localStorage)"
weight: 30
tipo: "guia"
opcional: true
---

En una aplicación solo frontend, todo lo que guardamos en variables de JavaScript **se pierde al recargar o cerrar la página**. Si necesitamos recordar datos entre visitas (por ejemplo, favoritos, un carrito, búsquedas recientes o el tema claro/oscuro) sin armar un backend, podemos usar **`localStorage`**.

`localStorage` es un espacio de almacenamiento integrado en el navegador que guarda pares **clave → valor** asociados al sitio web y los mantiene aunque se cierre la pestaña.

## Operaciones Básicas

```js
// Guardar un valor
localStorage.setItem("usuario", "Ana");

// Leer un valor (devuelve null si no existe)
const usuario = localStorage.getItem("usuario");
console.log(usuario); // "Ana"

// Eliminar un valor puntual
localStorage.removeItem("usuario");
```

## Guardar Listas y Objetos (con JSON)

`localStorage` **solo puede guardar texto (`string`)**. Para guardar listas u objetos de JavaScript los convertimos a texto JSON al guardar y los volvemos a convertir a objetos al leer (ver [6.2: Formato JSON](/temas/6-api/2-json/)):

- **`JSON.stringify(datos)`** al guardar con `setItem()`.
- **`JSON.parse(texto)`** al leer con `getItem()`.

```js
const favoritos = [
  { id: 4, nombre: "Charmander" },
  { id: 25, nombre: "Pikachu" },
];

// Guardar lista en localStorage
localStorage.setItem("favoritos", JSON.stringify(favoritos));

// Leer lista desde localStorage (si no existe, usamos una lista vacía)
const textoGuardado = localStorage.getItem("favoritos");
const favoritosCargados = textoGuardado ? JSON.parse(textoGuardado) : [];

console.log(favoritosCargados);
```

## Integración con Estado → Render

Con el patrón de [5.3: Estado, Render y Eventos Dinámicos](/temas/5-dom/3-estado-y-render/), sumar persistencia requiere solo dos pasos:

1. **Al iniciar la app**, leer el estado inicial desde `localStorage` (con un valor por defecto si todavía está vacío).
2. **Cada vez que cambia el estado**, guardarlo con `localStorage.setItem(...)` antes o después de llamar a `render()`.

```js
// 1. Cargar estado inicial
let favoritos = JSON.parse(localStorage.getItem("favoritos")) || [];

function guardarFavoritos() {
  localStorage.setItem("favoritos", JSON.stringify(favoritos));
}

function agregarFavorito(item) {
  favoritos.push(item);
  guardarFavoritos();
  mostrarFavoritos();
}
```

---

## Detalles adicionales

<details>
    <summary>Inspeccionar y borrar <code>localStorage</code> en DevTools</summary>

Desde las [Herramientas de Desarrollo](/temas/1-web/3-devtools/) (`F12`) se puede ver, editar y borrar en vivo todo lo guardado:

- En **Chrome / Edge**: pestaña **Aplicación** (*Application*) → **Almacenamiento local** (*Local Storage*).
- En **Firefox**: pestaña **Almacenamiento** (*Storage*) → **Almacenamiento local**.

Es muy útil para depurar si un dato se guardó mal o para probar cómo se comporta la app cuando todavía no hay nada guardado.

</details>

<details>
    <summary>Límites, seguridad y <code>sessionStorage</code></summary>

- **Capacidad**: alrededor de 5 MB por sitio (alcanza para texto y JSON, no para archivos ni imágenes pesadas).
- **Por dispositivo**: los datos quedan únicamente en el navegador de esa persona; no se sincronizan entre dispositivos ni entre usuarios distintos.
- **No es privado**: cualquiera con acceso al navegador puede ver o modificar el contenido desde DevTools. Nunca guardar contraseñas ni claves secretas.
- **`sessionStorage`**: funciona exactamente igual que `localStorage` (`setItem`, `getItem`, `removeItem`), pero se borra automáticamente al cerrar la pestaña.

</details>

---

## Para profundizar

- [MDN: `Window.localStorage` (en español)](https://developer.mozilla.org/es/docs/Web/API/Window/localStorage)
- [MDN: Usando la API de Almacenamiento Web (en español)](https://developer.mozilla.org/es/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)
- [MDN: Trabajando con JSON (en español)](https://developer.mozilla.org/es/docs/Learn/JavaScript/Objects/JSON)
