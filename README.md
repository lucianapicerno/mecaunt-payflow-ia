# Mecaunt PayFlow IA

Ecosistema de automatización para procesar solicitudes de pago recibidas por Gmail, extraer datos con IA, registrarlos en Airtable, solicitar aprobación humana y notificar al cliente únicamente cuando corresponda.

## Caso de uso

El flujo reemplaza un proceso manual de lectura, transcripción y aprobación de obligaciones de pago. Recibe correos en lenguaje natural, identifica empresa, período, conceptos, importes, monedas y vencimientos, valida la información y mantiene trazabilidad de punta a punta.

## Stack obligatorio integrado

- **Orquestador:** n8n.
- **Base de datos / memoria:** Airtable.
- **Procesamiento IA:** OpenAI GPT-4o mini con JSON Schema y Structured Outputs.
- **Canal de salida:** Gmail.
- **Human-in-the-loop:** Gmail Send and Wait con opciones Aprobar, Rechazar y Corregir.

## Flujo principal

1. Gmail Trigger toma mensajes no leídos con la etiqueta `Solicitudes de pago`.
2. Se normalizan IDs, remitente, asunto y cuerpo.
3. Se controla duplicidad por `Message ID`.
4. Se busca una empresa activa por email.
5. GPT-4o mini extrae un JSON estructurado.
6. Un nodo Code valida período, ítems, importes, monedas y fechas.
7. Airtable registra la solicitud, sus ítems y la aprobación pendiente.
8. El flujo espera una decisión humana.
9. Solo una aprobación envía el aviso al cliente.
10. Airtable registra el estado final y el resultado técnico.
11. Los fallos se derivan a una ruta común de error con registro y aviso interno.

## Enlaces públicos

- **Dashboard público de KPI:** https://airtable.com/appQKBvzQqr3UH0Qa/shrUvjQ3a1pPgy05C
- **Vista pública de solicitudes:** https://airtable.com/appQKBvzQqr3UH0Qa/shrFqGnRgOrsqCgLj
- **Video demostrativo:** https://drive.google.com/file/d/1x-6DFWVocF66qhhcEANR4rLMW38dc2Zd/view?usp=sharing

## Entregables

- `docs/Entrega_Final_Mecaunt_PayFlow_IA.pdf`: documentación integral alineada con la rúbrica.
- `docs/diagrama-arquitectura.png`: mapa visual del sistema.
- `workflow/mecaunt-payflow-final-sanitizado.json`: respaldo técnico sin credenciales ni identificadores privados.
- `tests/resultados-pruebas.md`: matriz de pruebas funcionales y caminos infelices.
- `evidencias/`: capturas seleccionadas del flujo, HITL, salida y dashboard.
- `video/guion-demo-3-min.md`: guion listo para grabar el video obligatorio.

## Seguridad

El JSON público está sanitizado. Las credenciales OAuth, API keys, tokens e identificadores internos no están incluidos. El workflow importado queda inactivo hasta que el implementador vincule sus propias credenciales y recursos.

## Estado

Versión final validada mediante pruebas de aprobación, rechazo, corrección, duplicados, datos incompletos, empresa inexistente y error técnico. El único paso manual pendiente es grabar el video, subirlo y reemplazar el placeholder del enlace.
