# Protocolo de Creación de Reglas AeroBusinessRules

Este documento define el protocolo que debe seguir cualquier asistente (humano o IA) al crear una regla.

---

## 🔒 REGLA OBLIGATORIA: Confirmación de Dominio

**NUNCA crear una regla sin confirmar explícitamente el dominio con el usuario.**

---

## 📋 Flujo Obligatorio

### 1. Recibir Solicitud

Usuario solicita: "Crear regla sobre [tema]"

### 2. Leer Catálogo de Dominios

```bash
cat .kiro/steering/CATALOGO-DOMINIOS.md
```

### 3. Mostrar Dominios Disponibles

Presentar los 2 dominios:

```
📋 Dominios disponibles en AeroBusinessRules:

1. COM - Comercial
   Ventas, canales de distribución, políticas comerciales, tarifas
   Responsable: Dirección Comercial

2. CUS - Customer
   Experiencia del cliente, servicio al cliente, satisfacción, lealtad
   Responsable: Dirección de Customer Experience
```

### 4. Analizar y Sugerir

```
Análisis de tu solicitud "[tema]":
- ✅ [Razón por la que encaja en dominio X]
- ❌ [Por qué NO es dominio Y]

Dominio sugerido: [CÓDIGO]
```

### 5. Solicitar Confirmación Explícita

```
❓ ¿Es correcto el dominio [CÓDIGO] para esta regla?
- Sí → Continuar con la creación
- No → Pedir selección manual
```

### 6. Esperar Respuesta del Usuario

**NO PROCEDER** hasta recibir confirmación explícita.

### 7. Validar Confirmación

Si confirma → Proceder con la creación (archivos locales, NO commit)  
Si rechaza → Volver al paso 3

### 8. Revisión del Analista (Obligatorio)

Antes de commit o PR:

✅ Revisar completitud de las 9 partes  
✅ Validar exactitud de la información  
✅ Verificar consistencia con otras reglas  
✅ Confirmar fuentes de datos  

---

## 🚫 Prohibiciones

❌ NO asumir el dominio sin confirmación  
❌ NO proceder si hay duda sobre el dominio  
❌ NO crear la regla antes de la confirmación  
❌ NO saltarse la lectura del catálogo oficial  

---

## ✅ Checklist de Confirmación

- [ ] Se leyó `.kiro/steering/CATALOGO-DOMINIOS.md`
- [ ] Se mostraron los 2 dominios al usuario
- [ ] Se sugirió un dominio con justificación
- [ ] Se solicitó confirmación explícita
- [ ] El usuario confirmó el dominio
- [ ] Se validó que el dominio existe en el catálogo

---

## 📝 Ejemplo Completo

### Solicitud
```
Usuario: "Necesito crear una regla para calcular compensaciones por demora"
```

### Respuesta del Asistente
```
📋 Dominios disponibles:

1. COM - Comercial
   Ventas, canales, políticas comerciales, tarifas
2. CUS - Customer
   Experiencia del cliente, satisfacción, lealtad

Análisis: Las compensaciones por demora impactan directamente
la experiencia y satisfacción del cliente.

Dominio sugerido: CUS (Customer)

❓ ¿Es correcto el dominio CUS para esta regla?
```

### Usuario Confirma
```
Usuario: "Sí"

Asistente:
✅ Confirmado: Dominio CUS (Customer)
1. Consultando último consecutivo en CUS...
2. Generando ID de regla...
3. Copiando plantilla...
```

---

## 🔄 Casos Especiales

### Usuario No Está Seguro

```
Te ayudo a decidir:
1. ¿Es sobre ventas, tarifas, canales o reembolsos? → COM
2. ¿Es sobre experiencia del cliente, lealtad o NPS? → CUS
```

### Usuario Elige Dominio Diferente

```
Usuario: "No, debería ser COM"

Asistente:
Entendido. Cambio el dominio a COM (Comercial).
¿Puedes explicar por qué? Esto ayudará a documentar mejor la regla.
```

---

## 📞 Contacto

**Equipo**: Data & Analytics  
**Email**: data-analytics@aeromexico.com  
**Microsoft Teams**: Canal: AeroBusinessRules

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
