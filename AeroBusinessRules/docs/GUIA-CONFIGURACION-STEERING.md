# Guía de Configuración del Steering AeroBusinessRules

**Versión**: 1.0  
**Fecha**: 2026-03-13  
**Audiencia**: Analistas de Negocio, Data Engineers, Desarrolladores

---

## 🎯 Objetivo

Esta guía te ayudará a configurar tu entorno local para trabajar con **AeroBusinessRules**, el sistema de gestión de reglas de negocio de Aeroméxico.

---

## 📋 Requisitos Previos

### Software Necesario

- **Git** (para clonar el repositorio)
- **Editor de texto** (VS Code, Sublime, Notepad++, etc.)
- **Kiro CLI** (opcional, para asistencia con IA)

### Conocimientos Básicos

- Navegación en terminal/línea de comandos
- Edición de archivos Markdown (.md)
- Conceptos básicos de Git

---

## 🚀 Paso 1: Clonar el Repositorio

```bash
# Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>

# Entrar al directorio
cd ModeloGobiernoOperativo
```

---

## 📁 Paso 2: Estructura del Proyecto

Una vez clonado, verás esta estructura:

```
ModeloGobiernoOperativo/
├── AeroBusinessRules/                          # Sistema de reglas de negocio
│   ├── reglas/                        # Reglas organizadas por dominio
│   │   ├── COM/                       # Comercial
│   ├── plantillas/                    # Plantillas para crear reglas
│   │   ├── PLANTILLA-REGLA.md         # Plantilla simple
│   │   └── PLANTILLA-REGLA-COMPLETA.md # Plantilla completa
│   ├── steering/                      # Archivos de gobierno
│   │   ├── CATALOGO-DOMINIOS.md       # Catálogo de dominios
│   │   ├── NOMENCLATURA-REGLAS.md     # Estándar de nomenclatura
│   │   └── GLOSARIO.md                # Glosario de términos
│   ├── docs/                          # Documentación
│   ├── config/                        # Archivos de configuración
│   └── scripts/                       # Scripts de automatización
└── .kiro/                             # Configuración de Kiro CLI
    └── steering/
        └── aerobusinessrules-config.json       # Configuración del steering
```

---

## ⚙️ Paso 3: Configuración del Steering

### 3.1 Verificar Archivo de Configuración

El archivo `.kiro/steering/aerobusinessrules-config.json` contiene la configuración del sistema:

```json
{
  "aerobusinessrules": {
    "version": "1.0",
    "lastUpdated": "2026-03-12",
    "description": "Configuración de AeroBusinessRules - Sistema de Gestión de Reglas de Negocio",
    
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
    
    "dominiosActivos": ["COM", "CUS"],,
    
    "formatoID": "ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion}",
    
    "camposObligatorios": [
      "ID",
      "Nombre",
      "Dominio",
      "Área Dueña",
      "Responsable Funcional",
      "Problema que Resuelve",
      "Lógica de la Regla",
      "Nivel de Criticidad"
    ]
  }
}
```

### 3.2 Validar Enlaces Simbólicos

Los archivos de steering en `.kiro/steering/` son enlaces simbólicos a los archivos reales en `AeroBusinessRules/`:

```bash
# Verificar que los enlaces funcionan
ls -la .kiro/steering/

# Deberías ver algo como:
# CATALOGO-DOMINIOS.md -> ../../AeroBusinessRules/steering/CATALOGO-DOMINIOS.md
# NOMENCLATURA-REGLAS.md -> ../../AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md
# GLOSARIO.md -> ../../AeroBusinessRules/docs/GLOSARIO.md
```

**Si los enlaces no funcionan** (en Windows, por ejemplo):

```bash
# Copiar archivos manualmente
cp AeroBusinessRules/steering/CATALOGO-DOMINIOS.md .kiro/steering/
cp AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md .kiro/steering/
cp AeroBusinessRules/docs/GLOSARIO.md .kiro/steering/
```

---

## 📖 Paso 4: Familiarizarse con los Archivos de Gobierno

### 4.1 CATALOGO-DOMINIOS.md

**Ubicación**: `AeroBusinessRules/steering/CATALOGO-DOMINIOS.md`

**Propósito**: Define los 2 dominios de negocio donde se clasifican las reglas.

**Dominios disponibles**:




- **COM** - Comercial (Ventas y distribución)



**Cuándo consultarlo**: Antes de crear una regla, para identificar el dominio correcto.

---

### 4.2 NOMENCLATURA-REGLAS.md

**Ubicación**: `AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md`

**Propósito**: Define el estándar de nomenclatura para IDs de reglas.

**Formato estándar**:
```
ABR-{DOMINIO}-{CONSECUTIVO}-{descripcion-corta}
```

