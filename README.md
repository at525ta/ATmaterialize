# ATMaterialize

ATMaterialize is a customized, responsive front-end framework based on
[Materialize CSS 1.0.0](http://materializecss.com). It combines the original
Materialize components and JavaScript with AT-specific styles for grids, cards,
articles, profile cards, colors, spacing, borders, and layout.

The project is published at [at525.0t0.jp](https://at525.0t0.jp).

## Features

- Responsive 12-column CSS grid
- Materialize components and interactive JavaScript
- Cards and profile cards
- Article and code-block typography
- Material color utilities
- Margin, padding, border, and width utilities
- Accordion, navbar, modal, dropdown, toast, sidenav, tabs, tooltip, and more

## Quick start

Include both the stylesheet and JavaScript in a regular HTML document:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="/css/ATmaterialize.css">
    <title>ATMaterialize</title>
  </head>
  <body>
    <main class="container">
      <h1>Hello, ATMaterialize</h1>
    </main>

    <script src="/js/ATmaterialize.js"></script>
  </body>
</html>
```

You can also load the files from the project website:

```html
<link rel="stylesheet" href="https://at525.0t0.jp/css/ATmaterialize.css">
<script src="https://at525.0t0.jp/js/ATmaterialize.js"></script>
```

## Components

### Grid

The grid uses 12 columns at each supported breakpoint:

```html
<div class="row">
  <div class="col s12 m6 l4">One</div>
  <div class="col s12 m6 l4">Two</div>
  <div class="col s12 m6 l4">Three</div>
</div>
```

### Card

```html
<div class="card">
  <div class="card-content">
    <span class="card-title">Card title</span>
    <p>Card content.</p>
  </div>
  <div class="card-action">
    <a href="#">Action</a>
  </div>
</div>
```

### Accordion

```html
<details class="accordion">
  <summary class="accordion-header">Section title</summary>
  <div class="accordion-body">
    <p>Section content.</p>
  </div>
</details>
```

### Profile card

```html
<div class="profileCard">
  <div class="profileCard-header">
    <div class="profileCard-header-img">
      <img src="profile.jpg" alt="Profile">
    </div>
    <h2 class="profileCard-header-name">
      Profile name
      <span>Subtitle</span>
    </h2>
  </div>
  <div class="profileCard-body">
    <p>Profile information.</p>
  </div>
</div>
```

### JavaScript components

The JavaScript bundle exposes Materialize-compatible components through the
global `M` object. Components can be initialized manually:

```js
M.Modal.init(document.querySelectorAll(".modal"));
M.Dropdown.init(document.querySelectorAll(".dropdown-trigger"));
M.Collapsible.init(document.querySelectorAll(".collapsible"));
M.Sidenav.init(document.querySelectorAll(".sidenav"));
M.Tabs.init(document.querySelectorAll(".tabs"));
M.Tooltip.init(document.querySelectorAll(".tooltipped"));
M.ScrollSpy.init(document.querySelectorAll(".scrollspy"));
M.FormSelect.init(document.querySelectorAll("select"));
```

You can initialize components with supported `data-*` attributes automatically:

```js
M.AutoInit();
```

## Utility classes

Common ATMaterialize utilities include:

| Category | Examples |
| --- | --- |
| Spacing | `.margin-0`, `.margin-1rem`, `.margin-top-1rem`, `.padding-1rem` |
| Borders | `.border-0`, `.border-black-1px`, `.border-white-1px` |
| Size | `.width-100` |
| Layout | `.container`, `.row`, `.col`, `.flex`, `.valign-wrapper` |
| Text | `.left-align`, `.right-align`, `.center-align`, `.truncate` |
| Elevation | `.z-depth-0` through `.z-depth-5` |
| Articles | `article`, `.article` |

Utility modules are available separately under [`css/`](css/) as well as
through [`css/ATmaterialize.css`](css/ATmaterialize.css).

## Local development

Clone the repository and open an HTML file directly in a browser:

```bash
git clone https://github.com/at525ta/ATmaterialize.git
cd ATmaterialize
```

There is currently no package manifest or build step. To preview changes while
developing, serve the repository with any static server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Project structure

```text
css/   Stylesheets and utility modules
js/    ATMaterialize JavaScript bundle
docs/  Documentation resources
extras/  Optional third-party resources
```

## Browser support

ATMaterialize is based on Materialize CSS 1.0.0. Use a modern browser for the
responsive grid and interactive components. Features may vary in older
browsers.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for project changes.

## Credits

ATMaterialize is built from and includes customized code from
[Materialize CSS](https://github.com/Dogfalo/materialize).

## License

ATMaterialize and Materialize-derived code are distributed under the MIT
License. See [LICENSE](LICENSE) for details.