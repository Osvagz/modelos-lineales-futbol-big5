# Predicción del Rendimiento Ofensivo (G+A) en las 5 Grandes Ligas Europeas (2023–2024)

![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![RMarkdown](https://img.shields.io/badge/RMarkdown-LaTeX-75AADB?style=flat)
![Modelos Lineales](https://img.shields.io/badge/Regresi%C3%B3n-Cl%C3%A1sica%20%26%20Robusta-1565C0?style=flat)
![Proyecto Individual](https://img.shields.io/badge/Autor%C3%ADa-Individual-2E7D32?style=flat)

Estudio estadístico aplicado al **Sports Analytics** que modela la producción ofensiva (**Goles + Asistencias por 90 minutos**, `G+A/90`) de atacantes de las cinco grandes ligas del fútbol europeo (temporada 2023–2024), integrando detección multivariada de valores atípicos, selección de variables, modelos penalizados y **regresión robusta**.

---

## Enfoque estadístico

1. **EDA univariado, bivariado y multivariado:** Exploración de métricas de producción y calidad de ocasiones (`npxG/90`, asistencias esperadas, volumen de minutos y liga).
2. **Detección rigurosa de valores atípicos:**
   - Univariados (regla de Tukey y z-scores).
   - Bivariados (residuos estudentizados pareados).
   - Multivariados (**Distancia de Mahalanobis** con Q–Q plot $\chi^2$ y proyección **PCA**).
3. **Modelamiento y selección:** Comparación entre Modelo Lineal Múltiple base, métodos de selección de variables, modelos penalizados y **Regresión Robusta** (Estimación-M de Huber / `robustbase`) para mitigar la influencia de jugadores de élite extremos sin distorsionar la escala original mediante transformaciones artificiales.
4. **Diagnóstico de supuestos e influencia:** Evaluación de linealidad (Test de Wald), independencia (Durbin–Watson), multicolinealidad (VIF), simetría residual, *leverage* (*hat values*) y Distancia de Cook robusta.

---

## Hallazgos clave

- **Convergencia hacia la calidad de ocasiones:** La relación entre ocasiones sin penales (`npxG`) y la producción real de goles es prácticamente 1 a 1 ($\beta \approx 0.96$) en el jugador profesional promedio, confirmando que las rachas extremas de definición tienden a revertirse.
- **Sin barreras estructurales por liga:** Al controlar por la calidad individual y atenuar el sesgo de atípicos mediante estimación robusta, las diferencias entre ligas desaparecen como factor determinante.
- **Desempeño e independencia:** El modelo robusto explica cerca del **59% de la varianza** (Pseudo-$R^2$) con ausencia de autocorrelación residual (**Durbin–Watson = 1.987**, $p = 0.696$).

---

## Estructura del repositorio

```text
modelos-lineales-futbol-big5/
├── analisis_ofensivo_big5.Rmd            # Informe reproducible en RMarkdown + LaTeX
├── Informe_Rendimiento_Ofensivo_Big5.pdf # Informe técnico compilado (43 páginas)
├── data/
│   └── big_5_players_stats_2023_2024.csv # Base de estadísticas Big 5 (2023–2024)
└── assets/
    └── Escudo_IESpng.png                 # Recurso gráfico para portada LaTeX
```

---

## Cómo reproducir

Requisitos: **R**, **RMarkdown** y **LaTeX (XeLaTeX)**.

```r
# Compilar el informe reproducible desde la raíz del repositorio
rmarkdown::render("analisis_ofensivo_big5.Rmd")
```

---

## Autoría

- **Osvaldo González** *(trabajo individual)*
- **Asignatura:** Modelos Lineales (IES-323) · Ingeniería en Estadística, Universidad Católica del Maule (UCM).
- **Docente:** Dr. José Zúñiga Núñez.
