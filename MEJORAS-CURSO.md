# Sugerencias de Mejora del Curso

Revisión de temas, enfoque y consistencia con foco en cubrir **lo mínimo necesario de fundamentos** para llegar al **Trabajo Integrador** (web app frontend, responsiva, conectada a una API y desarrollada en equipo).

---

## Prioridad 1 — Impacto directo para llegar bien al Integrador

- [ ] **1. Patrón de eventos en elementos generados dinámicamente**
  - **Archivo:** `content/temas/5-dom/2-dom-dinamico-y-estado.md`
  - **Detalle:** Ampliar el ejemplo de `Estado → Render` para incluir un botón por cada ítem creado dentro del `forEach` (por ejemplo, eliminar o marcar completada una tarea). Destraba `tp-lista-contactos`, `tp-api` y el Integrador.

- [ ] **2. Actualizar componentes de Bootstrap + utilidades esenciales**
  - **Archivo:** `content/temas/3-css/3-bootstrap-componentes.md`
  - **Detalle:**
    - Agregar `Navbar`, `Formularios` (`form-control`, `form-select`, `input-group`), `Spinner` y `Alert` (y `Modal` breve para vistas de detalle).
    - Sumar una sección corta de utilidades de espaciado y flex (`m-*`, `p-*`, `gap-*`, `d-flex`, `img-fluid`) que ya se usan en los TPs de Unidad 5 y 6.
    - Mover `Carousel` a `## Detalles adicionales`.

- [ ] **3. Agregar Box Model como fundamento en CSS**
  - **Archivo:** `content/temas/3-css/1-sintaxis-y-selectores.md`
  - **Detalle:** Incluir una explicación breve y visual de `margin`, `padding`, `border` y `content` antes de pasar a Bootstrap, para que las utilidades de espaciado y la grilla tengan sentido conceptual.

- [ ] **4. Mejorar el ejemplo práctico de Unidad 6**
  - **Archivo:** `content/temas/6-api/4-ejemplo-picsum.md`
  - **Detalle:** Mostrar el flujo real que piden los TPs y el Integrador: `fetch` de una **lista** JSON (Picsum tiene `/v2/list?limit=12`, sin cambiar de API), mostrar/ocultar un **spinner** de Bootstrap, renderizar **cards** en grilla responsiva y mostrar errores en un `<div class="alert">` en el DOM en lugar de `alert()`.

- [ ] **5. Guía mínima de Git colaborativo para el Integrador**
  - **Archivos:** `content/temas/1-web/2-github.md` o nueva sección/guía en `content/temas/7-integrador/_index.md`
  - **Detalle:** Flujo mínimo local/equipo (`clone`, `pull`, `commit`, `push` y regla básica de hacer `pull` antes de arrancar / dividir archivos) para que los grupos de 2–3 personas no se pisen código.

---

## Prioridad 2 — Consistencia, fundamentos faltantes y ajuste de TPs

- [ ] **6. Completar fundamentos básicos en Unidad 4 (JS)**
  - **Archivos:** `content/temas/4-js/1-sintaxis-y-funciones.md`, `content/temas/4-js/2-listas.md`
  - **Detalle:**
    - Introducir `const` vs `let`, `null`/`undefined`, comparación estricta (`===` en vez de `==`), *template strings* (`` `...${x}...` ``) y unificar ejemplos a `camelCase` (reemplazando `MiVariable` / `MiPrimeraFuncionSuma`).
    - Explicar brevemente cómo incluir JS externo (`<script src="app.js">`) y por qué se coloca al final del `<body>` (o con `defer`).

- [ ] **7. Unificar convenciones del DOM entre Unidad 5 y 6**
  - **Archivos:** `content/temas/5-dom/1-dom-y-eventos.md`, `content/temas/5-dom/2-dom-dinamico-y-estado.md`, `content/temas/6-api/4-ejemplo-picsum.md`
  - **Detalle:** Mantener una sola convención en todos los ejemplos: `textContent` (en lugar de mezclar `innerText`/`textContent`) y `append()` (en lugar de mezclar `append`/`appendChild`).

- [ ] **8. Ajustar el Bonus Track 1 de PokéAPI**
  - **Archivo:** `content/temas/6-api/tp-api.md`
  - **Detalle:** El endpoint `/pokemon?limit=151` solo devuelve `{ name, url }`, no imagen ni tipos. Aclarar el bonus (por ejemplo, construir la URL del sprite oficial por ID, pedir detalle solo al hacer clic, o usar una página más chica como 20 pokémon) para evitar que choquen contra 151 `fetch` en paralelo no vistos en clase.

- [ ] **9. Explicitar la separación en archivos (`index.html` + `app.js` + `styles.css`)**
  - **Archivos:** `content/temas/5-dom/2-dom-dinamico-y-estado.md` o `content/temas/6-api/tp-api.md`
  - **Detalle:** Dejar claro cuándo y cómo pasar del `<script>` inline de los primeros TPs a archivos separados antes de arrancar el Integrador.

- [ ] **10. Revisar el peso de Unidad 4 (4 clases + 4 TPs de consola)**
  - **Archivo:** `content/temas/4-js/_index.md`
  - **Detalle:** Evaluar si conviene compactar `4.1` (sintaxis/funciones) o `4.3` (objetos) o marcar alguno de sus TPs como opcional/repaso según el nivel del curso, para liberar tiempo en Unidad 5 (DOM) y Unidad 6 (APIs).

---

## Prioridad 3 — Opcionales y mantenimiento

- [ ] **11. Sumar `localStorage` como detalle adicional**
  - **Archivos:** `content/temas/6-api/2-json.md` o `content/temas/7-integrador/_index.md`
  - **Detalle:** Un `<details>` corto mostrando `localStorage.setItem` / `getItem` combinado con `JSON.stringify` / `JSON.parse`, útil para grupos del Integrador que quieran guardar favoritos o historial sin backend.

- [ ] **12. Afinar preguntas del diagnóstico inicial**
  - **Archivo:** `content/temas/1-web/actividad-diagnostico.md`
  - **Detalle:** Revisar preguntas más alejadas del foco web (ej. arquitectura/juego de instrucciones de procesador) si se busca alinear el diagnóstico 100% al curso.

- [ ] **13. Limpieza técnica pendiente en `README.md`**
  - **Archivo:** `README.md`
  - **Detalle:** Descargar y alojar localmente en `static/img/` las 5 imágenes hotlinkeadas y limpiar las 9 imágenes huérfanas sin referencias.
