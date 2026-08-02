# Checklist final de entrega

## Archivos ya preparados

- [x] PDF con los cinco criterios de la rúbrica.
- [x] Diagrama de arquitectura.
- [x] Manual de tablas vinculadas y esquemas JSON.
- [x] Matriz comparativa de costos.
- [x] Documentación de seguridad, resiliencia y HITL.
- [x] JSON sanitizado de n8n.
- [x] Evidencias de pruebas.
- [x] Shared View pública de KPI.
- [x] Vista pública de solicitudes.

## Único paso pendiente: video demo

1. Grabar un video de aproximadamente 3 minutos siguiendo `video/guion-demo-3-min.md`.
2. Subirlo a Google Drive, YouTube no listado o Loom.
3. Verificar que el enlace abra sin solicitar permisos especiales.
4. Reemplazar `PENDIENTE` en `links/enlaces-publicos.md`.
5. Reemplazar el texto pendiente del video en `README.md`.

## Publicación en GitHub

1. Crear un repositorio público llamado `mecaunt-payflow-ia`.
2. Subir el contenido de esta carpeta respetando la estructura.
3. Abrir el repositorio en una ventana privada y comprobar:
   - que el PDF abre;
   - que el JSON se descarga;
   - que las imágenes se ven;
   - que las dos Shared Views abren;
   - que el video abre.
4. Entregar en Coderhouse la URL pública del repositorio, no una URL de un archivo individual.

## Seguridad antes de enviar

- [x] No se incluyen API keys ni secretos OAuth.
- [x] El JSON público no contiene credential IDs, webhook IDs, instance ID ni IDs reales de Airtable.
- [x] El workflow sanitizado queda inactivo al importarse.
- [ ] Confirmar que el video no muestra credenciales ni pantallas de configuración sensibles.
