## 🏥 Proyecto Big Data – SaludDigital_2026 (Centro Médico Bienestar)

## 📘 Descripción General

Este proyecto implementa un flujo integral de gestión y análisis de datos en salud para el **Centro Médico Bienestar** (**SaludDigital_2026**), aplicando herramientas modernas de ingeniería y análisis de datos como **Python**, **MongoDB**, **Git**, **GitHub**, **Visual Studio Code** y **Jenkins**.

El pipeline abarca desde la creación de la estructura del proyecto y la generación de un dataset simulado con inconsistencias reales (nulos, valores `"NA"`, formatos mixtos de fecha y duplicados), pasando por un proceso **ETL** de limpieza y normalización, almacenamiento en una base de datos NoSQL (**MongoDB**), generación de reportes visuales y orquestación del flujo.

## 🚀 Fases del Proyecto

### 📁 1. Creación de Archivos y Carpetas
Creación de la estructura base del proyecto (`data/`, `database/`, `reports/`, `scripts/`, `ci/` y `git/`) mediante `1_Crear_Carpetas.ipynb`.

### 📐 2. Definición de Esquema (`base.csv`)
Definición de la estructura inicial de columnas (`id_paciente,nombre,edad,sexo,distrito,servicio,fecha_atencion,monto`) en `data/base.csv` mediante `2_Crear_Estructura.ipynb`.

### 🎲 3. Generación de Datos Aleatorios (`pacientes.csv`)
Simulación de **100,000 registros base** más duplicados intencionales (para validar la depuración posterior), incluyendo valores nulos, `"NA"`, variaciones de formato en fechas y montos, en `3_Generar_Data_Salud.ipynb`.

### 🧹 4. Proceso ETL y Limpieza de Datos (`pacientes_clean.csv`)
Limpieza, normalización de `"NA"` y nulos, eliminación de filas duplicadas, estandarización de fechas (`YYYY-MM-DD`) y tipado correcto de edades y montos en `4_Proceso_ETL.ipynb`, guardando el resultado en `database/pacientes_clean.csv`.

### 🍃 5. Almacenamiento en MongoDB (`SaludDigital_2026`)
Conexión a MongoDB local mediante `MONGODB_URI` cargado desde `.env` con `python-dotenv` y `pymongo`, cargando los registros limpios en la base de datos **`SaludDigital_2026`** y colección **`pacientes`** desde `5_Loading_MongoDB.ipynb`.

### 📊 6. Visualización de Datos y Reportes
Consulta de los datos almacenados en MongoDB y generación de reportes gráficos y tabulares en `6_Reportes.ipynb`, almacenando las imágenes resultantes en `reports/`.

## 🧠 Competencias Desarrolladas

- Diseño de pipelines de datos desde la simulación y depuración hasta el almacenamiento NoSQL.
- Limpieza, transformación y validación de datos con **Python**, **Pandas** y **NumPy**.
- Gestión de configuración segura con variables de entorno (`.env` y `python-dotenv`).
- Persistencia y consulta de documentos en **MongoDB** usando `pymongo`.
- Generación de visualizaciones analíticas con **Matplotlib**.
- Control de versiones con **Git** / **GitHub** (flujo en rama `main`) y automatización/seguimiento con **Jenkins**.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   ├── job_jenkins5.png
│   └── job_jenkins6.png
│
├── data/
│   ├── base.csv
│   └── pacientes.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
│   └── 7mo_commit_README_MAIN.png
│
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribucion_por_sexo.png
│   ├── distribucion_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Salud.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── .env
├── .gitignore
├── main.py
└── README.md
```

## ✅ Conclusiones

1. **Impacto del proceso ETL en datos con ruido:** Trabajar con un dataset simulado de 101,500 filas (100,000 registros base más 1,500 duplicados intencionales, valores `"NA"`, nulos y formatos de fecha variados) evidencia que una etapa de limpieza y normalización rigurosa es indispensable antes de analizar o almacenar información.
2. **Estandarización y calidad para análisis:** Convertir `"NA"` y nulos en valores manejables, eliminar duplicados, uniformar fechas a formato `YYYY-MM-DD` y validar edades y montos garantiza que los gráficos y reportes tabulares reflejen métricas confiables.
3. **Integración efectiva con MongoDB y `.env`:** Almacenar los datos depurados en la base de datos `SaludDigital_2026` (colección `pacientes`) usando `pymongo` y cargando `MONGODB_URI` desde `.env` separa la configuración sensible del código y centraliza los datos listos para consulta.
4. **Trazabilidad del flujo con Git, GitHub y Jenkins:** Documentar cada fase con commits ordenados en `main`, respaldar capturas en `git/` (`1er_commit.png` a `6to_commit.png`) y `ci/` (`job_jenkins1.png` a `job_jenkins6.png`), y contar con `main.py` como orquestador hace que el proyecto sea reproducible y fácil de auditar.

## 👨‍🏫 Autor
Soll Salazar Risco
Fecha: 14.12.2026