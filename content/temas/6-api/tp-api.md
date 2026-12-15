---
title: "Aplicación con API externa"
weight: 50
tipo: "tp"
opcional: false
---

## Objetivo

Construir una aplicación web con HTML, CSS (Bootstrap) y JavaScript que consuma la **[API de Comidas Argentinas](http://api-plataformas-moviles.apps.tec4.ar/)** implementando el patrón de **listado y detalle** junto con **filtrado por categoría**. Esta API pública ofrece un catálogo de comidas y bebidas típicas argentinas (con imagen, descripción, región e ingredientes), permite filtrar, buscar, ordenar, paginar y registrar votos, e incluye documentación interactiva para explorar y probar sus endpoints.

## Formato de entrega

- Crear un directorio `tp-api/` en el repositorio de entregas y subir un archivo `tp-api/index.html`, junto con los archivos JS y CSS correspondientes.
- Verificar el diseño y el funcionamiento de la aplicación en el modo responsive de las herramientas de desarrollo (DevTools) y abriendo la URL de GitHub Pages desde un celular.

## Consigna

1. **Listado de comidas**: mostrar una grilla de tarjetas responsivas a partir de `GET /comidas`. Cada tarjeta debe incluir:
   - Imagen (`imagen`)
   - Nombre (`nombre`)
   - Categoría (`grupo`) y/o tipos de comida (`tipo`)
   - Botón para ver el detalle.
2. **Filtro por categoría (`grupo`)**: permitir filtrar el listado según su grupo (`salados`, `dulces`, `bebidas`) o ver todas las comidas.
3. **Detalle**: al seleccionar una comida, consultar `/comidas/{id}` y mostrar su información completa en un **Modal** (ver [guía de modales con Bootstrap](/temas/5-dom/guia-modal/)) o en una **página de detalle** (ver [guía de parámetros en la URL](/temas/7-integrador/guia-query-params/)):
   - Nombre (`nombre`)
   - Imagen (`imagen`)
   - Descripción (`descripcion`)
   - Región geográfica de origen (`region`)
   - Ingredientes principales (`ingredientes_principales`)

## Bonus track

1. **Spinner de carga**: mostrar un indicador visual mientras se esperan las respuestas de la API (ver [guía de estados de carga y manejo de errores](/temas/6-api/guia-carga-y-errores/)).
2. **Manejo de errores**: mostrar un mensaje en pantalla si falla algún pedido a la API (ver [guía de estados de carga y manejo de errores](/temas/6-api/guia-carga-y-errores/)).
3. **Ordenamiento**: permitir ordenar los resultados por nombre o grupo de forma ascendente o descendente (`ordenar_campo` y `ordenar_sentido`).
4. **Buscador en tiempo real**: agregar un campo de texto para buscar platos por su nombre (`busqueda`).
5. **Paginación**: agregar controles para navegar entre páginas usando los parámetros `pagina` y `limite` de la API.
6. **Sistema de "Likes" o Votos**: incorporar un botón para votar cada comida mediante `POST /contador/{id}` y actualizar el contador en pantalla (ver [6.3: Pedidos HTTP y fetch](/temas/6-api/3-pedidos-http/)).
