# Backlog V1 — Ivolv Peptide Protocol App

**Fecha:** 2026-03-23
**Fuentes:** SOP del proyecto + Auditoría competitiva de PeptidePro + Transcripciones de los 4 videos de Linda
**Actualizado:** Revisión completa contra transcripciones — issues agregados, modificados y repriorizados

---

## Epic 1: Infraestructura y Setup del Proyecto

### 1.1 — Inicialización del monorepo
**Size:** S | **Prioridad:** P0
Crear estructura de proyecto con React + TypeScript (frontend) y Node.js + TypeScript (backend). Configurar tsconfig, eslint, prettier, scripts de dev. Definir estructura de carpetas.

### 1.2 — Setup de base de datos PostgreSQL
**Size:** S | **Prioridad:** P0
Configurar PostgreSQL local y en staging. Setup de migraciones (Prisma o Drizzle). Crear schema inicial vacío y script de seed.

### 1.3 — Sistema de autenticación y roles
**Size:** M | **Prioridad:** P0
Implementar auth con JWT o sessions. Dos roles: `clinician` (admin) y `patient`. Login, registro, recuperación de contraseña. Middleware de autorización por rol. El paciente se vincula a la clínica al registrarse vía invitación.

### 1.4 — CI/CD y deploy pipeline
**Size:** S | **Prioridad:** P0
Pipeline de deploy automático en GitHub Actions. Staging + producción. Build, lint, tests, deploy.

### 1.5 — PWA base
**Size:** S | **Prioridad:** P1
Manifest.json, service worker básico, iconos, meta tags. App instalable desde el navegador mobile. Linda dice que los pacientes usan la app desde "your phone and all your other devices".

---

## Epic 2: Gestión de Pacientes (Lado Clínica)

### 2.1 — CRUD de pacientes
**Size:** M | **Prioridad:** P0
Alta, edición, listado y baja de pacientes. Datos: nombre, email, teléfono, fecha de nacimiento, notas clínicas. Búsqueda y filtros. Linda dice: "I normally go in here on patients... and for each patient, this is what I do. I open it up."

### 2.2 — Perfil detallado del paciente
**Size:** S | **Prioridad:** P0
Vista de perfil individual con: datos personales, protocolos activos, péptidos en descanso, info de reconstitución, historial de adherencia y viales asignados. Desde acá Linda gestiona todo de cada paciente.

### 2.3 — Invitación de paciente al portal
**Size:** S | **Prioridad:** P1
Flujo para invitar a un paciente por email. El paciente recibe un link, se registra, y queda vinculado a la clínica.

---

## Epic 3: Constructor de Protocolos (Lado Clínica)

### 3.1 — Modelo de datos de protocolos
**Size:** M | **Prioridad:** P0
Diseñar y crear las tablas: protocolo, péptidos del protocolo, fases de titulación (rampa, mantenimiento, reducción), frecuencia, dosis por horario, duración, período de descanso, número de ciclos. Debe soportar:
- Dosis diferentes por horario (mañana ≠ noche) — PeptidePro solo permite custom evening dose, no morning
- Frecuencia flexible: diaria, días específicos (ej: lunes a viernes), cada X días
- Múltiples tomas por día (hasta 6x) — Linda: "certain peptides are designed to mimic the pulse of growth hormone... that happens a few times a day"
- Productos custom (suplementos, gotas, no solo péptidos)

### 3.2 — UI del constructor de protocolos
**Size:** L | **Prioridad:** P0
Interfaz para crear/editar protocolos. Campos:
- Péptido (de biblioteca o custom)
- Fecha de inicio
- Dosis por horario (mg/mcg/mL/IU/custom) con opción de dosis diferente mañana vs noche
- Frecuencia (diaria, días específicos de la semana, cada X días)
- Número de tomas por día (1-6x, no limitado a 2 como PeptidePro)
- Duración en días
- Período de descanso en días
- Número de ciclos (o auto-restart vs manual)
- Horario de notificación custom por paciente (ej: "this person wakes up around 7")
- Notas/instrucciones por péptido (ej: "take before bed") visibles al paciente
- Cálculo automático de "total peptide needed" al guardar — Linda: "it calculates how much there is... that's really helpful to me"

