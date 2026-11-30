# 📊 Priorización Basada en Datos, Retorno de Inversión y Gestión del Cambio

> **Empresa:** Taranis Black  
> **Ruta:** Ruta 0 — Base Estratégica Obligatoria (Etapa 2)

---

## 1. Matriz Esfuerzo × Impacto

Para optimizar la asignación de recursos y maximizar los beneficios inmediatos sin desestabilizar la operación, las iniciativas de Inteligencia Artificial se evalúan en una matriz bidimensional:

```
                      ▲
             ALTO     │    [ QUICK WINS ]                   [ BIG BETS ]
                      │    Iniciativa B: Copiloto de         Iniciativa A: Scoring Predictivo
                      │    Ventas Consultivas & Objeciones   & Enriquecimiento CRM Multicanal
                      │    ───────────────────────────────   ────────────────────────────────
                      │    • Esfuerzo: Bajo (2-3 semanas)    • Esfuerzo: Medio-Alto (8-10 sem.)
                      │    • Impacto: Muy Alto (+25% conv.)  • Impacto: Alto (lead velocity)
   IMPACTO            │
   EN EL              │
   NEGOCIO            │    [ MAYBES / FILL-INS ]            [ TIME SINKS / A EVITAR ]
                      │    Iniciativa C: Asistente           Iniciativa X: Agente Autónomo
                      │    Generador de Fichas Técnicas      de Cierre y Firma sin Humano
                      │    NR-17 y Comparativos TCO          ────────────────────────────────
             BAJO     │    ───────────────────────────────   • Esfuerzo: Muy Alto (>6 meses)
                      │    • Esfuerzo: Medio (4-5 semanas)   • Impacto: Negativo (riesgo legal
                      │    • Impacto: Moderado-Alto          y pérdida de confianza de cliente)
                      └─────────────────────────────────────────────────────────────────►
                                     BAJO                                ALTO
                                            ESFUERZO DE IMPLEMENTACIÓN
```

### Tabla Detallada de Priorización e Implementación

| Orden | Iniciativa | Cuadrante | Esfuerzo | Impacto | Semanas de Despliegue | Dependencias Clave |
|---|---|---|---|---|---|---|
| **1º** | **Copiloto Generativo de Venta Consultiva y Objeciones** | **Quick Win** | **Bajo** (3 sem.) | **Muy Alto** | Semanas 1 a 3 | Base documental limpia (Catálogo, Matriz de 5 Objeciones, Argumentos TCO). |
| **2º** | **Secuencias Automatizadas de Nutrición y Correo B2B** | **Quick Win** | **Bajo-Medio** (4 sem.) | **Alto** | Semanas 3 a 6 | Plantillas de tono de voz, integración webhook CRM básico o copy-paste guiado. |
| **3º** | **Scoring Predictivo y Enriquecimiento de Prospectos** | **Big Bet** | **Medio-Alto** (8 sem.) | **Alto** | Semanas 6 a 13 | Histórico de datos del CRM normalizado, API de modelos supervisados. |
| **4º** | **Generador Automatizado de Informes NR-17 y Bloques BIM** | **Maybe / Estratégico** | **Medio** (6 sem.) | **Moderado-Alto** | Semanas 12 a 18 | Validación formal del equipo de ingeniería ergonómica y peritaje legal. |

---

## 2. Métricas de Éxito y Retorno de Inversión (ROI) Estimado

### A. Diagnóstico de Capacidad y Horas Ahorradas
- **Equipo comercial:** 15 profesionales directos (SDR, Account Executives y Gerentes de Cuenta).
- **Situación actual (As-Is):**
  - Dedicación a burocracia, redacción genérica y llenado manual de CRM: **40% de la jornada** = 16 horas/semana por persona.
  - Horas totales perdidas en el equipo: $15 \times 16 = 240\text{ horas/semana}$ (960 horas/mes).
- **Situación proyectada con IA (To-Be):**
  - Reducción del tiempo burocrático en un **75%** (de 16 horas a 4 horas semanales por persona).
  - **Horas netas recuperadas:** **12 horas semanales por vendedor** (180 horas semanales a nivel de equipo; 720 horas/mes destinadas a prospección activa, llamadas consultivas y visitas presenciales).

### B. Modelo Financiero y Retorno de Inversión (ROI a 12 Meses)

