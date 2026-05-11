# Arquitectura Técnica: Newspapers AI (Project Think Edition)

Este documento detalla la propuesta técnica para construir un sistema de agentes autónomos de noticias utilizando **Cloudflare Project Think**, la evolución del Agents SDK, junto con la **API de Gemini**.

## 1. Visión General del Sistema

El sistema funciona como un pipeline de datos inteligente que descubre noticias, **agrupa múltiples fuentes para una misma información** y genera un **Resumen Unificado** junto con un **Análisis de Perspectivas** (comparando la mirada de cada medio). La arquitectura utiliza agentes autónomos para manejar el razonamiento multi-fuente y el descubrimiento de sesgos.

---

## 2. Estrategia de Extracción Adaptativa

Para el descubrimiento y extracción, el sistema utiliza herramientas gestionadas de Cloudflare:

- **Descubrimiento vía RSS de Google News:** Mantiene la estabilidad usando feeds estructurados para detectar nuevas URLs.
- **Extracción con Cloudflare Browser Run (/crawl):** Se utiliza el endpoint `/crawl` para obtener el contenido de las noticias directamente en formato **Markdown**. Esta herramienta permite:
    - Ejecución de JavaScript para sitios dinámicos.
    - Limpieza automática de ruido y menús.
    - Entrega de contenido optimizado para LLMs.
- **Sandboxed Code Execution (Project Think):** En casos donde el sitio requiera lógica personalizada o sorteo de protecciones avanzadas, el agente genera y ejecuta scripts propios en el Sandbox.

---

## 3. Arquitectura del Pipeline de Datos

El flujo de trabajo se divide en tres capas principales:

### A. Orquestación de Agentes (Project Think)

El sistema utiliza un modelo de **Agentes de ejecución prolongada**:

- **Fibers (Ejecución Duradera):** El proceso de lectura y resumen puede durar minutos. Gracias a los *Fibers*, si el proceso se interrumpe, el agente retoma exactamente donde se quedó (checkpointing), garantizando que no se pierdan resúmenes en progreso.
- **Sesiones Persistentes:** La memoria del sistema se gestiona mediante **SQLite integrado**. Permite búsquedas de texto completo sobre meses de noticias y la capacidad de hacer *forking* de hilos para investigar temas específicos en paralelo.
- **Orchestrator Agent:** Un agente principal puede instanciar sub-agentes especialistas (ej. un agente para Política, otro para Crypto) que se comunican vía RPC tipado.

### B. Capa de Descubrimiento y Cola (Cloudflare Queues)

1. El Agente despierta a un **Discovery Worker**.
2. Este Worker consulta los feeds RSS y envía las URLs a una **Cloudflare Queue**.
3. Las colas actúan como buffer para manejar picos de información sin saturar los límites de los LLMs.

### C. Procesamiento Agéntico (Multi-Source Synthesis)

El agente opera con una lógica de síntesis avanzada:

1.  **Agrupamiento Semántico (Vectorize):** El **Orchestrator Agent** utiliza **Cloudflare Vectorize** y modelos de *embeddings* locales para identificar cuando varias URLs tratan sobre el mismo evento, garantizando un *clustering* preciso e inmune a cambios de titular.
2.  **Extracción Paralela:** Utiliza el endpoint **`/crawl`** para leer todos los sitios identificados simultáneamente en formato Markdown.
3.  **Análisis de Perspectivas:** Antes del resumen, el agente compara los textos para detectar diferencias en el encuadre (*framing*), omisiones o énfasis particulares de cada medio.
4.  **Sintetización con Gemini 3:** Genera un único reporte que incluye un **Resumen Unificado** (lo que todos confirman) y un desglose de la **Mirada por Medio**.
5.  **Persistencia Híbrida:** El estado vive en la memoria persistente del agente y se sincroniza con **Cloudflare D1**.

### D. Capa de Interfaz en Tiempo Real (WebSockets)

