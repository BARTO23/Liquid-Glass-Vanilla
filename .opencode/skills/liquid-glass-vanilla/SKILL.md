# Liquid Glass Vanilla

Skill basada en el proyecto [Liquid-Glass-Vanilla](https://github.com/juanpined0/Liquid-Glass-Vanilla) — efecto de vidrio líquido estilo Apple usando SVG filters + CSS puro.

## Sistema de Filtros SVG

Dos filtros base definidos en un `<svg style="display: none">` en el HTML:

### `#container-glass` — Turbulencia procedural (paneles, cards)
```html
<filter id="container-glass" x="0%" y="0%" width="100%" height="100%">
  <feTurbulence type="fractalNoise" baseFrequency="0.008 0.008" numOctaves="2" seed="92" result="noise" />
  <feGaussianBlur in="noise" stdDeviation="0.02" result="blur" />
  <feDisplacementMap in="SourceGraphic" in2="blur" scale="77" xChannelSelector="R" yChannelSelector="G" />
</filter>
```

### `#btn-glass` — Mapa de ruido pre-generado (botones, elementos pequeños)
```html
<filter id="btn-glass" primitiveUnits="objectBoundingBox">
  <feImage href="data:image/png;base64,<base64-noise>" result="map" />
  <feGaussianBlur in="SourceGraphic" stdDeviation="0.02" result="blur" />
  <feDisplacementMap id="disp" in="blur" in2="map" scale="1" xChannelSelector="R" yChannelSelector="G" />
</filter>
```

## Patrón CSS: Pseudo-elementos

Cada componente glass usa dos pseudo-elementos:

| Capa | Elemento | Rol |
|------|----------|-----|
| 3 (arriba) | `::before` | Brillo interior (`box-shadow` inset blanco) |
| 1 (fondo) | `::after` | Distorsión SVG (`filter` + `backdrop-filter`) |
| 2 (medio) | `.content` | Contenido visible |

### `::before` — Brillo superior
```css
.component::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 0;
  overflow: hidden;
  border-radius: inherit;
  box-shadow:
    inset 2px 2px 0px -2px rgba(255, 255, 255, 0.7),
    inset 0 0 3px 1px rgba(255, 255, 255, 0.7);
  background-color: rgb(255 255 255 / 10%); /* opcional en botones */
}
```

### `::after` — Distorsión
```css
.component::after {
  content: '';
  position: absolute;
  z-index: -1;
  inset: 0;
  border-radius: inherit;
  backdrop-filter: blur(0px);
  -webkit-backdrop-filter: blur(0px);
  filter: url(#container-glass);   /* o #btn-glass */
  -webkit-filter: url(#container-glass);
  overflow: hidden;
  isolation: isolate;
}
```

## Componentes

### Panel / Contenedor (Vanilla)

```html
<div class="glassContainer">
  <!-- contenido -->
</div>
```

```css
.glassContainer {
  position: fixed;     /* o relative */
  display: flex;
  align-items: center;
  justify-content: center;
  width: 300px;
  height: 200px;
  border-radius: 30px;
}
```

### Botón circular (Vanilla)

```html
<button type="button" class="glassBtn">
  <svg>...</svg>
</button>
```

```css
.glassBtn {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  width: 70px;
  height: 70px;
  padding: 15px;
  background: transparent;
  border-radius: 9999px;
  outline: none;
  border: none;
  z-index: 0;
}

.glassBtn svg {
  width: 100%;
  height: 100%;
  stroke: #fff;
}
```

## Background Animado

```css
body {
  background: url(<image>) center center;
  background-size: 400px;
  animation: moveBackground 60s linear infinite;
}

@keyframes moveBackground {
  from { background-position: 0% 0%; }
  to   { background-position: 0% -1000%; }
}
```

## Equivalente en Tailwind

```html
<div class="group relative overflow-hidden rounded-[30px] w-[300px] h-[200px]
  before:absolute before:inset-0 before:z-0 before:overflow-hidden before:rounded-[30px] before:content-['']
  before:[box-shadow:inset_2px_2px_0px_-2px_rgba(255,255,255,0.7),inset_0_0_3px_1px_rgba(255,255,255,0.7)]
  after:absolute after:inset-0 after:isolate after:-z-10 after:overflow-hidden after:rounded-[30px] after:content-['']
  after:[backdrop-filter:blur(0px)]
  after:[filter:url(#container-glass)]">
  <button class="relative z-10 flex items-center justify-center cursor-pointer w-[70px] h-[70px] p-[15px] bg-transparent rounded-full outline-none border-none z-0
    before:absolute before:inset-0 before:z-0 before:overflow-hidden before:rounded-full before:content-['']
    before:[box-shadow:inset_2px_2px_0px_-2px_rgba(255,255,255,0.7),inset_0_0_3px_1px_rgba(255,255,255,0.7)]
    before:bg-white/10
    after:absolute after:inset-0 after:isolate after:-z-10 after:overflow-hidden after:rounded-full after:content-['']
    after:[backdrop-filter:blur(0px)]
    after:[filter:url(#btn-glass)]">
    <svg class="w-full h-full stroke-white" xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M5 12h14"/>
      <path d="M12 5v14"/>
    </svg>
  </button>
</div>
```

## Reglas

- `backdrop-filter: blur(0px)` en `::after` es **obligatorio** — sin esto el SVG filter no tiene nada que distorsionar
- `isolation: isolate` en `::after` evita que el filtro afecte elementos hermanos
- Usar `border-radius: inherit` en los pseudo-elementos o repetir el mismo valor
- El SVG con filtros debe estar en el HTML (oculto con `display: none`)
- Para `#btn-glass` se requiere una imagen PNG base64 de ruido en `feImage`
- El fondo del `body` debe ser una imagen con textura/patrón para que la distorsión sea visible

## Referencias

- Proyecto original: `https://github.com/juanpined0/Liquid-Glass-Vanilla`
- CodePen: Pure CSS iOS 26 Liquid Glass Effect
