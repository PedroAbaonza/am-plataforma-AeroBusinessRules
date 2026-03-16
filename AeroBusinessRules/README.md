# AeroBusinessRules - Sistema de Gestión de Reglas de Negocio

**Versión**: 1.0  
**Estado**: ✅ Operacional  
**Última actualización**: 2026-03-14  
**Mantenido por**: Equipo Data & Analytics

---
 
## 🎯 ¿Qué es AeroBusinessRules?

AeroBusinessRules es el **estándar único de documentación y gestión de reglas de negocio** de Aeroméxico. Proporciona un framework centralizado para:

- 📝 Documentar reglas de negocio de manera consistente
- 🔍 Buscar y consultar reglas existentes
- ✅ Aprobar y versionar cambios a reglas
- 🤖 Automatizar validación y creación de reglas
- 🔗 Integrar con Kiro CLI y GitHub Actions
- 📊 Mantener trazabilidad y gobierno de reglas

---

## 🚀 Inicio Rápido

### Para Nuevos Usuarios

**📖 Lee primero**: [Guía de Configuración del Steering](docs/GUIA-CONFIGURACION-STEERING.md)

Esta guía te ayudará a:
- ✅ Configurar tu entorno local
- ✅ Entender la estructura del proyecto
- ✅ Crear tu primera regla paso a paso
- ✅ Resolver problemas comunes

### Crear Nueva Regla (Proceso Manual)

```bash
# 1. Consultar catálogo de dominios
cat .kiro/steering/CATALOGO-DOMINIOS.md

# 2. Ver nomenclatura de IDs
cat .kiro/steering/NOMENCLATURA-REGLAS.md

# 3. Copiar plantilla
cp .kiro/steering/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 4. Editar archivo
vim AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 5. Actualizar README del dominio
vim AeroBusinessRules/reglas/COM/README.md

# 6. Commit y PR
git add AeroBusinessRules/reglas/COM/
git commit -m "feat: agregar regla ABR-COM-001"
git push
```

---

---

## 🏗️ Arquitectura del Sistema

### Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────────┐
│                         AeroBusinessRules                                 │
│                Sistema de Reglas de Negocio                      │
└─────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │   Steering   │ │  Plantillas  │ │    Reglas    │
        │   (Gobierno) │ │  (Templates) │ │  (Por Dominio)│
        └──────────────┘ └──────────────┘ └──────────────┘
                │               │               │
                │               │               │
        ┌───────┴───────┐       │       ┌───────┴────────┐
        │               │       │       │                │
        ▼               ▼       ▼       ▼                ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  CATALOGO   │ │ NOMENCLATURA│ │  PLANTILLA  │ │   2 Dominios│
│  DOMINIOS   │ │   REGLAS    │ │  COMPLETA   │ │  COM,CUS │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘
        │               │               │               │
        └───────────────┴───────────────┴───────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  Integración Kiro CLI │
                    │   .kiro/steering/     │
                    └───────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │   Symlinks   │ │    Config    │ │   Glosario   │
        │  a Steering  │ │     JSON     │ │   Términos   │
        └──────────────┘ └──────────────┘ └──────────────┘
```

### Flujo de Interacción

```
Usuario/Kiro CLI
       │
       ├─► Lee: .kiro/steering/CATALOGO-DOMINIOS.md
       │         (Identifica dominio correcto)
       │
       ├─► Lee: .kiro/steering/NOMENCLATURA-REGLAS.md
       │         (Valida formato de ID)
       │
       ├─► Copia: .kiro/steering/plantillas/PLANTILLA-REGLA-COMPLETA.md
       │         (Genera nueva regla)
       │
       ├─► Consulta: .kiro/steering/GLOSARIO.md
       │         (Verifica términos)
       │
       ├─► Guarda: AeroBusinessRules/reglas/{DOMINIO}/ABR-{DOMINIO}-{ID}.md
       │         (Regla en local - NO commit)
       │
       ├─► Revisión: Analista valida completitud
       │         (Control de calidad interno)
       │
       ├─► Commit: git push origin feature/ABR-{DOMINIO}-{ID}
       │         (Sube a branch feature)
       │
       ├─► Pull Request: Asigna a aprobador del dominio
       │         (Solicita revisión en GitHub)
       │
       ├─► Aprobación: Aprobador revisa en branch y aprueba PR
       │         (GitHub Review + Approve)
       │
       └─► Merge: Se hace merge a main
                 (Publicación oficial)
