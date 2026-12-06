# ¿Se puede distinguir la especie de un halcón por su ala, peso, pico y garra?

**Clustering no supervisado de una muestra de halcones — Iowa, migración 1992-2003**

> Si encuentras una rapaz y no sabes de qué especie es, ¿bastaría con medirle el ala, pesarla y medirle el pico y la garra para saberlo?
>
> Este proyecto lo comprueba sin usar la especie como ayuda: agrupa las aves solo por sus medidas y después compara los grupos con la especie real.

**Autor:** Ángel Soto García  
**Fecha:** 2026-12-06  
**Datos:** `Hawks` del paquete `Stat2Data` (R) — rapaces capturadas para anillamiento en Iowa, agosto-noviembre, 1992-2003.

---

## 1. Pregunta

¿Encuentran los algoritmos de clustering, sin conocer la especie, grupos que coincidan con las tres especies?

Que un clustering falle no demuestra que las especies no se puedan distinguir, solo que los grupos que encuentra no las reproducen.

## 2. Datos

**Muestra total: 908 halcones**

| Especie | Código | n original | Qué es |
| :--- | :--- | :--- | :--- |
| Ratonero de cola roja | RT - Red-tailed hawk | 577 | La más grande y variable |
| Gavilán americano | SS - Sharp-shinned hawk | 261 | El más pequeño y homogéneo |
| Gavilán de Cooper | CH - Cooper's hawk | 70 | Tamaño intermedio, el más difícil |

La muestra **no es aleatoria** y no está equilibrada por especie ni por edad (684 inmaduros vs 224 adultos). Los resultados describen estas aves, no deben generalizarse sin cautela a todas las rapaces de Iowa.

### Variables de estudio (4)

| Variable | Qué mide | Unidad |
| :--- | :--- | :--- |
| `Wing` | Longitud del ala | mm |
| `Weight` | Peso | g |
| `Culmen` | Longitud del pico | mm |
| `Hallux` | Longitud de la garra | mm |

La especie (`Species`) **no se usa para agrupar**. Solo se usa después para evaluar si los grupos coinciden con ella. `Age` y `Sex` se usan solo para interpretar, no para agrupar.

Otras variables del dataset (`Tail`, `Tarsus`, `Crop`, `WingPitFat`, `KeelFat`, `Month`, `Day`, `Year`, `CaptureTime`, etc.) no se usan en este análisis.

## 3. Limpieza y preparación

1.  **Nulos en las 4 variables de estudio:** muy bajos.
    - `Wing` 0,11 %, `Hallux` 0,66 %, `Culmen` 0,77 %, `Weight` 1,10 %
    - Solo 17 aves (1,87 %) tenían algún nulo en estas variables: 1 CH, 10 RT, 6 SS.
2.  **Test de Little (MCAR):** `D² = 9,17`, `df = 15`, `p = 0,868` → no se rechaza que los nulos sean completamente aleatorios. Se imputan con la mediana.
3.  **Campos con >30 % de nulos descartados:** `Sex` 63,44 % (codificado como `""`), `ReleaseTime` 92,84 %, `Tarsus` 91,74 %, `WingPitFat` 91,52 %, `Crop` 37,78 %, `KeelFat` 37,56 %, `StandardTail` 37,11 %. Imputarlos sería inventar demasiada información.
4.  **Atípicos (Tukey, 1,5 × RIC):** solo `Hallux` tenía 7 atípicos, con valores de hasta 341,4 mm (imposibles biológicamente, error de medida/transcripción). Se eliminan esas 7 filas: 3 RT y 4 SS.
5.  **Dataset final para clustering: 901 aves** (908 - 7 atípicos).
6.  **Estandarización:** puntuaciones z (media 0, desviación típica 1) en las 4 variables. Sin estandarizar, el peso (g) dominaría por escala frente al pico (mm).

## 4. Métodos comparados

Todos sobre los datos estandarizados. Criterios: silueta media, índice de Calinski-Harabasz, codo (WSS), dendrograma y pureza respecto a la especie real.

| Método | Configuración probada | Resultado clave |
| :--- | :--- | :--- |
| **K-Means** | k = 2 a 10, 25 repeticiones | **k=3, silueta 0,707**, explica el 91,1 % de la variabilidad |
| **PAM (k-medoides)** | k = 2 a 10 | Similar a K-Means, más robusto a atípicos, pero no lo supera |
| **Jerárquico Ward** | Ward.D2, corte en 2-10 grupos | Confirma la estructura en 2-3 grupos grandes |
| **DBSCAN** | eps 0,1-0,5, minPts 5 | eps=0,5: 3 grupos, 4,3 % ruido, **silueta sin ruido 0,737** |
| **OPTICS** | xi 0,03-0,15 | xi=0,09: 9 grupos, silueta 0,647, sin ruido |
| **Mezclas Gaussianas (GMM)** | mclust, 1-9 componentes | Tiende a sobredividir, no mejora la interpretación |

