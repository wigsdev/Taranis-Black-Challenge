# ⚖️ Política Corporativa de Inteligencia Artificial Responsable, Gobernanza y Protección de Datos

> **Documento:** POL-IA-2026-01 | Taranis Black Corporativo  
> **Alcance:** Todas las áreas de la compañía, con énfasis en el Equipo Comercial, Marketing, Finanzas y Operaciones  
> **Ruta:** Ruta 0 — Base Estratégica Obligatoria (Etapa 3)

---

## 1. Declaración de Principios Éticos

Taranis Black adopta la Inteligencia Artificial como una herramienta catalizadora de la excelencia, la productividad y el bienestar ergonómico humano. Toda interacción y desarrollo que involucre sistemas de IA en nuestra organización debe guiarse por cuatro pilares irrenunciables:

1. **Centralidad Humana (*Human-in-the-Loop*):** La IA propone, asiste y automatiza lo rutinario; el criterio, la empatía y la responsabilidad final de toda decisión comercial o contractual residen exclusivamente en personas.
2. **Privacidad y Confidencialidad por Diseño:** Protección irrestricta de los datos de colaboradores, prospectos, clientes y secretos industriales de la compañía.
3. **Transparencia y Explicabilidad:** Ningún cliente o colaborador debe ser inducido a creer que interactúa con un humano cuando conversa con un agente automatizado.
4. **Equidad y No Discriminación:** Monitoreo constante de modelos para evitar sesgos algorítmicos en la calificación de prospectos, fijación de precios o selección de talentos.

---

## 2. Matriz de Usos Permitidos, Condicionados y Estrictamente Prohibidos

| Categoría | Acciones / Usos Específicos | Criterio de Cumplimiento Obligatorio |
|---|---|---|
| **✅ PERMITIDO** | • Redacción y pulido de correos electrónicos de prospección comercial.<br>• Resumen ejecutivo de notas de llamadas y reuniones B2B.<br>• Consulta interactiva del catálogo de productos y fichas técnicas oficiales.<br>• Simulación y entrenamiento de manejo de objeciones comerciales (roleplay).<br>• Asistencia en redacción de borradores de propuestas ergonómicas y cálculo de TCO. | Usar únicamente las herramientas corporativas aprobadas (licencias Enterprise con aislamiento de datos). |
| **⚠️ CONDICIONADO** *(Requiere validación humana previa)* | • Generación de cotizaciones formales y aplicación de tablas de descuento.<br>• Generación de memorias técnicas de conformidad con la norma NR-17.<br>• Scoring de crédito y evaluación de plazos de pago (30/60/90 días).<br>• Automatizaciones de secuencias masivas de correo electrónico (CRM). | Todo contenido generado debe ser revisado, validado y rubricado por el responsable del área (Ventas / Legal / Finanzas) antes de ser emitido externamente. |
| **🚫 ESTRICTAMENTE PROHIBIDO** | • **Ingreso de Información Personal Identificable (PII)** sensible sin anonimizar (nombres de pacientes en clientes del sector salud, CPFs/números de documento fiscal personales, historiales clínicos de empleados).<br>• **Subir estados financieros no públicos**, márgenes brutos confidenciales de fábrica o algoritmos de costos a modelos públicos gratuitos (ej. ChatGPT Free).<br>• **Uso de cuentas personales no corporativas** para procesar información de Taranis Black.<br>• **Cierre automático y no supervisado de contratos** legales o comerciales.<br>• **Hacer pasar a un agente de IA por una persona física** en llamadas telefónicas o canales de mensajería (WhatsApp/chat). | El incumplimiento de estas prohibiciones constituye falta grave sujeta a medidas disciplinarias y desvinculación justificada. |

---

## 3. Riesgos Identificados y Marco de Protección de Datos (LGPD / Regulaciones Latam)

Dada la operación de Taranis Black en América Latina (con sede en Brasil y operaciones transfronterizas), el cumplimiento de la **Lei Geral de Proteção de Dados (LGPD - Ley 13.709/2018)** y estándares análogos es prioritario:

### A. Riesgos Identificados

