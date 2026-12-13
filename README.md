# BURBULIM – PWA

Aplicación web progresiva para gestión personal de lavandería.

## Archivos
- `index.html`: aplicación original adaptada para PWA.
- `manifest.webmanifest`: nombre, iconos y modo de instalación.
- `sw.js`: caché básica para abrir la aplicación sin conexión después de la primera visita.
- `icons/`: iconos para iPhone y otros dispositivos.

## Publicación desde GitHub + Netlify
1. Crea un repositorio nuevo en GitHub.
2. Sube el contenido de esta carpeta a la raíz del repositorio (no subas la carpeta ZIP).
3. En Netlify, importa el repositorio desde GitHub.
4. Deja el directorio de publicación como `.` y sin comando de compilación.
5. Publica el sitio y abre la URL HTTPS en Safari en tu iPhone.
6. En Safari: Compartir → Agregar a pantalla de inicio.

## Importante sobre los datos
Esta versión conserva la lógica original y guarda órdenes, movimientos y precios en `localStorage` del navegador/dispositivo. Los datos no se sincronizan automáticamente entre iPhone y computadora. Usa la sección **Respaldo** para exportar y restaurar tus datos periódicamente.

Los datos de esta app no se envían a un servidor. El uso de WhatsApp abre un mensaje prellenado; el usuario debe confirmar el envío.
