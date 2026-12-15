---
title: "1.2: Protocolo HTTP"
weight: 12
tipo: "apunte"
opcional: false
---

Una página web vive en una computadora remota (el servidor) y la persona la abre desde otra (su navegador). ¿Cómo hacen para pedirse y enviarse esa página y entenderse siempre, sin importar qué dispositivo use cada una?

Mediante **HTTP** (*Hypertext Transfer Protocol*, Protocolo de Transferencia de Hipertexto): un acuerdo común donde —por debajo de botones, colores e imágenes— **lo único que viaja entre navegador y servidor es texto**.

## Cómo viaja una página web

¿Qué pasa desde que escribimos una dirección hasta que vemos la página?

1. Escribimos la URL en el navegador.
2. El navegador consulta al **DNS** para obtener la dirección IP del servidor.
3. El navegador envía un **pedido HTTP** (en texto plano) al servidor.
4. El servidor responde con una **respuesta HTTP** (también en texto), generalmente con el código HTML del sitio.
5. El navegador lee ese texto, lo interpreta y dibuja la página en pantalla.

```goat
.-----------.            .-----.            .----------.
| Navegador |            | DNS |            | Servidor |
'-----+-----'            '--+--'            '----+-----'
      |   1. ¿IP de URL?    |                    |
      |-------------------->|                    |
      |                     |                    |
      |   2. Devuelve IP    |                    |
      |<--------------------|                    |
      |                                          |
      |         3. Solicitud HTTP (GET)          |
      |----------------------------------------->|
      |                                          |
      |         4. Respuesta HTTP (HTML)         |
      |<-----------------------------------------|
      |                                          |
```

Este mismo proceso ocurre en navegadores de hace 30 años y en navegadores actuales.

## Qué viaja realmente por la red

Un intercambio HTTP se ve literalmente así — texto estructurado en líneas:

**Pedido (*Request*) del navegador:**

```http
GET / HTTP/1.1
Host: example.com
```

**Respuesta (*Response*) del servidor:**

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html>
<html>
  <body>
    <h1>Example Domain</h1>
  </body>
</html>
```

No hay nada "mágico": el navegador escribe un pedido de texto, el servidor devuelve texto (HTML, CSS, JavaScript o datos en JSON), y es el navegador quien lo convierte en lo que vemos en pantalla.

## Ideas clave de HTTP

- **Cliente y Servidor:** el navegador (cliente) siempre inicia la comunicación y el servidor responde con lo pedido.
- **Solicitud y Respuesta:** cada intercambio tiene un pedido (*request*) y una respuesta (*response*).
- **Métodos HTTP:** indican qué acción quiere hacer el cliente (por ejemplo, `GET` para pedir datos o `POST` para enviarlos).
- **Códigos de Estado:** un número en la primera línea de la respuesta que resume el resultado (`200` OK, `404` no encontrado, `500` error del servidor).
- **"Sin Estado" (*stateless*):** cada pedido es independiente; el servidor no recuerda automáticamente los pedidos anteriores.

## Detalles adicionales

<details>
    <summary>Ver el texto crudo de HTTP en vivo</summary>

Podés inspeccionar los pedidos y respuestas reales de cualquier sitio desde la pestaña **Network** de las [Herramientas de Desarrollo (DevTools)](/temas/1-web/3-devtools/).

Si querés ver exactamente el texto plano que viaja por la red sin pasar por un navegador, también se puede probar desde una terminal con:

```bash
curl -v http://example.com
```

</details>

## Referencias

- [MDN — Generalidades del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Overview)
- [MDN — Códigos de estado de respuesta HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Status)
