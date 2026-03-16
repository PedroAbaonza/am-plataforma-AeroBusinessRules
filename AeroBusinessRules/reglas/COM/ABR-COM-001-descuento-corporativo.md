# Política de Descuento Corporativo

---

## 📋 PARTE 1: RESUMEN EJECUTIVO

### Información General

**ID**: ABR-COM-001-descuento-corporativo  
**Nombre**: Política de Descuento Corporativo  
**Dominio**: COM  
**Área Dueña**: Dirección Comercial  
**Responsable Funcional**: [Por definir]  
**Tipo de Registro**: Nueva Regla  
**Fecha de Captura**: 2026-03-13  
**Versión**: 1.0  
**Estado**: Borrador

### Objetivo Principal

Definir los criterios y porcentajes de descuento aplicables a clientes corporativos según su volumen de compra anual, garantizando consistencia en la política comercial.

### Entregables

- **Frecuencia**: On-Demand
- **Formato**: Tabla de descuentos
- **Distribución**: Equipo Comercial, Canales de Distribución

### KPIs y Métricas Impactadas

| KPI | Descripción | Fórmula/Cálculo | Rango Ideal |
|-----|-------------|-----------------|-------------|
| Tasa de conversión corporativa | Porcentaje de cotizaciones que se convierten en contratos | (Contratos firmados / Cotizaciones enviadas) × 100 | 30%-50% |
| Ingreso promedio por cuenta | Ingreso medio generado por cliente corporativo | Ingreso total corporativo / Número de cuentas activas | Variable por segmento |

### Nivel de Criticidad

**Media**

**Justificación**: Impacta directamente los ingresos por canal corporativo pero no afecta operación ni seguridad.

**Impacto en Reportes Regulatorios**: No

---

## 📘 PARTE 2: GUÍA PARA ÁREA DE NEGOCIO

### 📊 ¿Qué es esta regla?

Define los niveles de descuento que se pueden ofrecer a empresas según cuánto compran al año. Es como una tabla de precios mayoristas: a mayor volumen, mejor precio.

**Analogía**: Similar a los descuentos por volumen en un supermercado — quien compra más cajas paga menos por unidad.

### 🎯 ¿Para qué sirve?

1. Estandarizar los descuentos ofrecidos a clientes corporativos
2. Evitar descuentos arbitrarios que erosionen el margen
3. Incentivar mayor volumen de compra
4. Facilitar la negociación comercial con parámetros claros

### 📈 ¿Qué información mide o determina?

#### Indicador Principal: Nivel de Descuento Aplicable

**¿Qué es?**  
El porcentaje de descuento que corresponde a un cliente corporativo según su volumen anual.

**¿Por qué importa?**  
Asegura que los descuentos sean rentables y consistentes en todos los canales.

**Ejemplo**:  
- Situación: Empresa con compra anual de $2,000,000 USD
- Datos de entrada: Volumen anual = $2,000,000
- Resultado: Nivel Plata → 8% de descuento sobre tarifa publicada

**Ideal**: Descuentos entre 5% y 15% según nivel.

### 📅 ¿Cuándo se aplica?

**Períodos de análisis**:
- Revisión anual: Reclasificación de nivel por volumen del año anterior
- Revisión trimestral: Seguimiento de volumen acumulado

**Frecuencia de ejecución**: On-Demand (al cotizar o renovar contrato)

### ⚠️ Casos Especiales

1. **Cuenta nueva sin historial**: Se asigna nivel base (Bronce) con revisión a los 6 meses
2. **Alianzas estratégicas**: Pueden tener descuentos especiales fuera de esta tabla, previa aprobación de Dirección Comercial

### 💡 Preguntas Frecuentes

**P: ¿Se puede dar un descuento mayor al de la tabla?**  
R: Solo con aprobación escrita del Director Comercial.

**P: ¿Qué pasa si un cliente baja de nivel?**  
R: Se notifica con 30 días de anticipación y se ajusta en la siguiente renovación.

---

## 🔧 PARTE 3: LÓGICA DE LA REGLA (Técnico)

### Problema que Resuelve

Falta de estandarización en descuentos corporativos, lo que genera inconsistencias entre ejecutivos y erosión de márgenes.

