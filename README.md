# 📊 Proyecto de Regresión: Predicción de Gastos Médicos

Modelo predictivo en **R** para estimar los gastos médicos de los asegurados de una compañía de seguros, a partir de variables como la edad, el sexo, el IMC, el número de hijos, si es fumador y la región.

- **Autor:** Brahim Er-Rahmaouy
- **Lenguaje:** R

---

## 📌 Objetivo

Desarrollar y comparar distintos modelos de regresión para identificar cuál explica mejor los gastos médicos de los asegurados, siguiendo estos pasos:

1. Importar el dataset y analizar su estructura.
2. Analizar estadísticamente los atributos (resumen, normalidad, outliers).
3. Visualizar la distribución de `gastos` (histograma, boxplot).
4. Calcular la matriz de correlación.
5. Visualizar las relaciones entre atributos (`plot`, `pairs`).
6. Construir un modelo lineal simple (`m1`).
7. Construir un modelo polinómico (`m2`) y un modelo lineal generalizado (`m3`).
8. Comparar los modelos con `anova`.

---

## 🗂️ Dataset

Archivo: `riesgos.csv` — **1338 observaciones y 7 variables**.

| Variable  | Tipo       | Descripción                                   |
|-----------|------------|-----------------------------------------------|
| `edad`    | Entero     | Edad del asegurado (18–64 años)               |
| `sexo`    | Categórica | `hombre` / `mujer`                            |
| `bmi`     | Numérica   | Índice de masa corporal (15.96–53.13)         |
| `hijos`   | Entero     | Número de hijos (0–5)                         |
| `fumador` | Categórica | `si` / `no`                                   |
| `region`  | Categórica | Andalucía, Cataluña, Madrid, Murcia           |
| `gastos`  | Numérica   | Gastos médicos (variable objetivo)            |

---

## ⚙️ Requisitos

- [R](https://cran.r-project.org/) (≥ 4.0)
- [RStudio](https://posit.co/download/rstudio-desktop/) (opcional)
- Paquetes:

```r
install.packages(c("readr", "ggplot2"))
```

---

## ▶️ Cómo ejecutar

1. Clona el repositorio:

   ```bash
   git clone https://github.com/ERRAHMAOUY/Proyecto-De-Regresion.git
   cd Proyecto-De-Regresion
   ```

2. Abre el script en R/RStudio y carga el dataset con una **ruta relativa** (en el informe original se usa una ruta absoluta de Windows que solo funciona en el equipo del autor):

   ```r
   library(readr)
   riesgos <- read.csv("datasets/riesgos.csv")
   ```

3. Ejecuta el script completo.

---

## 🔍 Metodología y resultados

### Análisis exploratorio

- **No normalidad:** el test de Shapiro-Wilk sobre `gastos` da W = 0.81469 y p-value < 2.2e-16, por lo que se rechaza la normalidad.
- **Distribución sesgada a la derecha:** la mayoría de los gastos se concentran entre 0 y 20 000, y el boxplot muestra numerosos *outliers* por encima de ~35 000.
- **Correlaciones con `gastos`:**

| Variable | Correlación |
|----------|-------------|
| `edad`   | 0.299       |
| `bmi`    | 0.198       |
| `hijos`  | 0.068       |

La edad y el IMC son las variables numéricas más relacionadas con los gastos; el número de hijos apenas influye.

### Modelos construidos

| Modelo | Fórmula | Tipo | Resultado principal |
|--------|---------|------|---------------------|
| `m1` | `gastos ~ edad` | Regresión lineal | R² = 0.0894 (R² ajustado 0.0887) |
| `m2` | `gastos ~ edad + I(edad^2)` | Polinómico (grado 2) | R² = 0.0906; el término cuadrático **no** es significativo (p = 0.187) |
| `m3` | `gastos ~ .` | GLM (gaussiano), todas las variables | AIC = 27116; desviancia residual 4.884e10 frente a 1.9607e11 de la nula |

### Variables significativas en `m3`

- **`fumadorsi`** (+23 848): es el factor con mayor impacto en los gastos.
- **`edad`** (+257 por año), **`bmi`** (+339 por unidad) y **`hijos`** (+475 por hijo): efectos positivos y significativos.
- **`region`:** solo Cataluña es significativa (p = 0.045) respecto a la región de referencia.
- **`sexo`:** no es significativo (p = 0.693).

### Comparación con ANOVA

`anova(m1, m2, m3)` muestra que `m3` reduce drásticamente la suma de cuadrados residual (de 1.78e11 a 4.88e10) con una mejora altamente significativa (F = 587.19, p < 2e-16).

---

## ✅ Conclusiones

- Un modelo basado solo en la edad (`m1`) o con un término polinómico (`m2`) explica menos del 10 % de la variabilidad de los gastos.
- **`m3` es el mejor modelo**, ya que incorpora múltiples factores relevantes, en especial el hábito de **fumar**, la **edad** y el **IMC**.
- Los gastos presentan una distribución asimétrica con muchos valores atípicos, lo que sugiere probar en futuros trabajos transformaciones (p. ej., logaritmo de `gastos`), interacciones (p. ej., `fumador × bmi`) o familias de distribución distintas (Gamma).

---

## 👤 Autor

**Brahim Er-Rahmaouy** — [@ERRAHMAOUY](https://github.com/ERRAHMAOUY)
