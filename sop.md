# SOP — App Web de Protocolo de Péptidos

## 1. Contexto

Te sumás como desarrollador líder y product owner de una aplicación web personalizada para **la clínica de Linda Ivolv**. Ya conocés a Linda del build-out de agentes IA en su CRM — este es un nuevo proyecto dentro de la misma relación.

La clínica de Linda usa actualmente un SaaS de terceros llamado **PeptidePro** (https://www.peptidepro.app) para gestionar los protocolos de péptidos de sus pacientes. La herramienta funciona, pero la clínica no tiene control sobre el roadmap, la personalización es limitada, y el costo mensual de suscripción se acumula sin ningún tipo de propiedad a cambio.

**La misión: construir una app web interna personalizada que reemplace completamente a PeptidePro** — una que la clínica posea totalmente, pueda personalizar a su flujo de trabajo exacto, y pueda evolucionar con el tiempo sin depender de las decisiones de un proveedor externo.

Esto no es un proyecto puntual con fecha de fin. Es un **producto a largo plazo**. Sale la V1, después la V2, después nuevas features, integraciones, optimizaciones. La app crece a medida que crece la clínica.

---

## 2. Descripción General del Producto

La app tiene dos tipos de usuarios:

### Lado Clínica (Admin / Profesional)

- Dar de alta pacientes y crear sus perfiles
- Construir protocolos de péptidos por paciente: qué péptidos, dosis (mg/mcg/IU), frecuencia, número de inyecciones, agenda, fases de titulación (rampa de subida, mantenimiento, reducción)
- Calculadora de reconstitución: cantidad del vial + volumen de diluyente + tamaño de jeringa → cantidad exacta a extraer con guía visual de jeringa
- Seguimiento del inventario de viales y dosis restantes por paciente
- Monitoreo de adherencia y cumplimiento de todos los pacientes

### Lado Paciente (B2C)

- El paciente se loguea y ve su **dashboard diario**: qué tomar hoy, cuánto, cuándo
- Representación visual de la jeringa mostrando exactamente hasta dónde extraer
- Marcar dosis como tomadas
- Recordatorios y notificaciones
- **Sincronización con Google Calendar** para que nunca se pierdan una dosis
- UX limpia y simple — son pacientes, no desarrolladores

### Alcance Futuro (Post-V1)

- Seguimiento de progreso (peso, métricas corporales, registros de bienestar)
- Rotación del sitio de inyección con mapa corporal visual
- Soporte multi-profesional
- Dashboard de analíticas para la clínica
- Wrapper mobile (PWA o React Native)

---

## 3. Material de Referencia

### App Competidora

Descargá y explorá **PeptidePro** para entender el conjunto de features de referencia:
https://www.peptidepro.app

### Videos del Product Owner

Linda grabó videos explicando su visión, flujo de trabajo actual y lo que espera. **Mirá todos antes de tu primera reunión con ella:**

- 🎥 https://www.veed.io/view/5d187b35-6937-48f7-817e-5ad1ee11ecf6
- 🎥 https://www.veed.io/view/5c8666a8-f570-477c-99a4-6497d3adc37e
- 🎥 https://www.veed.io/view/f8007498-49a4-406b-95cc-b6f85bc2fe45
- 🎥 https://veed.io/view/b4b61d8e-9e47-4080-9f8f-e25a46e4d761

---

## 4. Stack Tecnológico

TypeScript de punta a punta:

| Capa | Tecnología |
| --- | --- |
| Frontend | React + TypeScript |
| Backend | Node.js + TypeScript |
| Base de datos | PostgreSQL |
| Gestión de proyecto | Linear |

---

## 5. Tu Rol

**No sos solo un desarrollador**. Sos el **product owner** de este proyecto.

Eso significa:

- **Comunicás directamente con Linda.** Sin intermediarios. Sin capa de PM. Sos su único punto de contacto para todo lo relacionado al producto.
- **Traducís sus necesidades en decisiones técnicas.** Ella te dice QUÉ quiere — vos decidís CÓMO construirlo.
- **Sos dueño de la arquitectura.** Diseño de base de datos, estructura de API, jerarquía de componentes — eso es tuyo.
- **Sos dueño del roadmap.** Proponés qué entra en cada ciclo, negociás el scope con Linda y te comprometés con los entregables.
- **Ponés límites cuando hace falta.** Si algo no tiene sentido, es técnicamente riesgoso o es demasiado para un ciclo — decilo. Ese es tu trabajo.

El CTO (Eddy) supervisa el engagement, revisa las decisiones de arquitectura y se involucra si hace falta — pero la relación del día a día es entre vos y Linda.

---

## 6. Flujo de Trabajo y Cadencia

### Reuniones

| Reunión | Frecuencia | Propósito |
| --- | --- | --- |
| Sync con Linda | **2x por semana** | Revisar avances, juntar feedback, demostrar features, alinear prioridades |
| Updates async | Diario (opcional) | Loom rápido o comentario en Linear para mantener a Linda al tanto |

### Ciclo de Sprint

Usamos **Linear** para gestionar todo. Cada ciclo = **1 sprint semanal**.

**Flujo del ciclo:**

1. **Planning** — Al inicio de cada ciclo, vos y Linda acuerdan el scope. Se crean los issues en Linear, se estiman y etiquetan.
2. **Building** — Desarrollás, testeás y deployás durante el ciclo.
3. **Entrega semanal** — Cada semana, algo shippable va a producción. No "en progreso". **En vivo.** Linda tiene que poder ver e interactuar con trabajo nuevo cada semana.
4. **Review** — Al final del ciclo, se revisan los issues completados, se hacen demos y se planifica el próximo ciclo.

### Regla de Entrega Semanal

Esto es innegociable. **Cada semana entregás features funcionales o progreso significativo que Linda pueda ver y testear.** Eso construye confianza, mantiene el momentum y evita la trampa del "estuve trabajando en cosas pero todavía no se ve nada".

---

## 7. Modelo de Compensación

### Retainer Mensual

Una base mensual fija que cubre tu disponibilidad, comunicación con el cliente, planning de sprints, decisiones de arquitectura y ownership del producto. Este es tu piso — se paga independientemente del volumen de output.

**Rango del retainer: a acordar en llamada según dedicación horaria y experiencia.**

### Bonus de Performance por Ciclo

Además del retainer, ganás un bonus en cada ciclo (1 ciclo = semana) según lo que shipeás. Así funciona:

Cada issue en Linear se estima usando estimación estándar:

| Tamaño | Descripción | Valor del Bonus |
| --- | --- | --- |
| **XS** | Fix mínimo, cambio de texto, actualización de config | $15 |
| **S** | Feature pequeña, bug fix, trabajo menor de UI | $35 |
| **M** | Feature media, endpoint de API + frontend | $75 |
| **L** | Feature grande, trabajo multi-componente | $125 |
| **XL** | Módulo mayor, integración compleja | $250 |

**Cómo funciona:**

- Los issues se estiman y acuerdan **antes** de que empiece el ciclo — sin sorpresas
- Al final del ciclo, se suman los issues completados (hechos, revisados, deployados)
- Bonus = suma de los valores de los issues completados
- Todo es visible en Linear — transparencia total para ambas partes

### Por qué este modelo

- Te recompensa por shipear, no por registrar horas
- El scope se acuerda de antemano — sin scope creep sin renegociación
- Features más grandes = pagos más grandes
- Las herramientas de IA (Claude Code, Cursor, etc.) amplifican tu velocidad = ganás más
- Visibilidad total en Linear — sin ambigüedad sobre qué se entregó

---

## 8. Herramientas y Accesos

| Herramienta | Propósito |
| --- | --- |
| **Linear** | Gestión de proyecto, tracking de issues, planning de ciclos |
| **GitHub** | Repositorio de código |
| **Google Calendar API** | Sincronización del calendario de pacientes |
| **Veed / Loom** | Updates de video async |
| **Slack o Telegram** | Comunicación del día a día |

El acceso a todas las herramientas se provisionará antes de tu primer ciclo.

---

## 9. Checklist de la Primera Semana

- [ ] Mirar los 4 videos de Linda
- [ ] Descargar y explorar PeptidePro (la app competidora)
- [ ] Primera llamada introductoria con Linda — entender sus prioridades para la V1
- [ ] Configurar entorno de desarrollo (TypeScript, React, Node, PostgreSQL)
- [ ] Borrador del modelo de datos y propuesta de arquitectura
- [ ] Crear épica de V1 en Linear con breakdown inicial de issues
- [ ] Obtener sign-off de Linda sobre el scope de la V1
- [ ] Arrancar el Ciclo 1

---

## 10. Principios Clave

1. **Shipeá semanalmente.** La visibilidad construye confianza.
2. **Pensá en producto, no solo en código.** Preguntá "por qué" antes que "cómo".
3. **Comunicá de forma proactiva.** Si algo está bloqueado, decilo de inmediato — no esperes a la siguiente reunión.
4. **Sé dueño de la calidad.** Nada de código espagueti, nada de deuda técnica escondida bajo la alfombra. Usá las herramientas de IA para ir más rápido, no para recortar esquinas.
5. **Respetá el tiempo del cliente.** Linda está dirigiendo una clínica. Llegá a las reuniones preparado, mantené el foco y hacé seguimiento con resúmenes escritos.

---

*Última actualización: Marzo 2026 — CTO: Eddy — WhatSnap / iSnap.ai*