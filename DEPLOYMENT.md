# Despliegue independiente HDU

1. Crear Google Sheet y carpeta Drive nuevos, no reutilizar los de Vivienda.
2. Crear proyecto Apps Script nuevo con Code.gs y DriveFolders.gs, appsscript.json; configurar SPREADSHEET_ID y DRIVE_FOLDER_ID nuevos. Ejecutar setup. Crear accesos autorizados con crearAcceso.
3. Desplegar aplicación web con la misma política institucional de acceso validada por responsables. Configurar API_URL de HDU en public/config.js; PUSH_URL solo con Worker y KV exclusivos.
4. Habilitar GitHub Pages con GitHub Actions. No importar datos de Vivienda.
5. Verificar acceso, roles, edición de prueba en base HDU e integridad. El cambio de clave por HTTP está bloqueado; gestionar accesos exclusivamente desde Apps Script.
