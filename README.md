# Matriz de compromisos MPCH 2027–2030

Página estática (HTML/CSS/JS) que se actualiza sola desde Google Sheets. Sin inicio de sesión ni clave.

## Archivos
- `index.html`: la página.
- `assets/logo-mpch.png` y `assets/eslogan-juntos-haciendo-historia.png`.
- `.nojekyll`: para GitHub Pages.

## Publicar en GitHub Pages
1. Suba todo el contenido de esta carpeta (incluida `assets/`) a la raíz de un repositorio.
2. Settings > Pages > Source: «Deploy from a branch» > `main` / `(root)` > Save.
3. En 1–2 minutos estará en `https://SU-USUARIO.github.io/NOMBRE-REPO/`.

## Actualización automática
- La hoja debe estar compartida como «Cualquier persona con el enlace: lector». Si deja de estarlo, la página no podrá leerla.
- Se lee al abrir, cada 5 minutos (`REFRESH_MIN`), al volver a la pestaña, al recuperar internet y con el botón «Actualizar».
- Si la lectura falla, muestra los últimos datos cargados y un aviso.
- Fila 1 de la hoja: `codigo, compromiso, fuente, detalle_fuente, organos_municipales, actores_externos, prioridad_semestres`. Valores múltiples separados por `;`. El eje se deduce del prefijo del código (S, E, A, I, C, PC, P).
- Cambiar de hoja: edite `SHEET_ID` o use `?sheet=ID&tab=Matriz`.
- Respaldo opcional: un `data.csv` (descarga de la hoja) junto a `index.html`, usado solo si falla Google.

## Privacidad
Cualquiera con el enlace de la página o de la hoja puede ver su contenido. Publique solo información que pueda difundirse.

## Uso local
`python -m http.server 8000` y abrir `http://localhost:8000`.


## Versión 2.0 – mejoras de experiencia móvil
- Rediseño visual mobile-first de cabecera, indicadores, navegación y tarjetas de compromisos.
- Cada compromiso incorpora una ficha desplegable con fuente, órganos municipales, actores externos y semestres consignados.
- Se conserva la conexión con Google Sheets, la actualización automática, los filtros, la exportación CSV y la impresión/PDF.
- Se mantienen los archivos de identidad gráfica y la estructura de publicación en GitHub Pages.
