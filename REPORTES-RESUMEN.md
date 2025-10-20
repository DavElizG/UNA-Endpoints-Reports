# 📋 Resumen Visual - Endpoints de Reportes

## 🎯 Vista Rápida

```
┌─────────────────────────────────────────────────────────────┐
│  MÓDULO DE REPORTES Y ESTADÍSTICAS                          │
│  Base: /api/reservas/reportes                               │
└─────────────────────────────────────────────────────────────┘

📊 KPIs (Métricas)
└─ GET /kpis
   ├─ Ocupación (%)
   ├─ Ingresos Totales ($)
   ├─ Total Reservas (#)
   ├─ Confirmadas (#)
   ├─ Canceladas (#)
   ├─ ADR (Average Daily Rate)
   └─ RevPAR (Revenue per Available Room)

📈 Series Temporales (Gráficos de Línea/Barra)
└─ GET /series-temporales
   ├─ Por fecha (diaria)
   ├─ Reservas por día
   ├─ Ingresos por día
   ├─ Ocupación por día
   └─ Cancelaciones por día

🥧 Distribuciones (Gráficos Circulares)
└─ GET /distribuciones
   ├─ Por tipo de habitación
   ├─ Por fuente de reserva
   └─ Por estado

📄 Exportar PDF
└─ GET /export/pdf
   ├─ KPIs
   ├─ Gráficos (opcional)
   └─ Tabla de reservas (opcional)
```

---

## 🕒 Filtros de Tiempo

Todos los endpoints soportan estos períodos:

| Parámetro | Descripción | Uso |
|-----------|-------------|-----|
| `periodo=7d` | Últimos 7 días | Semana actual |
| `periodo=30d` | Último mes | Vista mensual |
| `periodo=3m` | Últimos 3 meses | Trimestre |
| `periodo=6m` | Últimos 6 meses | Semestre |
| `periodo=1y` | Último año | Vista anual |
| `periodo=all` | Todo el historial | Análisis completo |
| `fecha_desde` + `fecha_hasta` | Rango personalizado | Fechas específicas |

**Ejemplo:**

```http
GET /api/reservas/reportes/kpis?periodo=30d
GET /api/reservas/reportes/series-temporales?fecha_desde=2025-01-01&fecha_hasta=2025-03-31
```

---

## 🎨 Flujo de Uso en Frontend

```
┌───────────────────────┐
│  Usuario abre página  │
│  de reportes          │
└───────────┬───────────┘
            │
            ├─► 1. Cargar KPIs (GET /kpis)
            │   └─► Mostrar métricas destacadas
            │
            ├─► 2. Cargar Series Temporales (GET /series-temporales)
            │   └─► Renderizar gráfico de líneas
            │
            ├─► 3. Cargar Distribuciones (GET /distribuciones)
            │   └─► Renderizar gráficos circulares
            │
            └─► 4. Usuario hace clic en "Exportar PDF"
                └─► Descargar PDF (GET /export/pdf)
```

---

## 📊 Estructura de Respuestas

### 1. KPIs

```json
{
  "occupancyRate": 75.5,         // % (0-100)
  "totalRevenue": 125000.00,     // $ (decimal)
  "confirmedReservations": 45,   // cantidad
  "cancelledReservations": 5,    // cantidad
  "totalReservations": 50,       // cantidad
  "averageDailyRate": 85.50,     // $ (decimal)
  "revPAR": 64.63                // $ (decimal)
}
```

### 2. Serie Temporal

```json
[
  {
    "date": "2025-01-01",
    "reservations": 12,
    "revenue": 10500.00,
    "occupancy": 80.0,
    "cancellations": 1
  },
  // ... más fechas
]
```

### 3. Distribuciones

```json
{
  "byRoomType": [
    { "name": "Suite", "value": 35, "percentage": 25.93 }
  ],
  "bySource": [
    { "name": "Web", "value": 81, "percentage": 60.0 }
  ],
  "byStatus": [
    { "name": "Confirmada", "value": 127, "percentage": 94.07 }
  ]
}
```

---

