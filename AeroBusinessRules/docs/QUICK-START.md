# Quick Start - AeroBusinessRules

**Tiempo estimado**: 15 minutos  
**Nivel**: Principiante

---

## 🚀 Inicio en 6 Pasos

### 1️⃣ Clonar Repositorio

```bash
git clone <URL_REPOSITORIO>
cd ModeloGobiernoOperativo
```

### 2️⃣ Configurar Steering

El steering es la configuración que permite a Kiro CLI y otras herramientas entender AeroBusinessRules.

#### Verificar Configuración Existente

```bash
cat .kiro/steering/aerobusinessrules-config.json
ls -la .kiro/steering/
```

#### Estructura del Archivo de Configuración

El archivo `.kiro/steering/aerobusinessrules-config.json` contiene:

```json
{
  "aerobusinessrules": {
    "version": "1.0",
    "lastUpdated": "2026-03-13",
    "description": "Configuración de AeroBusinessRules",
    
    "steeringFiles": {
      "catalogo": "../../AeroBusinessRules/steering/CATALOGO-DOMINIOS.md",
      "nomenclatura": "../../AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md",
      "glosario": "../../AeroBusinessRules/docs/GLOSARIO.md"
    },
    
    "plantillas": {
      "simple": "../../AeroBusinessRules/plantillas/PLANTILLA-REGLA.md",
      "completa": "../../AeroBusinessRules/plantillas/PLANTILLA-REGLA-COMPLETA.md"
    },
    
    "directorios": {
      "reglas": "../../AeroBusinessRules/reglas",
      "ejemplos": "../../AeroBusinessRules/ejemplos",
      "docs": "../../AeroBusinessRules/docs"
    },
    
    "dominiosActivos": ["COM", "CUS"],
    
    "formatoID": "ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion}",
    
    "camposObligatorios": [
      "ID", "Nombre", "Dominio", "Área Dueña",
      "Responsable Funcional", "Problema que Resuelve",
      "Lógica de la Regla", "Nivel de Criticidad"
    ]
  }
}
```

#### ¿Qué Hace Este Archivo?

- **steeringFiles**: Rutas a archivos de gobierno (catálogo, nomenclatura, glosario)
- **plantillas**: Rutas a plantillas de reglas
- **directorios**: Ubicación de reglas, ejemplos y documentación
- **dominiosActivos**: Lista de dominios válidos (COM, CUS)
- **formatoID**: Formato estándar de IDs de reglas
- **camposObligatorios**: Campos que toda regla debe tener

#### Copiar Configuración (Si No Existe)

```bash
mkdir -p .kiro/steering
cp AeroBusinessRules/config/aerobusinessrules-config.json .kiro/steering/

cd .kiro/steering
ln -s ../../AeroBusinessRules/steering/CATALOGO-DOMINIOS.md .
ln -s ../../AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md .
ln -s ../../AeroBusinessRules/docs/GLOSARIO.md .
ln -s ../../AeroBusinessRules/plantillas plantillas
cd ../..
```

**En Windows** (si los enlaces simbólicos no funcionan):

```bash
mkdir .kiro\steering
copy AeroBusinessRules\config\aerobusinessrules-config.json .kiro\steering\
copy AeroBusinessRules\steering\CATALOGO-DOMINIOS.md .kiro\steering\
copy AeroBusinessRules\steering\NOMENCLATURA-REGLAS.md .kiro\steering\
copy AeroBusinessRules\docs\GLOSARIO.md .kiro\steering\
xcopy AeroBusinessRules\plantillas .kiro\steering\plantillas\ /E /I
```

### 3️⃣ Explorar Estructura

```bash
ls -la
ls AeroBusinessRules/reglas/
ls AeroBusinessRules/plantillas/
cat .kiro/steering/aerobusinessrules-config.json
```

### 4️⃣ Leer Documentos Clave

```bash
cat AeroBusinessRules/steering/CATALOGO-DOMINIOS.md
cat AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md
cat AeroBusinessRules/docs/GLOSARIO.md
```

### 5️⃣ Ver Reglas Existentes

```bash
ls AeroBusinessRules/reglas/COM/
ls AeroBusinessRules/reglas/CUS/
```

### 6️⃣ Crear Tu Primera Regla

```bash
# Copiar plantilla (ejemplo para dominio Comercial)
cp AeroBusinessRules/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-mi-regla.md

# Editar con tu editor favorito
code AeroBusinessRules/reglas/COM/ABR-COM-001-mi-regla.md
```

---

## 📋 Checklist de Configuración

- [ ] Repositorio clonado
- [ ] Archivo `.kiro/steering/aerobusinessrules-config.json` existe
- [ ] Enlaces simbólicos funcionan (o archivos copiados)
- [ ] Puedo leer `CATALOGO-DOMINIOS.md`
- [ ] Puedo leer `NOMENCLATURA-REGLAS.md`
- [ ] Puedo leer `GLOSARIO.md`

---

## 🔧 Configuración con Kiro CLI (Opcional)

```bash
cd ModeloGobiernoOperativo
kiro-cli chat
```

**Comandos útiles en Kiro**:
- "Ayúdame a crear una regla de [tema]"
- "Valida el formato de mi regla"
- "¿Qué dominio debo usar para [tema]?"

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

# Ver dominios activos desde config
cat .kiro/steering/aerobusinessrules-config.json | jq '.aerobusinessrules.dominiosActivos'
```

---

## 🆘 Solución de Problemas

### No Existe `.kiro/steering/aerobusinessrules-config.json`

```bash
mkdir -p .kiro/steering
cp AeroBusinessRules/config/aerobusinessrules-config.json .kiro/steering/
```

### Enlaces Simbólicos No Funcionan

```bash
cd .kiro/steering
ln -sf ../../AeroBusinessRules/steering/CATALOGO-DOMINIOS.md .
ln -sf ../../AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md .
ln -sf ../../AeroBusinessRules/docs/GLOSARIO.md .
ln -sf ../../AeroBusinessRules/plantillas plantillas
```

### ¿No Sé Qué Dominio Usar?

- ¿Es sobre ventas, tarifas, canales, equipaje, reembolsos? → **COM**
- ¿Es sobre experiencia del cliente, lealtad, NPS, compensaciones? → **CUS**

### ¿Qué Consecutivo Uso?

```bash
ls AeroBusinessRules/reglas/COM/ | sort | tail -1
# Si ves: ABR-COM-003-xxx.md → usa 004
```

### ¿Mi ID Es Válido?

- ✅ Inicia con `ABR-`
- ✅ Dominio en MAYÚSCULAS (COM o CUS)
- ✅ Consecutivo con 3 dígitos (001, 042, 153)
- ✅ Descripción en minúsculas con guiones
- ✅ Descripción tiene 2-4 palabras

---

## 📖 Documentación Adicional

**[Guía de Configuración del Steering](GUIA-CONFIGURACION-STEERING.md)** (Opcional)

---

## 📞 Contacto

**Equipo**: Data & Analytics  
**Email**: data-analytics@aeromexico.com  
**Teams**: Canal #aerobusinessrules

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
