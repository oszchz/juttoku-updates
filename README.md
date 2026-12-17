# juttoku-updates

Actualizaciones del panel **Juttoku** para After Effects.

- `latest.json`: la última versión, su tamaño y su firma.
- `releases/juttoku-X.Y.Z.json`: los archivos del panel de esa versión.
- `public-key.txt`: la clave pública con la que el panel comprueba la firma (Ed25519).

El panel solo instala un paquete si:

1. está firmado con la clave de Juttoku,
2. es más nuevo que la versión instalada, y
3. solo trae archivos del panel (html, css, js, jsx y el manifest).

Si algo de eso falla, no cambia nada. Los archivos se escriben únicamente dentro de la carpeta de Juttoku y la versión anterior queda en `.backup`.

Este repositorio no contiene curvas personales ni la clave privada.