```

---

## 🔄 Flujo de Creación de Reglas

### Diagrama de Flujo Completo

```
                    ┌─────────────────────┐
                    │  Solicitud Usuario  │
                    │ "Crear regla sobre  │
                    │      [tema]"        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  1. Leer Catálogo   │
                    │     de Dominios     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ 2. Mostrar 2 Dominios│
                    │   + Descripciones   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ 3. Analizar Tema    │
                    │  Sugerir Dominio    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ 4. Solicitar        │
                    │   Confirmación      │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
            ┌──────────────┐      ┌──────────────┐
            │   Usuario    │      │   Usuario    │
            │  Confirma Sí │      │  Rechaza/Duda│
            └──────┬───────┘      └──────┬───────┘
                   │                     │
                   │                     └──────┐
                   │                            │
                   ▼                            ▼
        ┌─────────────────────┐    ┌─────────────────────┐
        │ 5. Consultar Último │    │  Volver a Paso 2    │
        │    Consecutivo      │    │  o Hacer Preguntas  │
        └──────────┬──────────┘    └─────────────────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 6. Generar ID       │
        │ ABR-{DOM}-{###}-{desc}│
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 7. Copiar Plantilla │
        │   COMPLETA.md       │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 8. Completar 9 Partes│
        │  - Resumen Ejecutivo│
        │  - Guía Negocio     │
        │  - Lógica Técnica   │
        │  - Diccionario Datos│
        │  - Dependencias     │
        │  - Ejemplos         │
        │  - Metadatos        │
        │  - Checklist        │
        │  - Historial        │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 9. Actualizar Índice│
        │  README del Dominio │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 10. ⚠️ REVISIÓN     │
        │    DEL ANALISTA     │
        │   (Obligatorio)     │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 11. Crear Pull      │
        │     Request         │
        │  (Solo si aprobado) │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 12. Aprobador Revisa│
        │   en Branch Feature │
        │  (GitHub Review)    │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 13. Aprobador       │
        │   Aprueba PR        │
        │  (GitHub Approve)   │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │ 14. Merge a Main    │
        │  (Publicación)      │
        └──────────┬──────────┘
                   │
                   ▼
        ┌─────────────────────┐
        │  ✅ Regla Publicada │
        │    en Main Branch   │
        └─────────────────────┘
```

### Puntos de Control

```
🔒 Control 1: Confirmación de Dominio (Obligatorio)
   └─► No se puede proceder sin confirmación explícita

🔒 Control 2: Validación de Nomenclatura
   └─► ID debe cumplir: ABR-{DOMINIO}-{###}-{descripcion}

🔒 Control 3: Completitud de Plantilla
   └─► Las 9 partes deben estar completas

🔒 Control 4: Actualización de Índice
   └─► README del dominio debe reflejar nueva regla

🔒 Control 5: Revisión del Analista (Obligatorio)
   └─► El analista debe validar la regla antes de commit/PR

🔒 Control 6: Aprobación en GitHub (Obligatorio)
   └─► Aprobador del dominio revisa en branch y aprueba PR

🔒 Control 7: Merge a Main
   └─► Solo después de aprobación se hace merge y publicación oficial
```

---

## 📁 Estructura del Repositorio

```
AeroBusinessRules/
├── README.md                          # Documentación principal del proyecto
│
├── steering/                          # 📋 Gobierno y Estándares
│   ├── CATALOGO-DOMINIOS.md          # Catálogo oficial de dominios
│   └── NOMENCLATURA-REGLAS.md        # Estándar de nomenclatura de IDs
│
├── plantillas/                        # 📝 Plantillas para Reglas
│   ├── PLANTILLA-REGLA.md            # Plantilla simplificada (9 secciones)
│   └── PLANTILLA-REGLA-COMPLETA.md   # Plantilla completa (9 partes: Resumen + Guía + Técnico + Datos)
│
├── reglas/                            # 📚 Reglas de Negocio por Dominio
│   │   ├── README.md                  # Índice de reglas del dominio + Estadísticas
│   │   └── README.md                  # Índice de reglas del dominio
│   │   └── README.md                  # Índice de reglas del dominio
│   │   └── README.md                  # Índice de reglas del dominio
│   ├── COM/                           # Comercial
│   │   └── README.md                  # Índice de reglas del dominio
│   │   └── README.md                  # Índice de reglas del dominio
│       └── README.md                  # Índice de reglas del dominio
│
├── config/                            # ⚙️ Configuración Técnica (JSON)
│   ├── dominios.json                  # Metadata de dominios y aprobadores
│   ├── validaciones.json              # Reglas de validación y campos obligatorios
│   └── integraciones.json             # Config de GitHub, KB, Microsoft Teams, APIs
│
├── docs/                              # 📖 Documentación Adicional
│   └── GLOSARIO.md                   # Glosario de términos y conceptos
│
├── scripts/                           # 🔧 Scripts de Automatización
│   └── README.md                     # 🚧 Pendiente de validación
│
└── .github/                           # 🔄 Configuración de GitHub
    ├── CODEOWNERS                     # Define aprobadores por dominio
    └── PULL_REQUEST_TEMPLATE.md      # Plantilla para PRs de reglas
```

### 📂 Descripción de Directorios

| Directorio | Propósito | Quién lo Modifica | Protección |
|------------|-----------|-------------------|------------|
| `/steering/` | Archivos de gobierno: catálogos, estándares y nomenclatura | Data & Analytics | Alta (CODEOWNERS) |
| `/plantillas/` | Plantillas reutilizables para crear reglas | Data & Analytics | Alta (CODEOWNERS) |
| `/reglas/{DOMINIO}/` | Reglas de negocio por dominio | Dueño del dominio + Aprobador | Media (Requiere aprobación) |
| `/reglas/{DOMINIO}/README.md` | Índice de reglas del dominio | Dueño del dominio | Media (Actualizar al agregar regla) |
| `/config/` | Configuración técnica en JSON | Data & Analytics | Alta (CODEOWNERS) |
| `/docs/` | Documentación de procesos y guías | Data & Analytics | Media |
| `/ejemplos/` | Ejemplos de referencia | Data & Analytics | Baja |
| `/scripts/` | Scripts de automatización (pendiente) | Equipo Técnico | Media |
| `/.github/` | Configuración de GitHub | Equipo Técnico | Alta |

---

## 🚀 Inicio Rápido

### Para Usuarios de Negocio

1. **Buscar una regla**: Navega a `reglas/{DOMINIO}/` y busca por nombre
2. **Leer una regla**: Abre el archivo `.md` y ve a la sección "Guía para Área de Negocio"
3. **Proponer nueva regla**: Lee `GUIA-CONTRIBUCION.md` y contacta al responsable de tu dominio

### Para Contribuidores

```bash
# 1. Consultar catálogo de dominios
cat .kiro/steering/CATALOGO-DOMINIOS.md

# 2. Ver nomenclatura
cat .kiro/steering/NOMENCLATURA-REGLAS.md

# 3. Copiar plantilla
cp .kiro/steering/plantillas/PLANTILLA-REGLA-COMPLETA.md \
   AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 4. Editar archivo
vim AeroBusinessRules/reglas/COM/ABR-COM-001-nueva-regla.md

# 5. Actualizar README del dominio
vim AeroBusinessRules/reglas/COM/README.md

# 6. Consultar glosario si es necesario
cat .kiro/steering/GLOSARIO.md

# 7. Guardar localmente (NO hacer commit aún)
# ⚠️ IMPORTANTE: La regla debe ser revisada por el analista antes de hacer commit

# 8. Revisión del analista
# El analista debe:
# - Revisar la regla completa
# - Validar que toda la información es correcta
# - Confirmar que está lista para commit

# 8. Una vez aprobada por el analista, hacer commit y PR
git add AeroBusinessRules/reglas/COM/
git commit -m "feat(COM): agregar regla ABR-COM-001"
git push origin feature/ABR-COM-001

# 9. Crear Pull Request en GitHub
# - Asignar al aprobador del dominio (ver CATALOGO-DOMINIOS.md)
# - El aprobador revisará en el branch
# - Una vez aprobado el PR, se hace merge a main
# - La regla queda publicada oficialmente en main
```

### Para Desarrolladores

```bash
# Consultar configuración
cat .kiro/steering/aerobusinessrules-config.json

# Ver integraciones
cat AeroBusinessRules/config/integraciones.json
```

---

## 🔗 Integración con Kiro CLI

AeroBusinessRules está integrado con Kiro CLI a través de symlinks en `.kiro/steering/`:

```bash
.kiro/steering/
├── CATALOGO-DOMINIOS.md → ../../AeroBusinessRules/steering/CATALOGO-DOMINIOS.md
├── NOMENCLATURA-REGLAS.md → ../../AeroBusinessRules/steering/NOMENCLATURA-REGLAS.md
├── GLOSARIO.md → ../../AeroBusinessRules/docs/GLOSARIO.md
├── plantillas/ → ../../AeroBusinessRules/plantillas/
└── aerobusinessrules-config.json
```

Esto permite acceso rápido a archivos de steering desde cualquier parte del proyecto.

---

## 📋 Dominios Disponibles

| Código | Nombre | Responsable | Reglas Activas |
|--------|--------|-------------|----------------|
| COM | Comercial | Dir. Comercial | 0 |
| CUS | Customer | Dir. Customer Experience | 0 |

**Total**: 0 reglas activas

Ver detalles completos en [`steering/CATALOGO-DOMINIOS.md`](./steering/CATALOGO-DOMINIOS.md)

---

## 🔤 Nomenclatura de Reglas

### Formato Estándar

```
ABR-{CÓDIGO_DOMINIO}-{CONSECUTIVO_3_DÍGITOS}-{descripcion-corta}
```

### Ejemplos

- `ABR-COM-001-cambio-boleto - Política de cambio de boleto
- `ABR-CUS-001-cliente-activo - Cliente activo en programa
- `ABR-COM-002-reembolso-politica - Política de reembolso

Ver detalles completos en [`steering/NOMENCLATURA-REGLAS.md`](./steering/NOMENCLATURA-REGLAS.md)

---

## 📝 Plantillas Disponibles

### 1. Plantilla Simplificada
**Archivo**: `plantillas/PLANTILLA-REGLA.md`  
**Uso**: Reglas simples o documentación rápida  
**Secciones**: 9 secciones básicas

### 2. Plantilla Completa (Recomendada)
**Archivo**: `plantillas/PLANTILLA-REGLA-COMPLETA.md`  
**Uso**: Reglas complejas o críticas  
**Secciones**: 9 partes que incluyen:
- Resumen Ejecutivo
- Guía para Área de Negocio
- Lógica Técnica
- Diccionario de Datos
- Dependencias
- Ejemplos
- Metadatos
- Checklist
- Historial

---

## ✅ Proceso de Aprobación

```mermaid
graph LR
    A[Crear Regla] --> B[Pull Request]
    B --> C[Validación Automática]
    C --> D{¿Pasa validaciones?}
    D -->|No| E[Corregir]
    E --> B
    D -->|Sí| F[Revisión Aprobador]
    F --> G{¿Aprobada?}
    G -->|No| H[Solicitar cambios]
    H --> E
    G -->|Sí| I[Merge a main]
    I --> J[Publicar a KB]
```

1. **Crear regla** usando plantilla
2. **Pull Request** con regla completa
3. **Validación automática** (GitHub Actions)
4. **Revisión del aprobador** del dominio
5. **Merge** a rama principal
6. **Publicación** automática a base de conocimiento

---

## 🔧 Scripts Disponibles

### `scripts/get-next-id.sh`
Obtiene el siguiente ID disponible para un dominio.

```bash
./scripts/get-next-id.sh COM
# Output: ABR-COM-001
```

### `scripts/validar-regla.sh`
Valida formato y completitud de una regla.

```bash
./scripts/validar-regla.sh reglas/COM/ABR-COM-001-cambio-boleto.md
# Output: ✅ Regla válida
```

### `scripts/sync-to-kb.py`
Sincroniza reglas con base de conocimiento.

```bash
python scripts/sync-to-kb.py --domain COM --rule ABR-COM-001
```

---

## 🤝 Contribuir

### Requisitos

- Conocimiento del dominio de negocio
- Acceso al repositorio AeroBusinessRules
- Aprobación del responsable del dominio

### Pasos

1. Lee [`docs/GUIA-CONTRIBUCION.md`](./docs/GUIA-CONTRIBUCION.md)
2. Identifica el dominio correcto en [`steering/CATALOGO-DOMINIOS.md`](./steering/CATALOGO-DOMINIOS.md)
3. Obtén el siguiente ID con `./scripts/get-next-id.sh {DOMINIO}`
4. Copia la plantilla apropiada desde `plantillas/`
5. Completa todos los campos
6. Actualiza el índice en `reglas/{DOMINIO}/README.md`
7. Consulta y actualiza `docs/GLOSARIO.md` si hay términos nuevos
8. Valida localmente con `./scripts/validar-regla.sh`
9. Crea Pull Request
10. Espera aprobación del responsable del dominio

---

## 📞 Contacto y Soporte

### Equipo AeroBusinessRules
**Email**: data-analytics@aeromexico.com  
**Microsoft Teams**: Canal: AeroBusinessRules  

### Responsables por Dominio

Ver contactos en [`CATALOGO-DOMINIOS.md`](./CATALOGO-DOMINIOS.md)

---

## 📚 Documentación Adicional

- [`steering/CATALOGO-DOMINIOS.md`](./steering/CATALOGO-DOMINIOS.md) - Catálogo oficial de dominios
- [`steering/NOMENCLATURA-REGLAS.md`](./steering/NOMENCLATURA-REGLAS.md) - Estándar de nomenclatura
- [`docs/PROTOCOLO-CREACION.md`](./docs/PROTOCOLO-CREACION.md) - **Protocolo obligatorio para crear reglas**
- [`plantillas/PLANTILLA-REGLA.md`](./plantillas/PLANTILLA-REGLA.md) - Plantilla simplificada
- [`plantillas/PLANTILLA-REGLA-COMPLETA.md`](./plantillas/PLANTILLA-REGLA-COMPLETA.md) - Plantilla completa
- [`docs/GLOSARIO.md`](./docs/GLOSARIO.md) - Glosario de términos y conceptos

---

## 📊 Estadísticas del Sistema

| Métrica | Valor |
|---------|-------|
| **Total de reglas** | 0 |
| **Dominios activos** | 7 |
| **Scripts de automatización** | Pendiente |
| **GitHub Actions** | Pendiente |
| **Términos en glosario** | 31 |
| **Última actualización** | 2026-03-13 |

### Reglas por Dominio

Todos los dominios están listos para recibir reglas.

---

## 🎯 Estado de Implementación

| Componente | Estado | Descripción |
|------------|--------|-------------|
| Estructura de directorios | ✅ | Completa |
| Archivos de steering | ✅ | CATALOGO-DOMINIOS, NOMENCLATURA, GLOSARIO |
| Plantillas | ✅ | Simple y Completa |
| Scripts de automatización | 🚧 | Pendiente de validación |
| GitHub Actions | 🚧 | Pendiente de validación |
| Integración Kiro CLI | ✅ | Symlinks configurados |
| Ejemplos de reglas | 🚧 | Pendiente de creación |
| Documentación | ✅ | README completo |

---

## 🔄 Historial de Versiones

| Versión | Fecha | Cambios | Autor |
|---------|-------|---------|-------|
| 1.0 | 2026-03-12 | Creación inicial de AeroBusinessRules | Data & Analytics |
| 1.1 | 2026-03-13 | Scripts de automatización, GitHub Actions, integración Kiro CLI | Data & Analytics |

---

## 📄 Licencia

© 2026 Aeroméxico. Uso interno exclusivo.

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
