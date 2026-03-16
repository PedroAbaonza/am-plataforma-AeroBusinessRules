# Scripts AeroBusinessRules

**Estado**: 🚧 Pendiente de validación con el equipo

---

## 📋 Funcionalidades Planeadas

### 1. Obtener Siguiente ID
- Calcular próximo consecutivo disponible por dominio
- Validar formato de descripción

### 2. Validar Regla
- Verificar formato de nombre de archivo
- Validar campos obligatorios
- Comprobar consistencia de IDs

### 3. Crear Regla
- Generar regla desde plantilla
- Reemplazar placeholders automáticamente
- Agregar fecha actual

### 4. Estadísticas de Dominio
- Contar reglas activas
- Mostrar último consecutivo
- Indicar próximo ID disponible

---

## 🔄 Proceso Manual (Mientras Tanto)

```bash
# 1. Ver dominios disponibles
cat .kiro/steering/CATALOGO-DOMINIOS.md

# 2. Ver nomenclatura
cat .kiro/steering/NOMENCLATURA-REGLAS.md

# 3. Copiar plantilla
cp .kiro/steering/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 4. Editar regla
vim AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 5. Actualizar README del dominio
vim AeroBusinessRules/reglas/COM/README.md
```

---

## 📞 Contacto

Para discutir automatización: data-analytics@aeromexico.com
