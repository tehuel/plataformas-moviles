# Plan de mejoras y simplificación del curso

Objetivo rector: **que cada tema se entienda de la forma más simple posible**, evitando sintaxis duplicadas, saltos sin puente entre unidades y carga innecesaria de TPs.

---

## 1. Correcciones rápidas y bugs

- [ ] **Botón de presentaciones roto en U3** (`3-css/slides/_index.md`): eliminar el archivo vacío (hoy genera un botón *"Ver Presentaciones"* que lleva a una página en blanco) y definir si se mantiene `slides/` para U1–U2 o se retira Reveal.js.
- [ ] **Mixed Content en TP de API** (`6-api/tp-api.md`): cambiar el enlace `http://api-plataformas-moviles.apps.tec4.ar/` a `https://` para que no falle al publicar en GitHub Pages.
- [ ] **Bug `splice` + filtro en Estado → Render** (`5-dom/3-estado-y-render.md`): reemplazar `tareas.splice(indice, 1)` por `tareas = tareas.filter((item) => item !== tarea)` (evita borrar el ítem equivocado con filtro activo y elimina un método no visto en U4).
- [ ] **Consistencia de API DOM moderna**:
  - `5-dom/guia-modal.md`: reemplazar `onclick="abrirDetalle(...)"` inline por `addEventListener`.
  - `static/demos/google-sheets.html`: reemplazar `innerText`, `appendChild` y `getElementById` por `textContent`, `append()` y `querySelector`.
- [ ] **Título duplicado en `/trabajos-practicos/`** (`layouts/trabajos-practicos/list.html`): evitar que Unidad 7 (`tipo: "tp"`) se renderice dos veces seguidas.
- [ ] **Erratas menores**:
  - `3-css/tp-bootstrap-grilla.md`: alinear el HTML inicial con el apunte (`col-*` en vez de `col`, quitar `container-sm g-0` y `<meta http-equiv="X-UA-Compatible">`).
  - `4-js/2-listas.md`: corregir variables sin declarar en el bloque `<details>` (`listaDeNumeros`, `nuevaLista`).
  - `5-dom/tp-tablero.md`: agregar `id`s faltantes en el HTML inicial de puntajes y botones.
  - `3-css/slides/1-css/_index.md`: corregir `:focused` → `:focus` (si se conservan slides).

---

## 2. Simplificación y rebalanceo por unidad

### Unidad 1: La web y el entorno de trabajo
- [ ] **Diagnóstico inicial** (`1-web/actividad-diagnostico.md`): alinear preguntas al foco web y quitar teoría ajena al curso (ISA, compilado/interpretado, tipado estático/dinámico, paradigmas).
- [ ] **Aclaraciones de arranque**: en `1-web/2-github.md` aclarar que se empieza creando archivos desde la web de GitHub; en `1-web/tp-github.md` indicar que el `index.html` es una plantilla para copiar/pegar que se verá en U2.

### Unidad 2: HTML
- [ ] **Alinear apunte y TP** (`2-html/1-estructura-y-semantica.md`, `2-html/tp-html.md`): quitar del TP etiquetas no enseñadas (`<dl>`, `<table>`, `<blockquote>`) o sumarlas al apunte; mencionar etiquetas sin cierre (`<img>`, `<input>`) y sumar un ejemplo mínimo de `<form>` / `<ul>` / `<a>` en el ejemplo completo.

### Unidad 3: CSS y diseño responsivo *(reducir de 6 TPs a 2)*
- [ ] **CSS: Box Model** (`3-css/1-sintaxis-y-selectores.md`): sumar explicación breve + diagrama `goat` de `margin`, `padding`, `border` y `content`.
- [ ] **Podar TPs opcionales redundantes/artificiales**: eliminar o archivar `tp-especificidad.md` (fuerza `!important`), `tp-media-queries.md` (pide `@media print`, `dppx`, `hover: none` en contradicción con el enfoque Bootstrap) y `tp-bootstrap-intro.md` (se solapa con los otros dos TPs de Bootstrap y pide componentes antes del apunte `3.3`).
- [ ] **Consolidar TPs obligatorios**: dejar `tp-selectores.md` (ajustando el bonus a selectores enseñados) + `tp-bootstrap-grilla.md` (corto) y `tp-bootstrap-layout.md` (o fusionarlos en un único TP de Bootstrap). Revisar orden de `weight`.

### Unidad 4: JavaScript *(compactar y tender puente a U5)*
- [ ] **Fundamentos y archivos externos** (`4-js/1-sintaxis-y-funciones.md`, `4-js/2-listas.md`):
  - Recortar la teoría inicial (Front/Back, compilado/interpretado, tipado) para arrancar más rápido con código.
  - Sumar `const`, `null`/`undefined`, `===`, *template strings* (`` `${}` ``), `camelCase`, `console.log()` y cómo separar código en `<script src="app.js">`.
  - Enseñar una sola forma de declarar funciones (`function nombre() {}`) en `4.1` y presentar `(x) => ...` solo al introducir callbacks en `4.2`.
  - Quitar `do...while` (`4.1`) y matrices `[][]` (`4.4`).
