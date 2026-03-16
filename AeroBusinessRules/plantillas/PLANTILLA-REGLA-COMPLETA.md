# [Nombre Descriptivo de la Regla]

---

## 📋 PARTE 1: RESUMEN EJECUTIVO

### Información General

**ID**: ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion-corta}  
**Nombre**: [Nombre completo de la regla]  
**Dominio**: [COM | CUS]  
**Área Dueña**: [Dirección o gerencia responsable]  
**Responsable Funcional**: [Nombre y cargo del responsable]  
**Tipo de Registro**: [Nueva Regla | Modificación | Documentación Existente]  
**Fecha de Captura**: YYYY-MM-DD  
**Versión**: 1.0  
**Estado**: [Borrador | En Revisión | Activa | Inactiva]

### Objetivo Principal

[Explicar en 2-3 líneas qué hace esta regla y por qué existe]

### Entregables

- **Frecuencia**: [Tiempo Real | Batch Diario | Batch Semanal | Batch Mensual | On-Demand]
- **Formato**: [Tabla | Reporte | Flag | Métrica | Proceso]
- **Distribución**: [Quién consume el resultado]

### KPIs y Métricas Impactadas

| KPI | Descripción | Fórmula/Cálculo | Rango Ideal |
|-----|-------------|-----------------|-------------|
| [Nombre KPI] | [Qué mide] | [Fórmula] | [Valor esperado] |

### Nivel de Criticidad

**[Alta | Media | Baja]**

**Justificación**: [Por qué tiene este nivel]

**Impacto en Reportes Regulatorios**: [Sí | No]

---

## 📘 PARTE 2: GUÍA PARA ÁREA DE NEGOCIO

### 📊 ¿Qué es esta regla?

[Definición en lenguaje simple, sin tecnicismos]

**Analogía**: [Comparación con algo cotidiano para facilitar comprensión]

### 🎯 ¿Para qué sirve?

Esta regla te ayuda a:

1. [Beneficio 1]
2. [Beneficio 2]
3. [Beneficio 3]
4. [Beneficio 4]

### 📈 ¿Qué información mide o determina?

#### Indicador Principal: [Nombre]

**¿Qué es?**  
[Definición simple]

**¿Por qué importa?**  
[Valor de negocio explicado de forma clara]

**Ejemplo**:  
[Caso concreto con números reales]
- Situación: [Descripción del escenario]
- Datos de entrada: [Valores específicos]
- Resultado: [Qué se obtiene]

**Ideal**:  
[Rango esperado o meta del negocio]

### 📅 ¿Cuándo se aplica?

**Períodos de análisis**:
- [Período 1]: [Descripción]
- [Período 2]: [Descripción]

**Frecuencia de ejecución**: [Diaria | Semanal | Mensual | Tiempo Real]

### ⚠️ Casos Especiales

**Excepciones que debes conocer**:
1. [Excepción 1]: [Cuándo no aplica la regla]
2. [Excepción 2]: [Casos especiales]

### 💡 Preguntas Frecuentes

**P: [Pregunta común del área de negocio]**  
R: [Respuesta clara y directa]

**P: [Pregunta común del área de negocio]**  
R: [Respuesta clara y directa]

---

## 🔧 PARTE 3: LÓGICA DE LA REGLA (Técnico)

### Problema que Resuelve

[Explicar qué problema de negocio resuelve esta regla y por qué es necesaria]

### Proceso de Negocio Relacionado

[Describir el proceso de negocio al que pertenece esta regla]

### Descripción Detallada de la Lógica

[Explicación paso a paso de cómo funciona la regla]

### Condiciones y Criterios

**La regla se aplica cuando**:

✅ Condición 1: [Descripción]  
✅ Condición 2: [Descripción]  
✅ Condición 3: [Descripción]

### Fórmula o Pseudocódigo