### Proceso de Negocio Relacionado

Proceso de venta y renovación de contratos corporativos.

### Descripción Detallada de la Lógica

Se clasifica al cliente en un nivel según su volumen de compra anual y se aplica el porcentaje de descuento correspondiente.

### Condiciones y Criterios

✅ Condición 1: El cliente debe tener contrato corporativo vigente  
✅ Condición 2: El volumen se calcula sobre los últimos 12 meses  
✅ Condición 3: Solo aplica sobre tarifas publicadas (no sobre promociones)

### Fórmula o Pseudocódigo

```
SI cliente.tipo = "Corporativo" Y cliente.contrato_vigente = verdadero ENTONCES
    volumen = calcular_volumen_anual(cliente.id)
    
    SI volumen >= 5000000 ENTONCES
        nivel = "Oro"
        descuento = 0.15
    SINO SI volumen >= 2000000 ENTONCES
        nivel = "Plata"
        descuento = 0.08
    SINO SI volumen >= 500000 ENTONCES
        nivel = "Bronce"
        descuento = 0.05
    SINO
        nivel = "Base"
        descuento = 0.00
    FIN SI
    
    tarifa_final = tarifa_publicada * (1 - descuento)
SINO
    resultado = "No elegible"
FIN SI
```

### Algoritmo Paso a Paso

1. **Paso 1**: Verificar que el cliente tiene contrato corporativo vigente
2. **Paso 2**: Calcular volumen de compra de los últimos 12 meses
3. **Paso 3**: Clasificar en nivel según tabla de umbrales
4. **Paso 4**: Aplicar porcentaje de descuento correspondiente

### Excepciones

| Excepción | Condición | Acción |
|-----------|-----------|--------|
| Alianza estratégica | Cliente con acuerdo especial | Aplicar descuento pactado en acuerdo |
| Cuenta nueva | Sin historial de 12 meses | Asignar nivel Bronce provisional |

### Tabla de Validaciones

| Validación | Descripción | Criterio de Éxito |
|------------|-------------|-------------------|
| Contrato vigente | Cliente tiene contrato activo | ✅ Fecha fin >= hoy |
| Volumen calculable | Existen transacciones en 12 meses | ✅ Al menos 1 transacción |

### Resultados Posibles

✅ **Si pasa**: Se aplica descuento según nivel (Oro 15%, Plata 8%, Bronce 5%)  
❌ **Si falla**: Tarifa publicada sin descuento  
⚠️ **Excepción**: Descuento especial por alianza estratégica

---

## 📊 PARTE 4: DICCIONARIO DE DATOS

### Resumen de Fuentes de Datos

**Sistemas involucrados**: 2 sistemas

| # | Sistema | Tipo | Propósito |
|---|---------|------|-----------|
| 1 | CRM Corporativo | Fuente | Datos de cliente y contrato |
| 2 | Sistema de Ventas | Fuente | Volumen de transacciones |

### Mapeo Completo de Campos

#### Campo 1: volumen_anual

**Descripción**: Monto total de compras del cliente en los últimos 12 meses

**Fuente de Datos**:
- **Sistema**: Sistema de Ventas
- **Tabla/Vista**: v_ventas_corporativas
- **Campo**: monto_total_12m
- **Tipo de Dato**: DECIMAL(15,2)
- **Formato**: USD
- **Obligatorio**: Sí

**Ejemplo de Valor**: `2350000.00`

#### Campo 2: contrato_vigente

**Descripción**: Indica si el cliente tiene contrato corporativo activo

**Fuente de Datos**:
- **Sistema**: CRM Corporativo
- **Tabla/Vista**: contratos_corporativos
- **Campo**: estatus
- **Tipo de Dato**: BOOLEAN
- **Obligatorio**: Sí

**Ejemplo de Valor**: `true`

### Tabla Resumen de Campos

| Campo | Sistema Fuente | Tabla/Vista | Tipo | Obligatorio | Descripción |
|-------|----------------|-------------|------|-------------|-------------|
| volumen_anual | Sistema de Ventas | v_ventas_corporativas | DECIMAL(15,2) | Sí | Compras últimos 12 meses |
| contrato_vigente | CRM Corporativo | contratos_corporativos | BOOLEAN | Sí | Contrato activo |
| nivel_cliente | Derivado | — | VARCHAR(10) | Sí | Oro/Plata/Bronce/Base |

