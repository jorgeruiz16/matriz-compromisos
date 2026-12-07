# Matriz de compromisos MPCH 2027–2030

Página estática (HTML/CSS/JS, sin dependencias) que lee la hoja de Google Sheets «Matriz Actividades 2027», pestaña `Matriz`.

## Archivos
- `index.html`: la página.
- `assets/logo-mpch.png` y `assets/eslogan-juntos-haciendo-historia.png`: identidad de la gestión.
- `.nojekyll`: evita el procesamiento de Jekyll en GitHub Pages.

## Publicar en GitHub Pages
1. Cree un repositorio y suba todo el contenido de esta carpeta, incluida `assets/`.
2. Settings > Pages > Source: «Deploy from a branch» > `main` / `(root)` > Save.
3. En 1–2 minutos estará en `https://SU-USUARIO.github.io/NOMBRE-REPO/`.

## Datos
- La hoja debe estar compartida como «Cualquier persona con el enlace: lector».
- Encabezados exactos en la fila 1: `codigo, compromiso, fuente, detalle_fuente, organos_municipales, actores_externos, prioridad_semestres`.
- Varios valores en una celda se separan con `;`. Semestres: `2027-I a 2028-II`.
- El eje (Social, Económica, etc.) se deduce del prefijo del código: S, E, A, I, C, PC, P.
- Cambiar de hoja: edite `SHEET_ID` en `index.html` o use `?sheet=ID&tab=Matriz`.
- Respaldo opcional: guarde la hoja como `data.csv` junto a `index.html`.

## Impresión
Botón «Imprimir / PDF»: imprime solo los compromisos filtrados, en A4 horizontal, con logo, fecha y filtros aplicados.

## Uso local
`python -m http.server 8000` y abrir `http://localhost:8000` (con doble clic el navegador puede bloquear la lectura de la hoja).

## Privacidad
La hoja y la página son públicas: no incluya información interna reservada ni datos personales.
