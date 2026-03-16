# Glosario de Términos AeroBusinessRules

**Versión**: 1.0  
**Fecha**: 2026-03-12  
**Mantenido por**: Equipo Data & Analytics

---

## 🎯 Propósito

Este glosario define los **términos y conceptos** utilizados en las reglas de negocio de AeroBusinessRules. Sirve como referencia única para garantizar que todos usemos el mismo lenguaje.

Cada vez que se crea una nueva regla, se debe consultar este glosario y agregar cualquier término nuevo que no exista.

---

## 📖 Cómo Usar Este Glosario

1. **Al crear una regla**: Consulta este glosario para usar términos estándar
2. **Si encuentras un término nuevo**: Agrégalo aquí con su definición
3. **Si un término es ambiguo**: Actualiza la definición para mayor claridad

---

## 📋 Términos

### A

**Aprobador**: Persona responsable de aprobar reglas de negocio en un dominio específico. Cada dominio tiene un aprobador designado en el catálogo de dominios.

**ASK (Available Seat Kilometers)**: Medida de capacidad de asientos disponibles multiplicada por la distancia volada en kilómetros.

### B

**Batch**: Proceso que se ejecuta en lotes a intervalos programados (diario, semanal, mensual), en contraste con tiempo real.

**Boleto**: Documento que acredita el derecho de un pasajero a viajar en un vuelo específico.

**Breakage**: Ingresos reconocidos por boletos o servicios pagados que nunca fueron utilizados por el cliente.

### C

**Compensación**: Beneficio otorgado a un cliente por irregularidades en el servicio (demoras, cancelaciones, etc.).

**Consecutivo**: Número secuencial de tres dígitos usado en el ID de una regla (001-999).

**Criticidad**: Nivel de importancia de una regla de negocio. Valores: Alta, Media, Baja.

**Cupón**: Segmento individual de un boleto que representa un tramo de vuelo específico.

### D

**Demora**: Diferencia en minutos entre la hora programada y la hora real de salida o llegada de un vuelo.

**Dominio**: Categoría de negocio que agrupa reglas relacionadas. Dominios válidos: COM, CUS.

### E

**Estatus de Cupón**: Código que indica el estado de un cupón de vuelo. Ejemplo: F=Volado, O=Abierto.

### F

**Frecuencia (FREQ)**: Número promedio de vuelos operados en una ruta durante un período específico.

### I

**Ingreso Diferido**: Ingreso recibido pero no reconocido contablemente porque el servicio aún no se ha prestado.

### K

**KPI (Key Performance Indicator)**: Indicador clave de desempeño usado para medir el éxito de una operación o proceso.

### L

**Load Factor (LF)**: Porcentaje de asientos ocupados en un vuelo. Fórmula: (Asientos vendidos / Asientos disponibles) × 100.

**Loyalty**: Programa de lealtad que recompensa a clientes frecuentes con puntos, millas o beneficios.

### M

**Milla**: Unidad de medida usada en programas de lealtad para acumular y redimir beneficios.

### N

**No-Show**: Pasajero que tiene reserva confirmada pero no se presenta al vuelo.

**NPS (Net Promoter Score)**: Métrica de satisfacción del cliente basada en la pregunta "¿Recomendarías este servicio?"

### O

**OTP (On-Time Performance)**: Métrica de puntualidad que indica el porcentaje de vuelos que salen o llegan dentro del umbral permitido.

**Overbooking**: Estrategia de vender más asientos que la capacidad del avión, anticipando no-shows.

### P

**Puntual**: Vuelo que sale o llega dentro del umbral de tiempo permitido (típicamente 15 minutos según estándar IATA).

### R

**Regla de Negocio**: Declaración que define o restringe algún aspecto del negocio, expresando lógica de decisión documentada y aprobada.

**Revenue Management**: Gestión de ingresos mediante estrategias de pricing y control de inventario.

### S

**Sistema Fuente**: Sistema de información que proporciona los datos necesarios para aplicar una regla.

**Steering**: Archivos de gobierno que definen estándares y políticas del proyecto AeroBusinessRules.

### T

**Tiempo Real**: Proceso que se ejecuta inmediatamente cuando ocurre un evento, sin esperar a un batch programado.

### U

**Umbral**: Valor límite usado como criterio de decisión en una regla (ej: 15 minutos para puntualidad, 120 minutos para compensación).

### V

**Vigencia**: Período durante el cual una regla está activa y debe aplicarse.

**Vuelo Operado**: Vuelo que efectivamente despegó y aterrizó, en contraste con cancelado o programado.

### W

**WoW (Week over Week)**: Comparación de una métrica con la semana anterior.

### Y

**Yield**: Ingreso promedio por asiento-kilómetro vendido. Métrica clave en revenue management.

**YoY (Year over Year)**: Comparación de una métrica con el mismo período del año anterior.

---

## 🔄 Proceso para Agregar Términos

### Cuándo Agregar

- ✅ Aparece en una regla nueva y no existe en este glosario
- ✅ Puede tener interpretaciones ambiguas entre áreas
- ✅ Es específico del dominio aeronáutico o de negocio
- ✅ Es un acrónimo que requiere definición

### Formato

```markdown
**Término (Acrónimo si aplica)**: Definición clara en una o dos oraciones. Incluir fórmula si es una métrica.
```

---

## 🔄 Historial de Cambios

| Versión | Fecha | Cambio | Términos Totales | Autor |
|---------|-------|--------|------------------|-------|
| 1.0 | 2026-03-12 | Creación del glosario con términos iniciales | 31 | Data & Analytics |

---

**AeroBusinessRules** - El estándar de reglas de negocio de Aeroméxico
