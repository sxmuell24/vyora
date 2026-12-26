VYORA 1.4 — actualización de cámara, galería y edición

Archivos:
- index.html
- sw.js

Cambios:
- Editor de entrenamientos en una sola pantalla.
- Permite modificar nombre, fecha, ejercicios, series, peso y repeticiones.
- Permite añadir y quitar ejercicios y series.
- Dos opciones para fotos: cámara (capture environment) y galería.
- Cada foto muestra fecha y tiene botón Eliminar con confirmación.
- Se conserva el almacenamiento local existente y la base IndexedDB de fotos (vyora_photos).
- Se actualizó el nombre de caché del service worker para forzar la descarga de los archivos nuevos.

Instalación:
1. Descomprime el ZIP.
2. En el repositorio GitHub de VYORA, reemplaza index.html y sw.js.
3. Haz Commit changes y espera a que GitHub Pages publique.
4. Cierra la app y vuelve a abrirla. No borres los datos del navegador ni desinstales la PWA.

Importante:
Haz una copia de seguridad JSON antes de actualizar. La edición y la gestión de fotos deben probarse en el teléfono. La cámara directa depende de que Android/Chrome conceda permiso y de que la PWA se ejecute en un contexto seguro (HTTPS).
