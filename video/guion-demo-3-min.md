# Guion para video demo - 3 minutos

## 0:00-0:20 - Presentación

“Este proyecto se llama Mecaunt PayFlow IA. Automatiza solicitudes de pago recibidas por Gmail usando n8n, Airtable, OpenAI y un punto de aprobación humana.”

Mostrar brevemente el canvas completo de n8n.

## 0:20-0:50 - Trigger y prevención de duplicados

Mostrar el Gmail Trigger y explicar que procesa únicamente correos no leídos con la etiqueta `Solicitudes de pago`. Señalar el control por `Message ID` y la búsqueda de empresa activa.

## 0:50-1:20 - IA y memoria

Abrir el nodo OpenAI y mostrar que usa GPT-4o mini, un prompt dinámico y JSON Schema. Mostrar el nodo de validación y luego Airtable con las tablas vinculadas.

## 1:20-2:05 - Human-in-the-loop

Mostrar el correo de aprobación, abrir el formulario con Aprobar / Rechazar / Corregir y explicar que el flujo queda esperando. Elegir `Aprobar` en una ejecución preparada.

## 2:05-2:30 - Resultado final

Mostrar el correo enviado al cliente y la confirmación al responsable. Mostrar el estado final en Airtable.

## 2:30-2:50 - Resiliencia

Señalar las conexiones hacia la ruta de error y mostrar un registro de ejecución con resultado Error. Aclarar que la ruta registra el fallo y envía una notificación interna.

## 2:50-3:00 - Dashboard y cierre

Mostrar el dashboard o la Shared View de KPI con tasa de éxito y error. Cerrar indicando que el sistema integra las cuatro categorías obligatorias y mantiene trazabilidad de extremo a extremo.

## Antes de grabar

- Ocultar credenciales y API keys.
- Cerrar pestañas personales.
- Usar zoom suficiente para leer nombres de nodos.
- Grabar en 1080p si es posible.
- Subir a Drive, YouTube no listado o Loom y pegar el enlace en `links/enlaces-publicos.md` y `README.md`.
