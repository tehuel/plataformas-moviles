---
title: "1.3: Herramientas de desarrollo (DevTools)"
weight: 30
tipo: "apunte"
opcional: false
---

Todos los navegadores modernos incluyen un conjunto de herramientas integradas llamadas **DevTools** (*Developer Tools* o Herramientas de Desarrollo). Son fundamentales para inspeccionar cómo interpreta el navegador una página, detectar errores y probar diseños en distintos tamaños de pantalla.

Para abrirlas sobre cualquier sitio web:

- Presionar `F12` (o `Ctrl + Shift + I` en Windows/Linux, `Cmd + Option + I` en macOS).
- Hacer clic derecho sobre cualquier elemento de la página y elegir **Inspeccionar**.

## Pestaña Elementos (Inspector)

Muestra la estructura HTML interpretada por el navegador y las reglas CSS aplicadas al elemento seleccionado.

- Permite explorar cómo están anidados los elementos y qué clases o atributos tienen.
- Permite editar textos, atributos o estilos **en vivo** para probar cambios rápidos antes de llevarlos al código fuente.

## Vista de dispositivo móvil

Desde el ícono de celular/tablet (*Toggle device toolbar*, o `Ctrl + Shift + M`) se puede simular el tamaño de pantalla de distintos teléfonos y tablets.

- Sirve para verificar que una página se vea y funcione bien en móvil y en escritorio.
- Es útil para pruebas rápidas durante el desarrollo, aunque siempre conviene validar el resultado final en un celular real (por ejemplo, abriendo el enlace publicado en GitHub Pages).

## Pestaña Consola

Muestra mensajes, advertencias y errores que ocurren al cargar o ejecutar una página.

- Cuando trabajemos con JavaScript, la vamos a usar para ver salidas con `console.log()`, detectar errores de ejecución y probar expresiones directamente.

## Pestaña Red (Network)

Registra todos los pedidos HTTP que realiza la página: el documento HTML, hojas de estilo CSS, imágenes y scripts.

- Permite ver si un archivo no se encontró (error `404`), cuánto tardó en cargar o qué datos devolvió un servidor.

---

## Detalles adicionales

<details>
    <summary>Los cambios en DevTools son temporales</summary>

Cualquier modificación que hagamos desde la pestaña **Elementos** o **Estilos** afecta únicamente a la copia cargada en la memoria del navegador. Al recargar la página (`F5`), los cambios desaparecen y el navegador vuelve a cargar los archivos originales.

</details>

## Referencias

- [Chrome DevTools — Documentación oficial](https://developer.chrome.com/docs/devtools/)
- [Chrome DevTools — Simular dispositivos móviles](https://developer.chrome.com/docs/devtools/device-mode/)
- [MDN — Herramientas de desarrollo del navegador](https://developer.mozilla.org/es/docs/Learn/Common_questions/Tools_and_setup/What_are_browser_developer_tools)