### 3.3 — Titulación funcional (ramp up / ramp down)
**Size:** L | **Prioridad:** P0
Sistema de titulación que FUNCIONE. Configuración:
- Cada X días, aumentar/reducir la dosis en Y cantidad
- Ej: "every 5 days increase by 500mcg" → día 1-5: 5mg, día 6-10: 5.5mg, etc.
- Soportar titulación UP (para reparación/injury) y DOWN (reducción gradual)
- **La dosis actual debe reflejarse correctamente en TODAS las vistas** — en PeptidePro el calendario muestra "0 units" con variable dosage, que Linda llama "a huge problem"
- Linda: "it would be a really helpful feature if it actually worked to ramp up the dosage of certain peptides that are utilized for repair"

### 3.4 — Asignación de protocolo a paciente
**Size:** M | **Prioridad:** P0
Asignar un protocolo a un paciente. Definir fecha de inicio. El protocolo genera automáticamente el calendario de dosis. Cuando se guarda, debe mostrar el cálculo de péptido total necesario y las fechas de cada fase.

### 3.5 — Fases automáticas activo/descanso
**Size:** L | **Prioridad:** P0
Configurar ciclos completos: X días activo → Y días descanso → restart. Dos modos:
- **Auto-restart:** el ciclo se repite N veces automáticamente. Linda: "if I know this person is going to do this product 3 times, I can start and stop 3 times and I don't have to touch it for 3 months"
- **Manual restart:** la clínica recibe alerta cuando termina el descanso y decide si reiniciar (para péptidos que requieren check-in, ej: tesamorelin que causa retención de agua, o péptidos con posibles reacciones histamínicas)
- Linda: "for people that have calls twice a month I take those things out of rest manually when I see fit"
- "That is possible for some peptides that are very safe to use. Some other peptides we must have a check-in."

### 3.6 — Estante de péptidos en descanso
**Size:** M | **Prioridad:** P0
Sección "peptides in rest" dentro del perfil del paciente. Linda la usa como un shelf: "I use this as a shelf because when I have the consultations I choose what comes in and out of rest." Mostrar:
- Lista de péptidos inactivos con días en descanso
- Acción rápida "start new cycle" para reactivar
- Info de reconstitución accesible (para cuando el paciente abre un segundo vial)

### 3.7 — Biblioteca de péptidos personalizable
**Size:** S | **Prioridad:** P1
CRUD de péptidos con nombre custom (branding propio de la clínica), nombre genérico, y descripción que los pacientes pueden leer. Linda: "these are the standard names, but some peptides because it's our brand have our brand names. They have descriptions and people can read about it."

### 3.8 — Protocolos con múltiples péptidos (stacking)
**Size:** M | **Prioridad:** P1
Soportar protocolos con varios péptidos, cada uno con dosis, frecuencia y fases independientes.

### 3.9 — Sincronizar horarios de péptidos
**Size:** S | **Prioridad:** P2
Alinear fechas de inicio y horarios de múltiples péptidos en un protocolo. En PeptidePro es confuso — no permite elegir si sincronizar solo mañana, solo noche, o ambos. Hacerlo bien.

### 3.10 — Templates de protocolos
**Size:** S | **Prioridad:** P2
Guardar protocolos como templates reutilizables. Biblioteca de templates de la clínica.

---

## Epic 4: Calculadora de Reconstitución

### 4.1 — Calculadora de dosis
**Size:** M | **Prioridad:** P0
Inputs: tamaño de jeringa (0.3mL/30U, 0.5mL/50U, 1.0mL/100U), cantidad del vial (mg), volumen de bacteriostatic water (mL), dosis deseada. Outputs: unidades a extraer en la jeringa, concentración (mg/mL), dosis totales por vial. Linda demuestra: "vial size is 50mg, 1mL of backwater, dose of 5mg = 10 units, 10 doses."

### 4.2 — Visualización de jeringa
**Size:** M | **Prioridad:** P0
Renderizado visual de la jeringa mostrando exactamente hasta dónde llenar. Marcas de unidades visibles. Linda en video 2: "I can't really see 1 unit. So what happens if I add 2mL of water? Now I see 2 units, so I can actually see it." — la visualización debe ser clara incluso para dosis pequeñas.

### 4.3 — Toggle de unidades mg/mcg/IU/mL/custom
**Size:** XS | **Prioridad:** P0
Conversión entre todas las unidades que Linda usa. "I can choose here between milligrams, micrograms, MLs, IUs or have a custom."

### 4.4 — Reconstitución integrada en el protocolo
**Size:** S | **Prioridad:** P0
Cuando Linda configura un protocolo, la info de reconstitución se muestra automáticamente al paciente en su vista de "current protocol". Linda: "the most important piece of information for your current protocol section is here — this is how you know how much to reconstitute with." Los pacientes consultan esto cada vez que abren un vial nuevo.

