# 🧭 AI Canvas: Taranis Black — Estrategia de Adopción de Inteligencia Artificial

> **Empresa:** Taranis Black (Mobiliario Corporativo y Ergonomía Activa)  
> **Facturación Anual:** USD 48.000.000 | **Colaboradores:** 280 | **Crecimiento:** +35% anual  
> **Ruta:** Ruta 0 — Base Estratégica Obligatoria (Aplicable a especialización en Ventas y Gestión Comercial)

---

## 1. Contexto Empresarial y Diagnóstico Estratégico

Taranis Black ha experimentado un crecimiento acelerado del 35% interanual impulsado por la adopción de esquemas de trabajo híbrido y la fiscalización de normativas de salud ocupacional (como la Norma Regulamentadora NR-17 / Portería MTPS 3.214). Sin embargo, su infraestructura operativa y comercial no ha escalado al mismo ritmo que la demanda:

- **Cuello de botella comercial:** El equipo de ventas consultivas B2B dedica más del **40% de su jornada laboral semanal** (aproximadamente 16 horas por vendedor) a tareas netamente burocráticas y manuales: transcripción de notas a CRM, prospección en frío con correos genéricos de bajo impacto, investigación dispersa de cuentas y elaboración artesanal de fichas técnicas y propuestas ergonómicas.
- **Fricción en el ciclo de ventas:** Las objeciones de clientes corporativos respecto a **precio** (frente a muebles generalistas no certificados), **congelamiento presupuestario de CAPEX**, **plazos de entrega logísticos** y **reticencia a cambiar de proveedor homologado** retrasan el cierre de propuestas de alto valor (deals de entre USD 50.000 y USD 800.000).
- **Riesgo de escalabilidad:** El crecimiento proyectado para los próximos 24 meses saturará la capacidad de los SDR y ejecutivos de cuenta (Account Executives) si no se implementa una arquitectura de IA que libere capacidad cognitiva, aumente la tasa de conversión y garantice la gobernanza de datos.

---

## 2. Los 3 Casos de Uso Identificados para Taranis Black

```mermaid
flowchart LR
    A["Prospección de Leads B2B"] --> B["Caso 1: Scoring Predictivo & Enriquecimiento CRM"]
    B --> C["Oportunidad Calificada"]
    C --> D["Caso 2: Copiloto Generativo de Venta Consultiva"]
    D --> E["Propuesta Técnica Personalizada"]
    E --> F["Caso 3: Asistente IA de Cumplimiento NR-17 & TCO"]
    F --> G["Cierre Comercial y Alta Fidelización"]
```

### Caso de Uso 1: Scoring Predictivo y Enriquecimiento Automatizado de Leads B2B
- **Objetivo:** Priorizar automáticamente las cuentas con mayor probabilidad de conversión, ticket promedio alto y urgencia regulatoria (inspecciones NR-17, quejas ergonómicas o mudanzas de sede).
- **Problema que resuelve:** Los SDR invierten horas revisando manualmente perfiles de LinkedIn, sitios web corporativos y balances financieros para identificar el tomador de decisión (Directores de RR. HH., Gerentes de Facilities o Jefes de Compras) y sus puntos de dolor reales.
- **Mecanismo:** El modelo ingesta el catálogo de prospectos del CRM, extrae señales de intención de compra (crecimiento de headcount, certificaciones de bienestar corporativo, aperturas de oficinas) y asigna un puntaje del 1 al 100 (*Propensity-to-Buy Score*), redactando un resumen ejecutivo precargado en el CRM.

### Caso de Uso 2: Copiloto Generativo de Venta Consultiva y Manejo Dinámico de Objeciones
- **Objetivo:** Empoderar a los ejecutivos comerciales durante las negociaciones complejas B2B con argumentos basados en valor, cálculos de Costo Total de Propiedad (TCO) y contra-argumentación en tiempo real.
- **Problema que resuelve:** Pérdida de oportunidades frente a competidores económicos por argumentación genérica ("nuestro producto es de mejor calidad y diseño") en lugar de una defensa fundamentada en el retorno de inversión por reducción de licencias médicas y blindaje legal.
- **Mecanismo:** Modelo LLM especializado configurado con el catálogo oficial de Taranis Black, fichas técnicas de las líneas *ErgoPro*, *SmartDesk* y *Silence*, directrices de la NR-17 y la matriz de las 5 objeciones comerciales estratégicas. Genera battlecards instantáneas, guiones para llamadas y correos hiperpersonalizados por segmento.

### Caso de Uso 3: Asistente IA de Auditoría Ergonómica y Cumplimiento NR-17 para Propuestas Técnicas
- **Objetivo:** Automatizar la generación de informes técnicos ergonómicos y configuraciones de estaciones de trabajo a medida para adjuntar a las propuestas comerciales.
- **Problema que resuelve:** Cada cotización mayor a 30 puestos requiere que el equipo de ventas consulte a los ingenieros de aplicación y ergonomistas para verificar si la combinación de escritorios y sillas cumple la normativa de altura y ángulo visual según la estatura y funciones del cliente, demorando hasta 5 días hábiles la entrega de la propuesta formal.
- **Mecanismo:** Asistente híbrido que procesa la cantidad de puestos, perfiles operativos (desarrolladores, teleatención, directores) y dimensiones de la planta para generar la memoria descriptiva de ergonomía activa, el desglose de amortización TCO a 5 años y la especificación de bloques BIM/CAD.

---

## 3. Clasificación por Tipo de Inteligencia Artificial y Justificación

