# Wallet Art

Arte público para Wallet Studio. Usa las carpetas para añadir diseños.

| [Logos](logos/) | [Banners](banners/) |
| --- | --- |
| PNG cuadrado de 660 × 660 px con margen para recorte circular | PNG panorámico de 1280 × 400 px con bordes difuminados |
| 11 logos en la colección inicial | 11 banners en la colección inicial |

## Cómo agregar imágenes

1. Sube un archivo a [logos](logos/) o [banners](banners/) en la rama `main`. Usa PNG, JPG o JPEG y nombres sin espacios ni tildes. Guarda cada revisión con un nombre nuevo, por ejemplo `auditorio-v2.png`.
2. Si quieres fijar una recomendación de color, agrega el nombre del banner y su color hexadecimal en [colors.json](colors.json). Por ejemplo, `"auditorio-v2.png": "#211D22"`. Sin esa entrada, Wallet Studio calcula el tono a partir de la imagen.
3. En Wallet Studio pulsa **Sincronizar GitHub**, selecciona el banner y revisa la vista previa antes de actualizar.

Los archivos sueltos en la raíz conservan los enlaces usados por pases antiguos. Mantén esos archivos. Las nuevas versiones van en las carpetas.

Este repositorio es público. Evita subir QR personales, claves de servicio, configuraciones locales o enlaces de emisión.
