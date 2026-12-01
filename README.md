# 📊 Réplica Computacional: Programación Multiproyecto con Recursos Limitados (RCMPSP)

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Entorno-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Metodología](https://img.shields.io/badge/Modelo-RCMPSP%20%7C%20SGS%20Paralelo-2B5B84)](#)

Este repositorio presenta la implementación computacional en Python, el diseño factorial de experimentos y el análisis estadístico del estudio clásico sobre programación multiproyecto propuesto por **Browning & Yassine (2010)**. El objetivo es evaluar cómo distintas heurísticas de priorización afectan el cumplimiento de plazos cuando múltiples proyectos compiten simultáneamente por recursos renovables escasos.

---

## 📄 Artículo Base de Referencia
* **Título:** *Resource-constrained multi-project scheduling: Priority rule performance revisited*
* **Autores:** Tyson R. Browning y Ali A. Yassine (2010)
* **Publicación:** *International Journal of Production Economics*, Vol. 126, No. 2, pp. 212–228.
* **DOI:** `10.1016/j.ijpe.2010.03.009`

---

## 🧠 Arquitectura y Metodología de Simulación

El modelo implementa un **Esquema de Generación de Cronogramas en Paralelo (Parallel SGS)** que avanza unidad por unidad en el tiempo ($t = 0, 1, 2, \dots$), asignando recursos renovables ($R = 5$ unidades/periodo) a las actividades elegibles según sus relaciones de precedencia y la regla de prioridad activa.

### 1. Diseño Experimental Factorial ($2 \times 2$)
Se generaron **200 portafolios sintéticos** (cada uno compuesto por $L = 3$ proyectos concurrentes) evaluados bajo las **6 reglas de prioridad**, totalizando **1,200 corridas de simulación**:

| Factor Experimental | Nivel Bajo (`BAJA`) | Nivel Alto (`ALTA`) | Impacto en el Modelo |
| :--- | :--- | :--- | :--- |
| **Complejidad de Red ($C$)** | 2 niveles secuenciales $\times$ 5 ramas paralelas | 5 niveles secuenciales $\times$ 2 ramas paralelas | Controla la densidad de dependencias y la longitud de la ruta crítica. |
| **Escasez / Contención ($MAUF$)** | Demanda de $1$ a $2$ recursos por actividad | Demanda de $2$ a $4$ recursos por actividad | Controla el nivel de competencia y cuellos de botella por recursos limitados. |

### 2. Reglas de Prioridad Evaluadas (Heurísticas)
Cada vez que múltiples actividades están listas para iniciar y compiten por recursos insuficientes, el motor aplica una de las siguientes reglas de desempate:

| Regla | Nombre Completo | Criterio Matemático de Selección | Enfoque de Gestión |
| :--- | :--- | :--- | :--- |
| **FIFO** | *First-In, First-Out* | $\min (ES_{ij})$ — Menor tiempo de inicio temprano | Tradicional (orden de llegada) |
| **LIFO** | *Last-In, First-Out* | $\max (ES_{ij})$ — Mayor tiempo de inicio temprano | Tradicional (último en llegar) |
| **SPT** | *Shortest Processing Time* | $\min (d_{ij})$ — Menor duración de la actividad | Local (despacho rápido de tareas) |
| **MINSLK** | *Minimum Slack* | $\min (SLK_{ij})$ — Menor holgura libre de la tarea | Clásico CPM (urgencia de tarea) |
| **TWK-LST** | *Total Work Content + Least Slack* | $\max (TWK_i), \min (SLK_{ij})$ — Mayor carga total de trabajo del proyecto | **Sistémico (protege proyectos grandes)** |
| **MINWCS** | *Minimum Worst-Case Slack* | $\max (CP_i), \min (SLK_{ij})$ — Mayor duración crítica ideal del proyecto | **Portafolio (protege el plazo global)** |

### 3. Métricas de Desempeño Calculadas
Para capturar la tensión real entre los **Gerentes de Proyecto Individuales** y el **Gerente del Portafolio**, se miden dos indicadores porcentuales de retraso:

* **Retraso Promedio de Proyectos ($R_3$):** Mide la demora media de cada proyecto respecto a su ruta crítica sin restricciones ($CP_i$):
  $$R_3 = \frac{1}{L} \sum_{i=1}^{L} \max\left(0, \frac{C_i - CP_i}{CP_i}\right) \times 100$$
* **Retraso Global del Portafolio ($R_5$):** Mide la extensión total del portafolio completo respecto al proyecto más largo:
  $$R_5 = \max\left(0, \frac{\max_i(C_i) - \max_i(CP_i)}{\max_i(CP_i)}\right) \times 100$$

---

## 📊 Resultados Visuales y Análisis Empírico

### 1. Comparación Global: Gerente de Proyecto ($R_3$) vs. Gerente de Portafolio ($R_5$)
![Comparación Global](1_comparacion_global_R3_R5.png)
> **Hallazgo clave:** Las reglas locales (**FIFO**, **LIFO**, **SPT**) penalizan severamente tanto los proyectos individuales como el cierre del portafolio. **TWK-LST** logra el mejor equilibrio para reducir el retraso promedio por proyecto ($R_3$), mientras que **MINWCS** minimiza el retraso global del portafolio ($R_5$).

### 2. Impacto de la Escasez de Recursos ($MAUF$)
![Impacto Escasez](2_impacto_escasez_recursos.png)
> **Hallazgo clave:** Al pasar de escasez `BAJA` a `ALTA`, los retrasos crecen de forma no lineal en todas las reglas, pero las heurísticas basadas en carga de trabajo y ruta crítica (**TWK-LST** y **MINWCS**) amortiguan drásticamente la congestión.

### 3. Desempeño según Complejidad de la Red ($C$)
![Impacto Complejidad](3_impacto_complejidad_red.png)
> **Hallazgo clave:** En redes altamente secuenciales (`ALTA` complejidad), ignorar la estructura global del proyecto dispara las demoras en cascada.

### 4. Estabilidad y Variabilidad del Retraso en el Portafolio ($R_5$)
![Variabilidad R5](4_distribucion_variabilidad_R5.png)
> **Hallazgo clave:** Además de reducir el promedio, **MINWCS** y **TWK-LST** presentan rangos intercuartílicos más estrechos y predecibles, evitando escenarios extremos de incumplimiento.

---

## 📁 Estructura de Archivos del Repositorio
* `Untitled3.ipynb`: Cuaderno interactivo de Python con el generador estocástico de portafolios, el motor SGS paralelo, el diseño factorial de 1,200 corridas y el código de visualización.
* `dataset_completo_1200_corridas.csv`: Dataset crudo con el registro detallado de las 1,200 simulaciones por escenario y regla.
* `resumen_metricas_mrpa.xlsx`: Libro de Excel con las tablas resumen consolidadas de $R_3$ y $R_5$.
* `1_comparacion_global_R3_R5.png` a `4_distribucion_variabilidad_R5.png`: Visualizaciones en alta resolución (300 DPI).

---

## 💡 Conclusiones Principales
1. **Superioridad de reglas sistémicas:** Confirmando los hallazgos de Browning & Yassine (2010), reglas miopes como **SPT** o **FIFO** resultan ineficientes en entornos multiproyecto porque fragmentan los recursos entre tareas cortas sin proteger las rutas críticas.
2. **Alineación según el rol directivo:** Si la organización prioriza el cumplimiento individual de cada jefe de proyecto ($R_3$), la regla recomendada es **TWK-LST**; si la prioridad estratégica es la entrega puntual de todo el portafolio ($R_5$), **MINWCS** ofrece el mejor desempeño y estabilidad estadística.
