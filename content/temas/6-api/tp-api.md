---
title: "Aplicación con API externa"
weight: 50
tipo: "tp"
opcional: false
---

## Objetivo

Construir una aplicación web con HTML, CSS (Bootstrap) y JavaScript que consuma la **[API de Comidas Argentinas](http://api-plataformas-moviles.apps.tec4.ar/)** ([documentación interactiva y OpenAPI](http://api-plataformas-moviles.apps.tec4.ar/)) implementando el patrón de **listado y detalle**, junto con **filtrado por categoría**.

## Formato de Entrega

- Crear un directorio `tp-api/` en su repositorio de entregas y subir un archivo `tp-api/index.html`, junto con los archivos JS y CSS correspondientes.
- Verificar el diseño y el funcionamiento de la aplicación en el modo responsive de las herramientas de desarrollo (DevTools) y abriendo la URL de GitHub Pages desde un celular.

## Requisitos

1. **Listado de comidas**: mostrar una grilla de tarjetas responsivas usando el sistema de grillas y componentes Card de Bootstrap a partir de `GET /comidas` (se recomienda usar el patrón [Estado → Render](/temas/5-dom/3-estado-y-render/)). Cada tarjeta debe incluir:
   - Imagen (`imagen`)
   - Nombre (`nombre`)
   - Categoría o grupo (`grupo`) y/o badges con los tipos de comida (`tipo`)
   - Botón para ver más información / detalle.
2. **Filtro por categoría (`grupo`)**: incluir botones o un menú de selección para filtrar el listado según su grupo (`salados`, `dulces`, `bebidas`) o ver todas las comidas.
3. **Detalle**: al hacer clic en el botón de una comida, consultar su endpoint específico por ID (`/comidas/{id}`) y mostrar su información completa en un **Modal** o panel lateral (**Offcanvas**) de Bootstrap (ver [guía de modales con Bootstrap](/temas/5-dom/4-ejemplo-modal/)):
   - Nombre (`nombre`)
   - Imagen destacada (`imagen`)
   - Descripción (`descripcion`)
   - Región geográfica de origen (`region`)
   - Listado de ingredientes principales (`ingredientes_principales`)

## Opcionales (Power Ups)

1. **Buscador en tiempo real**: agregar un campo de texto para buscar platos por su nombre utilizando el parámetro `?busqueda=...`.
2. **Paginación**: controles para navegar entre páginas (botones "Anterior / Siguiente" o botón "Cargar más"), aprovechando los parámetros `pagina` y `limite` de la API, junto con los metadatos devueltos (`pagina`, `paginas`, `total`).
3. **Sistema de "Likes" o Votos**: incorporar un botón de "Me gusta" o "Votar" en cada tarjeta o en el detalle que consulte e incremente el contador mediante `POST http://api-plataformas-moviles.apps.tec4.ar/contador/{id}` y actualice el número en pantalla.
4. **Spinner de carga y manejo de errores**: mostrar un indicador visual (`spinner-border` de Bootstrap) mientras se esperan las respuestas de la API y un mensaje en pantalla si falla el pedido (ver [guía de estados de carga y manejo de errores](/temas/6-api/guia-loading-y-errores/)).
5. **Ordenamiento**: permitir ordenar los resultados por nombre o grupo de forma ascendente o descendente usando los parámetros `ordenar_campo` y `ordenar_sentido`.

---

## Detalles adicionales

<details>
    <summary>Ejemplo de petición POST con fetch (Power Up: Likes)</summary>

Para enviar un pedido `POST` que sume un like o voto al contador de un plato:

```js
async function darLike(idComida) {
    try {
        const respuesta = await fetch(`http://api-plataformas-moviles.apps.tec4.ar/contador/${idComida}`, {
            method: "POST"
        });
        const datos = await respuesta.json();
        console.log(`Nuevo conteo para ${idComida}:`, datos.count);
        // Actualizar el elemento correspondiente en el DOM
        document.querySelector(`#likes-${idComida}`).textContent = datos.count;
    } catch (error) {
        console.error("Error al registrar el like:", error);
    }
}
```

</details>
