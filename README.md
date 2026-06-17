# Curva S — Dashboard de Avance Físico (Template)

Template reutilizable de Google Apps Script para reportes de avance físico de proyectos de construcción.

## Archivos

| Archivo | Descripción |
|---|---|
| `Config.js` | **Único archivo que se edita** para adaptar el dashboard a un nuevo proyecto |
| `Código.js` | Lógica del servidor (GAS): cálculos, curva S, proyecciones, KPIs |
| `ETL.js` | Extracción y transformación del Excel origen hacia Google Sheets |
| `Index.html.html` | Frontend HTML/CSS/JS del dashboard |
| `appsscript.json` | Manifiesto del proyecto Apps Script |
| `.clasp.json.example` | Plantilla de configuración de `clasp` (renombrar a `.clasp.json` y pegar el scriptId) |

## Cómo crear un nuevo proyecto desde este template

### 1. Crear el Google Apps Script vinculado al Sheet destino
- Abre el Google Sheets que servirá como caché → Extensiones → Apps Script.
- Crea 4 archivos: `Config` (.gs), `Código` (.gs), `ETL` (.gs), `Index` (HTML).
- Pega el contenido de cada archivo de este repo en su archivo correspondiente.

### 2. Editar **solo** `Config.js`

Reemplaza los valores marcados con `← EDITAR`:

```javascript
const PROJECT_NAME = "Nombre del Proyecto — Reporte Avance Físico";
const SOURCE_EXCEL_FOLDER_ID = "1abc...xyz";    // ID carpeta Drive
var   REPORTE_FISICO_URL     = "https://script.google.com/.../exec";
var   CACHE_SHEET_ID         = "1abc...xyz";    // ID Google Sheets cache
var   DASHBOARD_KEY          = "obra_xyz";      // clave unica sin tildes

const MAIN_UNIT = {
  unit      : "m",
  kpiTitle  : "AVANCE METROS DE CAÑERIA",
  kpiIcon   : "〰",
  kpiColor  : "#0369a1",
  kpiBg     : "#e0f2fe",
  unitLabel : "m",
};

const KEY_TASKS = [
  { key: "tarea1", label: "Nombre Tarea 1", re: /regex_tarea1/i },
  // ... hasta 6 tareas
];
```

El **título del dashboard** (browser tab y header) toma `PROJECT_NAME` automáticamente vía `meta.projectName` en la respuesta del backend — no hay que tocar nada en `Index.html.html`.

### 3. Hojas requeridas en el Google Sheets destino (caché)
- `Planificación Inicial`
- `AVANCE_REAL_CANT (2)`
- `AVANCE_HH_REAL (2)`
- `ETL_LOG` (se crea sola)

### 4. Hojas requeridas en el Excel origen
- `SEMANAS` con columnas `WEEK_START` y `WEEK_KEY`.
- `PLANIFICACIÓN LB` con: `Personal`, `ETAPA`, `ACTIVIDAD`, `TAREA`, `Cantidad Teórica`, `Unidad`, `Rendimiento Teorico*`, `HH TOTALES`, + columnas semanales.
- `AVANCE_REAL_CANT` matriz: `Personal | ETAPA | ACTIVIDAD | TAREA | Cantidad Real | <semanas...>`.
- `AVANCE_HH_REAL` matriz: `Personal | ETAPA | ACTIVIDAD | TAREA | <semanas...>`.

(*) El header de Rendimiento puede traer sufijo (ej. `Rendimiento Teorico hh/un`) — el ETL lo matchea por prefijo.

### 5. Permisos y despliegue
- Habilitar **Drive Advanced Service** en el editor de Apps Script.
- Deploy → New deployment → Web app, ejecutar como "Me", acceso "Anyone".
- Pegar la URL del web app en `REPORTE_FISICO_URL` de `Config.js`.

## Fixes incluidos en esta versión

- **FIX 6**: clave `eta||act||tar` en `taskMeta` y cortes por tarea — cuando la misma act+tar existe en varias etapas con cantidades/rendimientos distintos, cada combinación tiene su propio peso y los % no se mezclan entre etapas.
- **Selector de corte**: dos botones en la topbar para elegir hasta qué lunes mostrar (últimas dos semanas).
- **ETL tolerante**: matchea columnas con sufijo (ej. `Rendimiento Teorico hh/un`).
- **Debug**: `debugSobreejecucionPorTarea()` lista tareas con `qtyReal > qtyPlan` para diagnosticar inflación del % global.