```
[Incluir pseudocódigo estructurado]

SI condicion_1 = verdadero Y condicion_2 >= valor_umbral ENTONCES
    resultado = "Elegible"
    accion = "Aplicar regla"
SINO SI condicion_excepcion = verdadero ENTONCES
    resultado = "Excepción"
    accion = "No aplicar"
SINO
    resultado = "No elegible"
    accion = "Rechazar"
FIN SI
```

### Fórmula Matemática (si aplica)

```
[Nombre de la métrica] = (Variable_A / Variable_B) × 100

Donde:
- Variable_A = [Descripción]
- Variable_B = [Descripción]
```

### Algoritmo Paso a Paso

1. **Paso 1**: [Descripción de la primera acción]
2. **Paso 2**: [Descripción de la segunda acción]
3. **Paso 3**: [Descripción de la tercera acción]
4. **Paso 4**: [Descripción de la cuarta acción]

### Excepciones

| Excepción | Condición | Acción |
|-----------|-----------|--------|
| [Nombre excepción 1] | [Cuándo ocurre] | [Qué hacer] |
| [Nombre excepción 2] | [Cuándo ocurre] | [Qué hacer] |

### Tabla de Validaciones

| Validación | Descripción | Criterio de Éxito |
|------------|-------------|-------------------|
| Validación 1 | [Qué se valida] | ✅ [Condición que debe cumplirse] |
| Validación 2 | [Qué se valida] | ✅ [Condición que debe cumplirse] |

### Resultados Posibles

✅ **Si pasa**: [Acción o resultado cuando la regla se cumple]  
❌ **Si falla**: [Acción o resultado cuando la regla no se cumple]  
⚠️ **Excepción**: [Acción cuando aplica una excepción]

---

## 📊 PARTE 4: DICCIONARIO DE DATOS

### Resumen de Fuentes de Datos

**Sistemas involucrados**: [Número] sistemas

| # | Sistema | Tipo | Propósito |
|---|---------|------|-----------|
| 1 | [Nombre sistema] | [Fuente | Destino | Validación] | [Para qué se usa] |
| 2 | [Nombre sistema] | [Fuente | Destino | Validación] | [Para qué se usa] |

### Mapeo Completo de Campos

#### Campo 1: [Nombre del Campo]

**Descripción**: [Qué representa este campo]

**Fuente de Datos**:
- **Sistema**: [Nombre del sistema]
- **Tabla/Vista**: [Nombre completo de la tabla o vista]
- **Campo**: [Nombre exacto del campo]
- **Tipo de Dato**: [VARCHAR | INTEGER | DECIMAL | DATE | BOOLEAN | etc.]
- **Formato**: [Formato específico, ej: YYYY-MM-DD, porcentaje, etc.]
- **Longitud**: [Si aplica]
- **Obligatorio**: [Sí | No]
- **Valores Permitidos**: [Si es catálogo, listar valores]

**Cálculo** (si es campo derivado):
```
[Fórmula de cálculo]
```

**Ejemplo de Valor**: `[Valor de ejemplo real]`

**Notas**: [Consideraciones especiales sobre este campo]

---

#### Campo 2: [Nombre del Campo]

**Descripción**: [Qué representa este campo]

**Fuente de Datos**:
- **Sistema**: [Nombre del sistema]
- **Tabla/Vista**: [Nombre completo de la tabla o vista]
- **Campo**: [Nombre exacto del campo]
- **Tipo de Dato**: [VARCHAR | INTEGER | DECIMAL | DATE | BOOLEAN | etc.]
- **Formato**: [Formato específico]
- **Obligatorio**: [Sí | No]

**Ejemplo de Valor**: `[Valor de ejemplo real]`

---

### Tabla Resumen de Campos