### 4.5 — Calculadora de pedido (order calculator)
**Size:** S | **Prioridad:** P2
Dado un protocolo, calcular cuántos viales necesita el paciente. Input en **días** (no solo semanas). Linda: "I like to do days." Se usa ~1x/mes pero es útil para planificar compras y dividir viales entre fases.

### 4.6 — Calculadora de blend (multi-péptido)
**Size:** M | **Prioridad:** P3
Calcular proporciones para mezclar múltiples péptidos en un vial. Linda la usa ~1x por mes y advierte que "the pH of the products have to be compatible, otherwise they aggregate together and make a total new compound."

---

## Epic 5: Gestión de Inventario de Viales

### 5.1 — Cálculo automático de run-out date
**Size:** M | **Prioridad:** P1
Calcular automáticamente cuándo se acaba cada vial basándose en el protocolo ya configurado. Linda: "I already spent 5 minutes setting up the protocol and telling the program what date we're going to start, how much is in the bottle, how many days they're going to take it — so it's very easy to calculate the run-out date but this is manual. So I don't use it." **Nuestra versión lo calcula automáticamente sin input adicional.**

### 5.2 — Alertas de viales por agotarse
**Size:** S | **Prioridad:** P1
Notificar al paciente y clínica X días antes del run-out estimado. Email + push notification. Linda: "we're going to do it 5 days before and it says your vial is expected to run out, please contact your clinic to arrange a refill." En nuestra app esto es automático, no manual.

### 5.3 — Descuento automático de dosis
**Size:** S | **Prioridad:** P2
Cuando el paciente marca una dosis como tomada, descontar del inventario del vial. Mostrar dosis restantes.

---

## Epic 6: Dashboard del Paciente (B2C)

### 6.1 — Dashboard diario unificado
**Size:** L | **Prioridad:** P0
Vista principal del paciente: qué tomar hoy, cuánto (en units), cuándo. **UNA SOLA fuente de verdad** — nada de "today's schedule" vs "calendar" con dosis diferentes como en PeptidePro. Linda tuvo que hacer videos de training para explicar esta inconsistencia a sus pacientes. En nuestra app: un solo dashboard muestra la dosis ACTUAL correcta (incluyendo titulación), el paciente toca para marcar como tomada (se pone verde), y ve su progreso del día.

### 6.2 — Marcar dosis como tomada
**Size:** S | **Prioridad:** P0
Tap para registrar dosis → se marca verde. Timestamp automático. Linda: "all they require to do is to tap on it, it goes green." Opción de agregar notas.

### 6.3 — Visualización de jeringa en dashboard
**Size:** M | **Prioridad:** P0
Para cada dosis del día, mostrar la jeringa visual con la cantidad exacta a extraer. Integrado con la reconstitución configurada en el protocolo. El paciente no tiene que hacer cálculos.

### 6.4 — Vista de calendario del paciente
**Size:** M | **Prioridad:** P0
Calendario mensual donde el paciente ve sus dosis pasadas (verdes = tomadas) y futuras. Linda: "the calendar is extremely important for your protocol because this is where you will know what to take and when." El paciente NO puede ver más allá de la fase actual (deliberado — Linda evalúa periodo a periodo).

### 6.5 — Protocolo actual y reconstitución
**Size:** S | **Prioridad:** P0
Sección en el perfil del paciente mostrando todos los productos en su protocolo (activos + en descanso) con la info de reconstitución. Linda: "when you open the second bottle, this is where you can double check how much to reconstitute it with."

### 6.6 — Notas diarias del paciente (Today's Insight)
**Size:** S | **Prioridad:** P1
Campo para que el paciente anote observaciones diarias + selección rápida de keywords (ej: energía, náuseas, sueño). Linda las revisa en las consultas bi-semanales. **A diferencia de PeptidePro, notificar a la clínica si el paciente usa keywords de alerta** (ej: "nausea", "swelling").

### 6.7 — Historial de dosis
**Size:** M | **Prioridad:** P1
Vista de historial: todas las dosis pasadas con filtro por fecha, péptido, rango. Estado (tomada/saltada/tarde).

### 6.8 — Exportar historial a PDF
**Size:** S | **Prioridad:** P2
Generar PDF descargable con el historial de inyecciones para registros médicos.

---

## Epic 7: Notificaciones y Recordatorios

