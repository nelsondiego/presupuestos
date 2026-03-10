Este es el documento maestro de Visión de Producto y Especificaciones Técnicas para
el equipo. Está diseñado para que cualquier desarrollador, diseñador o estratega entienda
no solo qué estamos construyendo, sino el porqué técnico y el impacto político de cada
funcionalidad.
🚀 Socialiticos: Ecosistema Integral de Gestión
Política 2026
Propósito: Profesionalizar la política mediante una arquitectura serverless que centraliza la
comunicación oficial, audita la logística territorial y gamifica la militancia digital.
🏗 1. Arquitectura del Ecosistema
A. Core Administrativo (Web Next.js SSR)
Entorno crítico para el equipo de campaña y el político. Corre sobre Cloudflare Workers
para máxima velocidad.
●
Centro de Prensa Inmutable:
●
Feature: Generación de comunicados con Certificado de Autenticidad vía
Hash SHA-256.
●
●
●
Impacto: Los medios pueden verificar si un video o texto es real. Si una captura
de pantalla es editada, el Hash no coincide.
Tecnología: Almacenamiento en R2 y registro de firmas en D1.
Monitor Anti-Trolls & Narrativas:
●
Feature: Dashboard que utiliza Gemini 3 Flash para analizar miles de
comentarios. Detecta picos de toxicidad y patrones de cuentas creadas
recientemente.
●
●
Impacto: Permite al político diferenciar entre "enojo real del vecino" y "operación
paga de la oposición"
.
Gestión Logística Central:
●
Feature: Panel de control de la flota de transporte. Asignación de circuitos y
visualización de kilómetros en tiempo real.
●
Impacto: Transparencia total en el uso de fondos de campaña destinados a
movilidad.
B. Red Social Web & Portal Público (Next.js SSR)
La cara visible de la plataforma. Optimizada para la viralidad y el SEO.
●
●
●
Acceso sin Barreras: Permite leer propuestas y ver videos oficiales sin necesidad
de registro (máximo alcance).
SEO de Propuestas: Cada comunicado es una página renderizada en el servidor,
permitiendo que las ideas del político rankeen primero en Google.
Widget de Validación para Medios: Fragmento de código (iframe/script) que los
diarios pueden insertar para validar que la noticia que publican es oficial.
C. App Móvil: La "Navaja Suiza" del Militante (Nativa)
Enfocada en la acción coordinada y el sentido de pertenencia.
●
Smart-Links de Trazabilidad:
●
Feature: Cada link compartido por un militante lleva un parámetro único.
●
Impacto: Sabemos quién trajo cada clic, cada registro y cada nuevo suscriptora.
Métrica real de valor.
●
Gamificación (Rangos y Puntos):
●
Feature: Sistema de niveles (Simpatizante → Aliado → Cuadro → Líder).
●
Impacto: Los militantes compiten por estatus y acceso al círculo íntimo del
candidato.
●
Ciber-Acciones Coordinadas:
●
Feature: Notificaciones push de alta prioridad con instrucciones: "¡Todos a este
post de Instagram a defender la verdad!"
.
●
Impacto: Capacidad de respuesta masiva en segundos para dominar la
conversación digital.
●
Micro-Suscripciones (Crowdfunding):
●
Feature: Pagos recurrentes integrados para sostener el proyecto.
●
Impacto: Financiación transparente "de abajo hacia arriba"
.
D. Socialiticos Go: Logística de Campo (Nativa)
Exclusiva para el día de la elección (o eventos masivos).
●
●
●
Uber Político (Tracking GPS): Monitoreo del recorrido de los autos contratados.
Validación Cruzada por QR: El viaje se inicia cuando el puntero escanea el QR del
chofer y finaliza cuando se escanea en el destino.
Liquidación Dinámica: Cálculo automático de pagos basado en Kilómetros +
Zonas registrados en D1.
🛠 2. El Stack Tecnológico (Por qué somos escalables)
Componente Herramienta Razón Técnica
Frontend Next.js (Edge Runtime) SSR con latencia mínima
cerca del usuario (Nodos en
Bs.As.).
Backend Cloudflare Workers Escalabilidad infinita sin
servidores; costo operativo
casi nulo.
Base de Datos Cloudflare D1 SQL nativo en el edge para
consistencia de datos en
logística.
Archivos Cloudflare R2 Almacenamiento de media
de prensa sin costos de
salida (egress).
IA Gemini 3 Flash Procesamiento masivo de
texto y moderación a un
costo de $0.50/M tokens.
Seguridad Cloudflare WAF Protección nativa contra
ataques DDoS de la
oposición.
📈 3. El Impacto en el Modelo de Negocio

1. Ingreso SaaS (B2B): El político paga por el Dashboard de gestión, la IA y el control
   de logística (ahorro directo de dinero).
2. Ingreso por Suscripción (B2C): Miles de militantes pagan una cuota mensual por
   pertenecer a la "élite digital" y recibir formación.
3. Eficiencia Logística: El sistema se "paga solo" al detectar y eliminar un 20-30% de
   gastos en transporte no realizados o duplicados.
   🛡 4. Seguridad y Privacidad
   ●
   ●
   Shadowbanning Inteligente: Los trolls detectados por IA son aislados sin que lo
   sepan para que no muten sus tácticas.
   Encriptación de Datos Sensibles: Los datos de contacto de los militantes están
   protegidos bajo estándares de seguridad bancaria en Cloudflare.
