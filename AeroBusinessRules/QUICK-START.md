# Quick Start - AeroBusinessRules

**Tiempo estimado**: 10 minutos  
**Nivel**: Principiante

---

## 🚀 Inicio en 5 Pasos

### 1️⃣ Clonar Repositorio

```bash
git clone <URL_REPOSITORIO>
cd ModeloGobiernoOperativo
```

### 2️⃣ Explorar Estructura

```bash
# Ver estructura principal
ls -la

# Ver dominios disponibles
ls AeroBusinessRules/reglas/

# Ver plantillas
ls AeroBusinessRules/plantillas/
```

### 3️⃣ Leer Documentos Clave

```bash
# Catálogo de dominios (¿dónde va mi regla?)
cat .kiro/steering/CATALOGO-DOMINIOS.md

# Nomenclatura (¿cómo nombro mi regla?)
cat .kiro/steering/NOMENCLATURA-REGLAS.md

# Glosario (¿qué significan los términos?)
cat .kiro/steering/GLOSARIO.md
```

### 4️⃣ Ver Ejemplo de Regla

```bash
# Ver reglas existentes
ls AeroBusinessRules/reglas/COM/
ls AeroBusinessRules/reglas/CUS/
```

### 5️⃣ Crear Tu Primera Regla

```bash
# Copiar plantilla (ejemplo para dominio Comercial)
cp AeroBusinessRules/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-mi-regla.md

# Editar con tu editor favorito
code AeroBusinessRules/reglas/COM/ABR-COM-001-mi-regla.md
```

---

## 📋 Checklist Rápido

Antes de crear una regla, verifica:

- [ ] Leí el catálogo de dominios
- [ ] Identifiqué el dominio correcto (COM o CUS)
- [ ] Consulté la nomenclatura de IDs
- [ ] Tengo claro qué problema resuelve mi regla

---

## 🎯 Formato de ID

```
ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion-corta}
```

**Ejemplos válidos**:
- `ABR-COM-001-cambio-boleto`
- `ABR-CUS-001-cliente-activo`
- `ABR-COM-002-reembolso-politica`

**Reglas**:
- Prefijo: `ABR-` (obligatorio)
- Dominio: 3 letras MAYÚSCULAS
- Consecutivo: 3 dígitos (001, 002, 003...)
- Descripción: 2-4 palabras en minúsculas con guiones

---

## 📚 Dominios Disponibles

| Código | Nombre | Ejemplo de Regla |
|--------|--------|------------------|
| **COM** | Comercial | Políticas de cambio, tarifas, reembolsos |
| **CUS** | Customer | Cliente activo, NPS, compensaciones |

---

## 🔍 Comandos Útiles

```bash
# Buscar término en todas las reglas
grep -r "cambio" AeroBusinessRules/reglas/

# Contar reglas por dominio
ls AeroBusinessRules/reglas/COM/ | wc -l
ls AeroBusinessRules/reglas/CUS/ | wc -l

# Ver última regla creada
ls -lt AeroBusinessRules/reglas/COM/ | head -2
```

---

## 📖 Documentación Completa

Para una guía detallada, consulta:

**[Guía de Configuración del Steering](docs/GUIA-CONFIGURACION-STEERING.md)**

---

## 🆘 Ayuda Rápida

### ¿No sé qué dominio usar?

- ¿Es sobre ventas, tarifas, canales, equipaje, reembolsos? → **COM**
- ¿Es sobre experiencia del cliente, lealtad, NPS, compensaciones? → **CUS**

### ¿Qué consecutivo uso?

```bash
# Ver último consecutivo del dominio
ls AeroBusinessRules/reglas/COM/ | sort | tail -1
# Si ves: ABR-COM-003-xxx.md → usa 004
```

### ¿Mi ID es válido?

Verifica:
- ✅ Inicia con `ABR-`
- ✅ Dominio en MAYÚSCULAS (COM o CUS)
- ✅ Consecutivo con 3 dígitos (001, 042, 153)
- ✅ Descripción en minúsculas con guiones
- ✅ Descripción tiene 2-4 palabras

---

## 📞 Contacto

**Equipo**: Data & Analytics  
**Email**: data-analytics@aeromexico.com  
**Teams**: Canal #aerobusinessrules

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
