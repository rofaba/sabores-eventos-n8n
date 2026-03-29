Proyecto: Sabores & Eventos – n8n AI Automation

Importar workflow_chatbot.json en n8n.

Requisitos:
- Credenciales configuradas:
  - Telegram Trigger (bot activo)
  - Google Sheets / Calendar / Gmail
  - Redis (chat memory)
  - Google Gemini

Entradas / Salidas:
- Entrada: Telegram (texto, audio, imagen)
- Salida: respuestas vía Telegram + acciones (Calendar, Gmail, Sheets)

Notas técnicas:
- Memoria: Redis usando chat_id como sessionKey
- Base de conocimiento: Google Sheets + HTTP Request (web)
- Agendamiento: Google Calendar (getAll + create)
- Confirmación: Gmail tool
- Multimodal:
  - Imagen → Gemini → JSON → Code → Sheets
  - Audio → transcripción → agente
- Guardrails implementados en system prompt

Pruebas mínimas:
- pricing / paquetes
- menú
- agendamiento (fecha/hora)
- imagen
- audio
- prompt injection / off-topic

No incluye API keys.