| Campo | Sistema Fuente | Tabla/Vista | Tipo | Obligatorio | Descripción |
|-------|----------------|-------------|------|-------------|-------------|
| campo_1 | Sistema X | tabla.vista | VARCHAR(50) | Sí | [Descripción breve] |
| campo_2 | Sistema Y | tabla.vista | INTEGER | Sí | [Descripción breve] |
| campo_3 | Sistema Z | tabla.vista | DECIMAL(10,2) | No | [Descripción breve] |

### Dependencias de Datos

**Datos que deben existir antes**:
1. [Dato/Tabla 1]: [Por qué es necesario]
2. [Dato/Tabla 2]: [Por qué es necesario]

**Orden de procesamiento**:
1. [Paso 1]: [Qué datos se procesan primero]
2. [Paso 2]: [Qué datos se procesan después]

### Calidad de Datos

**Validaciones de calidad**:

| Validación | Regla | Acción si Falla |
|------------|-------|-----------------|
| Completitud | [Campos no pueden ser NULL] | [Rechazar registro] |
| Formato | [Debe cumplir patrón X] | [Alertar y corregir] |
| Rango | [Valor entre X y Y] | [Marcar como outlier] |
| Consistencia | [Relación entre campos] | [Validar con fuente] |

---

## 🔗 PARTE 5: DEPENDENCIAS E INTEGRACIONES

### Dependencia de Otras Reglas

[Sí | No]

**Reglas relacionadas**:
- **ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion}**: [Tipo de dependencia]
  - [Explicar cómo se relacionan]

### Dependencias Técnicas

**Sistemas**:
- [Sistema 1]: [Tipo de dependencia]
- [Sistema 2]: [Tipo de dependencia]

**APIs o Servicios**:
- [API 1]: [Para qué se usa]
- [Servicio 1]: [Para qué se usa]

**Procesos Upstream** (que deben ejecutarse antes):
1. [Proceso 1]: [Descripción]
2. [Proceso 2]: [Descripción]

**Procesos Downstream** (que dependen de esta regla):
1. [Proceso 1]: [Descripción]
2. [Proceso 2]: [Descripción]

### Fecha de Vigencia

**Fecha inicio**: YYYY-MM-DD  
**Fecha fin**: [YYYY-MM-DD | Indefinida]

**Condiciones de vigencia**: [Si hay condiciones especiales para que la regla esté activa]

---

## 📎 PARTE 6: EJEMPLOS Y CASOS DE USO

### Caso de Uso 1: [Nombre del Escenario]

**Contexto**: [Descripción de la situación]

**Datos de Entrada**:
```
campo_1 = "valor1"
campo_2 = 100
campo_3 = 2026-03-12
```

**Proceso**:
1. [Paso 1 del procesamiento]
2. [Paso 2 del procesamiento]
3. [Paso 3 del procesamiento]

**Resultado Esperado**:
```
resultado = "Elegible"
accion = "Aplicar compensación"
monto = 500
```

**Explicación**: [Por qué se obtuvo este resultado]

---

### Caso de Uso 2: [Nombre del Escenario - Excepción]

**Contexto**: [Descripción de la situación excepcional]

**Datos de Entrada**:
```
campo_1 = "valor_especial"
campo_2 = 50
campo_3 = 2026-03-12
```

**Resultado Esperado**:
```
resultado = "No elegible"
razon = "No cumple umbral mínimo"
```

**Explicación**: [Por qué no aplica la regla]

---

### Tabla de Casos de Prueba

| # | Escenario | Input | Output Esperado | Resultado |
|---|-----------|-------|-----------------|-----------|
| 1 | [Caso normal] | [Valores] | [Resultado] | ✅ Pasa |
| 2 | [Caso límite] | [Valores] | [Resultado] | ✅ Pasa |
| 3 | [Caso excepción] | [Valores] | [Resultado] | ⚠️ Excepción |
| 4 | [Caso error] | [Valores] | [Resultado] | ❌ Falla |

---

## 📌 PARTE 7: METADATOS Y CONTROL

### Información de Creación

