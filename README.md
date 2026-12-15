
# Sistema de Control de Rescate y Adopción Animal - UI Kit

Librería de componentes visuales desarrollada con HTML5 y CSS3 utilizando variables nativas (`:root`).

## 🎨 Design System
Las variables corporativas están definidas en `style.css`:
- **Colores principales:** `--color-primary`, `--color-secondary`
- **Colores de estado:** `--color-success`, `--color-warning`, `--color-danger`

## 🧩 Guía de uso de componentes

### Botones
Combina `.btn` con su modificador de acción:
```html
<button class="btn btn-primary">Primario</button>
<button class="btn btn-secondary">Secundario</button>
<button class="btn btn-danger">Peligro</button>
```

### Formularios
Aplica `.form-control` a `<input>` y `<select>`, acompañado de `<label class="form-label">`:
```html
<label for="campo" class="form-label">Etiqueta</label>
<input type="text" id="campo" class="form-control">
```

### Alertas (Badges)
Usa `.badge` junto con el nivel de urgencia del rescate:
```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```

### Tarjetas (Cards)
Agrupa tarjetas dentro de `.cards-grid` usando la clase `.card`:
```html
<article class="card">
  <div class="card-header">...</div>
  <p>Descripción del caso</p>
  <div class="card-footer">...</div>
</article>
```# Sistema de Control de Rescate y Adopción Animal - UI Kit

Librería de componentes visuales desarrollada con HTML5 y CSS3 utilizando variables nativas (`:root`).

## 🎨 Design System
Las variables corporativas están definidas en `style.css`:
- **Colores principales:** `--color-primary`, `--color-secondary`
- **Colores de estado:** `--color-success`, `--color-warning`, `--color-danger`

## 🧩 Guía de uso de componentes

### Botones
Combina `.btn` con su modificador de acción:
```html
<button class="btn btn-primary">Primario</button>
<button class="btn btn-secondary">Secundario</button>
<button class="btn btn-danger">Peligro</button>
```

### Formularios
Aplica `.form-control` a `<input>` y `<select>`, acompañado de `<label class="form-label">`:
```html
<label for="campo" class="form-label">Etiqueta</label>
<input type="text" id="campo" class="form-control">
```

### Alertas (Badges)
Usa `.badge` junto con el nivel de urgencia del rescate:
```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```

### Tarjetas (Cards)
Agrupa tarjetas dentro de `.cards-grid` usando la clase `.card`:
```html
<article class="card">
  <div class="card-header">...</div>
  <p>Descripción del caso</p>
  <div class="card-footer">...</div>
</article>
```
