# codej-modules

Módulos de sitio de **CodeJ** (Javtiful, MissAV, 123AV…). La app los descarga desde aquí para
arreglar o añadir sitios sin publicar una versión nueva del APK.

- `index.json`: la última versión publicada de cada módulo (URL, tamaño, SHA-256 y firma).
- `dist/*.cjm`: los módulos. Cada uno es un zip con `manifest.json` y `classes.dex`.

## Seguridad

Cada `.cjm` está firmado con ECDSA P-256 (SHA-256). La app trae la clave pública y **rechaza**
cualquier módulo cuyo tamaño, SHA-256 o firma no coincida con el índice. La clave privada no
está en este repositorio ni en el de la app.

## Publicar una versión

No se edita nada a mano. Desde el proyecto de la app:

1. Cambia el código del módulo en `modules/<sitio>/` y sube `version` y `versionCode` en
   `modules/<sitio>/src/main/module/manifest.json` (`critical: true` si es un arreglo urgente).
2. Ejecuta `gradlew publishModules`: compila, firma y actualiza `index.json` y `dist/` aquí.
3. Haz commit y push de este repositorio. La app lo verá en la siguiente comprobación.
