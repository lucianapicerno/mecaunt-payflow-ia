# Configuración del workflow sanitizado

Este archivo conserva la lógica del flujo, pero fue preparado para un repositorio público.

Antes de importarlo en n8n hay que:

1. Vincular una credencial OAuth2 de Gmail.
2. Vincular una credencial de Airtable con permisos de lectura y escritura.
3. Vincular una credencial de OpenAI o usar los créditos administrados por n8n.
4. Reemplazar los placeholders de Airtable:
   - `AIRTABLE_BASE_ID`
   - `AIRTABLE_TABLE_SOLICITUDES`
   - `AIRTABLE_TABLE_EMPRESAS`
   - `AIRTABLE_TABLE_ITEMS`
   - `AIRTABLE_TABLE_APROBACIONES`
   - `AIRTABLE_TABLE_EJECUCIONES`
5. Reemplazar `responsable-interno@example.com` por el correo interno correspondiente.
6. Revisar la etiqueta de Gmail `Solicitudes de pago`.
7. Probar el flujo y publicarlo solo después de validar las credenciales.

## Seguridad aplicada

- Se eliminaron IDs internos de credenciales.
- Se eliminaron webhook IDs, workflow ID, version ID e instance ID.
- Se sustituyeron identificadores de Airtable y el correo personal por placeholders.
- El workflow queda `active: false` para evitar ejecuciones accidentales al importarlo.
