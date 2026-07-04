# Documentación del Sistema: Aumenta Solutions

Este documento detalla la arquitectura, flujos de datos, conexiones y configuraciones de seguridad del portal web y el backend de automatización de Aumenta Solutions. Diseñado como manual de referencia para futuros mantenimientos.

---

## 1. Arquitectura General

El ecosistema se divide en 3 capas principales:
1. **Frontend (Portal Web):** Alojado en un servidor estático/Dockploy (URL de producción: `https://mercadoxr.proset63.duckdns.org/`).
2. **Backend (Automatización):** Orquestado en n8n (URL: `https://proset63.duckdns.org/`).
3. **Base de Datos:** Supabase (URL: `https://tnfbhtolcpqajnacmhsp.supabase.co`).

---

## 2. Frontend (Portal Web)
El núcleo del frontend reside en el archivo `index.html`. Está construido usando HTML, CSS, Vanilla JavaScript y empaquetado con Vite.

### Integraciones Clave en el Frontend:
- **Formulario de Captación de Leads:**
  - Código: JavaScript mediante `fetch()`.
  - Acción: Recopila datos del usuario (nombre, email, empresa, etc.) y hace un POST al webhook de n8n.
  - Endpoint de destino: `https://proset63.duckdns.org/webhook/recepcion-leads-v3`
- **Widget de Chatbot (IA):**
  - Código: Se inyecta al final del body utilizando `@n8n/chat`.
  - Endpoint de destino: `https://proset63.duckdns.org/webhook/chatbot-aumenta/chat`
  - Idioma por defecto: Español (`defaultLanguage: 'es'`).

---

## 3. Backend y Automatización (n8n)
Toda la lógica de negocio se gestiona a través de los flujos de n8n.

### Flujos Principales:
1. **Lead Capture & Qualification** (Procesamiento de Presupuestos)
   - **Trigger:** Webhook (`recepcion-leads-v3`).
   - **Lógica:** Recibe el payload del HTML, utiliza **Google Gemini (PaLM)** para analizar la solicitud del lead, guarda un registro de los datos de forma estructurada y redacta un presupuesto adaptado al sector.
   - **Salida:** Envía un correo electrónico al cliente (y con copia opcional) a través del nodo de **Gmail**, y guarda un registro en **Google Sheets / Supabase**.

2. **Chatbot Web Aumenta Solutions** (Asistente Virtual)
   - **Trigger:** Chat Trigger Webhook (`chatbot-aumenta/chat`).
   - **Lógica:** Interfaz conversacional conectada a la IA para responder preguntas frecuentes y ofrecer soporte en tiempo real en la web.

### Credenciales y Autenticación en n8n:
- **Gmail OAuth2 API & Google Sheets OAuth2 API:**
  - Utilizan autenticación OAuth2 directa con Google.
  - *Mantenimiento:* Si la app de Google Cloud está en fase "Testing" o se cambia la contraseña del correo, los tokens caducan. Cuando un flujo falla en el envío de correo, hay que ir a **Credentials** en n8n y hacer clic en **Reconnect** en ambas credenciales.
- **Google Gemini API:**
  - Conexión vía API Key de Google Studio / Vertex.
- **Postgres (Supabase):**
  - Conexión directa a la base de datos de Supabase usando el Host, Usuario, Contraseña y Puerto proporcionados por el panel de configuración de Supabase.

---

## 4. Sistema Anti-Caídas y Monitorización (Watchdogs)

Para garantizar la estabilidad 24/7 y que ningún error pase desapercibido, se han implementado tres sistemas de seguridad que trabajan en paralelo.

### A. Global Error Handler (Flujo en n8n)
- **Propósito:** Actúa como red de seguridad global. Si el flujo de presupuestos falla (ej: token de Gmail caducado), este flujo se dispara.
- **Funcionamiento:** Usa el nodo `Error Trigger` y está asignado en n8n (Settings > Executions > Default Error Workflow).
- **Acción:** Envía un email automático a `roset.pere@gmail.com` indicando qué flujo falló, el ID de ejecución y el mensaje de error técnico.

### B. Supabase Keep-Alive (Flujo en n8n)
- **Propósito:** Evitar que el plan gratuito de Supabase pause el proyecto por inactividad.
- **Funcionamiento:** Un `Schedule Trigger` se ejecuta cada 12 horas. Activa un nodo de PostgreSQL que envía un ping inofensivo (`SELECT 1;`) a Supabase. Esto renueva el contador de actividad de la base de datos eternamente.

### C. UptimeRobot (Monitorización Externa)
- **Propósito:** Alertar de caídas de hardware, caídas de la red, o si el servidor de Hostinger / Dockploy deja de responder.
- **Funcionamiento:** Ping HTTP a `mercadoxr.proset63.duckdns.org` y a `proset63.duckdns.org` cada 5 minutos.
- **Acción:** Envía alertas por correo si algún servicio entra en status 'Down'.

---

## 5. Control de Versiones
El proyecto completo del Frontend está versionado y respaldado en GitHub bajo el repositorio:
`https://github.com/proset/mercadoxr` (Rama `main`).
Cualquier cambio en el código HTML o integraciones debe subirse a este repositorio (mediante `git commit` y `git push`) para que el sistema de despliegue lo replique en producción.