```
┌──────────────────────────────────────────┬─────────────────────────────────────────────────────────┐
│ RIESGO DE SEGURIDAD / ÉTICA              │ IMPACTO POTENCIAL                                       │
├──────────────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ 1. Fuga de Datos Confidenciales          │ Subir contratos con clientes, márgenes de utilidad      │
│    (Data Leakage a modelos públicos)     │ o proyectos de clientes multinacionales a chats libres. │
├──────────────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ 2. Violación de PII en Prospección       │ Almacenar o procesar datos personales de decisores sin  │
│    (Incumplimiento LGPD)                 │ base legal de legítimo interés o sin anonimización.     │
├──────────────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ 3. Alucinación Técnica en Ergonomía      │ Prometer especificaciones falsas sobre certificaciones  │
│    (Riesgo Regulatorio y Civil)          │ NR-17 o BIFMA que deriven en demandas laborales al cliente. │
├──────────────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ 4. Sesgo Algorítmico en Calificación     │ Descartar prospectos por sesgos de geolocalización o    │
│    (Injusticia Comercial)                │ sector industrial no validados por datos objetivos.     │
└──────────────────────────────────────────┴─────────────────────────────────────────────────────────┘
```

### B. Medidas de Mitigación y Protocolo de Anonimización

1. **Adopción de Entornos "Zero Data Retention":** Se prohíbe el uso de herramientas con suscripción personal gratuita. Se exige el despliegue de **ChatGPT Enterprise / Team** o **Azure OpenAI Service / Google Cloud Vertex AI**, cuyos contratos garantizan formalmente que los datos y prompts ingresados **no son utilizados para re-entrenar modelos fundacionales** y cuentan con cifrado en reposo (AES-256) y en tránsito (TLS 1.3).
2. **Protocolo Obligatorio de Sanitización de Prompts (Regla de las 3 'P'):**
   - *Persona:* Reemplazar nombres de ejecutivos por cargos funcionales (ej. *"Directora de RR. HH. de fintech de 85 colaboradores"* en lugar de *"Mariana Silveira de FinCloud"*).
   - *Privacidad:* Enmascarar números de contacto directos, CNPJs o salarios exactos antes de solicitar análisis de texto.
   - *Pertenencia:* No adjuntar balances auditados completos ni planos arquitectónicos confidenciales con logotipos de clientes de terceros.
3. **Mecanismo RAG con Fuente Única de Verdad (*Single Source of Truth*):** Para evitar alucinaciones en cotizaciones y fichas técnicas, el Copiloto de Ventas operará anclado estrictamente al catálogo oficial versionado `01_Catalogo_de_productos_y_precios_Taranis_Black.docx`.

---

## 4. Comité de Gobernanza de IA y Cronograma de Auditorías

### A. Composición del Comité Multidisciplinario de IA

Para asegurar una supervisión integral, equilibrada y sin sesgos de departamento, el **Comité de Gobernanza de IA de Taranis Black** queda conformado por:

```mermaid
graph TD
    C["Comité de Gobernanza de IA<br>Taranis Black"]
    C --> C1["Oficial de Privacidad & DPO<br>(Cumplimiento Legal & LGPD)"]
    C --> C2["Director Comercial & Ventas<br>(Alineación de Negocio & Eficiencia)"]
    C --> C3["Gerente de Ciberseguridad & TI<br>(Infraestructura, APIs & Accesos)"]
    C --> C4["Ingeniero Ergonómico Senior<br>(Validación Técnica NR-17 & Calidad)"]
```

- **Oficial de Privacidad de Datos (DPO / Legal):** Custodio del cumplimiento normativo (LGPD), gestión de consentimiento y supervisión de contratos de proveedores tecnológicos de IA.
- **Director de Ventas y Gestión Comercial:** Garante de la aplicabilidad práctica, adopción del equipo, impacto en KPIs de ingresos y alineación del tono de marca.
- **Gerente de Ciberseguridad y Sistemas de TI:** Responsable del control de accesos, gestión de credenciales API, monitoreo de fuga de datos (DLP) y auditoría de logs.
- **Especialista en Ergonomía y Salud Ocupacional (ABERGO):** Responsable de la veracidad técnica y respaldo científico de todos los argumentos y plantillas ergonómicas automatizadas.

### B. Frecuencia y Procedimiento de Auditorías

1. **Auditorías Operacionales Quincenales (Fase de Implementación - Meses 1 a 3):**
   - Muestreo aleatorio del 10% de las respuestas generadas por los prompts comerciales en CRM.
   - Verificación de ausencia de PII en los registros de chat institucionales.
   - Revisión de incidencias o desvíos reportados por los usuarios.
2. **Auditorías Mensuales del Comité (Régimen Regular - Mes 4 en adelante):**
   - Evaluación de KPIs de adopción, calidad de respuestas y tasa de alucinaciones (target: 0% en especificaciones técnicas).
   - Actualización de fichas de producto en la base de conocimiento vectorial cuando cambien precios o políticas de flete.
3. **Auditoría Externa Anual de Ciberseguridad y Ética:**
   - Auditoría externa de penetración y revisión de contratos de proveedores de nube para asegurar la vigencia de las cláusulas de privacidad y no-entrenamiento.
