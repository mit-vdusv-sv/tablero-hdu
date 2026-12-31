# Pizarra ejecutiva · Hábitat y Desarrollo Urbano

Copia del código, sin datos ni credenciales de Vivienda. Mantiene las funciones de Novedades, Gestiones, Favoritos, Avisos e Histórico. La API, el libro, anexos y servicio push deben ser independientes. No ejecutar migraciones desde Vivienda.

Configuración: crear un libro vacío y carpeta exclusiva HDU, crear un proyecto Apps Script independiente, configurar SPREADSHEET_ID y DRIVE_FOLDER_ID, ejecutar setup y crear accesos autorizados; desplegar el Web App y configurar public/config.js con su URL. Configurar un Worker y KV nuevos si requiere avisos push. Activar Pages desde GitHub Actions.
