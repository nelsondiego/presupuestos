# Cloudflare AI Agents: La evolución de los Durable Objects

Las aplicaciones de Inteligencia Artificial tradicionales suelen ser _stateless_ (sin estado): envías un mensaje, recibes una respuesta, y la IA olvida todo inmediatamente. Para tener contexto, tu aplicación (el backend) tiene que enviarle todo el historial de la conversación en cada nueva petición.

Los verdaderos **Agentes de IA** necesitan mucho más que eso: necesitan recordar conversaciones, ejecutar tareas programadas en el futuro, usar herramientas (ej. buscar en tu base de datos), comunicarse con otros agentes y mantener conexiones en tiempo real con los usuarios.

Para resolver esto, Cloudflare ha lanzado el **Agents SDK**, que construye una capa de abstracción directamente sobre los **Durable Objects**.

---

## 1. ¿Qué es un Cloudflare Agent?

Técnicamente, **un Agente es un Durable Object supervitaminado**.
Cloudflare tomó la infraestructura de los Durable Objects (estado persistente, unicidad global, base de datos SQLite integrada y WebSockets) y creó un SDK (un conjunto de herramientas en TypeScript) para que programar Agentes de IA sea extremadamente fácil.

### Características Principales:

- **Memoria Integrada:** Cada agente tiene su propia base de datos SQL integrada (cortesía del DO) para guardar historiales de chat, preferencias y estados. Esta memoria sobrevive reinicios, despliegues y ciclos de hibernación.
- **WebSockets Simplificados:** Ya no tienes que manejar manualmente las conexiones, el upgrade o la hibernación (como vimos en el documento de DO). El SDK te da métodos listos para usar (`@callable()`) que permiten al frontend hablar directamente con el agente por RPC a través de WebSockets.
- **Autonomía (Cron/Scheduling):** Un agente puede programarse para "despertarse" a cierta hora, hacer un trabajo (ej. revisar correos, ejecutar un modelo de IA) y volver a dormir, sin necesidad de que un usuario esté conectado.
- **Uso de Herramientas (Tools):** Pueden ejecutar herramientas tanto del lado del servidor (ej. consultar tu base de datos D1) como solicitarle al navegador del usuario que ejecute herramientas del lado del cliente.
- **Agnóstico del Modelo:** Viene preconfigurado con _Workers AI_ (los modelos gratuitos/baratos de Cloudflare), pero puedes usar OpenAI, Anthropic, Gemini o cualquier otro proveedor.

---

## 2. ¿Cómo se ve en el Código?

El SDK abstrae toda la complejidad del Durable Object tradicional en clases muy limpias.

### A. El Agente en el Backend (Cloudflare Worker)

Crear un agente que transmita respuestas de IA por streaming a un chat es tan simple como extender la clase `AIChatAgent`.

```typescript
import { AIChatAgent } from "@cloudflare/ai-chat";
import { createWorkersAI } from "workers-ai-provider";
import { streamText, convertToModelMessages } from "ai"; // Vercel AI SDK

export class MiAgenteDeVentas extends AIChatAgent {
  // Este método se ejecuta automáticamente cuando el usuario envía un mensaje
  async onChatMessage() {
    const workersai = createWorkersAI({ binding: this.env.AI });

    // Llamamos al modelo de IA.
    // NOTA: "this.messages" ya contiene todo el historial automáticamente.
    const result = streamText({
      model: workersai("@cf/meta/llama-3-8b-instruct"),
      messages: await convertToModelMessages(this.messages),
    });

    // Devolvemos el stream al usuario
    return result.toUIMessageStreamResponse();
  }
}
```

### B. El Cliente en el Frontend (React / Next.js)

En lugar de crear WebSockets manualmente y parsear JSON, el SDK te da un hook de React (`useAgent`) que se encarga de la conexión RPC, el reconectado automático y la sincronización de estado.

```tsx
"use client";
import { useAgent } from "agents/react";
import { useState } from "react";

export function ChatBot() {
  const [count, setCount] = useState(0);

  // Nos conectamos al agente. Si se desconecta, el stream se pausa y se reanuda solo.
  const agent = useAgent({
    agent: "MiAgenteDeVentas",
    onStateUpdate: (state) => setCount(state.count),
  });

  return (
    <button onClick={() => agent.stub.increment()}>
      Contador del Agente: {count}
    </button>
  );
}
```

---

## 3. ¿Por qué es revolucionario?