### 7.1 — Recordatorios de dosis push/email
**Size:** M | **Prioridad:** P1
Notificaciones cuando es hora de una dosis. **Horario custom por paciente** — Linda configura según cuándo se despierta cada persona: "this person wakes up around 7 so she'll get that." Manejo de timezones.

### 7.2 — Notificaciones clínicas configurables
**Size:** M | **Prioridad:** P1
Linda puede enviar notificaciones manuales a pacientes (ej: "hey, you forgot your dose") y configurar reglas/triggers automáticos. Linda: "I can set up rules and triggers of when it's going to send the notifications."

### 7.3 — Sincronización con Google Calendar
**Size:** L | **Prioridad:** P1
Integrar con Google Calendar API. Crear eventos para cada dosis del protocolo. Actualizar automáticamente si cambia el protocolo o la titulación.

### 7.4 — Recordatorios de viales por agotarse
**Size:** S | **Prioridad:** P2
Notificación automática cuando un vial está próximo a run-out (calculado desde el protocolo, no manual).

---

## Epic 8: Monitoreo de Adherencia (Lado Clínica)

### 8.1 — Dashboard home de la clínica
**Size:** M | **Prioridad:** P0
Pantalla principal al abrir la app como clínica. Popup/sección con pacientes cuya fase de descanso terminó y necesitan decisión (reiniciar o no). Linda: "as soon as we open, we get this pop-up — these are people that have rest phase completed. So I can restart it from here. I can see it for everybody."

### 8.2 — Snapshot summary semanal
**Size:** M | **Prioridad:** P1
Vista resumen de toda la clínica: pacientes activos, en descanso, completados, running low, out of stock. Con acciones: poder navegar al detalle de cada paciente, ver calendario de quién toma qué, rest start/end dates, run-out dates. Linda descubrió esta feature nueva en PeptidePro durante el video y reaccionó: "This is pretty good. This is totally new guys. I have not seen this before." — le encantó. **En nuestra app, además se puede accionar desde acá** (PeptidePro no: "Can I touch anything? No.").

### 8.3 — Dashboard de adherencia por paciente
**Size:** M | **Prioridad:** P1
Para cada paciente: porcentaje de cumplimiento, dosis tomadas vs esperadas, racha actual, progreso por producto.

### 8.4 — Vista general de adherencia de todos los pacientes
**Size:** M | **Prioridad:** P1
Tabla con todos los pacientes y su nivel de cumplimiento. Filtros y ordenamiento (ver quién necesita atención primero).

### 8.5 — Alertas de incumplimiento
**Size:** S | **Prioridad:** P2
Notificar a la clínica cuando un paciente lleva X días sin marcar dosis.

---

## Epic 9: Configuración de Clínica

### 9.1 — Perfil y branding de la clínica
**Size:** S | **Prioridad:** P1
Nombre, logo, website, banner. El logo aparece en la vista del paciente. Linda se queja de que en PeptidePro "looks really tiny". Hacer que el branding se vea profesional.

### 9.2 — Learning resources para pacientes
**Size:** M | **Prioridad:** P2
La clínica puede subir guías, videos y recursos educativos que los pacientes ven en una sección "Learn". Linda ya tiene contenido: guías de reconstitución, de inyección, videos instructivos. "We can add things... people can learn and they can see all these resources."

### 9.3 — Notas clínicas por paciente
**Size:** S | **Prioridad:** P1
La clínica puede agregar instrucciones visibles al paciente por péptido (ej: "take before bed"). También notas internas solo visibles para la clínica. Linda: "notes, for example, adding extra instructions — take before bed." En PeptidePro no sabe ni dónde las ve el paciente.

---

## Epic 10: UX y Polish

### 10.1 — Design system y componentes base
**Size:** M | **Prioridad:** P0
Paleta de colores, tipografía, componentes reutilizables (botones, inputs, cards, modales, tablas). UI limpia y profesional. Mobile-first para el lado paciente.

### 10.2 — Responsive design
**Size:** S | **Prioridad:** P0
Toda la app funciona bien en mobile, tablet y desktop. Mobile-first para el lado paciente, desktop-optimized para el lado clínica.

### 10.3 — Onboarding del paciente
**Size:** M | **Prioridad:** P2
Flujo guiado cuando un paciente se registra: bienvenida, explicación de la app, configuración inicial. Reemplaza los videos de training que Linda tuvo que hacer para explicar PeptidePro.

### 10.4 — Dark mode
**Size:** XS | **Prioridad:** P3
Soporte de tema oscuro.

---

## Resumen por Prioridad