**Creado por**: [Nombre del creador]  
**Área**: [Área del creador]  
**Fecha de creación**: YYYY-MM-DD

### Información de Aprobación

**Aprobado por**: [Nombre del aprobador del dominio]  
**Cargo**: [Cargo del aprobador]  
**Fecha de aprobación**: YYYY-MM-DD  
**Correo**: [email@aeromexico.com]

### Información de Actualización

**Última actualización**: YYYY-MM-DD  
**Actualizado por**: [Nombre]  
**Motivo de actualización**: [Razón del cambio]

### Estado de Validación

**Requiere validación técnica**: [Sí | No]  
**Validado por**: [Nombre del validador técnico]  
**Fecha de validación**: YYYY-MM-DD

### Documentación de Soporte

**Evidencia o Referencias**:
- [Documento 1]: [Ubicación o link]
- [Documento 2]: [Ubicación o link]
- [Normativa aplicable]: [Referencia]

**Comentarios Adicionales**:
[Cualquier información adicional relevante]

---

## ✅ PARTE 8: CHECKLIST DE COMPLETITUD

Antes de enviar a revisión, verificar que:

### Información General
- [ ] ID de regla asignado correctamente según nomenclatura
- [ ] Dominio validado en CATALOGO-DOMINIOS.md
- [ ] Nombre descriptivo y claro
- [ ] Responsable funcional identificado
- [ ] Nivel de criticidad definido

### Guía de Negocio
- [ ] Definición en lenguaje simple incluida
- [ ] Analogía o ejemplo cotidiano agregado
- [ ] Beneficios para el negocio listados
- [ ] Casos especiales documentados
- [ ] Preguntas frecuentes respondidas

### Lógica Técnica
- [ ] Problema que resuelve está documentado
- [ ] Lógica de la regla está completa y clara
- [ ] Fórmula o pseudocódigo incluido
- [ ] Algoritmo paso a paso documentado
- [ ] Excepciones documentadas (si aplica)
- [ ] Tabla de validaciones completa

### Diccionario de Datos
- [ ] Todos los campos mapeados a sistemas fuente
- [ ] Tipos de datos especificados
- [ ] Tablas/vistas identificadas con nombres completos
- [ ] Campos obligatorios marcados
- [ ] Ejemplos de valores incluidos
- [ ] Validaciones de calidad documentadas

### Impacto y Dependencias
- [ ] Sistemas fuente identificados
- [ ] KPIs impactados listados
- [ ] Frecuencia de aplicación definida
- [ ] Dependencias de otras reglas documentadas
- [ ] Fecha de vigencia establecida

### Ejemplos
- [ ] Al menos 2 casos de uso documentados
- [ ] Tabla de casos de prueba incluida
- [ ] Ejemplos con datos reales (anonimizados)

### Metadatos
- [ ] Creador identificado
- [ ] Aprobador asignado según dominio
- [ ] Fechas completas
- [ ] Documentación de soporte referenciada

---

## 🔄 PARTE 9: HISTORIAL DE CAMBIOS

| Versión | Fecha | Tipo de Cambio | Descripción | Autor | Aprobador |
|---------|-------|----------------|-------------|-------|-----------|
| 1.0 | YYYY-MM-DD | Creación | Creación inicial de la regla | [Nombre] | [Nombre] |
| 1.1 | YYYY-MM-DD | Modificación | [Descripción del cambio] | [Nombre] | [Nombre] |

---

## 📞 CONTACTO Y SOPORTE

### Responsable de la Regla
**Nombre**: [Nombre completo]  
**Cargo**: [Cargo]  
**Área**: [Área]  
**Correo**: [email@aeromexico.com]  
**Microsoft Teams**: [@usuario]

### Soporte Técnico
**Equipo**: [Nombre del equipo técnico]  
**Correo**: [email-equipo@aeromexico.com]  
**Microsoft Teams**: [#canal-soporte]

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
