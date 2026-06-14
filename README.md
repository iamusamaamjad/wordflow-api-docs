# WordFlow API Reference

Complete API documentation for all WordFlow services.

**Server:** `187.124.116.253` | **Domain:** `wordflow.site`

---

## Services Overview

| Service | Port | Public URL | Status |
|---------|------|------------|--------|
| [Voice Agent](#1-voice-agent-api) | 3000 | `agent.wordflow.site` | Live |
| [Swarm AI](#2-swarm-ai-api) | 8000 | Internal | Live |
| [Search Tool](#3-search-tool-api) | 3006 | `187.124.116.253/search-tool/` | Live |
| [WordFlow SaaS](#4-wordflow-saas-api) | 3007 | Internal | Live |
| [Auto Outreach](#5-auto-outreach) | 3008 | Internal | Live |
| [Live Chat](#6-live-chat-api) | 3009 | `chat.wordflow.site` | Live |
| [Voice Demo](#7-voice-demo-api) | 3011 | `call.wordflow.site` | Live |
| [UI Control](#8-ui-control-api) | 3091 | `wordflow.site/ui-api` | Live |
| [WhatsApp Gateway](#9-whatsapp-gateway-api) | 3095 | `wordflow.site/whatsapp` | Live |

---

## 1. Voice Agent API

**Base URL:** `https://agent.wordflow.site`  
**Purpose:** Manage AI voice agents powered by Twilio + Qwen S2S

### Authentication
```
Authorization: Bearer <jwt_token>
```
Get token from `POST /api/auth/login`

### Endpoints

#### Health
```http
GET /api/health
```
```json
{ "status": "ok", "agents": 3, "activeCalls": 1 }
```

#### Auth
```http
POST /api/auth/signup
Content-Type: application/json

{ "email": "user@example.com", "password": "pass123", "name": "John" }
```
```http
POST /api/auth/login
Content-Type: application/json

{ "email": "user@example.com", "password": "pass123" }
```
Response: `{ "token": "eyJ...", "user": { "id": 1, "email": "..." } }`

```http
GET /api/auth/me
Authorization: Bearer <token>
```

#### Agents (CRUD)
```http
GET    /api/agents                    # List all agents
POST   /api/agents                    # Create agent
GET    /api/agents/:id                # Get agent
PUT    /api/agents/:id                # Update agent
DELETE /api/agents/:id                # Delete agent
GET    /api/agents/:id/calls          # Call history
POST   /api/agents/:id/reload-greeting  # Refresh TTS greeting
```

**Create Agent Body:**
```json
{
  "name": "Sales Agent",
  "voice": "Chelsie",
  "system_prompt": "You are a helpful sales assistant...",
  "greeting": "Hello! How can I help you today?",
  "language": "en"
}
```

#### Live Call Control
```http
POST /agent/:id/inject-text
Content-Type: application/json

{ "callSid": "CA...", "text": "Tell the customer about our pricing" }
```
```http
POST /agent/:id/incoming-call       # Twilio webhook
POST /agent/:agentId/call/:callSid/prompt   # Inject to phone call
POST /agent/:agentId/widget/:sessionId/prompt  # Inject to widget session
```

#### Leads
```http
POST /leads/submit                  # Public lead form submission
GET  /api/leads                     # Get all leads (auth required)
```

#### Widget Embed
```http
GET /agent/:id/widget.js            # Embeddable JS widget
GET /agent/:id/token                # WebSocket auth token
```

**Embed on any website:**
```html
<script src="https://agent.wordflow.site/agent/YOUR_AGENT_ID/widget.js"></script>
```

---

## 2. Swarm AI API

**Base URL:** `http://localhost:8000`  
**Purpose:** 30-agent Qwen3-max AI for lead analysis, email writing, chat

### Endpoints

#### Health
```http
GET /health
```
```json
{ "status": "ok", "model": "qwen3-max-2026-01-23", "sessions": 15770 }
```

#### Chat
```http
POST /chat
Content-Type: application/json

{
  "message": "Analyze this lead and suggest an email approach",
  "session_id": "optional-session-id-for-history"
}
```
```json
{ "response": "Based on the lead data...", "session_id": "abc123" }
```

#### Lead Analysis
```http
POST /api/analyze-leads
Content-Type: application/json

{
  "leads": [
    { "business": "Dental Clinic Dubai", "email": "info@clinic.ae", "website": "clinic.ae" }
  ]
}
```

#### Batch Email Generation
```http
POST /api/batch-emails
Content-Type: application/json

{
  "leads": [...],
  "template_type": "dental",
  "tone": "professional"
}
```

---

## 3. Search Tool API

**Base URL:** `http://localhost:3006`  
**Dashboard:** `http://187.124.116.253/search-tool/`  
**Purpose:** Google Maps scraper + email outreach + lead CRM

### Endpoints

#### Health & Config
```http
GET /health
GET /api/locations        # Available countries/cities
GET /api/business-types   # Available business categories
GET /api/session          # Current scan session status
GET /api/last-session     # Previous session info
```

#### Scraping
```http
POST /api/start
Content-Type: application/json

{
  "location": "Dubai, UAE",
  "businessType": "dental clinic",
  "maxResults": 100
}
```
```http
POST /api/stop            # Stop current scan
POST /api/reset           # Reset session
POST /api/full-reset      # Full reset + clear data
POST /api/clear-queue     # Clear pending queue
POST /api/city-search     # Search specific city
```

#### Live Progress (SSE)
```http
GET /api/stream           # Real-time scan progress (Server-Sent Events)
GET /api/logs-stream      # Live log stream
GET /api/progress         # Current progress snapshot
```

#### Leads CRM
```http
GET  /api/records         # All scraped leads
GET  /api/leads           # Leads with filters
POST /api/leads/update    # Update lead status/notes
POST /api/leads/ai-compose  # AI-write personalized email for lead
```

#### Email Outreach
```http
GET  /api/outreach/accounts   # Gmail accounts configured
GET  /api/outreach/config     # Outreach settings
POST /api/outreach/config     # Update settings
POST /api/outreach/send       # Send outreach emails
```

---

## 4. WordFlow SaaS API

**Base URL:** `http://localhost:3007`  
**Purpose:** Client management, website analytics, AI chat widget

### Endpoints

#### Client Management
```http
GET    /api/clients           # List all clients
POST   /api/clients           # Add client
PUT    /api/clients/:key      # Update client
DELETE /api/clients/:key      # Remove client
```

**Create Client:**
```json
{
  "name": "Dental Clinic Dubai",
  "website": "https://dentalclinic.ae",
  "whatsapp": "971501234567",
  "plan": "pro"
}
```
Response includes `key` — embed code for client's website.

#### Analytics
```http
GET /api/analytics/:key           # Current analytics for client
GET /api/analytics/:key/history   # Historical data
```

#### Widget & Tracking
```http
GET  /agent.js                    # Universal tracking script
POST /api/track                   # Track pageview/event
POST /api/agent/chat              # AI chat response for widget
```

**Embed on client website:**
```html
<script src="http://localhost:3007/agent.js" data-key="CLIENT_KEY"></script>
```

#### Reports
```http
POST /api/reports/send/:key       # Send WhatsApp/email report to client
GET  /api/portal/:key             # Client analytics portal page
GET  /snippet/:key                # Embed snippet for client
```

#### Config
```http
GET  /api/config                  # Global SaaS config
POST /api/config                  # Update config
```

---

## 5. Auto Outreach

**Port:** 3008  
**Purpose:** Automated daemon — runs 12 countries × 10 business types

This is a background daemon with no REST API. It runs automatically and:
- Polls search-tool for new leads
- Sends emails via Gmail rotation
- Respects rate limits: 28s delay, batch 25, max 1500/day

**Check status via PM2:**
```bash
pm2 logs auto-outreach --lines 50
```

---

## 6. Live Chat API

**Base URL:** `http://localhost:3009`  
**Admin Panel:** `http://localhost:3009/admin` (password: `wordflow2026`)  
**Purpose:** Real-time live chat — WhatsApp-style inbox

### Endpoints

#### Rooms
```http
POST /api/room              # Create chat room
GET  /api/rooms             # List all rooms
GET  /api/room/:id          # Get room + messages
DELETE /api/room/:id        # Delete room
```

**Create Room:**
```json
{ "name": "John Doe", "source": "website" }
```

#### Messages
```http
POST /api/send              # Visitor sends message
POST /api/reply             # Admin replies
```

**Send Message:**
```json
{ "roomId": "room_123", "text": "Hello, I need help" }
```

#### Live Streams (SSE)
```http
GET /api/stream/:roomId     # Visitor — stream messages for their room
GET /api/admin-stream       # Admin — stream all room activity
```

**Connect visitor to live chat:**
```javascript
const es = new EventSource('/api/stream/room_123');
es.onmessage = e => console.log(JSON.parse(e.data));
```

---

## 7. Voice Demo API

**Base URL:** `http://localhost:3011`  
**Public URL:** `https://call.wordflow.site`  
**Purpose:** WebRTC P2P live call between website visitor and owner

### Pages
```
GET /       → Caller page (visitor)
GET /live   → Owner page (accept/decline calls)
```

### Endpoints
```http
GET /api/status
```
```json
{ "owners": 1, "calls": 0, "missedToday": 3 }
```

**WebSocket:** Signaling happens via WebSocket on the same port  
**STUN/TURN:** Uses `openrelay.metered.ca`

---

## 8. UI Control API

**Base URL:** `https://www.wordflow.site/ui-api`  
**Purpose:** Control any visitor's browser in real-time (scroll, highlight, popup, etc.)

### Auth Header
```
x-api-key: wf-ui-2024
```

### Get Connected Device
```http
GET /latest
x-api-key: wf-ui-2024
```
```json
{
  "device_id": "wf_abc123_1234567890",
  "page": "/",
  "ip": "1.2.3.4",
  "tz": "Asia/Karachi"
}
```

### Info Endpoints
```http
GET /health           # Server health
GET /sessions         # All connected browsers
GET /events           # Connection event log
GET /sections         # Available section names
GET /help             # Full API reference (JSON)
```

### Scroll
```http
POST /scroll-up       { "device_id": "...", "pixels": 500 }
POST /scroll-down     { "device_id": "...", "pixels": 500 }
POST /scroll-top      { "device_id": "..." }
POST /scroll-bottom   { "device_id": "..." }
POST /scroll-to       { "device_id": "...", "section": "pricing" }
```

**Available sections:** `home` `results` `features` `how-it-works` `services` `agents` `demo` `ai-call` `pricing` `whatsapp` `faq` `testimonials` `contact`

### Effects
```http
POST /highlight   { "device_id": "...", "selector": "#pricing-plans", "color": "amber", "duration": 3000 }
POST /shake       { "device_id": "...", "selector": ".btn-primary" }
POST /focus       { "device_id": "...", "selector": "#pricing-plans", "zoom": true }
POST /pulse       { "device_id": "...", "selector": ".pricing-card", "color": "amber", "count": 3 }
POST /reset       { "device_id": "..." }
```
**Colors:** `amber` `green` `red` `blue` `purple`

### Notifications
```http
POST /notify      { "device_id": "...", "message": "Special offer!", "type": "info", "duration": 5000 }
POST /popup       { "device_id": "...", "title": "Offer!", "message": "50% off", "type": "success", "btn_text": "Grab it" }
POST /close-popup { "device_id": "..." }
POST /confetti    { "device_id": "...", "duration": 3000 }
```
**Notification types:** `info` `success` `warning` `error`

### Content
```http
POST /set-text    { "device_id": "...", "selector": "h1", "text": "New heading!" }
POST /set-style   { "device_id": "...", "selector": "#hero", "property": "background", "value": "#000" }
POST /set-class   { "device_id": "...", "selector": ".btn", "action": "add", "className": "pulsing" }
```

### Interaction
```http
POST /click       { "device_id": "...", "selector": "#submit-btn" }
POST /type        { "device_id": "...", "selector": "#message", "text": "I want pricing info" }
POST /visibility  { "device_id": "...", "selector": ".banner", "visible": true }
POST /navigate    { "device_id": "...", "url": "https://wordflow.site/#pricing" }
```

### Widget Control
```http
POST /open-widget   { "device_id": "..." }
POST /close-widget  { "device_id": "..." }
POST /start-call    { "device_id": "..." }
POST /pulse-widget  { "device_id": "..." }
```

### Broadcast (All Browsers At Once)
```http
POST /broadcast
x-api-key: wf-ui-2024

{ "action": "scroll_to", "section": "pricing" }
{ "action": "notify", "message": "Flash Sale!", "type": "success" }
{ "action": "confetti", "duration": 3000 }
{ "action": "popup", "title": "Offer", "message": "50% off!", "btn_text": "Grab it" }
```

### Common CSS Selectors

| Element | Selector |
|---------|----------|
| Main heading | `h1` |
| Pricing section | `#pricing-plans` |
| Pricing cards | `.pricing-card` |
| Featured card | `.pricing-card-featured` |
| CTA buttons | `.btn-primary` |
| Hero section | `#home` |
| Navbar | `#navbar` |
| Order form name | `#name` |
| Order form message | `#message` |
| Order form WhatsApp | `#whatsapp` |

---

## 9. WhatsApp Gateway API

**Base URL:** `https://www.wordflow.site/whatsapp`  
**Purpose:** Send WhatsApp messages via REST API

### Endpoints

#### Status
```http
GET /api/status
```
```json
{ "state": "CONNECTED", "connected": true, "phone": "923007711435", "queueDepth": 0 }
```

#### Send Single Message
```http
POST /api/send
Content-Type: application/json

{ "to": "923001234567", "message": "Hello from WordFlow!" }
```
```json
{ "success": true, "to": "923001234567" }
```

#### Bulk Send (Streaming)
```http
POST /api/send-bulk
Content-Type: application/json

{
  "numbers": ["923001234567", "923009876543"],
  "message": "Hello everyone!",
  "delayMs": 2000
}
```
Returns NDJSON stream — one line per message sent:
```
{"to":"923001234567","success":true,"index":1,"total":2}
{"to":"923009876543","success":true,"index":2,"total":2}
{"done":true,"total":2,"sent":2}
```

#### Session Management
```http
GET  /api/qr          # QR code (base64 PNG) for scanning
POST /api/reconnect   # Restart auth / get new QR
POST /api/logout      # Unlink device
```

#### Logs
```http
GET /api/logs                # Last 100 log lines
GET /api/logs/stream         # Live log stream (SSE)
```

**Phone number format:** Country code + number, no `+` or spaces  
`Pakistan: 923001234567` | `UAE: 971501234567` | `USA: 14155551234`

---

## Quick Reference — All Ports

```
localhost:3000  →  Voice Agent        (agent.wordflow.site)
localhost:8000  →  Swarm AI           (internal)
localhost:3006  →  Search Tool        (IP/search-tool/)
localhost:3007  →  WordFlow SaaS      (internal)
localhost:3008  →  Auto Outreach      (daemon, no API)
localhost:3009  →  Live Chat          (chat.wordflow.site)
localhost:3011  →  Voice Demo         (call.wordflow.site)
localhost:3091  →  UI Control         (wordflow.site/ui-api)
localhost:3095  →  WhatsApp Gateway   (wordflow.site/whatsapp)
```