---

## 🔗 PARTE 5: DEPENDENCIAS E INTEGRACIONES

### Dependencia de Otras Reglas

No

### Dependencias Técnicas

**Sistemas**:
- CRM Corporativo: Datos de contratos
- Sistema de Ventas: Historial de transacciones

### Fecha de Vigencia

**Fecha inicio**: 2026-03-13  
**Fecha fin**: Indefinida

---

## 📎 PARTE 6: EJEMPLOS Y CASOS DE USO

### Caso de Uso 1: Cliente Nivel Plata

**Contexto**: Empresa con alto volumen de compra solicita cotización

**Datos de Entrada**:
```
cliente.tipo = "Corporativo"
cliente.contrato_vigente = true
volumen_anual = 2350000
tarifa_publicada = 15000
```

**Resultado Esperado**:
```
nivel = "Plata"
descuento = 0.08
tarifa_final = 13800
```

**Explicación**: Volumen >= $2M y < $5M → Nivel Plata → 8% descuento

### Caso de Uso 2: Cliente Sin Contrato

**Contexto**: Empresa solicita descuento pero no tiene contrato corporativo

**Datos de Entrada**:
```
cliente.tipo = "Regular"
cliente.contrato_vigente = false
```

**Resultado Esperado**:
```
resultado = "No elegible"
descuento = 0.00
```

**Explicación**: Sin contrato corporativo vigente, no aplica descuento.

### Tabla de Casos de Prueba

| # | Escenario | Input | Output Esperado | Resultado |
|---|-----------|-------|-----------------|-----------|
| 1 | Cliente Oro | volumen=6M, contrato=true | 15% descuento | ✅ Pasa |
| 2 | Cliente Plata | volumen=2.5M, contrato=true | 8% descuento | ✅ Pasa |
| 3 | Cliente Bronce | volumen=800K, contrato=true | 5% descuento | ✅ Pasa |
| 4 | Sin contrato | contrato=false | No elegible | ❌ Falla |

---

## 📌 PARTE 7: METADATOS Y CONTROL

### Información de Creación

**Creado por**: Kiro CLI (regla de prueba)  
**Área**: Data & Analytics  
**Fecha de creación**: 2026-03-13

### Información de Aprobación

**Aprobado por**: [Pendiente]  
**Cargo**: Director Comercial  
**Fecha de aprobación**: [Pendiente]

### Estado de Validación

**Requiere validación técnica**: Sí  
**Validado por**: [Pendiente]  
**Fecha de validación**: [Pendiente]

---

## ✅ PARTE 8: CHECKLIST DE COMPLETITUD

- [x] ID de regla asignado correctamente según nomenclatura
- [x] Dominio validado en CATALOGO-DOMINIOS.md
- [x] Nombre descriptivo y claro
- [ ] Responsable funcional identificado
- [x] Nivel de criticidad definido
- [x] Definición en lenguaje simple incluida
- [x] Analogía agregada
- [x] Beneficios listados
- [x] Casos especiales documentados
- [x] Preguntas frecuentes respondidas
- [x] Lógica completa y clara
- [x] Pseudocódigo incluido
- [x] Algoritmo paso a paso documentado
- [x] Excepciones documentadas
- [x] Campos mapeados a sistemas fuente
- [x] Tipos de datos especificados
- [x] Al menos 2 casos de uso documentados
- [x] Tabla de casos de prueba incluida

---

## 🔄 PARTE 9: HISTORIAL DE CAMBIOS

| Versión | Fecha | Tipo de Cambio | Descripción | Autor | Aprobador |
|---------|-------|----------------|-------------|-------|-----------|
| 1.0 | 2026-03-13 | Creación | Creación inicial de la regla | Kiro CLI | [Pendiente] |

---

## 📞 CONTACTO Y SOPORTE

### Responsable de la Regla
**Nombre**: [Por definir]  
**Cargo**: Gerente Comercial  
**Área**: Dirección Comercial  
**Correo**: [Por definir]

### Soporte Técnico
**Equipo**: Data & Analytics  
**Correo**: data-analytics@aeromexico.com

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
