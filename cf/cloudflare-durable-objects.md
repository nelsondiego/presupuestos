# Cloudflare Durable Objects: Guía y Conceptos Básicos

Los **Durable Objects (DO)** son una de las herramientas más potentes del ecosistema de Cloudflare. Permiten introducir **estado persistente y consistencia fuerte** en una arquitectura serverless que normalmente opera en el Edge (como los Cloudflare Workers).

A diferencia de los Workers tradicionales, que son _stateless_ (sin estado) y pueden ejecutarse simultáneamente en miles de servidores alrededor del mundo, un Durable Object garantiza **unicidad global**: para un ID específico, solo existirá una única instancia ejecutándose en todo el mundo en un momento dado.

---

## 1. Conceptos Clave

### Unicidad Global (Global Uniqueness)

Cada Durable Object tiene un identificador único (ID). Cloudflare garantiza que todas las peticiones dirigidas a ese ID serán enrutadas exactamente al mismo servidor físico en la red global de Cloudflare. Si ese servidor falla, el objeto se reinicia automáticamente en otro lugar.

### Estado en Memoria y Almacenamiento Persistente

Al ser una única instancia, puedes guardar variables en la memoria RAM de la clase de JavaScript. Además, los DO incluyen una API de almacenamiento persistente (clave-valor, respaldada por SQLite) que es transaccional y fuertemente consistente.

### WebSockets vs WebSocket Hibernation API

Los Durable Objects son excelentes para manejar WebSockets, pero Cloudflare ofrece dos APIs distintas para hacerlo:

1. **Web Standard WebSocket API (Tradicional):**
   - Mantiene el Durable Object activo en memoria _todo el tiempo_ mientras haya al menos un cliente conectado.
   - **Problema:** Si tienes miles de usuarios conectados a un chat pero nadie escribe nada durante horas, Cloudflare te seguirá cobrando por el tiempo de computación (GB-s) de ese servidor que está simplemente esperando.

2. **WebSocket Hibernation API (Recomendada):**
   - Permite que el Durable Object se "vaya a dormir" (se elimine de la memoria RAM) cuando no hay actividad, **sin desconectar a los clientes**.
   - Cloudflare mantiene las conexiones de red TCP/WebSocket abiertas en su infraestructura perimetral.
   - **Ventaja de Costos:** No pagas ni un centavo por tiempo de ejecución mientras el DO está hibernando.
   - **El Despertar:** Cuando un cliente finalmente envía un mensaje, Cloudflare "despierta" al DO, ejecuta su `constructor` y procesa el mensaje.
   - **Gestión de Estado:** Como la RAM se borra al hibernar, debes usar métodos especiales como `ws.serializeAttachment()` para guardar a qué sala pertenece cada usuario, y leerlos en el `constructor` al despertar.

---

## 2. Casos de Uso Principales

1. **Aplicaciones Colaborativas:** Editores de texto en tiempo real (tipo Google Docs), pizarras compartidas.
2. **Salas de Chat y Juegos Multijugador:** Un Durable Object por sala/partida donde todos los usuarios se conectan por WebSocket.
3. **Rate Limiting (Límite de Tasa):** Contadores precisos para evitar abusos en APIs, ya que no sufren de consistencia eventual (como KV).
4. **Colas y Coordinación:** Cuando necesitas garantizar el orden exacto de eventos o transacciones.

---

## 3. ¿Cómo funcionan en el código?

Un entorno con Durable Objects generalmente tiene dos partes: **La Clase del DO** y **El Worker Cliente** que lo invoca.

### A. La Clase del Durable Object

Se define como una clase de JavaScript/TypeScript que extiende de `DurableObject`.

```typescript
import { DurableObject } from "cloudflare:workers";

export class Counter extends DurableObject {
  async increment() {
    // 1. Leemos el valor actual del almacenamiento persistente
    let value: number = (await this.ctx.storage.get("count")) || 0;

    // 2. Modificamos el valor
    value += 1;

    // 3. Guardamos el nuevo valor
    await this.ctx.storage.put("count", value);

    return value;
  }
}
```

### B. El Worker que lo invoca

Para interactuar con el Durable Object, un Worker debe obtener una referencia ("stub") usando su ID, y luego puede llamar a sus métodos (gracias a RPC) o enviarle peticiones HTTP.

```typescript
export default {
  async fetch(request, env) {
    // 1. Obtenemos un ID basado en un nombre ("mi-contador-global")
    let id = env.COUNTER.idFromName("mi-contador-global");

    // 2. Obtenemos el "stub" (la conexión hacia esa instancia única)
    let stub = env.COUNTER.get(id);

    // 3. Llamamos al método remotamente (RPC)
    let newValue = await stub.increment();

    return new Response(`El nuevo valor es: ${newValue}`);
  },
};
```

### C. Configuración en `wrangler.jsonc`

Debes vincular la clase en tu archivo de configuración y crear un _binding_ para que tu Worker pueda acceder a ella.

```json
{
  "name": "mi-app",
  "durable_objects": {
    "bindings": [
      {
        "name": "COUNTER",
        "class_name": "Counter"
      }
    ]
  },
  "migrations": [
    {
      "tag": "v1",
      "new_classes": ["Counter"]
    }
  ]
}
```

