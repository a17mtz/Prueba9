
# Memorama – Deploy rápido (GitHub Pages)

## Archivos incluidos
- index.html (página principal)
- images_base64_hd.js (imágenes en base64)
- Tarjeta-8.png (logo cabecera)
- Memorama_cara-8.png (cara/reverso de las cartas)

## Publicar en GitHub Pages
1) Crea un repositorio nuevo en GitHub (por ejemplo: `memorama-mi`).
2) Sube estos 4 archivos a la **raíz** del repositorio.
3) Ve a **Settings → Pages**. En "Build and deployment":
   - Source: *Deploy from a branch*
   - Branch: `main` / Folder: `/ (root)`
   - Guarda.
4) La URL quedará: `https://TU-USUARIO.github.io/memorama-mi/`

Si ves 404, revisa:
- El archivo se llama **index.html** exactamente (minúsculas).
- La ruta de los archivos coincide con mayúsculas/minúsculas.
- Estás usando la URL con el **nombre del repositorio** al final.
- Pages está activado en Settings.
