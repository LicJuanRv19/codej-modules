# codej-modules

Módulos de sitio de **CodeJ** (J, M, 1…). La app los descarga desde aquí para
arreglar o añadir sitios sin publicar una versión nueva del APK.

- `index.json`: la última versión publicada de cada módulo (URL, tamaño, SHA-256 y firma).
- `dist/*.cjm`: los módulos. Cada uno es un zip con `manifest.json` y `classes.dex`.

## Seguridad

Cada `.cjm` está firmado con ECDSA P-256 (SHA-256). La app trae la clave pública y **rechaza**
cualquier módulo cuyo tamaño, SHA-256 o firma no coincida con el índice. La clave privada no
está en este repositorio ni en el de la app.
