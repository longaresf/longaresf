![Francisco Longares GitHub Banner](docs/banner.png)

# Francisco Longares — Data Scientist, Analytics Engineer & BI Architect

Data Scientist and Analytics Engineer bridging **production-grade data engineering** (`Python`, `SQL`, `DuckDB`, `FastAPI`, `Docker`, `GitHub Actions CI/CD`) with **commercial operations, pricing analytics, and financial control**.

---

## Core Data Science & Analytics Engineering Portfolio

| Repository | Domain & Business Problem | Technical Architecture & Stack |
|---|---|---|
| [**marketplace-pricing-monetization-lab**](https://github.com/longaresf/marketplace-pricing-monetization-lab) | Marketplace price elasticity, *take-rate* optimization, payment funnel fees & causal A/B uplift | Log-Log OLS (HC3) + LightGBM, IPW / T-Learner CATE, Streamlit UI, FastAPI, Docker Compose & CI |
| [**ecommerce-medallion-lakehouse-pipeline**](https://github.com/longaresf/ecommerce-medallion-lakehouse-pipeline) | End-to-end e-commerce lakehouse & dimensional BI mart with formal KPI governance | Bronze → Silver → Gold layers, Star Schema SQL, DuckDB/Parquet, Dagster, Streamlit & CI |
| [**retail-intermittent-forecasting-lab**](https://github.com/longaresf/retail-intermittent-forecasting-lab) | Intermittent demand forecasting separating stockout censoring from true zero demand | Croston, SBA & TSB models, leakage-free walk-forward backtesting, empirical quantiles (`p10/p50/p90`) |
| [**b2b-churn-credit-risk-xgboost**](https://github.com/longaresf/b2b-churn-credit-risk-xgboost) | B2B customer churn and credit default risk modeling under class imbalance | XGBoost, financial threshold optimization, SHAP explainability & automated CI checks |
| [**retail-demand-forecasting-engine**](https://github.com/longaresf/retail-demand-forecasting-engine) | Multi-SKU retail demand forecasting and operational batch scoring | Time-series feature engineering, cross-validation benchmarking, local ops CLI & CI |

### Credentials & Stack
* **Certifications (Google / Coursera, 2026):** Google Advanced Data Analytics · Google Business Intelligence · Google Data-Driven Decision Making · Google Project Management
* **Technical Stack:** `Python` (`Pandas`, `NumPy`, `Scikit-learn`, `Statsmodels`, `LightGBM`, `XGBoost`) · `SQL` (`PostgreSQL`, `DuckDB`, `BigQuery`, `MySQL`) · `Power BI` (`DAX`, `Power Query`, Star Schema) · `FastAPI` · `Streamlit` · `Redis` · `Docker` · `GitHub Actions (CI/CD)`

---

## Consultoría B2B: Automatización de Datos e Ingeniería Operativa (Chile)

Ayudo a PyMEs y medianas empresas a eliminar el trabajo manual en planillas Excel, integrar sus fuentes de datos (ERP, SII, ventas, inventarios, finanzas) y obtener visibilidad gerencial diaria mediante **Sprints de implementación de 10 días hábiles**.

> **Enfoque:** Procesos primero, código después. Arquitecturas modulares, auditables y sin cajas negras.

### Soluciones Empaquetadas (Sprints de 2 Semanas) & Demos Interactivas

| Solución | Problema que resuelve | Entregable Principal | Demo / Referencia |
|---|---|---|---|
| **Torre de Control Operativa** | Horas semanales perdidas cruzando exportaciones del ERP con múltiples planillas Excel y cifras que no cuadran entre áreas. | Pipeline automatizado + Tablero gerencial único actualizado cada mañana. | [**excel-chaos-to-dashboard-demo**](https://github.com/longaresf/excel-chaos-to-dashboard-demo) |
| **Radar de Caja y Conciliación** | Ceguera de liquidez real, cruces manuales entre cartolas bancarias, facturación SII y cuentas por cobrar vencidas. | Motor de conciliación automática + Proyección de flujo de caja a 13 semanas y alertas de mora. | [**pyme-cashflow-reconciliation-demo**](https://github.com/longaresf/pyme-cashflow-reconciliation-demo) |
| **Escudo de Stock y Cumplimiento** | Quiebres de inventario en productos críticos, sobrestock inmovilizado o vencimientos documentales sin alerta previa. | Semáforo de reposición sugerida por SKU + Auditoría automática de anomalías. | [**retail-intermittent-forecasting-lab**](https://github.com/longaresf/retail-intermittent-forecasting-lab) |

*¿Quieres estimar el ahorro de horas y retorno financiero de un Sprint en tu operación? Solicita una sesión de diagnóstico con nuestra calculadora de ROI en `csc@a2b.cl`.*

### Utilidades Abiertas — [gist.github.com/longaresf](https://gist.github.com/longaresf)
* **Validador y Normalizador de RUT Chileno (Módulo 11):** Librería en Python puro para estandarizar IDs tributarios y aislar errores en cuarentena.
* **Conciliador SQL SII vs. ERP vs. Cartola Bancaria:** Consulta analítica compatible con DuckDB y PostgreSQL con tolerancia conservadora y clasificación de excepciones.
* **Parser de Fechas Mixtas y Moneda CLP en Excel:** Limpieza trazable en `pandas` sin conversión silenciosa de errores a cero.

---

## Contacto Profesional
* **Consultoría y Diagnósticos B2B:** `csc@a2b.cl`
* **Portafolio & Código:** [github.com/longaresf](https://github.com/longaresf) · [gist.github.com/longaresf](https://gist.github.com/longaresf)
* **Ubicación:** Santiago, Chile
