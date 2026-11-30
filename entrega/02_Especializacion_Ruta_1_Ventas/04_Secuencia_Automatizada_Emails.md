# ✉️ Secuencias Automatizadas de Correo y Nutrición de Leads B2B (Lógica IF/ELSE)

> **Empresa:** Taranis Black  
> **Ruta:** Ruta 1 — Especialización en IA para Ventas y Gestión Comercial (Etapa 2 — Automatización de Correos y Nutrición)

---

## 1. Arquitectura y Lógica de la Secuencia Multicanal (IF / ELSE)

Para nutrir a los 20 prospectos del CRM y calificar nuevas cuentas entrantes sin sobrecargar al equipo humano, se establece una cadencia automatizada de 4 toques con bifurcación condicional basada en el comportamiento del prospecto (apertura, clic en ficha técnica o respuesta):

```mermaid
flowchart TD
    Start["Ingreso del Lead Calificado en CRM"] --> T1["Toque 1: Correo Consultivo de Apertura<br>(Personalizado según Buyer Persona)"]
    T1 --> Wait1{"¿Abre o hace clic en las primeras 72 horas?"}
    
    Wait1 -- SÍ (Interés Activo) --> T2A["Toque 2A: Envío de Estudio Clínico & TCO<br>(Informe NR-17 de ABERGO y ROI financiero)"]
    Wait1 -- NO (Sin Respuesta) --> T2B["Toque 2B: Ángulo Alternativo de Urgencia<br>(Pregunta directa sobre pasivo laboral o mudanza)"]
    
    T2A --> Wait2A{"¿Responde o agenda llamada?"}
    T2B --> Wait2B{"¿Abre o hace clic tras 96 horas?"}
    
    Wait2A -- SÍ --> SDR["Asignación Inmediata a Account Executive<br>(Llamada consultiva en menos de 2 horas)"]
    Wait2A -- NO --> T3A["Toque 3: Oferta de Piloto Sin Riesgo<br>(2 puestos por 15 días sin costo de flete)"]
    
    Wait2B -- SÍ --> T2A
    Wait2B -- NO --> T3B["Toque 4: Break-Up Consultivo<br>(Cierre elegante de seguimiento temporal)"]
    
    T3A --> Wait3{"¿Acepta el piloto?"}
    Wait3 -- SÍ --> Pilot["Envío de Muestras desde CD Santa Catarina"]
    Wait3 -- NO --> T3B
    T3B --> Nurture["Ingreso a Newsletter Trimestral de Ergonomía"]
```

---

## 2. Prompts para Generación de Asuntos y Cuerpos por Segmento

### A. Prompt para Segmento 1: Directores de RR. HH. y Bienestar
```text
Actúa como Consultor Senior de Taranis Black especializado en Salud Ocupacional.
Genera una secuencia de prospección en frío de 2 correos para [Nombre_Decisor], [Cargo] de [Empresa], una compañía de [Sector] con [Numero_Empleados] colaboradores.
Dolor del cliente: El retorno a oficinas ha desatado un aumento en quejas de lumbalgia y ausentismo médico por trastornos posturales.
Requisitos:
- Asunto: 3 opciones cortas (menos de 45 caracteres), intrigantes y sin sonar a spam de ventas.
- Cuerpo del correo: Máximo 130 palabras. Mencionar cómo la certificación NR-17 de la línea ErgoPro ayuda a reducir hasta un 40% las licencias médicas. Cerrar con una pregunta abierta de bajo compromiso ("¿tendría sentido compartirte el reporte de ABERGO esta semana?").
- Tono: Científico, empático y profesional.
```

### B. Prompt para Segmento 2: Gerentes de Compras y CFO
```text
Actúa como Especialista en Eficiencia Financiera B2B de Taranis Black.
Genera un correo de seguimiento para [Nombre_Decisor], Gerente de Compras de [Empresa], quien postergó la cotización de USD [Monto] porque el presupuesto semestral de CAPEX está cerrado.
Requisitos:
- Asunto: 3 variantes enfocadas en impacto presupuestario, flujo de caja y amortización.
- Cuerpo del correo: Máximo 140 palabras. Proponer el modelo de facturación escalonada en 30/60/90 días vía OPEX y el análisis de TCO que demuestra un costo diario menor a USD 1,90 por colaborador frente a mobiliario genérico de corta duración.
- Tono: Numérico, ejecutivo y analítico.
```

---

## 3. Ejemplo Completo de Correo Generado (Caso Real del CRM)

A continuación se muestra el correo generado mediante la IA para el prospecto **#1042 — FinCloud Soluções**:

- **Destinataria:** Mariana Silveira, Directora de Recursos Humanos en FinCloud Soluções
- **Contexto:** Fintech de 85 colaboradores. Cotizó 80 sillas ErgoPro Specialist (USD 199.200). Dolores: 80 colaboradores sufriendo dolor lumbar tras el retorno híbrido (+15% en licencias médicas de columna). Objeción: Considera que el plazo de 25 días es muy extenso; necesita solución en 10 días para su inauguración.

---

### 📧 Correo de Solución y Cierre Logístico

**De:** Camilo Rendón | Consultor Comercial Senior, Taranis Black (`camilo.rendon@taranisblack.com`)  
**Para:** Mariana Silveira | Directora de RR. HH., FinCloud Soluções (`m.silveira@fincloud.com.br`)  
**Asunto:** Mariana, solución para el dolor lumbar en FinCloud + entrega en 7 días  

Estimada Mariana,

Leí con mucha atención tu preocupación sobre el aumento del 15% en certificados médicos por molestias lumbares tras el retorno presencial de tu equipo. Cuando 80 desarrolladores y analistas sufren dolor de espalda, el impacto en la retención y en los sprints de entrega es inmediato.

Sé también que el plazo estándar de 25 días comprometía la fecha de inauguración de sus nuevas oficinas en Belo Horizonte. Para resolverlo de inmediato, coordiné directamente con nuestro **Centro de Distribución en Santa Catarina**:

1. **Entrega prioritaria en 7 días hábiles:** Despachamos un primer lote de 40 sillas *ErgoPro Specialist* este mismo viernes para asegurar que ningún colaborador empiece la semana sin ergonomía activa.
2. **Saldo restante programado:** Las 40 unidades complementarias llegarán en la secuencia prevista, con flete CIF bonificado por Taranis Black.
3. **Blindaje legal y salud:** Cada silla incluye el informe técnico de conformidad integral con la **Norma Regulamentadora NR-17 de ABERGO** y 5 años de garantía estructural, reduciendo hasta en un 40% las reincidencias de ausentismo médico.

Mariana, ¿te parece si formalizamos hoy la liberación de inventario para que el camión salga a ruta mañana a primera hora?

Quedo a tu entera disposición.

Un cordial saludo,

**Camilo Rendón**  
Especialista en Ergonomía Corporativa B2B | Taranis Black  
Tel / WhatsApp: +55 (11) 98765-4321  
[Ficha Técnica ErgoPro & Certificado ABERGO](https://taranisblack.com/ergopro-nr17-cert)
