# Nomenclatura de Reglas AeroBusinessRules

**Versión**: 1.0  
**Fecha**: 2026-03-12  
**Mantenido por**: Equipo Data & Analytics

---

## 🎯 Formato Estándar

### Estructura del ID

```
ABR-{CÓDIGO_DOMINIO}-{CONSECUTIVO_3_DÍGITOS}-{DESCRIPCIÓN_CORTA}
```

### Componentes

| Componente | Descripción | Formato | Ejemplo |
|------------|-------------|---------|---------|
| **Prefijo** | Identificador AeroBusinessRules | `ABR` (fijo) | `ABR` |
| **Separador** | Guión | `-` | `-` |
| **Código Dominio** | Código de 3 letras del dominio | `XXX` (mayúsculas) | `COM`, `CUS` |
| **Separador** | Guión | `-` | `-` |
| **Consecutivo** | Número secuencial por dominio | `001-999` (3 dígitos con ceros a la izquierda) | `001`, `042`, `153` |
| **Separador** | Guión | `-` | `-` |
| **Descripción Corta** | Identificador nemotécnico | 2-4 palabras en kebab-case | `vuelo-puntual`, `ingreso-diferido` |

---

## 📋 Ejemplos por Dominio

### Comercial (COM)
- `ABR-COM-001-cambio-boleto` - Política de cambio de boleto
- `ABR-COM-002-reembolso-politica` - Política de reembolso

---

## ✅ Reglas de Nomenclatura

### 1. Prefijo Obligatorio
- **Siempre** debe iniciar con `ABR-`
- No se permiten variaciones (`AeroBusinessRules-`, `ar-`, `Ar-`)

### 2. Código de Dominio
- Debe existir en `CATALOGO-DOMINIOS.md`
- Siempre en **MAYÚSCULAS**
- Exactamente **3 caracteres**

### 3. Consecutivo
- **Secuencial por dominio** (no global)
- Cada dominio tiene su propia secuencia: 001, 002, 003...
- Siempre **3 dígitos** con ceros a la izquierda
- Rango: `001` a `999` (máximo 999 reglas por dominio)

### 4. Descripción Corta
- **2 a 4 palabras** máximo
- Formato **kebab-case** (minúsculas con guiones)
- Debe ser **nemotécnica** y descriptiva
- Sin artículos (el, la, de, etc.)
- Ejemplos: `vuelo-puntual`, `ingreso-diferido`, `cliente-activo`

### 5. Separadores
- Siempre guión medio (`-`)
- No usar guión bajo (`_`), punto (`.`) u otros caracteres

### 6. Unicidad
- El ID completo debe ser **único** en todo AeroBusinessRules
- No se pueden reutilizar IDs de reglas eliminadas

---

## 🔢 Asignación de Consecutivos

### Proceso

1. **Consultar último consecutivo** del dominio
2. **Incrementar en 1**
3. **Formatear con 3 dígitos** (agregar ceros a la izquierda)
4. **Validar unicidad** antes de crear

### Ejemplo

Si el dominio `COM` tiene:
- `ABR-COM-001-cambio-boleto`
- `ABR-COM-002-reembolso-politica`
- `ABR-COM-003-equipaje-tarifa`

La siguiente regla será: `ABR-COM-004-{descripcion-corta}`

### Automatización

```bash
# Script para obtener siguiente ID
./scripts/get-next-id.sh COM
# Output: ABR-COM-004

# Con descripción
./scripts/create-rule.sh COM "tripulacion-asignacion"
# Output: ABR-COM-004-descuento-corporativo
```

---

## 📁 Nomenclatura de Archivos

### Formato de Archivo

```
{ID_COMPLETO}.md
```

### Ejemplos

```
ABR-COM-001-cambio-boleto.md
ABR-CUS-001-cliente-activo.md
ABR-COM-005-compensacion-demora.md
ABR-CUS-001-cliente-activo.md
ABR-COM-001-cambio-boleto.md
ABR-COM-007-calidad-datos.md
ABR-CUS-003-cliente-promotor.md
```

### Reglas para Nombres de Archivo

- El nombre del archivo **es el ID completo** con extensión `.md`
- La descripción corta ya está incluida en el ID
- No agregar información adicional al nombre del archivo
- Usar exactamente el mismo formato que el ID

---

## 🔄 Migración desde CCNA

### Mapeo de IDs Antiguos a Nuevos

| ID Antiguo | Dominio | Nuevo ID | Archivo |
|------------|---------|----------|---------|
| RULE-001 | CUS | ABR-CUS-001-cliente-activo | ABR-CUS-001-cliente-activo.md |
| RULE-002 | COM | ABR-COM-001-cambio-boleto | ABR-COM-001-cambio-boleto.md |
| RULE-003 | CUS | ABR-CUS-001-cliente-activo | ABR-CUS-001-cliente-activo.md |
| RULE-004 | CUS | ABR-CUS-003-cliente-promotor | ABR-CUS-003-cliente-promotor.md |
| RULE-005 | COM | ABR-COM-005-compensacion-demora | ABR-COM-005-compensacion-demora.md |