Aprovechando el **Agents SDK**, el estado del Orchestrator Agent (`agent.state`) se sincroniza automáticamente con el frontend (ej. aplicación en **TanStack Start**) mediante WebSockets manejados de forma nativa. Esto permite a los usuarios visualizar en vivo el progreso del sistema (ej. *"Procesando 3 fuentes... -> Sintetizando"*), ofreciendo una experiencia interactiva sin requerir servidores adicionales como Socket.io.

---

## 4. Integración de Inteligencia Artificial

Se propone un uso dual de modelos para optimizar costos y calidad:

| Tarea                       | Modelo Sugerido                | Razón                                                                        |
| :-------------------------- | :----------------------------- | :--------------------------------------------------------------------------- |
| **Resumen Principal**       | **Gemini 3 Flash/Pro**         | Manejo de contextos largos y alta calidad de redacción en español.           |
| **Extracción de Tags**      | **Workers AI (Llama 3.2 3B)**  | Latencia ultra-baja y optimizado para tareas agénticas de resumen y tags.    |
| **Análisis de Sentimiento** | **Workers AI (DistilBert)**    | Especializado y eficiente para clasificación de sentimiento.                 |

### Gestión de Modelos Externos (Cloudflare AI Gateway)

Toda la comunicación con la API de **Gemini 3** se enruta obligatoriamente a través de **Cloudflare AI Gateway**. Esta capa intermedia es vital para la viabilidad del proyecto en producción, ya que provee:
1. **Caché Automática:** Previene costos innecesarios al devolver respuestas cacheadas si por error se envía la misma solicitud de resumen a Gemini.
2. **Control de Presupuesto (Rate Limiting):** Protege contra picos de facturación estableciendo límites estrictos de peticiones.
3. **Observabilidad:** Ofrece un panel unificado de métricas sobre la latencia y el consumo exacto de tokens por cada llamada al LLM externo.

---

## 5. Beneficios de la Evolución a Project Think

1. **Resiliencia Extrema:** Los *Fibers* permiten que el agente sobreviva a reinicios de infraestructura sin perder el contexto de su "pensamiento".
2. **Costo de Hibernación Real:** El agente cuesta **$0 mientras no está procesando**, pero mantiene todo su estado e hilos de conversación intactos.
3. **Scraping Adaptativo:** La capacidad de ejecutar código en sandbox elimina la necesidad de mantenimiento manual de scrapers para diferentes medios de comunicación.
4. **Búsqueda Semántica Nativa:** La integración de SQLite y búsqueda de texto completo permite al usuario preguntar sobre noticias pasadas con lenguaje natural de forma ultra-rápida.

---

## 6. Flujo de Trabajo Detallado (Paso a Paso)

Este es el recorrido de una noticia desde su detección hasta su almacenamiento final:

1.  **Activación:** Un temporizador (*Cron*) despierta al **Orchestrator Agent**.
2.  **Descubrimiento:** El agente consulta los feeds RSS de Google News buscando tópicos de interés preconfigurados.
3.  **Encolamiento:** Las nuevas URLs detectadas se envían a **Cloudflare Queues** para ser procesadas de forma asíncrona.
4.  **Extracción Inteligente:** El proceso (*Fiber*) toma el grupo de URLs y utiliza **Browser Run (/crawl)** para obtener el Markdown de cada una.
5.  **Análisis de Contraste:** El agente compara las fuentes y extrae las "miradas" individuales, detectando sesgos o enfoques únicos.
6.  **Generación de Reporte Unificado:** **Gemini 3** procesa el conjunto de Markdowns para generar el resumen final y el cuadro comparativo de perspectivas.
7.  **Enriquecimiento local:** Se extraen metadatos comunes (tags) y se analiza el sentimiento agregado con **Llama 3.2** y **DistilBert**.
8.  **Persistencia y Sincronización:** Se guarda el reporte completo (unificado + perspectivas) en la **Persistent Session** del agente y se sincroniza con **Cloudflare D1**.
9.  **Hibernación:** El sistema entra en reposo hasta el próximo ciclo.
