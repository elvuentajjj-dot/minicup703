# Mini Cup 703 ⚽

Mini-juego web donde Slippy, el mascota del servidor 703, es el portero. Arrastra (deslízalo rápido) el balón hacia la portería para anotar goles. Cada gol acelera el movimiento de Slippy bajo los tres palos.

## Estructura del proyecto

```
.
├── index.html      # Página y lógica del juego (HTML + CSS + JS, todo en un archivo)
└── slippy.png      # Imagen del personaje Slippy usada como portero
```

Todo va en la raíz, sin carpetas.

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (puede ser público o privado, pero para Pages gratis debe ser público).
2. Sube todo el contenido de esta carpeta (`index.html` y la carpeta `assets/`) a la raíz del repositorio, manteniendo la misma estructura.
   - Puedes arrastrar los archivos en la interfaz web de GitHub ("Add file" → "Upload files"), o usar git:
     ```bash
     git init
     git add .
     git commit -m "Mini Cup 703"
     git branch -M main
     git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
     git push -u origin main
     ```
3. En el repositorio, ve a **Settings → Pages**.
4. En "Build and deployment", selecciona como Source: **Deploy from a branch**.
5. Elige la rama `main` y la carpeta `/ (root)`.
6. Guarda. GitHub te dará una URL del estilo:
   ```
   https://TU-USUARIO.github.io/TU-REPO/
   ```
7. Espera 1-2 minutos y abre esa URL: el juego debería cargar con la imagen de Slippy incluida.

## Notas

- No necesitas backend ni build steps: es HTML, CSS y JavaScript puro en un solo archivo (`index.html`), más una imagen.
- Si cambias el nombre de la imagen, actualiza la línea `const SLIPPY_SRC = "slippy.png";` dentro de `index.html`.
- Funciona en escritorio (mouse) y en móvil (touch).