**Ejemplos**:
- `ABR-COM-001-cambio-boleto`
- `ABR-CUS-001-cliente-activo`
- `ABR-COM-002-reembolso-politica`

**Cuándo consultarlo**: Al crear el ID de una nueva regla.

---

### 4.3 GLOSARIO.md

**Ubicación**: `AeroBusinessRules/docs/GLOSARIO.md`

**Propósito**: Define términos técnicos y de negocio usados en las reglas.

**Cuándo consultarlo**: 
- Al escribir una regla, para usar términos estándar
- Al encontrar un término desconocido
- Para agregar nuevos términos

---

## 📝 Paso 5: Crear Tu Primera Regla

### 5.1 Elegir Plantilla

Hay dos plantillas disponibles:

1. **PLANTILLA-REGLA.md** (Simple)
   - Para reglas sencillas
   - Menos secciones
   - Más rápida de completar

2. **PLANTILLA-REGLA-COMPLETA.md** (Completa)
   - Para reglas complejas o críticas
   - Todas las secciones detalladas
   - Documentación exhaustiva

**Recomendación**: Usa la plantilla completa para reglas de criticidad Alta o Media.

---

### 5.2 Proceso de Creación

#### Paso 1: Identificar el Dominio

Consulta `CATALOGO-DOMINIOS.md` y determina a qué dominio pertenece tu regla.

**Ejemplo**: Si tu regla es sobre políticas comerciales → Dominio **COM**

---

#### Paso 2: Obtener el Siguiente Consecutivo

Revisa el directorio del dominio para ver el último consecutivo usado:

```bash
# Ver reglas existentes en COM
ls AeroBusinessRules/reglas/COM/

# Si ves: ABR-COM-001-cambio-boleto.md
# El siguiente será: ABR-COM-002-{tu-descripcion}
```

---

#### Paso 3: Definir Descripción Corta

Crea una descripción de 2-4 palabras en formato kebab-case:

**Buenas descripciones**:
- ✅ `vuelo-puntual`
- ✅ `compensacion-demora`
- ✅ `cliente-activo`

**Malas descripciones**:
- ❌ `vuelo` (muy corta)
- ❌ `determinacion-de-vuelo-puntual-otp` (muy larga)
- ❌ `Vuelo_Puntual` (formato incorrecto)

---

#### Paso 4: Copiar Plantilla

```bash
# Copiar plantilla completa
cp AeroBusinessRules/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md
```

---

#### Paso 5: Completar la Regla

Abre el archivo y completa todas las secciones:

**Secciones obligatorias**:
1. ✅ Información General (ID, Nombre, Dominio, etc.)
2. ✅ Objetivo Principal
3. ✅ Guía para Negocio (explicación simple)
4. ✅ Lógica de la Regla (pseudocódigo)
5. ✅ Diccionario de Datos (campos y fuentes)
6. ✅ Ejemplos y Casos de Uso
7. ✅ Metadatos (creador, aprobador, fechas)

**Usa el checklist** en la Parte 8 de la plantilla para verificar completitud.

---

#### Paso 6: Validar Formato del ID

Verifica que tu ID cumple el formato:

```bash
# Formato correcto
^ABR-[A-Z]{3}-[0-9]{3}-[a-z0-9]+(-[a-z0-9]+){1,3}$

# Ejemplos válidos:
ABR-COM-001-cambio-boleto          ✅
ABR-CUS-042-cliente-activo       ✅
ABR-CUS-153-compensacion-demora    ✅

# Ejemplos inválidos:
RULE-001                          ❌ (falta prefijo AR)
ABR-COM-1-cambio                    ❌ (falta ceros en consecutivo)
ABR-COM-001                        ❌ (falta descripción)
```

---

#### Paso 7: Guardar y Versionar

```bash
# Agregar archivo al repositorio
git add AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# Hacer commit
git commit -m "feat(COM): Agregar regla ABR-COM-001-nueva-regla"

# Subir cambios
git push origin main
```

---

## 🔍 Paso 6: Consultar Reglas Existentes

### Ver Todas las Reglas

```bash
# Listar todas las reglas
find AeroBusinessRules/reglas -name "*.md" -type f

# Contar reglas por dominio
ls AeroBusinessRules/reglas/COM/ | wc -l
ls AeroBusinessRules/reglas/COM/ | wc -l
```

### Buscar Reglas por Término

```bash
# Buscar reglas que mencionen "puntual"
grep -r "puntual" AeroBusinessRules/reglas/

# Buscar reglas de un dominio específico
ls AeroBusinessRules/reglas/CUS/
```

---

## 🛠️ Paso 7: Usar Kiro CLI (Opcional)

Si tienes Kiro CLI instalado, puedes usarlo para asistencia con IA:

```bash
# Inicializar Kiro en el proyecto
cd ModeloGobiernoOperativo
kiro-cli chat

# Comandos útiles en Kiro:
# "Ayúdame a crear una regla de [tema]"
# "Valida el formato de mi regla"
# "Genera ejemplos de casos de uso para mi regla"
```

