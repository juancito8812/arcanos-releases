# Arcanos Mayores — canal de actualización

Este repositorio **no contiene código**: es el espejo público desde el que la app
instalada descarga sus APKs firmados. El código vive en un repositorio privado y
el workflow de release replica aquí cada versión.

- `latest.json` — manifiesto que consulta la app (versión, URL, SHA-256, tamaño).
- `releases/tag/vX.Y.Z` — APK firmado + `.sha256` de esa versión.

La app compara `version` con la instalada; si es mayor, descarga el APK del
manifiesto, verifica `size` y `sha256` y sólo entonces lanza el instalador.
Nunca se instala nada que no coincida con el hash publicado.
