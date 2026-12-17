# marca.css

Identidad visual común de los aplicativos publicados en carloxmd.github.io: cabecera fija, portada y pie iguales en todas las apps.

## Enlazar

```html
<link rel="stylesheet" href="https://carloxmd.github.io/marca/marca.css?v=1">
```

Cuando cambie este archivo, sube el número de `?v=` en cada app para evitar la caché.

## Bloques

```html
<header class="mc-bar">
  <div class="mc-wrap">
    <a class="mc-brand" href="./">
      <span class="mc-logo" aria-hidden="true">↗</span>
      <span class="mc-name">nombre.</span>
      <span class="mc-ver">v1.0</span>
    </a>
    <a class="mc-back" href="https://carloxmd.github.io/">
      <span aria-hidden="true">←</span>
      <span class="mc-long">Todas las herramientas</span><span class="mc-short">Inicio</span>
    </a>
  </div>
</header>

<section class="mc-hero mc-wrap">
  <p class="mc-eyebrow">Disciplina / Norma</p>
  <h1 class="mc-title">Del X a la <em>Y</em>.</h1>
  <p class="mc-lead">Entrada de dos líneas como máximo.</p>
</section>

<footer class="mc-foot">
  <div class="mc-wrap">
    <p class="mc-foot-id"><b>nombre.</b> <span>Del X a la Y.</span></p>
    <div class="mc-foot-notes">
      <p>Aviso de uso referencial de la norma.</p>
      <p>Fuentes u otras notas (opcional).</p>
    </div>
    <p class="mc-foot-meta">
      <span>MSc. Arq. Carlos Morales Dávila</span>
      <a href="https://github.com/carloxmd/REPO">Código en GitHub</a>
      <a href="https://carloxmd.github.io/">Todas las herramientas</a>
    </p>
  </div>
</footer>
```

El contenido propio de cada app va dentro de un contenedor `mc-wrap` para que el ancho sea el mismo en todas.
