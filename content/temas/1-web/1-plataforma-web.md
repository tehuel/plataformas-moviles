---
title: "1.1: La plataforma web"
weight: 10
tipo: "apunte"
opcional: false
---

Para empezar a trabajar con la plataforma web es necesario entender el proceso que permite su funcionamiento: qué hace un navegador, cómo viaja la información por HTTP y por qué importan los estándares abiertos.

## Cómo funciona un navegador

¿Qué pasa cuando accedemos desde un navegador a un sitio web?

- Escribimos la URL.
- El navegador consulta al DNS por la IP asociada a esa URL.
- El navegador consulta al servidor web en la IP por el contenido en esa URL, a través de HTTP.
- El servidor web responde la consulta HTTP con el contenido del sitio, generalmente en HTML.
- El navegador procesa, interpreta y muestra ese contenido.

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

Este proceso se puede ver tanto en navegadores de hace 30 años como en navegadores actuales.

## Protocolo HTTP

HTTP, que significa Protocolo de Transferencia de Hipertexto (*Hypertext Transfer Protocol* en inglés), es el protocolo de comunicación utilizado para transferir datos en la web.

- **Cliente y Servidor:** el navegador (cliente) inicia la comunicación y el servidor web responde con el recurso pedido.
- **Solicitud y Respuesta:** cada intercambio tiene un pedido (*request*) con lo que se solicita y una respuesta (*response*) con el resultado.
- **Métodos HTTP:** indican qué acción quiere hacer el cliente (por ejemplo, `GET` para pedir datos o `POST` para enviarlos).
- **Códigos de Estado:** números que resumen cómo salió el pedido (por ejemplo, `200` OK, `404` no encontrado, `500` error del servidor).
- **"Sin Estado" (*stateless*):** cada pedido es independiente; el servidor no recuerda automáticamente los pedidos anteriores.

## Historia y monopolios

Recorremos la historia de los navegadores y las problemáticas que puede tener un monopolio en ese territorio:

- Hace que la web deje de ser estándar.
- Hace que los sitios dejen de funcionar en todos los navegadores.
- Hace que las empresas "sean dueñas" de internet.

## Estándares y especificaciones

Todas las tecnologías que componen la web están definidas por estándares, y eso permite la interoperabilidad y la compatibilidad entre dispositivos y navegadores.

---

## Detalles adicionales

<details>
    <summary>Ejemplos cotidianos (enchufes, talles, husos horarios y tamaño de papel)</summary>

### Fichas de Enchufes

![Mapa mundial de los distintos tipos de fichas y enchufes eléctricos](https://elordenmundial.com/wp-content/uploads/2021/11/Mapa-enchufes-mundo.png)

[Fuente](https://elordenmundial.com/mapas-y-graficos/el-mapa-de-los-enchufes-en-el-mundo/)

### Talles de Zapatillas

![Tabla comparativa de talles de zapatillas en distintos sistemas](https://fitzrovia.com.ar/img/cms/talles%20reebok.jpg)

[Fuente](https://fitzrovia.com.ar/info/13-guia-de-talles)

### Husos Horarios

![Mapa mundial de husos horarios](https://proyectoviajero.com/wp-content/uploads/2022/11/husos_horarios_mundo-XL.jpg)

[Fuente](https://proyectoviajero.com/mapas-mundo/mapa-de-los-husos-horarios/)

### Tamaño de Papel

![Comparativa de tamaños de papel estándar](https://i0.wp.com/vemployed.com/wp-content/uploads/2015/03/tamanosdelpapel.jpg)

[Fuente](https://vemployed.com/tamanos-del-papel/)

</details>

## Referencias

- [MDN — Cómo funciona la Web](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/How_the_Web_works)
- [MDN — Generalidades del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Overview)
- [W3C — Estándares Web](https://www.w3.org/standards/)
