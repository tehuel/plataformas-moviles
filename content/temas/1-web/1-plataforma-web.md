---
title: "1.1: La plataforma web"
weight: 10
tipo: "apunte"
opcional: false
---

Hacer una aplicación distinta para cada celular o computadora multiplica el trabajo y nos ata a cada fabricante. Para evitarlo construimos sobre **la plataforma web**: un servicio que funciona sobre Internet y permite que una misma aplicación corra en cualquier dispositivo porque los navegadores comparten **estándares abiertos**.

<div id="diagrama-web-capas" class="card my-4" tabindex="0">
  <div class="card-body">
    <style>
      #diagrama-web-capas .capa-paso {
        opacity: 0;
        transform: translateY(-6px);
        transition: opacity 0.35s ease, transform 0.35s ease;
      }
      #diagrama-web-capas .capa-paso.visible {
        opacity: 1;
        transform: translateY(0);
      }
    </style>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 384" style="width: 100%; height: auto; display: block;" role="img" aria-label="Diagrama paso a paso: La Web, Navegador, Internet, Otras apps, Red y Redes privadas">
      <defs>
        <marker id="web-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#6c757d" />
        </marker>
      </defs>
      <!-- Paso 2: Navegador (en el DOM va antes que La Web para no taparla) -->
      <g class="capa-paso" data-paso="2">
        <rect x="20" y="16" width="290" height="140" rx="12" fill="#e7f1ff" stroke="#0d6efd" stroke-width="2" />
        <text x="36" y="44" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#084298">Navegador</text>
        <text x="132" y="44" font-family="system-ui, -apple-system, sans-serif" font-size="12.5" fill="#0a58ca">(Chrome, Firefox)</text>
      </g>
      <!-- Paso 1: La Web -->
      <g class="capa-paso visible" data-paso="1">
        <rect x="36" y="62" width="258" height="76" rx="8" fill="#ffffff" stroke="#0d6efd" stroke-width="1.75" />
        <text x="165" y="94" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#0d6efd">La Web</text>
        <text x="165" y="117" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="13" fill="#495057">Páginas y apps (HTML, CSS, JS)</text>
      </g>
      <!-- Paso 3: Internet -->
      <g class="capa-paso" data-paso="3">
        <line x1="165" y1="156" x2="165" y2="184" stroke="#6c757d" stroke-width="2" marker-end="url(#web-arrow)" />
        <rect x="20" y="192" width="460" height="74" rx="12" fill="#d1e7dd" stroke="#198754" stroke-width="2" />
        <text x="250" y="223" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#0f5132">Internet</text>
        <text x="250" y="246" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="13" fill="#146c43">Red mundial que conecta computadoras y servidores</text>
      </g>
      <!-- Paso 4: Otras apps -->
      <g class="capa-paso" data-paso="4">
        <line x1="402" y1="156" x2="402" y2="184" stroke="#6c757d" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#web-arrow)" />
        <rect x="324" y="16" width="156" height="140" rx="12" fill="#f8f9fa" stroke="#adb5bd" stroke-width="1.75" stroke-dasharray="6 4" />
        <text x="402" y="72" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#495057">Otras apps</text>
        <text x="402" y="96" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="12.5" fill="#6c757d">Correo, chat,</text>
        <text x="402" y="115" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="12.5" fill="#6c757d">juegos, etc.</text>
      </g>
      <!-- Paso 5: Red -->
      <g class="capa-paso" data-paso="5">
        <line x1="250" y1="266" x2="250" y2="294" stroke="#6c757d" stroke-width="2" marker-end="url(#web-arrow)" />
        <rect x="20" y="302" width="680" height="66" rx="12" fill="#e9ecef" stroke="#6c757d" stroke-width="2" />
        <text x="360" y="331" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#212529">Red</text>
        <text x="360" y="353" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="13" fill="#495057">Cables, fibra óptica, Wi-Fi, antenas 4G / 5G</text>
      </g>
      <!-- Paso 6: Redes privadas -->
      <g class="capa-paso" data-paso="6">
        <line x1="598" y1="266" x2="598" y2="294" stroke="#6c757d" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#web-arrow)" />
        <rect x="496" y="192" width="204" height="74" rx="12" fill="#f8f9fa" stroke="#adb5bd" stroke-width="1.75" stroke-dasharray="6 4" />
        <text x="598" y="218" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="700" font-size="17" fill="#495057">Redes privadas</text>
        <text x="598" y="238" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="12.5" fill="#6c757d">LAN, intranet escolar,</text>
        <text x="598" y="254" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-size="12.5" fill="#6c757d">impresoras, llamadas / SMS</text>
      </g>
    </svg>
    <div class="d-flex flex-wrap justify-content-center align-items-center gap-2 mt-3">
      <button type="button" id="btn-paso-anterior" class="btn btn-sm btn-outline-secondary">← Anterior</button>
      <span id="diagrama-web-contador" class="small text-body-secondary px-2">1 / 6</span>
      <button type="button" id="btn-paso-siguiente" class="btn btn-sm btn-primary">Siguiente →</button>
      <button type="button" id="btn-paso-todos" class="btn btn-sm btn-outline-secondary">Ver todo</button>
    </div>
  </div>
