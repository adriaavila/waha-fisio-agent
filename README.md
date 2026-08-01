# Agente de citas por WhatsApp — Fisioterapia

Agente de IA que atiende WhatsApp, consulta disponibilidad real y **agenda la cita** sin que nadie
del consultorio toque el teléfono.

**Categoría:** Automatización · agentes · **Estado:** demo funcional · **Código:** https://github.com/adriaavila/waha-fisio-agent

## El problema

Un fisioterapeuta no puede contestar mientras trata a un paciente. El mensaje llega a las 11:00,
se responde a las 19:00, y para entonces la persona ya reservó en otro lado. Los chatbots de menú
("marca 1 para agendar") no resuelven nada: no saben qué horarios hay libres de verdad, así que
igual termina un humano abriendo el calendario.

## Qué hace

- **Conversa en español** por WhatsApp con historial por número (últimos 15 mensajes de contexto).
- **Consulta disponibilidad real** en Cal.com (API v2) y la resume en lenguaje natural.
- **Reserva la cita** y la guarda localmente; el LLM llama herramientas (`check_availability`,
  reserva), no improvisa horarios.
- **Recordatorios** automáticos antes de la cita, con control de si ya se enviaron.
- **Webhook de Cal.com** (`/webhook/calcom`) — si la cita se cancela o cambia desde el calendario,
  el agente se entera.
- **Dashboard** (`/dashboard`) para ver conversaciones, reservas y logs; conectar/desconectar la
  sesión de WhatsApp; y cambiar API keys y prompt sin redeploy (se leen desde la base de datos con
  fallback a variables de entorno).
- **Landing pública** incluida (`/`).

## Stack

Python · FastAPI · WAHA (gateway de WhatsApp) · Cal.com API v2 · Gemini u OpenAI (intercambiables)
· SQLite · Jinja2 · Docker

## Por qué está en el portafolio

Es un agente que **completa una transacción**, no uno que responde bonito. La diferencia está en
las herramientas: disponibilidad real, reserva real, webhook de vuelta cuando el calendario cambia.
Es el patrón que se replica en clínicas, academias y talleres.

## Ejecutar

```bash
pip install -r requirements.txt
cp .env.example .env   # completar WAHA, Cal.com y la API key del LLM
uvicorn main:app --reload
```

O con Docker:

```bash
docker build -t fisio-agent . && docker run -p 8000:8000 --env-file .env fisio-agent
```

Necesita un gateway [WAHA](https://waha.devlike.pro/) corriendo y accesible en `WAHA_BASE_URL`.
Variables en [`.env.example`](.env.example). Cambia `DASHBOARD_PASSWORD` y `SESSION_SECRET_KEY`
antes de exponerlo.

---

**Construido por [creativ3](https://allok.fun)** — software y automatización para negocios.
[Ver el portafolio](https://allok.fun/projects) · [Pedir cotización](https://allok.fun/cotizar)
