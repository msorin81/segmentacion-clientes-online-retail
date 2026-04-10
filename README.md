---

## 🤖 Modelos Aplicados

### 1. DBSCAN *(Density-Based Spatial Clustering)*
- Parámetros: `eps=0.5`, `min_samples=5`
- Utilizado para **detectar y aislar outliers** (mayoristas con comportamiento atípico)
- ~14% de clientes clasificados como ruido (Cluster -1)
- Cluster principal (0): comportamiento típico del segmento minorista

### 2. K-Means
- Selección de K mediante **Método del Codo** y **Silhouette Score**
- K óptimo elegido: **K=4** (equilibrio entre calidad e interpretabilidad)
- Aplicado sobre datos sin outliers (filtrado con DBSCAN)

---

## 📊 Resultados — Perfiles de Segmentos

| Cluster | Perfil | Recency | Frecuencia | Gasto | Estrategia Sugerida |
|---------|--------|---------|------------|-------|---------------------|
| **0** | 🏆 Alto valor — Activos | Bajo | Alta | Alto | Fidelización y retención |
| **1** | 😴 Inactivos — En riesgo | Alto | Baja | Bajo | Campaña de reactivación |
| **2** | 🔄 Ocasionales activos | Medio | Media | Medio | Up-selling / cross-selling |
| **3** | 🌱 Potencial de crecimiento | Medio | Media | Medio-alto | Programas de lealtad |

---

## 📈 Visualizaciones incluidas

- Distribución de clientes por cluster
- Frecuencia de compras por cluster (boxplot)
- Gasto total por cluster (boxplot)
- Recency por cluster (boxplot)
- Recency vs Frecuencia (scatter segmentado)
- Frecuencia vs Gasto (scatter segmentado)
- **Heatmap de perfil promedio por cluster**
- Variedad de productos por cluster
- Participación geográfica por cluster (Top 10 países)

---

## 🛠️ Stack Tecnológico

```python
pandas          # Manipulación y transformación de datos
numpy           # Cálculos numéricos y transformaciones (log1p)
scikit-learn    # DBSCAN, K-Means, StandardScaler, Silhouette Score
matplotlib      # Visualizaciones base
seaborn         # Visualizaciones estadísticas
ucimlrepo       # Carga directa del dataset desde UCI
```

---

## 🚀 Cómo ejecutar el proyecto

```bash
# 1. Clonar el repositorio
git clone https://github.com/msorin81/segmentacion-clientes-online-retail.git
cd segmentacion-clientes-online-retail

# 2. Instalar dependencias
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo

# 3. Abrir el notebook
jupyter notebook "Técnicas_No_Supervisadas_Online_Retail.ipynb"
```

> **Nota:** El dataset se descarga automáticamente mediante `ucimlrepo`. No es necesario descargar archivos adicionales.

---

## 📁 Estructura del repositorio
