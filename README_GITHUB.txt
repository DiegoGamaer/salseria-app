SALSERÍA - APLICACIÓN WEB INSTALABLE (PWA)

CONTENIDO
- index.html: programa principal.
- manifest.webmanifest: datos para instalar la aplicación.
- sw.js: funcionamiento básico sin conexión después de la primera carga.
- icons/: iconos de la aplicación.

PUBLICAR EN GITHUB PAGES
1. En tu repositorio, sube TODOS los archivos y carpetas de este paquete.
2. Los archivos deben quedar en la raíz del repositorio: index.html, manifest.webmanifest, sw.js e icons/.
3. En GitHub entra a Settings > Pages.
4. En Build and deployment selecciona Deploy from a branch.
5. Selecciona la rama main y la carpeta /(root), y guarda.
6. Espera a que GitHub Pages publique el sitio.
7. Abre la dirección publicada en Chrome.

INSTALAR
- Android: abre el sitio en Chrome > menú ⋮ > Instalar aplicación o Añadir a pantalla principal.
- Windows: abre el sitio en Chrome > icono Instalar de la barra de direcciones, o menú > Instalar Salsería.

IMPRESORA Y GAVETA
- La conexión USB directa se debe configurar desde Chrome en el computador, en Ajustes > Factura, impresora y gaveta.
- La impresora y gaveta deben ser compatibles con comandos ESC/POS y el puerto de gaveta debe estar conectado a la impresora.
- Si el navegador o el controlador no permiten conexión USB directa, se puede usar la impresión normal del navegador.
- Para imprimir sin ventana en Windows, Chrome debe iniciarse con --kiosk-printing y POS-58 debe ser la impresora predeterminada.
- La apertura automática no se puede garantizar hasta probarla físicamente con esa impresora y esa gaveta.

IMPORTANTE SOBRE LOS DATOS
Este programa guarda los datos en el almacenamiento local del navegador/dispositivo. Publicarlo en GitHub Pages NO sincroniza automáticamente las ventas entre el teléfono y el computador. Usa Copia de seguridad para respaldar y restaurar datos. Para sincronización real se necesita conectar una base de datos en la nube.