> K-Means es el mejor compromiso: simple, 100 % de aves asignadas, alta silueta y grupos interpretables. DBSCAN tiene silueta ligeramente mayor, pero se calcula sin las aves más difíciles (las que marca como ruido).

## 5. Resultados principales

### K-Means con k = 3 — casi recupera las especies

| Grupo K-Means | n | % | Pureza | Silueta | Perfil medio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Grupo SS | 253 | 28,1 % | 99,6 % SS | 0,74 | Ala  ~200 mm, Peso ~170 g, Pico ~12 mm, Garra ~14 mm |
| Grupo RT | 575 | 63,8 % | 99,3 % RT | 0,72 | Ala ~385 mm, Peso ~1097 g, Pico ~27 mm, Garra ~31 mm |
| Grupo CH | 73 | 8,1 % | Mayoría CH | ~0,65 | Intermedio, entre SS y RT |

- **SS es el grupo más homogéneo** (silueta 0,74): ave ágil, especializada en cazar pájaros pequeños.
- **RT es el más grande y el más variable**, pero sigue siendo separable.
- Con 2 grupos, la silueta es aún mayor (0,75-0,78): se separa RT de SS+CH. Con 3 grupos baja solo a 0,70-0,71, y esa división es la biológicamente interesante.

### El hallazgo que no se ve con k=3: el Cooper tiene dos tamaños

Al forzar más grupos (k=9 / OPTICS), el Cooper no se queda como un grupo único:

- Un grupo ligero: **~334 g**, ala ~230 mm, pico ~16 mm, garra ~20 mm (n=31)
- Un grupo grande: **~493 g**, ala ~259 mm, pico ~19 mm, garra ~24 mm (n=24)

La diferencia se repite en ala, pico y garra, así que no es solo que unas aves estén más alimentadas. **Probablemente refleje la diferencia entre machos y hembras**, aunque hay que confirmarlo con el sexo registrado (que tiene 63 % de nulos).

Esto cambia cómo usar las referencias: **no hay un único gavilán de Cooper "medio"**.

### Aves intermedias

Hay pocas aves en la frontera entre grupos. Las que caen entre CH y RT o entre SS y CH son las que más riesgo tienen de identificarse mal en campo si solo se usan estas 4 medidas.

## 6. Cómo reproducir

### Requisitos

- R (≥ 4.0)
- RStudio / Quarto
- Paquetes: `tidyverse`, `Stat2Data`, `cluster`, `factoextra`, `dbscan`, `mclust`, `naniar`, `ggplot2`

```r
install.packages(c("tidyverse", "Stat2Data", "cluster", "factoextra", "dbscan", "mclust", "naniar"))
```

### Ejecutar

```bash
# 1. Clona el repo
git clone https://github.com/<tu-usuario>/clustering-halcones.git
cd clustering-halcones

# 2. Abre el cuaderno en RStudio
# Cuaderno_de_Análisis.Rmd / .qmd

# 3. Renderiza
quarto render Cuaderno_de_Análisis.qmd
# o en RStudio: Knit
```

El cuaderno está pensado para leerse de principio a fin: cada gráfico tiene su explicación y cada decisión (imputar, eliminar atípicos, estandarizar, elegir k) está justificada.

## 7. Estructura del repo (sugerida)

```
clustering-halcones/
├── README.md
├── Cuaderno_de_Análisis.qmd      # Cuaderno completo (36 págs.)
├── Cuaderno_de_Análisis.pdf      # Versión renderizada
├── data/
│   └── hawks.csv                 # Hawks de Stat2Data (si lo exportas)
├── R/
│   └── 01_limpieza.R
│   └── 02_clustering.R
└── figuras/
    ├── pca.png
    ├── kmeans_k3.png
    └── dbscan.png
```

## 8. Limitaciones

- Muestra de migración en Iowa, no aleatoria. No generalizar a toda la población.
- `Sex` con 63 % de nulos: no se pudo confirmar la hipótesis de dimorfismo sexual en CH con estos datos.
- Solo 70 CH originales: el grupo intermedio es el más inestable.
- 4 medidas morfológicas no bastan para una identificación perfecta en campo; en la práctica se combinan con plumaje, comportamiento y localización.

## 9. Qué demuestra este proyecto

- Limpieza reproducible con justificación estadística (test de Little, Tukey).
- Comparación honesta de 6 métodos de clustering, no solo K-Means.
- Interpretación biológica, no solo métricas: pureza, perfiles medios y aves intermedias.
- Un resultado utilizable en campo: el Cooper tiene dos tamaños, no uno.

---

**Fuente de datos:** `Stat2Data::Hawks` — Cannon et al.  
**Licencia:** Uso académico / divulgativo. Cita la fuente original si reutilizas los datos.