</div>
<script>
  (() => {
    const contenedor = document.querySelector("#diagrama-web-capas");
    const capas = contenedor.querySelectorAll(".capa-paso");
    const contador = document.querySelector("#diagrama-web-contador");
    const btnAnterior = document.querySelector("#btn-paso-anterior");
    const btnSiguiente = document.querySelector("#btn-paso-siguiente");
    const btnTodos = document.querySelector("#btn-paso-todos");
    let pasoActual = 1;
    const totalPasos = 6;
    function actualizar() {
      capas.forEach((capa) => {
        const paso = Number(capa.dataset.paso);
        capa.classList.toggle("visible", paso <= pasoActual);
      });
      contador.textContent = `${pasoActual} / ${totalPasos}`;
      btnAnterior.disabled = pasoActual === 1;
      btnSiguiente.disabled = pasoActual === totalPasos;
      btnTodos.textContent = pasoActual === totalPasos ? "Reiniciar" : "Ver todo";
    }
    btnAnterior.addEventListener("click", () => {
      if (pasoActual > 1) {
        pasoActual--;
        actualizar();
      }
    });
    btnSiguiente.addEventListener("click", () => {
      if (pasoActual < totalPasos) {
        pasoActual++;
        actualizar();
      }
    });
    btnTodos.addEventListener("click", () => {
      pasoActual = pasoActual === totalPasos ? 1 : totalPasos;
      actualizar();
    });
    contenedor.addEventListener("keydown", (e) => {
      if (e.key === "ArrowRight" && pasoActual < totalPasos) {
        pasoActual++;
        actualizar();
      } else if (e.key === "ArrowLeft" && pasoActual > 1) {
        pasoActual--;
        actualizar();
      }
    });
    actualizar();
  })();
</script>

## Qué hace un navegador

Un **navegador web** (como Firefox, Chrome o Safari) es el programa que traduce el código que recibe desde un servidor en una página interactiva que podemos ver y usar.

No importa si la persona entra desde un celular, una tablet o una computadora de escritorio: el mismo sitio funciona en todos lados porque los navegadores siguen reglas comunes.

## Historia y monopolios

La web nació en 1990 y evolucionó junto con los navegadores (incluso todavía se puede visitar [el primer sitio web de 1991: info.cern.ch](https://info.cern.ch/)):

- **1990:** Primer navegador web.
- **1993:** Primer navegador popular (Mosaic).
- **1994:** Netscape.
- **1995:** Internet Explorer.
- **2004:** Firefox.
- **2008:** Google Chrome.

A lo largo de esa historia, cuando un solo navegador domina el mercado aparece el problema del **monopolio**:

- Hace que la web deje de ser estándar.
- Hace que los sitios dejen de funcionar en todos los navegadores.
- Hace que las empresas "sean dueñas" de internet.

![Gráfico de cuota de mercado de navegadores web entre 2009 y 2025](/img/browser-yearly-2009-2025.png)

## Estándares y especificaciones

Todas las tecnologías que componen la web (HTML, CSS, JavaScript, [HTTP](/temas/1-web/http/)) están definidas por **estándares abiertos**. Eso garantiza:

- **Compatibilidad:** un mismo sitio funciona en distintos navegadores y dispositivos.
- **Accesibilidad:** cualquier persona puede usar la web con herramientas de asistencia.
- **Seguridad:** reglas claras y auditables sobre cómo se ejecutan los sitios.
- **Evolución:** las tecnologías mejoran sin romper los sitios ya existentes.

## Detalles adicionales

<details>
    <summary>Ejemplos cotidianos de estándares (enchufes, talles, husos horarios y tamaño de papel)</summary>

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
- [W3C — Estándares Web](https://www.w3.org/standards/)
- [StatCounter — Cuota de mercado de navegadores (2009–2025)](https://gs.statcounter.com/browser-market-share#yearly-2009-2025)
- [Wikipedia — Sitios web creados antes de 1995](https://en.wikipedia.org/wiki/List_of_websites_founded_before_1995)
