# pista-updates

Actualizaciones automáticas de **Pista**.

Pista lee `latest.json` cada vez que se abre. Si la versión es más nueva que la instalada,
baja el paquete de `bundles/`, verifica su tamaño y su SHA-256, y lo usa la próxima vez que se abre.

- `latest.json`: versión actual, archivo, tamaño, sha256 y notas.
- `bundles/pista-<versión>.zip`: código de la app (sin motor de audio ni Electron).

No borres versiones viejas de `bundles/` mientras `latest.json` apunte a ellas.
