# Referencia de API y Agentes (Frontend a Workers)

Este documento detalla cómo el proyecto frontend (Next.js) debe interactuar con los Cloudflare Workers y Agentes de IA implementados en este repositorio.

## 1. Conexión a los Agentes de IA (Vía WebSockets/RPC)

El SDK de `@cloudflare/ai-chat` y `agents` nos provee hooks de React para conectarnos directamente a los Durable Objects desde componentes de cliente en Next.js. No necesitas hacer `fetch` manual.

### Instalación requerida en el Frontend
```bash
npm install agents @cloudflare/ai-chat
```

---

### A. Agente de Ventas (Chatbot IA con Gemini)
Este Agente maneja el historial del chat y responde utilizando `gemini-3.0-flash-preview` actuando como un experto en Neuroventas. Además, descuenta automáticamente los tokens del usuario.

**Hook de conexión:**
```tsx
"use client";
import { useChatAgent } from "@cloudflare/ai-chat/react";

export function SalesChat({ userId }: { userId: string }) {
  const { messages, input, handleInputChange, handleSubmit } = useChatAgent({
    agent: "SalesAssistantAgent",
    // El 'name' debe ser exactamente el ID del usuario para aislar su historial y balance
    name: userId, 
  });

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          <strong>{m.role}:</strong> {m.content}
        </div>
      ))}
      
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
        <button type="submit">Enviar</button>
      </form>
    </div>
  );
}
```

*Nota sobre costos:* Cada mensaje enviado cuesta **1 token**. Si envías un mensaje que contiene una imagen adjunta (soporte de `parts`), costará **2 tokens**. Si el usuario se queda sin saldo, el Agente devolverá un error en stream notificando la falta de saldo directamente en el array de `messages`.

---

### B. Agente de Créditos (Balance en Tiempo Real)
Este agente es un Durable Object puro (no de chat) que gestiona el estado en vivo de los tokens del usuario (`trialTokens`, `subscriptionTokens`, `additionalTokens`).

**Hook de conexión:**
```tsx
"use client";
import { useAgent } from "agents/react";

interface CreditState {
  trialTokens: number;
  subscriptionTokens: number;
  additionalTokens: number;
  subscriptionExpirationDate: string | null;
}

export function UserBalance({ userId }: { userId: string }) {
  const agent = useAgent<CreditState>({
    agent: "CreditAgent",
    name: userId,
  });

  const state = agent.state;

  if (!state) return <p>Cargando balance...</p>;

  const total = state.trialTokens + state.subscriptionTokens + state.additionalTokens;

  return (
    <div>
      <p>Tokens Totales Disponibles: {total}</p>
      <ul>
        <li>Prueba: {state.trialTokens}</li>
        <li>Suscripción: {state.subscriptionTokens}</li>
        <li>Adicionales: {state.additionalTokens}</li>
      </ul>
    </div>
  );
}
```

*Nota:* Al registrarse un usuario nuevo y conectarse por primera vez a su `CreditAgent`, el sistema le otorgará automáticamente **5 tokens de prueba**.

---

## 2. Comunicación Servidor-a-Worker (El Wrapper RPC Genérico)

Para evitar problemas de compatibilidad local (`Durable Object RPC is not yet supported between multiple dev sessions`) y maximizar el rendimiento en producción, la comunicación desde los **Server Actions de Next.js** hacia los Agentes (Durable Objects) utiliza un wrapper inteligente.

### Uso de `getAgentClient`
Esta utilidad decide automáticamente si enviar el tráfico por HTTP (Service Binding) en entorno local o por RPC Nativo (0 latencia) en producción. Sirve para invocar métodos de **cualquier Agente** configurado.

```typescript
import { getAgentClient } from "@/lib/cloudflare/agent-client";
import type { CreditAgentStub } from "@/types/agents"; // O SalesAssistantStub, etc.

// 1. Obtener el cliente del agente (Valido para CreditAgent, SalesAssistantAgent, etc)
const creditAgent = getAgentClient<CreditAgentStub>("CreditAgent", userId);

// 2. Ejecutar métodos (Transparente para el desarrollador)
await creditAgent.setBalance({ subscriptionTokens: 150 });
const state = await creditAgent.getState();
```

*Importante:* Para que este wrapper funcione en local, debes asegurarte de que tu Worker esté corriendo y tengas la variable `INTERNAL_API_KEY` configurada en tu `.dev.vars` (por defecto el sistema hace fallback a `"chamu-dev-secret-key"` si no la defines localmente). Todo el tráfico local pasa por el endpoint genérico y protegido `POST /api/agents/rpc` del Worker.

---

## 3. Rutas HTTP Especiales (API Endpoints Internos)

Estas rutas están expuestas por el Worker de Cloudflare (`index.ts` con Hono) para recibir eventos HTTP convencionales.

### A. Iniciar el Workflow de Suscripción

Debe ser llamado por el backend de Next.js (Server Action o Route Handler) justo después de que el usuario compre exitosamente un plan en la plataforma, para programar el ciclo de vida mensual (renovaciones). 

**Nota de Seguridad:** Esta ruta es **privada**. Requiere el envío del header `X-Internal-Token`.

**Endpoint:** `POST https://<tu-worker-url>/api/subscriptions/start`

**Headers Requeridos:**
- `Content-Type: application/json`
- `X-Internal-Token: <tu-INTERNAL_API_KEY>`

**Payload:**
```json
{
  "userId": "user_12345",
  "subscriptionId": "sub_mercado_pago_abc",
  "planTokens": 1000,
  "nextBillingDate": "2024-05-15T12:00:00Z"
}
```

**Respuesta Exitosa (200 OK):**
```json
{
  "success": true,
  "workflowId": "sub-sub_mercado_pago_abc-1715774400000"
}
```

---

### B. Webhook de Mercado Pago (Público)

Este endpoint es **público** por defecto, pensado para ser configurado directamente en el panel de desarrolladores de Mercado Pago. El Worker se encargará de notificar al Workflow en pausa cuando se reciba un pago exitoso recurrente.

**Endpoint:** `POST https://<tu-worker-url>/api/webhooks/mercadopago`

*Nota para el frontend:* No necesitas llamar a este endpoint manualmente desde Next.js. El Worker valida el payload, busca la suscripción en la base de datos `D1`, reconstruye el ID del Workflow y emite el evento `"payment_webhook"` para reanudar el proceso y recargar los tokens del usuario automáticamente.