_(Nota: Los DO requieren migraciones al crearlos o eliminarlos para que Cloudflare sepa cómo gestionar su almacenamiento)._

---

## 4. Tipos de IDs en Durable Objects

Existen dos formas principales de generar un ID para conectarte a un DO:

1. **`idFromName(name)`**: Le pasas un string (ej. `"sala-chat-123"`). Siempre devolverá el mismo ID para ese string. Ideal cuando quieres que varios usuarios se conecten a la misma instancia conociendo su nombre.
2. **`newUniqueId()`**: Genera un ID aleatorio único que nunca volverá a repetirse. Útil cuando estás creando entidades nuevas (ej. un nuevo carrito de compras o una nueva partida) y guardarás ese ID en tu base de datos (como D1) para usarlo después.

---

## 5. Diferencia con D1 (Base de datos) y KV

- **Cloudflare D1:** Es una base de datos relacional (SQL). Excelente para guardar catálogos, usuarios y datos estructurados.
- **Workers KV:** Almacenamiento clave-valor de lectura rápida global pero de **consistencia eventual** (tarda unos segundos en propagarse por el mundo).
- **Durable Objects:** Estado en memoria y transaccional fuertemente consistente. Si escribes algo, la próxima lectura garantiza tener ese dato. Ideal para datos que cambian muy rápido, concurrencia de usuarios y estado en tiempo real.

---

## 6. Ejemplo: Integración en Tiempo Real (WebSockets) con Next.js

Para usar un Durable Object con WebSockets en una aplicación Next.js, necesitas dos partes: un API Route Handler en el servidor (que negocie la conexión entre el cliente y el DO) y un componente React en el cliente (que mantenga la conexión WebSocket abierta).

### A. El Route Handler (Next.js App Router)

Crea una ruta de API que acepte conexiones WebSocket y las pase al Durable Object.

`app/api/room/[id]/route.ts`

```typescript
import { NextRequest } from "next/server";
import { getRequestContext } from "@cloudflare/next-on-pages"; // o @opennextjs/cloudflare

export const runtime = "edge";

export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } },
) {
  // Verificamos que sea una petición de WebSocket
  if (request.headers.get("Upgrade") !== "websocket") {
    return new Response("Expected Upgrade: websocket", { status: 426 });
  }

  // 1. Obtenemos el entorno de Cloudflare
  const ctx = getRequestContext();
  const env = ctx.env;

  // 2. Obtenemos el ID del Durable Object basado en la URL
  const id = env.CHAT_ROOM.idFromName(params.id);
  const stub = env.CHAT_ROOM.get(id);

  // 3. Pasamos la petición de WebSocket directamente al Durable Object
  // El DO debe tener un método fetch() que maneje el upgrade del WebSocket
  return stub.fetch(request);
}
```

### B. El Componente Cliente (React)

Usa la API nativa de `WebSocket` en un componente de cliente (`"use client"`) para conectarte a tu ruta de API.

`app/chat/[id]/page.tsx`

```tsx
"use client";

import { useEffect, useState, useRef } from "react";

export default function ChatRoom({ params }: { params: { id: string } }) {
  const [messages, setMessages] = useState<string[]>([]);
  const [input, setInput] = useState("");
  const wsRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    // 1. Determinamos el protocolo (ws:// en dev, wss:// en prod)
    const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
    const wsUrl = `${protocol}//${window.location.host}/api/room/${params.id}`;

    // 2. Iniciamos la conexión WebSocket
    const ws = new WebSocket(wsUrl);
    wsRef.current = ws;

    ws.onopen = () => console.log("Conectado a la sala:", params.id);

    // 3. Escuchamos los mensajes entrantes del Durable Object
    ws.onmessage = (event) => {
      setMessages((prev) => [...prev, event.data]);
    };

    ws.onclose = () => console.log("Desconectado");

    // Limpieza al desmontar el componente
    return () => {
      ws.close();
    };
  }, [params.id]);

  const sendMessage = (e: React.FormEvent) => {
    e.preventDefault();
    if (wsRef.current && wsRef.current.readyState === WebSocket.OPEN) {
      wsRef.current.send(input); // Enviamos el mensaje al DO
      setInput("");
    }
  };

  return (
    <div className="p-4 max-w-md mx-auto">
      <h1 className="text-xl font-bold mb-4">Sala: {params.id}</h1>

      <div className="h-64 overflow-y-auto border p-2 mb-4 rounded bg-muted/20">
        {messages.map((msg, i) => (
          <div key={i} className="mb-1 p-2 bg-primary/10 rounded">
            {msg}
          </div>
        ))}
      </div>

      <form onSubmit={sendMessage} className="flex gap-2">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          className="border p-2 flex-1 rounded text-foreground bg-background"
          placeholder="Escribe un mensaje..."
        />
        <button
          type="submit"
          className="bg-primary text-primary-foreground p-2 rounded"
        >
          Enviar
        </button>
      </form>
    </div>
  );
}
```

Este patrón te permite construir aplicaciones _Realtime_ en Next.js sin necesidad de servidores Node.js pesados (como Socket.io o Pusher), delegando toda la gestión de conexiones simultáneas y estado al Durable Object en la red Edge de Cloudflare.