| Caso de Uso | Tipo de IA | Justificación Técnica y de Negocio |
|---|---|---|
| **1. Scoring Predictivo y Enriquecimiento CRM** | **Predictiva + Tradicional (Machine Learning Supervisado + Reglas Heurísticas)** | Se requieren algoritmos de clasificación (ej. Gradient Boosting / Random Forest o regresión logística) entrenados con datos históricos de conversiones, tamaño de plantilla, sector industrial e historial de crédito para calcular una probabilidad matemática calibrada (0 a 100). Las reglas heurísticas tradicionales aseguran filtros duros (ej. CNPJ activo > 2 años). |
| **2. Copiloto Generativo de Venta Consultiva** | **Generativa (Large Language Models - LLM con RAG)** | Se requiere comprensión de lenguaje natural avanzado, síntesis contextual y generación flexible de texto persuasivo adaptado al interlocutor (RR. HH. vs Compras vs Facilities). Mediante RAG (*Retrieval-Augmented Generation*), el modelo consulta exclusivamente la base de conocimiento oficial de Taranis Black sin alucinar precios ni especificaciones técnicas. |
| **3. Asistente IA de Cumplimiento NR-17 y TCO** | **Híbrida (Generativa + Analítica / Basada en Reglas)** | El cálculo de fórmulas de amortización financiera (CAPEX vs OPEX, TCO diario de USD 1,90, ROI por reducción del 40% en ausentismo) y los parámetros dimensionales de la norma NR-17 deben ser 100% deterministas (analítica tradicional/reglas matemáticas). El componente generativo se encarga de redactar la narrativa ejecutiva y el dictamen técnico ergonómico. |

---

## 4. Marco de Supervisión Humana: Human-in-the-Loop (HITL)

La implementación de IA en Taranis Black está concebida bajo el principio de **aumento de capacidades humanas**, no de sustitución autónoma descontrolada. El diseño define puntos de control obligatorios (*gates* de validación):

```mermaid
flowchart TD
    subgraph IA["IA: Generación & Análisis"]
        I1["Scoring & Enriquecimiento"]
        I2["Borrador de Correo Personalizado"]
        I3["Propuesta Técnica & Cálculos TCO"]
    end

    subgraph Humano["Humano (HITL): Validación & Decisión"]
        H1{"¿Revisar y Validar Lead?"}
        H2{"¿Aprobar Tono y Oferta?"}
        H3{"¿Validar Descuento y Margen?"}
    end

    subgraph Accion["Acción Ejecutada"]
        A1["Contacto Estratégico Asignado"]
        A2["Envío de Correo al Cliente"]
        A3["Propuesta Formal Presentada"]
    end

    I1 --> H1
    H1 -- Aprobado --> A1
    I2 --> H2
    H2 -- Aprobado --> A2
    I3 --> H3
    H3 -- Aprobado --> A3
```

### ¿Qué iniciativas requieren supervisión humana obligatoria y por qué?

1. **Aprobación de condiciones financieras y descuentos comerciales:**
   - *Por qué:* Ningún modelo generativo o automatización puede comprometer descuentos excepcionales (ej. 15% o 25% por volumen), plazos de pago extendidos (30/60/90 días) o fletes bonificados sin la validación explícita del Gerente Comercial o la Dirección Financiera. La IA sugiere la estructura de cuotas o la entrega escalonada, pero la firma de la propuesta económica siempre es humana.
2. **Envío de comunicaciones comerciales hacia cuentas estratégicas:**
   - *Por qué:* Los borradores de correos de prospección y respuesta a objeciones generados por la IA deben ser revisados por el SDR o Account Executive antes del clic de envío. Esto previene desalineaciones contextuales, mantiene la empatía humana en la relación B2B y garantiza que no se compartan promesas operativas no viables (ej. prometer entrega en 5 días a zonas sin inventario regulador).
3. **Validación de dictámenes de conformidad ergonómica NR-17:**
   - *Por qué:* La certificación ergonómica ante el Ministerio de Trabajo y la asociación ABERGO conlleva responsabilidad civil y legal en caso de demandas laborales por trastornos musculoesqueléticos (LER/DORT). La IA elabora el anteproyecto técnico, pero el visto bueno final debe llevar la rúbrica del ergónomo o perito técnico responsable.

---

## 5. Lienzo AI Canvas Resumido (Cuadrantes Operativos)

| Dimensión del Canvas | Descripción Estratégica para Taranis Black |
|---|---|
| **Problema Central** | Pérdida de 40% de tiempo en burocracia comercial, ciclos de venta largos (60-90 días) y pérdida de propuestas por objeciones mal abordadas. |
| **Solución con IA** | Trilogía integrada: Scoring predictivo de cuentas + Copiloto de negociación consultiva con RAG + Automatización de propuestas técnicas ergonómicas. |
| **Propuesta de Valor** | Reducir el tiempo de preparación de propuestas de 5 días a 20 minutos; aumentar la conversión de cotizaciones en un 28%; liberar 12 horas semanales por vendedor para interacciones de alto valor. |
| **Fuentes de Datos** | Catálogo oficial de productos, base histórica de 20+ leads y clientes B2B, informes ergonómicos NR-17/ABERGO, métricas de churn/ausentismo de mercado y logs del CRM. |
| **Infraestructura Requerida** | Workspace seguro de LLM empresarial (OpenAI API / Claude API / Gemini Enterprise con aislamiento de datos de entrenamiento), integración webhook con CRM (HubSpot/Salesforce) y base vectorial para RAG. |
| **Costos Asociados** | Licencias de API de modelos fundacionales, desarrollo de integraciones, capacitación del equipo comercial y horas de auditoría del Comité de Gobernanza de IA. |
| **Métricas de Éxito Primarias** | Reducción de horas burocráticas semanales por vendedor (-75%), incremento en tasa de conversión comercial (+25%), ROI del proyecto > 300% en el año 1. |