| Prioridad | Descripción | Issues |
|-----------|-------------|--------|
| **P0** | MVP — lo mínimo para reemplazar PeptidePro | 1.1, 1.2, 1.3, 1.4, 2.1, 2.2, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.1, 4.2, 4.3, 4.4, 6.1, 6.2, 6.3, 6.4, 6.5, 8.1, 10.1, 10.2 (24 issues) |
| **P1** | V1 completa | 1.5, 2.3, 3.7, 3.8, 5.1, 5.2, 6.6, 6.7, 7.1, 7.2, 7.3, 8.2, 8.3, 8.4, 9.1, 9.3 (16 issues) |
| **P2** | Nice-to-have / Early V2 | 3.9, 3.10, 4.5, 5.3, 6.8, 7.4, 8.5, 9.2, 10.3 (9 issues) |
| **P3** | V2+ | 4.6, 10.4 (2 issues) |

## Resumen por Size

| Size | Count | Valor por issue | Valor total estimado |
|------|-------|-----------------|----------------------|
| XS | 2 | $15 | $30 |
| S | 16 | $35 | $560 |
| M | 19 | $75 | $1,425 |
| L | 5 | $125 | $625 |
| XL | 0 | $250 | $0 |
| **Total** | **42 issues** | — | **$2,640** |

---

## Features Descartadas para V1

Validado contra los videos de Linda — features que existen en PeptidePro pero NO hacen falta:

| Feature | Razón de exclusión |
|---------|-------------------|
| Interaction Checker | Linda nunca lo usó: "I've never used this. I don't know how it works." |
| Secure Messaging / Chat | No envía notificaciones al CRM. Linda usa Slack/Telegram. "We don't receive notifications." Chat monitoreado solo semanalmente. |
| Marketplace / Store Links | No aplica — la clínica no revende |
| Wellness Quiz (70 preguntas) | Linda asigna protocolos manualmente |
| Weight Tracker | "Nobody uses it. I don't use it. I track the weight in Chronometer instead." |
| Blend Calculator | ~1x/mes, movido a P3 |
| Inventory con Excel upload | "We don't use it. I would like to keep inventory on the CRM." |
| Bundles | "I've never used this." |
| FAQ / Enciclopedia built-in | Linda sube sus propios recursos. Mejor darle un CMS de learning resources (9.2) |

---

## Diferenciadores Clave vs PeptidePro

| Problema en PeptidePro | Nuestra solución |
|------------------------|-----------------|
| Titulación rota ("it doesn't work") | Titulación funcional con ramp up/down, reflejada correctamente en todas las vistas |
| Dosis inconsistente entre vistas ("huge problem") | Una sola fuente de verdad — dashboard unificado |
| Max 2 dosis/día | Frecuencia flexible hasta 6x/día |
| Inventario manual ("I don't use it") | Cálculo automático de run-out desde el protocolo |
| Restart manual de ciclos cada vez | Auto-restart configurable con N ciclos |
| Notas sin notificación a la clínica | Keywords de alerta que notifican a la clínica |
| Solo custom evening dose, no morning | Dosis independiente por horario |
| Snapshot summary sin acciones ("Can I touch anything? No") | Snapshot con acciones directas |
| Nombres genéricos de péptidos | Biblioteca personalizable con branding propio |
| Videos de training necesarios para explicar la app | UX intuitiva + onboarding guiado |

---

## Plan de Ciclos Sugerido

| Ciclo | Semana | Foco | Issues |
|-------|--------|------|--------|
| **1** | 1 | Infraestructura + Design system + Pacientes | 1.1, 1.2, 1.3, 1.4, 10.1, 10.2, 2.1, 2.2 |
| **2** | 2 | Constructor de protocolos (core) | 3.1, 3.2, 3.4, 3.5 |
| **3** | 3 | Titulación + Fases + Calculadora | 3.3, 3.6, 4.1, 4.2, 4.3, 4.4 |
| **4** | 4 | Dashboard paciente + Calendario | 6.1, 6.2, 6.3, 6.4, 6.5 |
| **5** | 5 | Clinic dashboard + Adherencia | 8.1, 8.2, 8.3, 8.4 |
| **6** | 6 | Notificaciones + Inventario auto | 7.1, 7.2, 5.1, 5.2 |
| **7** | 7 | Google Calendar + Biblioteca + Branding | 7.3, 3.7, 3.8, 9.1 |
| **8** | 8 | Polish, P2s, testing integral | PWA, notas paciente, onboarding, bug fixes |

*Nota: cada ciclo debe entregar algo shippable que Linda pueda ver y testear.*