1. **Cero Infraestructura Externa:** En arquitecturas tradicionales, para hacer un chatbot con memoria necesitas: un servidor Node.js (Pusher/Socket.io), una base de datos (PostgreSQL/Redis) para el historial, y un sistema de colas (RabbitMQ/Celery) para tareas asíncronas. Con Cloudflare Agents, **todo eso es una simple clase de TypeScript**.
2. **Escalabilidad Global:** Como funcionan sobre Durable Objects, si un millón de usuarios abren tu app, Cloudflare instanciará un millón de bases de datos SQLite diminutas y aisladas alrededor del mundo, cada una manejando la memoria de un solo usuario, sin tirar abajo ninguna base de datos central.
3. **Integración con Vercel AI SDK:** El SDK está diseñado para trabajar en conjunto con la popular librería `ai` (Vercel AI SDK), lo que significa que puedes reutilizar todo el conocimiento y componentes de interfaz que ya existen en el ecosistema de Next.js.

---

## 4. Usar Agents SOLO para Tiempo Real (Sin IA)

Aunque el SDK se promocione como "AI Agents", su núcleo subyacente (`Agent`) es simplemente la forma más moderna, limpia y de alto nivel para interactuar con Durable Objects.

**No estás obligado a usar IA en absoluto.** Puedes usar la clase base `Agent` puramente para sincronizar estado en tiempo real (un chat multijugador, un tablero colaborativo, cursores en vivo) eliminando el 90% del código _boilerplate_ que vimos en la guía tradicional de Durable Objects (sin necesidad de crear la Ruta API "proxy" ni de manejar el `new WebSocket()` a mano en React).

Aquí tienes el ejemplo de **una sala de chat en tiempo real puro**, donde el servidor transmite los mensajes a todos los usuarios automáticamente:

### A. El Backend (La clase Agent pura)

Solo extendemos `Agent` (no `AIChatAgent`). Declaramos el estado y un método público.

```typescript
import { Agent, callable } from "agents";

// Definimos la forma de nuestro estado
interface ChatState {
  messages: Array<{ user: string; text: string; time: number }>;
}

export class MultiplayerChatAgent extends Agent<ChatState> {
  // 1. El estado inicial (se guarda en SQLite automáticamente y sobrevive reinicios)
  initialState: ChatState = {
    messages: [],
  };

  // 2. Usamos @callable() para que el cliente pueda llamar a esta función vía WebSocket
  @callable()
  sendMessage(user: string, text: string) {
    const newMessage = { user, text, time: Date.now() };

    // 3. Al llamar a this.setState(), el SDK actualiza la base de datos
    // Y MÁGICAMENTE transmite (broadcast) el nuevo estado a todos los
    // usuarios conectados en esta sala al instante.
    this.setState({
      messages: [...this.state.messages, newMessage],
    });

    return true; // Podemos devolver confirmación al cliente que llamó
  }
}
```

### B. El Frontend (Componente React / Next.js)

Usamos el hook `useAgent`. El SDK se encarga de negociar el WebSocket, parsear el JSON y actualizar la UI cada vez que el agente en el backend llama a `setState()`.

```tsx
"use client";

import { useAgent } from "agents/react";
import { useState } from "react";

export function ChatRoom({
  roomId,
  username,
}: {
  roomId: string;
  username: string;
}) {
  const [text, setText] = useState("");

  // 1. Nos conectamos a la sala.
  // Todos los usuarios que pasen el mismo "name" (roomId)
  // se conectarán a la misma instancia del Agente/Durable Object.
  const agent = useAgent({
    agent: "MultiplayerChatAgent",
    name: roomId,
  });

  // 2. El estado se sincroniza automáticamente. Solo lo leemos.
  const messages = agent.state?.messages || [];

  const handleSend = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!text.trim()) return;

    // 3. Llamamos al método del backend directamente (vía RPC sobre WebSocket)
    await agent.stub.sendMessage(username, text);
    setText("");
  };

  return (
    <div className="p-4 border rounded max-w-md mx-auto">
      <h2 className="font-bold mb-4">Sala de Chat: {roomId}</h2>

      {/* Mostramos el estado sincronizado en tiempo real */}
      <div className="h-64 overflow-y-auto mb-4 bg-muted p-2 rounded">
        {messages.map((msg, i) => (
          <div key={i} className="mb-1">
            <strong>{msg.user}:</strong> {msg.text}
          </div>
        ))}
      </div>

      <form onSubmit={handleSend} className="flex gap-2">
        <input
          value={text}
          onChange={(e) => setText(e.target.value)}
          className="border flex-1 p-2 rounded"
          placeholder="Escribe un mensaje..."
        />
        <button type="submit" className="bg-primary text-white p-2 rounded">
          Enviar
        </button>
      </form>
    </div>
  );
}
```

### ¿Por qué esto es mejor que el enfoque clásico de Durable Objects?

Si comparas este código con el ejemplo clásico del documento anterior (`cloudflare-durable-objects.md`):