| Concepto Económico | Valor Anual (USD) | Justificación y Supuestos |
|---|---|---|
| **Inversión en Tecnología y Licencias IA** | USD 28.800 | Licencias LLM Enterprise para 15 usuarios + infraestructura API / RAG. |
| **Inversión en Capacitación y Consultoría** | USD 25.000 | Talleres prácticos, creación de biblioteca de prompts y change management. |
| **Costos de Integración y Soporte Técnico** | USD 18.000 | Configuración de webhooks CRM y almacenamiento seguro de datos. |
| **INVERSIÓN TOTAL AÑO 1** | **USD 71.800** | Inversión consolidada de puesta en marcha. |
| **Ahorro por Productividad Directa** | USD 115.200 | 720 horas mensuales recuperadas valorizadas a costo empresa (USD 13,33/hora). |
| **Ingresos Incrementales por Mayor Conversión** | USD 480.000 | Incremento conservador de 1% sobre la facturación comercial de USD 48M gracias al aumento de win-rate de 18% a 23% en cotizaciones de alto valor. |
| **BENEFICIO ECONÓMICO TOTAL AÑO 1** | **USD 595.200** | Retorno bruto generado por la iniciativa comercial. |
| **RETORNO DE INVERSIÓN (ROI NETO)** | **+729%** | $\text{ROI} = \frac{\text{Beneficio Neto}}{\text{Inversión}} = \frac{595.200 - 71.800}{71.800} \approx 729\%$ |

### C. Metas de Adopción Operacional

```mermaid
flowchart LR
    M1["Mes 1: Lanzamiento<br>• Adopción: 50%<br>• Prompts validados: 100%"] --> M2["Mes 2: Consolidación<br>• Adopción: 75%<br>• Tiempo de respuesta: -50%"]
    M2 --> M3["Mes 3: Madurez Operativa<br>• Adopción: >90%<br>• Conversión: +25%"]
```

- **Meta de Adopción activa en 30 días:** 50% de los vendedores utilizando el Copiloto de Ventas al menos 3 veces al día.
- **Meta de Adopción activa en 60 días:** 75% del equipo comercial generando propuestas y seguimiento mediante los flujos de IA aprobados.
- **Meta de Adopción activa en 90 días:** > 90% de adopción sostenida; reducción del ciclo promedio de venta de 60 a 42 días (-30%).

---

## 3. Plan de Gestión del Cambio Organizacional (Modelo ADKAR)

Para erradicar la resistencia al cambio, mitigar el temor infundado a la sustitución laboral y garantizar una transición cultural armónica, se implementa una estrategia basada en el modelo **ADKAR** (*Awareness, Desire, Knowledge, Ability, Reinforcement*):

### 1. Conciencia (*Awareness*) — "¿Por qué el cambio es urgente?"
- **Diagnóstico transparente:** Presentación ejecutiva a todo el equipo comercial mostrando la realidad de los números: el 40% del tiempo se consume en tareas mecánicas que agotan al vendedor e impiden alcanzar las metas de comisiones.
- **Mensaje central de liderazgo:** *"La IA no viene a reemplazar al vendedor consultivo de Taranis Black; la IA viene a reemplazar el trabajo administrativo tedioso para que los ejecutivos ganen más comisiones y cierren más proyectos estratégicos."*

### 2. Deseo (*Desire*) — "¿Qué gano yo con esto? (*WIIFM*)"
- **Incentivos alineados:** Mostrar que al recuperar 12 horas semanales, el tiempo en llamadas de descubrimiento y reuniones de cierre se triplica, impactando directamente en la retribución variable (bonos y comisiones).
- **Seguridad psicológica institucional:** Compromiso formal de la Dirección General de que ninguna persona del equipo comercial será despedida por causa de la automatización de tareas.

### 3. Conocimiento (*Knowledge*) — "¿Cómo se utiliza en la práctica?"
- **Talleres Hands-On ("Prompting para Cerradores"):** Tres sesiones prácticas de 90 minutos con ejercicios reales:
  - Módulo 1: Anatomía de un prompt consultivo (Rol, Contexto, Instrucción, Restricciones y Ejemplos).
  - Módulo 2: Cómo usar la Matriz de las 5 Objeciones para desmontar objeciones de CFOs y Directores de RR. HH.
  - Módulo 3: Creación de secuencias de correo personalizadas y enriquecimiento de notas en CRM.
- **Playbook interactivo accesible:** Publicación del *Manual de Prompts Comerciales Taranis Black* en el repositorio interno con un clic de copiado.

### 4. Habilidad (*Ability*) — "¿Cómo asegurar la ejecución fluida en el día a día?"
- **Programa de "AI Champions Comerciales":** Selección de 3 ejecutivos líderes de opinión interna (un SDR, un Account Executive y un Gerente de Grandes Cuentas) capacitados como referentes de primer nivel para resolver dudas de sus compañeros en tiempo real.
- **Espacio semanal de calibración ("Prompt Clinic"):** Reunión de 30 minutos los viernes donde el equipo comparte qué prompts tuvieron mejor tasa de respuesta y cómo se refinaron los argumentos ante prospectos difíciles.

### 5. Refuerzo (*Reinforcement*) — "¿Cómo hacer el cambio permanente?"
- **Reconocimiento y Gamificación:** Mención en la reunión mensual de resultados al vendedor con la mejor negociación rescatada gracias al uso del Copiloto de IA (*"Cierre del Mes con IA"*).
- **Métricas de satisfacción interna:** Medición mensual del eNPS interno del equipo de ventas sobre las herramientas de IA, ajustando prompts e integraciones según el feedback continuo de los usuarios.
