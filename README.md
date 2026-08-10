# 👋 Hola, soy Christopher Pérez

💻 **Data Analyst / Data Engineer Jr.**
📍 Lima, Perú

Apasionado por el **análisis y transformación de datos** para generar *insights* que apoyen la toma de decisiones. Formación sólida en **Python, SQL, BI y Machine Learning**, con experiencia construyendo pipelines de datos end-to-end (ETL/ELT, streaming, modelado predictivo) y dashboards ejecutivos.

---

## 🚀 Tech Stack

**Data & BI:** Python (Pandas, NumPy, Scikit-learn, XGBoost), SQL, Power BI, Metabase
**Pipelines & Orquestación:** Airflow, dbt, Kafka/Redpanda
**Bases de Datos:** PostgreSQL, MySQL, SQL Server, MongoDB
**Cloud:** Microsoft Azure
**Web:** React, Node.js, Express
**Otros:** Docker, Git/GitHub, JWT, Stripe API, Cloudinary

---

## 📌 Proyectos Destacados

### 💳 Scoring de Riesgo Crediticio
* Modelo de probabilidad de default (**XGBoost**, AUC 0.76, KS 0.39) sobre el dataset Home Credit Default Risk
* Arquitectura lakehouse (bronze/silver/gold) con **dbt** + PostgreSQL, variables derivadas de riesgo (ratio deuda/ingreso, historial de buró)
* Cálculo de pérdida esperada (PD×LGD×EAD) y dashboard ejecutivo en **Power BI** con análisis de cosechas (vintage) y comparación aprobación vs. mora real
🔗 [Repositorio en GitHub](https://github.com/ChristopherRPS/scoring-riesgo-crediticio)

### 🕵️ Detección de Fraude Bancario
* Modelo de clasificación (**Random Forest**, recall 84.7%) sobre transacciones bancarias con fuerte desbalance de clases (99.8%/0.2%)
* Pipeline orquestado con **Airflow** sobre Docker + PostgreSQL, ejecutando scoring de transacciones cada hora
* Dashboard ejecutivo en **Power BI** con matriz de confusión y monitoreo del pipeline
🔗 [Repositorio en GitHub](https://github.com/ChristopherRPS/fraud-detection-banking)

### 📡 Pipeline de Streaming en Tiempo Real (Kafka)
* Ingesta en tiempo real de precios de criptomonedas vía **Binance WebSocket**
* Arquitectura: Producer Python → **Kafka/Redpanda** → Consumer Python → PostgreSQL/TimescaleDB
* Dashboard de monitoreo en tiempo real con **Metabase**
🔗 [Repositorio en GitHub](https://github.com/ChristopherRPS/crypto-streaming-pipeline)

### 🛍️ Pipeline ETL Batch (E-commerce Olist)
* Pipeline completo orquestado con **Airflow**: extract → transform → load sobre Docker + PostgreSQL
* Modelado dimensional (esquema estrella) con **dbt** (staging + fact tables, tests y documentación)
* Integración de dbt run/test dentro del DAG de Airflow, y dashboard en **Metabase** (ventas por estado, por categoría, tiempo de entrega)
🔗 [Repositorio en GitHub](https://github.com/ChristopherRPS/ecommerce-etl-pipeline)

### 📊 Predicción de Desnutrición Infantil en Perú
* Análisis de datos de salud infantil a nivel distrital
* Evaluación del impacto de programas sociales (SIS, Qaliwarma)
* Modelo predictivo **Random Forest** para riesgo de desnutrición
🔗 *Repositorio en GitHub*

### 🛒 E‑Commerce Full Stack
* Tienda online con autenticación y pagos en línea
* Integración con Stripe y Cloudinary
🔗 *Repositorio en GitHub*

---

## 🎓 Educación

**Desarrollo de Sistemas Informáticos**
Instituto Zegel (2021 – 2025)

---

## 📫 Contacto

* 📧 **[pschristopher.23@gmail.com](mailto:pschristopher.23@gmail.com)**
* 💼 [LinkedIn](https://www.linkedin.com/in/perchrist)
* 🧑‍💻 [GitHub](https://github.com/ChristopherRPS)

⭐ *Abierto a oportunidades en Data Analytics, BI y Data Engineering Jr.*
