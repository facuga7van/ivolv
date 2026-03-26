# Resumen de Videos de Linda — Insights para el Producto

**Fecha:** 2026-03-23
**Fuente:** 4 videos transcritos con Whisper (archivos transcript_video1-4.txt)

---

## Video 1: "PeptidePro App Walkthrough 1 of 2" (18 min)
**Perspectiva:** Vista clínica — cómo Linda configura protocolos

### Puntos clave:

1. **Dashboard de bienvenida** muestra pacientes con fase de descanso completada — Linda puede reiniciar ciclos desde ahí.

2. **Protocolo por paciente:** Linda abre cada paciente y configura:
   - Péptido (de la biblioteca)
   - Fecha de inicio
   - Dosis (mg/mcg/mL/IU o custom)
   - Frecuencia (diaria, ciertos días)
   - Duración (ej: 10 días)
   - Período de descanso (ej: 20 días)
   - Horario (mañana/noche = 2x por día, máximo)

3. **Productos custom:** Linda puede agregar productos que NO son péptidos (suplementos, gotas). Esto le gusta mucho.

4. **PAIN POINT - Titulación NO funciona:** La feature de titulación (aumentar/reducir dosis gradualmente) está rota en PeptidePro. Linda la necesita para protocolos de reparación donde se sube la dosis y luego se baja. **OPORTUNIDAD CLAVE.**

5. **PAIN POINT - Variable dosage cycle:** El workaround que usa PeptidePro para titulación es confuso — muestra dosis diferentes en distintas partes de la app (calendario vs protocolo). Linda tuvo que hacer videos de training para que los pacientes entiendan. **Dice que los units no aparecen en el calendario, lo cual es un "huge problem".**

6. **Calculadora de reconstitución:** Vial size → back water → dosis → units a extraer. Linda la usa para configurar y los pacientes para referencia.

7. **Bio-management (inventario de viales):** Existe pero es MANUAL. Linda no lo usa porque debería calcular automáticamente cuándo se acaba el vial basándose en el protocolo ya configurado. **"I already spent 5 minutes setting up the protocol... it's very easy to calculate the run-out date but this is manual."**

8. **Peptides en descanso:** Linda usa esta sección como un "shelf" (estante). Cuando tiene consultas con pacientes, decide qué sacar de descanso y reactivar.

9. **FEATURE REQUEST - Auto-restart de ciclos:** Linda quiere poder configurar un protocolo completo para 3-4 meses de antemano, con fases automáticas de activo/descanso, sin tener que reiniciar manualmente. Para péptidos seguros esto es viable; para otros requiere check-in clínico.

10. **Limitación de frecuencia:** Máximo 2x por día (mañana/noche). Algunos péptidos requieren 3-4x por día (mimicking growth hormone pulses), y Linda tiene que crear 2 productos custom como workaround.

---

## Video 2: "PeptidePro Walkthrough 2 of 2" (13 min)
**Perspectiva:** Vista clínica — features adicionales y pain points

### Puntos clave:

1. **Sync peptides:** Sincronizar horarios de múltiples péptidos. Funciona pero es confuso — no permite elegir si sincronizar solo mañana, solo noche, o ambos.

2. **Notas de pacientes:** Los pacientes pueden escribir notas pero **NO generan notificación a la clínica**. Linda las revisa solo durante las consultas. **No están conectadas al CRM.**

3. **Calculadora de dosis (vista paciente):** Syringe type (0.3mL, etc), vial size, back water, dosis → visual de la jeringa. Linda la usó al principio, ya no tanto porque todos usan el mismo tipo de jeringa o pen.

4. **Weight tracker:** Existe, nadie lo usa. Linda trackea peso en Chronometer en cambio.

5. **NUEVA FEATURE - Snapshot Summary:** Linda descubre esta feature EN VIVO durante el video. Muestra resumen semanal: pacientes out of stock, en descanso, en fase activa, completados, running low. **Le gusta mucho.** Puede navegar a cada paciente desde ahí.

6. **Clinic profile:** Logo (se ve muy chiquito), website, personalización limitada.

7. **Biblioteca de péptidos custom:** Linda quiere poder agregar péptidos con nombres propios de su marca, no solo los genéricos.

8. **Learning resources:** La clínica puede subir guías y recursos educativos para pacientes.

9. **Order calculator:** Calcula cuántos viales necesita un paciente para un protocolo. Linda lo usa ~1x por mes. **Le gustaría poder ingresar días exactos, no solo semanas.**

10. **Interaction checker:** Linda nunca lo usó, no entiende cómo funciona. No parece ser una prioridad.