El archivo `.kiro/steering/aerobusinessrules-config.json` permite que Kiro entienda el contexto de AeroBusinessRules.

---

## ✅ Checklist de Configuración Completa

Verifica que completaste todos los pasos:

- [ ] Repositorio clonado correctamente
- [ ] Estructura de directorios visible
- [ ] Archivo `.kiro/steering/aerobusinessrules-config.json` existe
- [ ] Enlaces simbólicos funcionan (o archivos copiados)
- [ ] Leído `CATALOGO-DOMINIOS.md`
- [ ] Leído `NOMENCLATURA-REGLAS.md`
- [ ] Consultado `GLOSARIO.md`
- [ ] Plantillas identificadas
- [ ] Primera regla creada (opcional)
- [ ] Git configurado para commits

---

## 🆘 Solución de Problemas

### Problema 1: Enlaces Simbólicos No Funcionan

**Síntoma**: Al abrir archivos en `.kiro/steering/` aparece error "archivo no encontrado"

**Solución**:
```bash
# Copiar archivos manualmente
cp AeroBusinessRules/steering/CATALOGO-DOMINIOS.md .kiro/steering/
cp AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md .kiro/steering/
cp AeroBusinessRules/docs/GLOSARIO.md .kiro/steering/
```

---

### Problema 2: No Sé Qué Dominio Usar

**Solución**: Consulta la tabla en `CATALOGO-DOMINIOS.md` sección "Resumen de Dominios" y busca ejemplos similares a tu regla.

---

### Problema 3: No Sé Qué Consecutivo Usar

**Solución**:
```bash
# Ver último consecutivo del dominio
ls AeroBusinessRules/reglas/COM/ | sort | tail -1

# Si ves: ABR-COM-003-xxx.md
# Tu consecutivo será: 004
```

---

### Problema 4: Mi ID No Pasa Validación

**Solución**: Verifica estos puntos:
- ✅ Inicia con `ABR-`
- ✅ Código de dominio en MAYÚSCULAS (COM o CUS)
- ✅ Consecutivo con 3 dígitos (001, 042, 153)
- ✅ Descripción en minúsculas con guiones
- ✅ Descripción tiene 2-4 palabras

---

## 📞 Contacto y Soporte

### Equipo Responsable

**Equipo**: Data & Analytics  
**Email**: data-analytics@aeromexico.com  
**Microsoft Teams**: Canal #aerobusinessrules

### Documentación Adicional

- **README Principal**: `AeroBusinessRules/README.md`
- **Guía de Contribución**: `AeroBusinessRules/.github/CONTRIBUTING.md`
- **Ejemplos**: `AeroBusinessRules/ejemplos/`

---

## 📚 Recursos Adicionales

### Archivos Clave

| Archivo | Ubicación | Propósito |
|---------|-----------|-----------|
| Catálogo de Dominios | `AeroBusinessRules/steering/CATALOGO-DOMINIOS.md` | Definición de dominios |
| Nomenclatura | `AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md` | Estándar de IDs |
| Glosario | `AeroBusinessRules/docs/GLOSARIO.md` | Términos técnicos |
| Plantilla Simple | `AeroBusinessRules/plantillas/PLANTILLA-REGLA.md` | Plantilla básica |
| Plantilla Completa | `AeroBusinessRules/plantillas/PLANTILLA-REGLA-COMPLETA.md` | Plantilla detallada |
| Configuración | `.kiro/steering/aerobusinessrules-config.json` | Config del steering |

### Comandos Útiles

```bash
# Ver estructura del proyecto
tree -L 3 AeroBusinessRules/

# Buscar término en todas las reglas
grep -r "término" AeroBusinessRules/reglas/

# Contar reglas totales
find AeroBusinessRules/reglas -name "*.md" -type f | wc -l

# Ver última regla creada
find AeroBusinessRules/reglas -name "*.md" -type f -exec ls -lt {} + | head -1

# Validar formato de ID (requiere script)
./AeroBusinessRules/scripts/validar-id.sh ABR-COM-001-cambio-boleto
```

---

## 🎓 Próximos Pasos

Una vez configurado tu entorno:

1. **Lee una regla existente** para familiarizarte con el formato
   - Ejemplo: `AeroBusinessRules/reglas/COM/ABR-COM-001-cambio-boleto.md`

2. **Identifica una regla de tu área** que necesite documentarse

3. **Crea tu primera regla** usando la plantilla completa

4. **Solicita revisión** al equipo Data & Analytics

5. **Comparte conocimiento** con tu equipo

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico

---

**Versión**: 1.0  
**Última actualización**: 2026-03-13  
**Mantenido por**: Equipo Data & Analytics