- [ ] **Compactar TPs de U4 (hoy 4 TPs / 44 funciones)**: reducir a **2 TPs enfocados** (1 de funciones acotado sin forzar 3 sintaxis + 1 de listas y objetos alineado a lo que usa U5: `filter`, `map`, `sort`, búsqueda).
- [ ] **Corregir trampa de mutación en tests** (`tp-listas.md`, `tp-objetos.md`, `tp-listas-y-objetos.md`): evitar que mutar el dato de ejemplo compartido (`sort`, `delete`) rompa los `console.log` siguientes.

### Unidad 5: DOM y eventos *(ordenar y eliminar solapamientos)*
- [ ] **Ejemplos concretos en `5.1`** (`5-dom/1-dom-y-eventos.md`): agregar un bloque corto de código mostrando `textContent`, `classList`, `style` y `disabled`.
- [ ] **Reordenar y podar TPs**:
  - Mover `tp-tablero.md` a `weight: 15` (justo después de `5.1`).
  - Eliminar `tp-lista-compras.md` (se solapa con `tp-lista-contactos.md` y parte de HTML hardcodeado) o convertirlo en ejercicio guiado de `5.2`.
  - Si se mantiene `tp-editor.md` como opcional, simplificar su código inicial quitando `switch` y `dataset`.

### Unidad 6: APIs HTTP *(recortar `6.3` y reforzar `tp-api`)*
- [ ] **Aclarar `respuesta.json()` antes de `JSON.parse()`** (`6-api/2-json.md`): evitar la confusión de aplicar `JSON.parse()` sobre el resultado de `fetch`.
- [ ] **Alivianar `6-api/3-pedidos-http.md`** (hoy 315 líneas con 8 `<details>`): eliminar la duplicación de `try/catch` derivando a `guia-carga-y-errores.md`, y reducir `.then()` y `POST` a lo mínimo indispensable.
- [ ] **Reforzar andamiaje de `6-api/tp-api.md`**: incluir ejemplo real del JSON de `GET /comidas` y `GET /comidas/{id}`, aclarar si el filtro por categoría es por endpoint o en JS, sumar un HTML base mínimo y acotar los 6 bonus tracks.

### Unidad 7: Trabajo integrador y ubicación de guías
- [ ] **Reubicar guías cruzadas**: mover `guia-query-params.md` de U7 a U6 (ya la requiere `tp-api.md`) y `guia-google-sheets.md` de U6 a U7 (se usa solo en el integrador).
- [ ] **Pulido menor en U7**: quitar la lista manual duplicada de guías en `7-integrador/_index.md` (ya las lista el layout), unificar la lectura segura en `guia-localstorage.md` y sumar `try/catch` en `guia-query-params.md`.

---

## 3. Estructura del sitio, recursos y mantenimiento

- [ ] **Navegación del sitio**:
  - `layouts/_default/list.html`: agrupar visualmente **Apuntes**, **Trabajos Prácticos** y **Guías opcionales** dentro de cada unidad.
  - `layouts/_default/single.html`: agregar navegación **Anterior / Siguiente** al pie de cada página.
- [ ] **Actualizar `content/recursos.md`**: podar hostings de backend (Railway, Render, InfinityFree) y APIs con API key/backend (Maps, MercadoPago); sumar **MDN JavaScript**, **Bootstrap 5.3**, **API de Comidas Argentinas** y enlazar la guía propia de Google Sheets.
- [ ] **Imágenes hotlinkeadas** (descargar a `static/img/`):
  - `1-web/1-plataforma-web.md`:
    - `https://elordenmundial.com/wp-content/uploads/2021/11/Mapa-enchufes-mundo.png`
    - `https://fitzrovia.com.ar/img/cms/talles%20reebok.jpg`
    - `https://proyectoviajero.com/wp-content/uploads/2022/11/husos_horarios_mundo-XL.jpg`
    - `https://i0.wp.com/vemployed.com/wp-content/uploads/2015/03/tamanosdelpapel.jpg`
  - `2-html/1-estructura-y-semantica.md`:
    - `https://i.pinimg.com/736x/ce/27/da/ce27daa6646f005c7cfb8cfe88ba7f27.jpg`
- [ ] **Imágenes huérfanas en `static/img/`** (eliminar o reutilizar):
  - `argentina-gob-ar-lg.png`, `argentina-gob-ar-md.png`, `argentina-gob-ar-sm.png`
  - `armored-core-6.jpg`, `ejercicioPokeAPI.png`, `ejemplofetch.png`, `github-nuevo-archivo.png`
  - `html-semantico.png`, `http.png`, `tp-1-repositorio.png`