11. **Blend calculator:** Para mezclar múltiples péptidos en un vial. Útil pero se usa raramente (~1x por mes).

12. **Inventario:** No lo usa. Preferiría que esté en el CRM. Soporta upload de Excel.

13. **Chat:** Existe pero **NO envía notificaciones al CRM**. Linda tiene que entrar a PeptidePro para ver mensajes. Poco práctico.

14. **Notificaciones push:** Linda puede enviar notificaciones manuales a pacientes (ej: "forgot your dose"). Puede configurar reglas y triggers.

---

## Video 3: "Peptide Mastery 1" (3.5 min)
**Perspectiva:** Tutorial para pacientes — cómo usar la app

### Puntos clave:

1. **Home del paciente:** Muestra schedule de hoy, protocolo actual, y today's insight.

2. **Calendario = fuente de verdad:** Es donde el paciente ve qué tomar y cuándo. Tap para marcar como completado (se pone verde).

3. **Protocolo actual ≠ calendario:** El protocolo muestra TODOS los productos (activos e inactivos). El calendario muestra solo lo que toca HOY. Pacientes se confunden con esto.

4. **Reconstitución:** Cuando un paciente abre un segundo vial, mira la sección "current protocol" para recordar cuánto back water usar.

5. **Today's insight:** Campo para notas rápidas del paciente. Keywords para review. **Importante: NO envía notificación a la clínica.** Linda aclara que para preguntas directas deben usar el chat o llamar.

6. **Chat:** Monitoreado semanalmente, no en tiempo real.

---

## Video 4: "Peptide App Mastery, 2026" (5.5 min)
**Perspectiva:** Tutorial para pacientes — cambios de dosis y fases

### Puntos clave:

1. **Dosaje variable:** Linda explica que la dosis aumenta con el tiempo y se refleja en el calendario. El protocolo original muestra la dosis inicial, el calendario muestra la dosis actual.

2. **Confusión de units:** "Today's schedule" en el home muestra la dosis original, no la actual. **Solo el calendario tiene la dosis correcta.** Linda tiene que explicar esto a los pacientes.

3. **Fases manuales:** Linda no configura el futuro automáticamente. Evalúa periodo a periodo porque quiere monitorear la respuesta del paciente ("we are turning on the lights and directly turning on genetic expression").

4. **Peptides en rest = estante:** Linda reitera que es un shelf para mover péptidos dentro/fuera del programa.

5. **Vista clínica vs vista paciente:** Linda muestra brevemente la vista clínica donde ve la dosis original y la configuración de dosaje variable.

---

## Resumen de Pain Points Críticos

| # | Pain Point | Severidad | Oportunidad |
|---|-----------|-----------|-------------|
| 1 | **Titulación rota** — no funciona, es la feature más necesitada | ALTA | Diferenciador clave de nuestra app |
| 2 | **Dosis inconsistente** — muestra valores diferentes en distintas vistas | ALTA | UX clara con una sola fuente de verdad |
| 3 | **Inventario manual** — debería calcularse auto desde el protocolo | MEDIA | Automatización completa |
| 4 | **Máximo 2 dosis/día** — algunos protocolos necesitan 3-4x | MEDIA | Soportar frecuencia flexible |
| 5 | **Sin auto-restart de ciclos** — Linda reinicia manualmente cada vez | MEDIA | Configurar protocolo completo de antemano |
| 6 | **Notas sin notificación** — las notas del paciente no alertan a la clínica | MEDIA | Sistema de notificaciones bidireccional |
| 7 | **Chat sin notificación al CRM** — Linda no se entera de mensajes | MEDIA | Integración con herramientas existentes |
| 8 | **Order calculator en días** — solo permite semanas | BAJA | Input flexible |
| 9 | **Nombres custom de péptidos** — no puede usar nombres de su marca | BAJA | Biblioteca personalizable |
| 10 | **Logo chiquito** — branding limitado | BAJA | White-label básico |

---

## Features que Linda SÍ Valora

1. Calculadora de reconstitución con visual de jeringa
2. Calendario como fuente de verdad del paciente
3. Snapshot summary (resumen semanal de todos los pacientes)
4. Productos custom (no solo péptidos)
5. Notificaciones push a pacientes
6. Order calculator
7. Sistema de fases (activo/descanso)

## Features que Linda NO Usa

1. Weight tracker (usa Chronometer)
2. Interaction checker (no entiende cómo funciona)
3. Bio-management/inventario (es manual, no vale la pena)
4. Blend calculator (muy raro, ~1x por mes)
5. Titulación (está rota)
6. Bundle syncing (confuso)
