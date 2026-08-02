# Resultados de pruebas

Fecha de cierre: 2 de agosto de 2026.

| # | Caso | Entrada / acción | Resultado esperado | Resultado observado | Estado |
|---|---|---|---|---|---|
| 1 | Camino feliz | Correo válido con IVA e IRAE; decisión `Aprobar` | Crear registros, esperar HITL, enviar al cliente y cerrar en éxito | Aviso enviado al cliente; confirmación al responsable; Airtable actualizado | OK |
| 2 | Rechazo humano | Solicitud válida; decisión `Rechazar` | No contactar al cliente; estado `Rechazada por humano` | Confirmación interna indica que no se envió aviso | OK |
| 3 | Corrección humana | Solicitud válida; decisión `Corregir` | No contactar al cliente; estado `Requiere datos` | Estado final de revisión y sin aviso al cliente | OK |
| 4 | Datos incompletos | Solicitud sin información obligatoria | Detener antes del HITL y derivar a manejo de error | La validación impide continuar y se activa la ruta de error | OK |
| 5 | Empresa inexistente | Remitente no registrado como empresa activa | No ejecutar el proceso de negocio y registrar incidencia | La rama negativa deriva al manejo de error | OK |
| 6 | Duplicado | Reprocesar un correo con el mismo `Message ID` | Finalizar sin crear registros duplicados | El IF de duplicado corta el flujo | OK |
| 7 | Error técnico | Fallo controlado en una operación de Airtable | Registrar ejecución de error y notificar internamente | Ruta `Normalizar error → Ejecución Error → Gmail interno` ejecutada | OK |

## Evidencia principal

- `01_workflow_completo.png`: arquitectura implementada en n8n.
- `02_workflow_camino_aprobado.png`: ejecución aprobada.
- `03_email_aprobacion.png` y `04_formulario_hitl.png`: validación humana.
- `06_email_cliente.png`: salida final.
- `07_rechazo_humano.png`: camino alternativo sin contacto al cliente.
- `08_ruta_error.png`: resiliencia ante fallos.
- `09_dashboard_kpis.png`: KPI y tasa de errores.

## Observación de métricas

El snapshot final de Airtable registró 21 ejecuciones: 13 exitosas, 7 con error y 1 en curso. Por eso la tasa de éxito fue 61,90 % y la tasa de error 33,33 %; el porcentaje restante correspondía a la ejecución en curso.