- **Cero Rutas API:** No necesitas programar la ruta `api/room/[id]/route.ts` para hacer de proxy.
- **Cero manejo manual de WebSockets:** No hay `new WebSocket()`, ni `ws.onmessage`, ni reconexiones manuales, ni manejo de cierres sucios.
- **Estado Sincronizado (State Sync):** No tienes que hacer un bucle para enviar mensajes a todos los WebSockets activos (`getWebSockets().forEach(ws => ws.send(...))`). El simple acto de llamar a `this.setState()` en el backend actualiza automáticamente el `agent.state` en los componentes React de **todos** los usuarios conectados a esa sala.

---

## 5. Ejemplo: Sistema de Notificaciones Globales

Un sistema de notificaciones es el caso de uso perfecto para Agents. La arquitectura cambia ligeramente respecto al chat: en lugar de que muchos usuarios se conecten a la _misma_ sala, **cada usuario tiene su propio Agente personal** (su propia bandeja de notificaciones).

El "nombre" (`name`) de la conexión será el ID del usuario.

### A. El Agente (Backend)

Guarda la lista de notificaciones y el conteo de no leídas.

```typescript
import { Agent, callable } from "agents";

interface Notification {
  id: string;
  text: string;
  read: boolean;
  createdAt: number;
}

interface NotificationState {
  items: Notification[];
  unreadCount: number;
}

export class UserNotificationAgent extends Agent<NotificationState> {
  initialState: NotificationState = {
    items: [],
    unreadCount: 0,
  };

  // 1. Método para CREAR una notificación (Llamado por tu Backend/Server Actions)
  @callable()
  pushNotification(text: string) {
    const newNotif = {
      id: crypto.randomUUID(),
      text,
      read: false,
      createdAt: Date.now(),
    };

    this.setState({
      items: [newNotif, ...this.state.items],
      unreadCount: this.state.unreadCount + 1,
    });
  }

  // 2. Método para MARCAR COMO LEÍDA (Llamado por el Frontend del usuario)
  @callable()
  markAsRead(id: string) {
    const items = this.state.items.map((n) =>
      n.id === id && !n.read ? { ...n, read: true } : n,
    );

    this.setState({
      items,
      unreadCount: Math.max(0, this.state.unreadCount - 1),
    });
  }
}
```

### B. El Componente Frontend (La Campanita)

Este componente se renderiza en tu Navbar. Automáticamente recibe las actualizaciones en tiempo real si tiene la pestaña abierta, y si la recarga, recupera el estado de la base de datos del Agente.

```tsx
"use client";

import { useAgent } from "agents/react";
import { Bell } from "lucide-react";

export function NotificationBell({ userId }: { userId: string }) {
  // Nos conectamos al Agente exclusivo de este usuario
  const agent = useAgent({
    agent: "UserNotificationAgent",
    name: `notifs-${userId}`, // El "name" aísla la instancia por usuario
  });

  const unreadCount = agent.state?.unreadCount || 0;
  const notifications = agent.state?.items || [];

  return (
    <div className="relative">
      <button className="p-2 relative">
        <Bell className="w-6 h-6" />
        {unreadCount > 0 && (
          <span className="absolute top-0 right-0 bg-red-500 text-white rounded-full text-xs w-5 h-5 flex items-center justify-center">
            {unreadCount}
          </span>
        )}
      </button>

      {/* Lista (ejemplo simplificado) */}
      <div className="absolute right-0 mt-2 w-64 bg-background border rounded shadow-lg">
        {notifications.map((notif) => (
          <div
            key={notif.id}
            className={`p-3 border-b cursor-pointer ${notif.read ? "opacity-50" : "font-bold"}`}
            onClick={() => agent.stub.markAsRead(notif.id)}
          >
            {notif.text}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### C. ¿Cómo enviar una notificación desde otra parte de tu app?

Si ocurre un evento en tu servidor (ej. "Se pagó la factura"), puedes despertar al Agente de ese usuario y empujar la notificación desde un Server Action de Next.js o cualquier otro Worker:

```typescript
// En un Server Action (Next.js) o ruta de API
export async function confirmarPago(userId: string) {
  // ... lógica de pago en base de datos D1 ...

  // Obtener el Agente del usuario y enviarle la notificación
  // 'env' proviene de getRequestContext().env en OpenNext
  const agentId = env.USER_NOTIFICATIONS.idFromName(`notifs-${userId}`);
  const stub = env.USER_NOTIFICATIONS.get(agentId);

  // Esto actualizará la DB del Agente y, si el usuario tiene
  // la pestaña abierta, su campanita sumará "+1" instantáneamente.
  await stub.pushNotification("Tu pago ha sido procesado exitosamente.");
}
```

Con este patrón obtienes: persistencia (las notificaciones no se pierden al cerrar la página), tiempo real (llegan instantáneamente) y sincronización entre pestañas (si el usuario lee la notificación en la pestaña A, el contador bajará en la pestaña B mágicamente gracias a `this.setState()`).
