---
title: "GitHub dentro de VS Code"
weight: 10
tipo: "guia"
opcional: true
---

En los primeros trabajos prácticos subíamos archivos manualmente desde la web de GitHub. Para el **Trabajo Integrador en equipo**, trabajar directamente desde **Visual Studio Code** permite editar cómodamente, sincronizar cambios con el resto del grupo y mantener el historial ordenado sin pisarse archivos.

> **Requisitos previos:** tener instalado [Git](https://git-scm.com/downloads) en la computadora y una cuenta de GitHub (ver [1.2: Git, GitHub y GitHub Pages](/temas/1-web/2-github/)).

## 1. Clonar el repositorio del equipo

Antes de empezar, un integrante crea el repositorio en GitHub y agrega al resto del equipo desde **Settings → Collaborators**.

Luego, cada integrante descarga una copia local en VS Code:

1. Abrir VS Code e iniciar sesión en GitHub desde el ícono de **Cuentas** (esquina inferior izquierda).
2. Abrir la paleta de comandos con `Ctrl + Shift + P` (o `Cmd + Shift + P` en macOS).
3. Escribir y elegir **`Git: Clone`** → **`Clone from GitHub`**.
4. Seleccionar el repositorio del equipo y elegir una carpeta en la computadora donde guardarlo.
5. Al terminar, hacer clic en **Open** para abrir el proyecto.

## 2. El ciclo diario de trabajo

Todo el flujo básico se maneja desde el panel **Control de Código Fuente** (*Source Control*, ícono de ramas en la barra lateral o `Ctrl + Shift + G`):

```goat
.--------.     .--------.     .-----------.     .--------.     .-------------.
|  Pull  |---->| Editar |---->| Stage (+) |---->| Commit |---->| Sync (Push) |
'--------'     '--------'     '-----------'     '--------'     '-------------'
```

1. **Antes de empezar a programar (`Pull`)**: hacer clic en el menú `...` del panel de Control de Código Fuente → **Pull** (o en el ícono de sincronizar en la barra inferior) para traer lo último que subió el resto del equipo.
2. **Editar y probar**: trabajar normalmente sobre los archivos del proyecto. En el panel irán apareciendo los archivos modificados.
3. **Preparar los cambios (*Stage*)**: pasar el mouse sobre cada archivo modificado y hacer clic en **`+`** para incluirlo en el próximo commit.
4. **Guardar un punto en el historial (*Commit*)**: escribir un mensaje breve y descriptivo (por ejemplo, `"Agregar buscador por nombre"`) y presionar **Commit**.
5. **Subir a GitHub (`Sync Changes` / `Push`)**: presionar el botón **Sync Changes** para enviar nuestros commits al repositorio remoto y recibir cambios nuevos si hubiera.

## 3. Reglas mínimas para no pisarse en equipo

- **Hacer `Pull` siempre antes de empezar** y **`Commit` + `Sync`** al terminar cada bloque de trabajo.
- **Commits chicos y frecuentes**: mejor varios commits claros que uno gigante al final de la semana con todo mezclado.
- **Dividir archivos o tareas**: coordinar en el [Tablero Kanban](/temas/7-integrador/guia-kanban/) quién trabaja en qué parte (por ejemplo, una persona en estilos/HTML y otra en la lógica de la API) reduce al mínimo los conflictos.
- **No subir archivos rotos a `main`**: probar que la página cargue sin errores en DevTools antes de hacer `Push`.

---

## Detalles adicionales

<details>
    <summary>Configurar nombre y correo de Git la primera vez</summary>

Si es la primera vez que usamos Git en esa computadora, VS Code puede pedir configurar nombre y correo para firmar los commits. Se hace una sola vez desde la terminal integrada de VS Code (`` Ctrl + ` ``):

```bash
git config --global user.name "Nombre Apellido"
git config --global user.email "email@ejemplo.com"
```

</details>

<details>
    <summary>¿Qué hacer si aparece un conflicto al sincronizar?</summary>

Un **conflicto** (*merge conflict*) ocurre cuando dos integrantes editaron las **mismas líneas** del mismo archivo. No es un error grave: Git simplemente pide decidir qué versión conservar.

1. VS Code resalta el archivo en rojo y marca ambos bloques de código (`Current Change` = nuestra versión local, `Incoming Change` = la versión de GitHub).
2. Sobre el bloque marcado aparecen botones para elegir: **Accept Current**, **Accept Incoming**, **Accept Both**, o podemos editar el resultado manualmente.
3. Guardar el archivo, marcarlo con **`+`** (*Stage*), hacer **Commit** y luego **Sync Changes**.

</details>

<details>
    <summary>Equivalente en comandos de terminal</summary>

Los botones de VS Code ejecutan por detrás los comandos estándar de Git:

| Acción en VS Code | Comando en terminal |
| :--- | :--- |
| `Git: Clone` | `git clone <url-del-repo>` |
| Ver archivos modificados | `git status` |
| `Pull` (traer cambios) | `git pull` |
| `Stage` (`+`) | `git add <archivo>` |
| `Commit` | `git commit -m "Mensaje descriptivo"` |
| `Push` / `Sync Changes` | `git push` |

</details>

---

## Referencias

- [Using Git source control in VS Code (Documentación oficial)](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Working with GitHub in VS Code (Documentación oficial)](https://code.visualstudio.com/docs/sourcecontrol/github)
- [GitHub Docs: Acerca de Git y GitHub (en español)](https://docs.github.com/es/get-started/start-your-journey/about-github-and-git)
- [Libro Pro Git (referencia completa en español)](https://git-scm.com/book/es/v2)
- [Learn Git Branching (práctica interactiva en español)](https://learngitbranching.js.org/?locale=es_AR)
