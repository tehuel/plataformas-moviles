---
title: "2.2: Rutas relativas y absolutas"
weight: 20
tipo: "apunte"
opcional: false
---

Al construir un sitio web necesitamos referenciar otros archivos o direcciones: imágenes (`src`), enlaces a otras páginas (`href`), hojas de estilo CSS o archivos JavaScript. La forma en que escribimos esa ubicación se llama **ruta** (*path*).

## Rutas absolutas

Una **ruta absoluta** indica la dirección completa de un recurso en la web, incluyendo el protocolo (`https://`) y el dominio.

```html
<!-- Enlace a un sitio externo -->
<a href="https://developer.mozilla.org/es/">Documentación en MDN</a>

<!-- Imagen alojada en otro servidor -->
<img src="https://ejemplo.com/imagenes/logo.png" alt="Logo de ejemplo">
```

Se usan cuando apuntamos a sitios externos o recursos alojados en otro servidor (como un CDN).

## Rutas relativas

Una **ruta relativa** indica la ubicación de un archivo **partiendo desde la carpeta del archivo actual**. No incluye dominio ni protocolo, por lo que sigue funcionando aunque movamos el proyecto de carpeta o lo publiquemos en GitHub Pages.

Supongamos la siguiente estructura de carpetas en un repositorio:

```text
mi-repositorio/
├── index.html
├── css/
│   └── estilos.css
├── img/
│   └── foto.png
└── tp-html/
    └── index.html
```

Desde `mi-repositorio/index.html`:

- **Misma carpeta:** `archivo.html` o `./archivo.html`
- **Entrar en una subcarpeta:** `img/foto.png` o `css/estilos.css`

Desde `mi-repositorio/tp-html/index.html`:

- **Subir a la carpeta padre (`..`):** `../index.html`
- **Subir y entrar en otra carpeta:** `../img/foto.png`

```html
<!-- Desde tp-html/index.html -->
<a href="../index.html">Volver al inicio</a>
<img src="../img/foto.png" alt="Foto de ejemplo">
```

## Errores frecuentes al publicar en GitHub Pages

- **Rutas locales de la computadora:** nunca usar rutas como `C:\Users\...\foto.png` o `/home/.../foto.png`. Esos archivos solo existen en nuestra máquina y se rompen al abrir el sitio en otro dispositivo.
- **Mayúsculas y minúsculas:** Windows no distingue entre `Foto.PNG` y `foto.png`, pero los servidores web (incluido GitHub Pages) **sí distinguen**. Conviene usar siempre nombres en minúscula y sin espacios.
- **Barra inicial `/` en rutas de proyecto:** escribir `/img/foto.png` busca desde la raíz del dominio (`https://usuario.github.io/img/foto.png`), omitiendo el nombre del repositorio (`/mi-repositorio/`). Usar rutas relativas sin barra inicial (`img/foto.png` o `../img/foto.png`) evita este problema.

---

## Detalles adicionales

<details>
    <summary>Anatomía de una URL</summary>

Una dirección web completa (URL) se compone de varias partes:

```text
https://usuario.github.io/mi-repositorio/tp-html/index.html?orden=asc#seccion-2
└─┬─┘   └───────┬───────┘└──────────────┬─────────────────┘└────┬────┘└───┬─────┘
protocolo    dominio                   ruta                 parámetros  ancla
```

- **Protocolo (`https://`):** define cómo se transfieren los datos.
- **Dominio (`usuario.github.io`):** identifica al servidor.
- **Ruta (`/mi-repositorio/...`):** ubica el recurso dentro del servidor.
- **Parámetros (`?orden=asc`):** datos adicionales opcionales (muy usados en APIs HTTP).
- **Ancla o fragmento (`#seccion-2`):** apunta a un elemento con ese `id` dentro de la misma página.

</details>

## Referencias

- [MDN — ¿Qué es una URL?](https://developer.mozilla.org/es/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL)
- [MDN — Trabajar con archivos (rutas relativas)](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/Dealing_with_files)
- [MDN — Elemento <a>](https://developer.mozilla.org/es/docs/Web/HTML/Element/a)