### Proceso de Migración

1. Identificar dominio de cada regla CCNA
2. Asignar consecutivo según orden de migración
3. Renombrar archivo con nueva nomenclatura
4. Actualizar ID dentro del documento
5. Mantener referencia al ID antiguo en metadatos

---

## 🚫 Ejemplos Incorrectos

| ❌ Incorrecto | ✅ Correcto | Razón |
|--------------|------------|-------|
| `RULE-001` | `ABR-COM-001-cambio-boleto` | Falta prefijo AR y descripción |
| `ar-com-001-cambio-boleto` | `ABR-COM-001-cambio-boleto` | Debe ser mayúsculas |
| `ABR-COM-1-cambio-boleto` | `ABR-COM-001-cambio-boleto` | Falta ceros a la izquierda |
| `ABR-COM-001-Cambio-Boleto` | `ABR-COM-001-cambio-boleto` | Descripción en minúsculas |
| `ABR-COM-001-cambio_boleto` | `ABR-COM-001-cambio-boleto` | Usar guiones, no guión bajo |
| `ABR-COM-001` | `ABR-COM-001-cambio-boleto` | Falta descripción corta |
| `ABR-COM-001-politica-de-cambio-boleto-nacional` | `ABR-COM-001-cambio-boleto` | Descripción muy larga (máx 4 palabras) |
| `ABR-COMERCIAL-001-cambio-boleto` | `ABR-COM-001-cambio-boleto` | Código debe ser 3 caracteres |

---

## 🔍 Validación de Nomenclatura

### Expresión Regular

```regex
^ABR-[A-Z]{3}-[0-9]{3}-[a-z0-9]+(-[a-z0-9]+){1,3}$
```

**Explicación**:
- `^ABR-` - Inicia con "ABR-"
- `[A-Z]{3}` - Código de dominio (3 letras mayúsculas)
- `-[0-9]{3}` - Consecutivo (3 dígitos)
- `-[a-z0-9]+(-[a-z0-9]+){1,3}$` - Descripción (2-4 palabras en kebab-case)

### Validación en Scripts

```bash
#!/bin/bash
# Validar formato de ID

ID="$1"

if [[ ! $ID =~ ^ABR-[A-Z]{3}-[0-9]{3}-[a-z0-9]+(-[a-z0-9]+){1,3}$ ]]; then
    echo "❌ Error: ID inválido '$ID'"
    echo "Formato esperado: ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion-corta}"
    echo "Ejemplo: ABR-COM-001-cambio-boleto"
    exit 1
fi

echo "✅ ID válido: $ID"
```

### Validación en Python

```python
import re

def validar_id_regla(id_regla: str) -> bool:
    """Valida formato de ID de regla AeroBusinessRules"""
    patron = r'^ABR-[A-Z]{3}-[0-9]{3}-[a-z0-9]+(-[a-z0-9]+){1,3}$'
    return bool(re.match(patron, id_regla))

def validar_descripcion_corta(descripcion: str) -> bool:
    """Valida que la descripción tenga 2-4 palabras"""
    palabras = descripcion.split('-')
    return 2 <= len(palabras) <= 4

# Ejemplos
validar_id_regla("ABR-COM-001-cambio-boleto")  # True
validar_id_regla("RULE-001")                   # False
validar_id_regla("ABR-COM-1-cambio")            # False (falta ceros)
validar_id_regla("ABR-COM-001")                # False (falta descripción)

validar_descripcion_corta("vuelo-puntual")    # True (2 palabras)
validar_descripcion_corta("compensacion")     # False (1 palabra)
validar_descripcion_corta("a-b-c-d-e")        # False (5 palabras)
```

---

## 📊 Estado Actual de Consecutivos

| Dominio | Código | Último ID | Siguiente ID | Reglas Activas |
|---------|--------|-----------|--------------|----------------|
| Comercial | COM | - | ABR-COM-001-{descripcion} | 0 |
| Customer | CUS | - | ABR-CUS-001-{descripcion} | 0 |

**Última actualización**: 2026-03-12

---

## 🔄 Historial de Cambios

| Versión | Fecha | Cambio | Autor |
|---------|-------|--------|-------|
| 1.0 | 2026-03-12 | Definición inicial de nomenclatura ABR-{DOMINIO}-{CONSECUTIVO} | Data & Analytics |

---

## 📞 Contacto

Para dudas sobre nomenclatura:

**Equipo**: Data & Analytics  
**Email**: data-analytics@aeromexico.com  
**Microsoft Teams**: Canal: AeroBusinessRules

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
