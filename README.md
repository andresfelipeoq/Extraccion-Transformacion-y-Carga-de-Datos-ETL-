<div align="center">

# Extracción, Transformación y Carga de Datos (ETL)

**Sitio web interactivo con 8 unidades: de los fundamentos de ETL al gobierno de datos y el proyecto integrador.**

Docente: Ingeniero de Software Andrés Felipe Osorio Quintero

[Ver el curso en YouTube](https://youtube.com/playlist?list=PLHUwbT-erL78&si=vwDFnEQYJ9QEuuKL)

</div>

---

## Descripción

Página web dinámica y responsive, en azul oscuro, plateado y blanco, donde cada unidad es un botón desplegable que muestra sus temas. Cada tema explica qué es y por qué seguirá siendo importante hacia el futuro.

## Unidades

| N.º | Unidad |
|---|---|
| 1 | Fundamentos de ETL y ecosistema de datos |
| 2 | Extracción de datos (E) |
| 3 | Perfilado y evaluación de calidad |
| 4 | Transformación I: limpieza y estructuración (T) |
| 5 | Transformación II: integración y modelado para análisis |
| 6 | Carga (L) y estrategias de actualización |
| 7 | Orquestación, automatización y operaciones (DataOps) |
| 8 | Gobierno, seguridad y proyecto integrador |

## Tecnologías utilizadas

Proyecto construido con **HTML5**, **CSS3** y **JavaScript** puro, sin librerías ni frameworks.

### HTML

| Elemento | Uso |
|---|---|
| `<!DOCTYPE html>`, `<html lang>`, `<head>`, `<body>` | Estructura base del documento |
| `<meta charset>` y `<meta name="viewport">` | Codificación y diseño responsive |
| `<title>`, `<link>`, `<script src>` | Título, hoja de estilos, fuentes y script |
| `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` | Etiquetas semánticas |
| `<h1>`, `<h2>`, `<h3>`, `<p>` | Títulos y párrafos |
| `<a>`, `<button>`, `<input type="search">` | Enlace a YouTube, botones y buscador |
| Atributos `aria-expanded`, `aria-controls`, `aria-label`, `aria-live` | Accesibilidad |
| Atributos `data-*`, `id`, `class`, `target`, `rel` | Datos personalizados, identificación y enlaces |

### CSS

- **Selectores:** de elemento, de clase, de id, de atributo (`[aria-expanded=true]`), descendiente e hijo, y pseudoclases como `:hover`, `:focus-visible` y `:first-child`.
- **Variables personalizadas** declaradas en `:root` (`--bg`, `--ink`, `--a`, `--b`) y usadas con `var()`.
- **Diseño:** Flexbox, CSS Grid (`repeat`, `auto-fill`, `minmax`) y `position: sticky`.
- **Responsive:** `@media (max-width)` y la función `clamp()` para tamaños de texto.
- **Efectos:** `transition`, `transform`, `linear-gradient`, `box-shadow`, `border-radius` y `grid-template-rows` animado para el despliegue.
- **Accesibilidad:** `@media (prefers-reduced-motion)`.
- **Fuentes:** Google Fonts con tipografías alternativas.

### JavaScript

- **Variables y constantes:** `const` y `let`.
- **Estructuras de datos:** arreglos y objetos, con el arreglo `DATA` que contiene todas las unidades.
- **Funciones:** funciones flecha y funciones declaradas.
- **Cadenas:** plantillas literales (template literals).
- **Arreglos:** `map`, `forEach`, `join`, `includes`.
- **DOM:** `getElementById`, `querySelector`, `querySelectorAll`, `closest`, `classList.toggle`, `dataset`, `setAttribute`, `innerHTML` y `scrollIntoView`.
- **Eventos:** `addEventListener` con delegación de eventos para clic y entrada de texto.
- **Seguridad:** función `esc` que escapa caracteres especiales antes de insertar texto.

## Estructura

```text
etl-datos/
├── index.html     Estructura de la página
├── styles.css     Estilos, variables y diseño responsive
├── script.js      Datos de las unidades y comportamiento
└── README.md      Documentación
```

## Publicar en GitHub Pages

1. Sube los cuatro archivos a la raíz de un repositorio público.
2. En **Settings**, **Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. El sitio quedará en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`.

## Editar el contenido

El texto está en el arreglo `DATA` de `script.js`. Cada tema tiene esta forma:

```js
L("Nombre del tema", "Qué es", "Por qué importa hacia el futuro")
```

---

<div align="center">

*Datos confiables, decisiones confiables.*

</div>
