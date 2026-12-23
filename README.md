# Ventas de plaza

App web para llevar el inventario y las ventas de un puesto. Se toma una foto de lo vendido,
la app reconoce el producto, lo descuenta y suma costo y ganancia por día.

- **Datos:** se guardan solo en el teléfono (IndexedDB). La copia de seguridad se saca desde Inventario.
- **Reconocimiento:** corre en el mismo teléfono con MediaPipe (`lib/`), sin servidor ni pagos por uso.
- **Publicación:** GitHub Pages, desde la rama `main`.

Al cambiar `app.js`, sube la versión `?v=AAAAMMDDx` en `index.html` y en `sw.js`.
Al cambiar algo de `lib/`, sube `PESADO` en `sw.js`.
