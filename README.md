# Matriz de compromisos MPCH 2027–2030

Página estática que lee la hoja de Google Sheets «Matriz Actividades 2027» (pestaña `Matriz`).

## Publicar en GitHub Pages
1. Cree un repositorio (por ejemplo `matriz-compromisos`) y suba `index.html`, `.nojekyll` y este `README.md`.
2. Settings > Pages > Source: «Deploy from a branch» > `main` / `(root)` > Save.
3. En 1–2 minutos estará en `https://SU-USUARIO.github.io/matriz-compromisos/`.

## Datos
- La hoja debe estar compartida como «Cualquier persona con el enlace: lector».
- Encabezados exactos en la fila 1: `codigo, compromiso, fuente, detalle_fuente, organos_municipales, actores_externos, prioridad_semestres`.
- Varios valores en una celda se separan con `;`. Semestres: `2027-I a 2028-II`.
- Para cambiar de hoja: edite `SHEET_ID` en `index.html` o use `?sheet=ID&tab=Matriz`.

## Respaldo opcional
Descargue la hoja como CSV (Archivo > Descargar > CSV) y guárdela como `data.csv` junto a `index.html`. La página la usará solo si no puede leer Google Sheets.

## Uso local
Abrir `index.html` con doble clic (`file://`) puede bloquear la lectura de la hoja. Use un servidor local:
`python -m http.server 8000` y abra `http://localhost:8000`.

## Privacidad
La hoja y la página son públicas: no incluya información interna reservada ni datos personales.
