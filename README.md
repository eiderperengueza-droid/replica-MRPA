# replica-MRPA
Réplica computacional en Python, datasets y análisis comparativo del modelo de Programación Multiproyecto con Recursos Limitados (RCMPSP) basado en Browning &amp; Yassine (2010).
# Réplica Computacional: Programación Multiproyecto con Recursos Limitados (RCMPSP)

Este repositorio contiene los datasets generados, el análisis visual y la réplica computacional en Python del modelo de programación multiproyecto propuesto por **Browning & Yassine (2010)**.

## 📄 Artículo de Referencia
* **Título:** *Resource-constrained multi-project scheduling: Priority rule performance revisited*
* **Autores:** Tyson R. Browning y Ali A. Yassine (2010)
* **Revista:** *International Journal of Production Economics*, 126(2), 212–228.
* **DOI:** `10.1016/j.ijpe.2010.03.009`

## 📁 Estructura del Repositorio
* `Untitled3.ipynb`: Código fuente en Python (Google Colab) con el generador de portafolios, el motor SGS en paralelo y las 6 reglas de prioridad.
* `dataset_completo_1200_corridas.csv`: Base de datos con las 1,200 ejecuciones detalladas por complejidad y escasez de recursos.
* `resumen_metricas_mrpa.xlsx`: Tabla resumen en Excel con los promedios de retraso $R_3$ y $R_5$.
* `1_comparacion_global_R3_R5.png` a `4_distribucion_variabilidad_R5.png`: Gráficas comparativas de rendimiento.

## ⚙️ Metodología y Reglas Evaluadas
Se simuló un experimento factorial de **200 portafolios** (3 proyectos concurrentes por portafolio con recursos renovables limitados) combinando niveles bajos y altos de complejidad de red ($C$) y contención de recursos ($MAUF$), evaluados bajo **6 reglas de prioridad**:
1. **FIFO (FCFS):** Primero en llegar, primero en ser atendido.
2. **LIFO (LCFS):** Último en llegar, primero en ser atendido.
3. **SPT (SOF):** Tiempo de procesamiento más corto primero.
4. **MINSLK:** Holgura mínima primero.
5. **TWK-LST:** Contenido total de trabajo y menor holgura (óptima para proyectos individuales $R_3$).
6. **MINWCS:** Protección del proyecto más extenso / peor margen (óptima para el portafolio global $R_5$).

## 📊 Resultados Visuales de la Réplica

### 1. Comparación Global: Gerente de Proyecto ($R_3$) vs. Gerente de Portafolio ($R_5$)
![Comparación Global](1_comparacion_global_R3_R5.png)

### 2. Impacto de la Escasez de Recursos ($MAUF$)
![Impacto Escasez](2_impacto_escasez_recursos.png)

### 3. Desempeño según Complejidad de la Red ($C$)
![Impacto Complejidad](3_impacto_complejidad_red.png)

### 4. Estabilidad y Variabilidad del Retraso en el Portafolio ($R_5$)
![Variabilidad R5](4_distribucion_variabilidad_R5.png)

## 💡 Conclusiones Principales
Los resultados replican las conclusiones empíricas de Browning & Yassine (2010): reglas tradicionales como **FIFO**, **LIFO** y **SPT** generan altos porcentajes de retraso al ignorar las dependencias críticas del portafolio. Por el contrario, **TWK-LST** y **MINWCS** reducen significativamente las demoras al priorizar la carga global de trabajo y los proyectos de mayor duración.
