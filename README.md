# Talento Digital — Caja Clara | Proyecto de Análisis de Datos

Módulo de analítica, ingeniería de datos y Business Intelligence desarrollado por el equipo de **Data Analysts** para **Caja Clara**, proyecto colaborativo de la **Comunidad de Talento Digital 2026**.

---

## Contexto del proyecto y trabajo en paralelo

Muchas microempresas y pymes venden de forma constante, pero igual tienen problemas de caja a fin de mes: confunden lo facturado con el dinero efectivamente cobrado, no distinguen qué productos dejan mayor ganancia real y otorgan crédito informal (*fiado*) sin control de vencimientos.

Para resolver esto, un equipo multidisciplinario trabajó en paralelo durante 5 semanas en dos frentes conectados:

- **Desarrollo de la aplicación web (Backend Django, Frontend UX/UI en Vue 3 y Project Management):** construyeron la plataforma operativa para registrar movimientos, controlar cuentas por cobrar y visualizar el estado financiero del negocio.  
  - Repositorio completo del equipo: [RonnieRBG/td_cajaclara](https://github.com/RonnieRBG/td_cajaclara)  
  - Demo web publicada: [Caja Clara UI](https://tdcajaclara-cajaclara-ui-omega.vercel.app/)
- **Área de Análisis de Datos (este repositorio):** diseñamos y construimos en paralelo la base de datos relacional en la nube que alimenta a la aplicación, depuramos el historial transaccional, creamos las vistas SQL de métricas y alertas de cobranza, y desarrollamos el tablero ejecutivo en Power BI con las recomendaciones de negocio.

---

## ¿Qué hicimos paso a paso?

Trabajamos aplicando la metodología **PACE** (*Plan, Analyze, Construct, Execute*) sobre un archivo real de ventas de supermercado (`2010–2022`):

1. **Diagnóstico y limpieza de datos (`1.002.986` → `103.489` ventas maestras):** auditamos el archivo original y corregimos 9 problemas de calidad (duplicados exactos, réplicas multiplicadas ~10x, formatos de fecha mezclados, errores de decimales y escalas monetarias), estandarizando todos los montos a **Pesos Chilenos (CLP)** sin decimales ajustados por IPC.
2. **Modelado relacional y despliegue en la nube:** diseñamos un modelo normalizado de **6 tablas** (`cliente`, `producto`, `venta`, `detalle_venta`, `cuenta_por_cobrar` y `gastos_insumo`, sumando `247.972` registros) desplegado en **Neon PostgreSQL**, con carga ETL verificada al peso (`$0` de diferencia frente al origen), permisos por rol y respaldos automáticos.
3. **Métricas de negocio y alertas de cobro en SQL:** materializamos **8 vistas SQL reutilizables** para medir rentabilidad por categoría, flujo de caja real mensual (contado + cobros efectivos de fiado menos insumos), clasificación de productos por cuadrantes, indicadores de morosidad y una cola priorizada de alertas de cobro lista para el backend.
4. **Dashboard interactivo y reporte ejecutivo:** construimos un tablero de **4 páginas en Power BI** (Resumen y Sustentabilidad, Flujo de Caja dinámico, Ranking de Productos y Cobranza escalable con buscador de deudores, tramos de atraso y `Top 10 Deudores`), junto con un resumen ejecutivo de 2 páginas pensado para toma de decisiones.

---

## Herramientas utilizadas

| Área | Herramientas |
| :--- | :--- |
| **Limpieza, ETL y análisis** | Python (`pandas`, `numpy`, `psycopg2`), Jupyter Notebooks |
| **Base de datos y modelado** | PostgreSQL (Neon Serverless), SQLite, SQL (DDL, vistas analíticas, roles y alertas), Lucidchart |
| **Visualización y BI** | Power BI Desktop, DAX, modelado semántico (`.pbip`) |
| **Gestión y metodología** | Metodología PACE, Git / GitHub, trabajo colaborativo por sprints |

---

## Principales hallazgos (Serie completa 2010–2020)

- **Volumen no es igual a ganancia:** *Abarrotes* lidera en facturación (`$70,3M`), pero **Belleza y maquillaje lidera en utilidad (`$17,4M`, margen `30,9%`)** vendiendo `$14,0M` menos.
- **Efecto Super-Pareto en el catálogo:** El `45,5%` de los productos (*Estrella*) genera el **`98,45%` del margen bruto**, mientras `3.370` artículos de *Baja venta* aportan menos del `1%` e inmovilizan capital.
- **Liquidez sólida con valle estacional en febrero:** El negocio tuvo flujo positivo en `131` de `132` meses (`99,88%` de cobro efectivo), pero **febrero cae un `37%`** frente a los meses pico de **agosto y octubre**, marcando cuándo conviene guardar reserva de caja.
- **Riesgo creciente en el fiado:** Aunque el margen cubre `4,34x` los gastos de insumos, en `2020` el fiado escaló al **`70,1%` del margen bruto** y el `27,0%` histórico se pagó con atraso. Al corte operativo, **3 clientes concentran el `84,7%` de la mora activa**.

![Rentabilidad por Categoría y Exposición al Fiado](./04_entregables_ejecutivos/img/panel_1_rentabilidad_y_fiado_hd.png)

![Estacionalidad de Caja y Prioridad de Cobranza](./04_entregables_ejecutivos/img/panel_2_estacionalidad_y_cobranza_hd.png)

---

## ¿Dónde ver las conclusiones y entregables?

Si quieres revisar los resultados sin entrar al código, empieza por los dos primeros documentos:

| Qué quieres revisar | Archivo |
| :--- | :--- |
| **Resumen Ejecutivo PACE (2 páginas)** — hallazgos clave, gráficos HD y plan de acción | [INFORME_EJECUTIVO_PACE_CAJA_CLARA.pdf](./04_entregables_ejecutivos/INFORME_EJECUTIVO_PACE_CAJA_CLARA.pdf) |
| **Dashboard Power BI (exportación vectorial en PDF)** — las 4 páginas completas en alta nitidez | [Dashboard_CajaClara.pdf](./04_entregables_ejecutivos/Dashboard_CajaClara.pdf) |
| **Guía de uso del tablero Power BI** — cómo leer cada filtro, KPI y gráfico | [GUIA_VISUALIZACIONES_DASHBOARD.md](./04_entregables_ejecutivos/GUIA_VISUALIZACIONES_DASHBOARD.md) |
| **Informe Técnico PACE (12 páginas)** — auditoría de calidad, MER, arquitectura cloud y trazabilidad | [INFORME_TECNICO_PACE_CAJA_CLARA.pdf](./04_entregables_ejecutivos/INFORME_TECNICO_PACE_CAJA_CLARA.pdf) |

---

## Estructura de este repositorio

```text
├── 01_limpieza_y_auditoria/     # Notebooks de limpieza (Etapas 2-3), bitácora de reglas, tareas y auditoría de integridad
├── 02_modelo_bd_y_etl/          # Diagrama MER, esquema PostgreSQL/SQLite, script ETL, roles y reconciliación
├── 03_metricas_y_alertas_sql/   # 8 vistas SQL analíticas, análisis Python, alertas de cobro, gráficos y resultados
└── 04_entregables_ejecutivos/   # Informe Ejecutivo (2p), Informe Técnico (12p), Dashboard PDF y Guía BI
```

> **Nota sobre datos y seguridad:** Las ventas, costos y márgenes provienen de transacciones reales depuradas (`2010–2020` serie completa; `2021–2022` muestra parcial). Los clientes, gastos de insumos y fechas de pago fueron simulados de forma controlada para validar el sistema. Por buenas prácticas, no se versionan credenciales (`.env`), bases locales (`.db`) ni respaldos binarios o endpoints privados de Power BI.

---

## Equipo de Datos

- **Ana Torrejón** — Data Analyst *(validación MER, tablas normalizadas, flujo de caja y tablero Power BI)*
- **Cristian Angulo González** — Data Analyst *(limpieza de datos, ETL, base en la nube Neon, seguridad/respaldos y métricas analíticas)*
- **Eduardo Huentén Amigo** — Data Analyst *(diagnóstico inicial, diccionario de datos, MER preliminar, vistas SQL y motor de alertas)*
