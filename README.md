# Tarjeta de Cumpleaños Interactiva

## Estructura de carpetas para subir a GitHub

```text
tarjeta-cumpleanos-33/
├── index.html
├── README.md
└── assets/
    ├── mi-audio.mp3
    ├── amor-de-mi-vida.mp3
    └── foto.jpg
```

## Dónde va cada cosa

1. **`index.html`** (en la raíz de la carpeta): Es la página principal de la tarjeta interactiva. No le cambies el nombre.
2. **`assets/mi-audio.mp3`**: Tu nota de voz felicitándola. Si tu archivo tiene otro formato o nombre (por ejemplo `audio.m4a`), colócalo dentro de `assets/` y actualiza `src="assets/mi-audio.mp3"` en `index.html`.
3. **`assets/amor-de-mi-vida.mp3`**: La canción *Amor de Mi Vida* de Maluma dentro de la carpeta `assets/`.
4. **`assets/foto.jpg`**: Una foto de ustedes dentro de la carpeta `assets/`.

## Cómo subirlo a GitHub y publicarlo con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `tarjeta-cumpleanos-33`).
2. Sube el contenido de `tarjeta-cumpleanos-33/` (que `index.html` quede en la raíz del repositorio, no dentro de una subcarpeta extra).
3. Ve a **Settings > Pages**.
4. En **Branch**, selecciona `main` y carpeta `/ (root)`, luego guarda.
5. Espera un minuto y abre el enlace que te genera GitHub Pages en tu celular para probarlo.