## ✅ Checklist de Implementación

### Paso 1: Endpoints Básicos

- [ ] `GET /api/reservas/reportes/kpis`
- [ ] `GET /api/reservas/reportes/series-temporales`
- [ ] `GET /api/reservas/reportes/distribuciones`

### Paso 2: Soporte de Filtros

- [ ] Parámetro `periodo` (7d, 30d, 3m, 6m, 1y, all)
- [ ] Parámetros `fecha_desde` y `fecha_hasta`
- [ ] Parámetro `tipo_habitacion`
- [ ] Parámetro `estado`
- [ ] Parámetro `fuente`

### Paso 3: Exportación

- [ ] `GET /api/reservas/reportes/export/pdf`
- [ ] Generar PDF con DomPDF o similar
- [ ] Incluir gráficos en PDF (opcional)
- [ ] Incluir tabla de reservas (opcional)

### Paso 4: Optimización

- [ ] Queries agregadas (GROUP BY)
- [ ] Cache de KPIs (5 minutos)
- [ ] Índices en BD (fecha_entrada, estado, fuente_reserva)
- [ ] Validación de parámetros

### Paso 5: Testing

- [ ] Probar con Postman/Thunder Client
- [ ] Validar formato de respuesta
- [ ] Verificar performance con dataset grande
- [ ] Probar exportación de PDF

---

## 🎬 Ejemplos de Uso

### Ejemplo 1: Dashboard Principal

```http
# Cargar KPIs del último mes
GET /api/reservas/reportes/kpis?periodo=30d

# Cargar serie temporal del último mes
GET /api/reservas/reportes/series-temporales?periodo=30d

# Cargar distribuciones del último mes
GET /api/reservas/reportes/distribuciones?periodo=30d
```

### Ejemplo 2: Análisis Trimestral

```http
# KPIs de los últimos 3 meses
GET /api/reservas/reportes/kpis?periodo=3m

# Series temporales de los últimos 3 meses
GET /api/reservas/reportes/series-temporales?periodo=3m
```

### Ejemplo 3: Reporte Personalizado

```http
# KPIs de un rango específico
GET /api/reservas/reportes/kpis?fecha_desde=2025-01-01&fecha_hasta=2025-03-31

# Solo reservas confirmadas de tipo Suite
GET /api/reservas/reportes/kpis?periodo=1y&estado=confirmed&tipo_habitacion=suite
```

### Ejemplo 4: Exportar Reporte

```http
# PDF completo del último año
GET /api/reservas/reportes/export/pdf?periodo=1y&incluir_graficos=true&incluir_tabla=true
```

---

## 💡 Tips de Implementación

### 1. Cálculo de Períodos

```javascript
// Ejemplo de cómo calcular las fechas según el período
const calculateDates = (period) => {
  const today = new Date();
  
  switch(period) {
    case '7d':
      return { from: subDays(today, 7), to: today };
    case '30d':
      return { from: subDays(today, 30), to: today };
    case '3m':
      return { from: subMonths(today, 3), to: today };
    case '6m':
      return { from: subMonths(today, 6), to: today };
    case '1y':
      return { from: subYears(today, 1), to: today };
    case 'all':
      return { from: null, to: today };
  }
};
```

### 2. Query Optimization

```sql
-- Usar índices compuestos
CREATE INDEX idx_reservas_report ON reservas(fecha_entrada, estado, fuente_reserva);

-- Agregación eficiente
SELECT 
    DATE(fecha_entrada) as date,
    COUNT(*) as reservations,
    SUM(precio_total) as revenue
FROM reservas
WHERE fecha_entrada BETWEEN ? AND ?
GROUP BY DATE(fecha_entrada);
```

### 3. Cache Strategy

```php
// Laravel Cache example
Cache::remember("kpis_{$period}", 300, function() {
    return $this->calculateKPIs();
});
```

---

## 📞 Contacto

**Frontend Developer:** Jose  
**Documentación completa:** `docs/API-REPORTES-ENDPOINTS.md`

---

**Generado:** 20 de Octubre, 2025
