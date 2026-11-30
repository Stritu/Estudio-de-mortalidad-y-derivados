<!-- ============================================================================
     README DEL REPO → Stritu/Estudio-de-mortalidad-y-derivados/README.md
     Mejora del original: badge corregido, capturas y tabla de tecnologías.
     Las capturas son marcadores: crea docs/ y súbelas para que se vean.
     ============================================================================ -->

# Análisis de defunciones — España y Europa

[![tests](https://github.com/Stritu/Estudio-de-mortalidad-y-derivados/actions/workflows/tests.yml/badge.svg)](https://github.com/Stritu/Estudio-de-mortalidad-y-derivados/actions)

**App Shiny de mortalidad con datos del INE y Eurostat**: 52 provincias × 13 capítulos de causa × 5 años (2018–2022), exceso 2009–2024 y comparación con 35 países europeos.

> 🚀 **[Probar la app en vivo](https://stritu.shinyapps.io/mortalidad-provincias/)** · 📄 [Materiales y publicaciones en OSF](https://osf.io/vnbxk/overview)

<!-- Captura principal: sustituye por tu PNG real
![Vista general de la app](docs/preview.png)
-->

## Qué incluye

- **Resumen general**: portada con hero, titulares calculados y accesos directos.
- **Causas de defunción**: mapa provincial, estacionalidad, evolución, comparador de provincias y de CCAA, APVP, tasas estandarizadas (ESP-2013), edad y mes, mortalidad evitable, desigualdad territorial (Gini), alertas de atípicos e informes Excel por territorio.
- **Métricas demográficas**: pirámide, envejecimiento, brecha de género, esperanza de vida.
- **Europa**: mapa, comparador de países, comparación estadística y modelo de efectos fijos con errores cluster por país.
- **Determinantes**: renta, médicos e índice sintético por CCAA.
- **Regresiones**: entre causas con supuestos, Moran y matriz de validez.
- **Exceso de mortalidad**: P-score vs. media 2015–2019, anual y mensual.
- **Multivariante**: PCA + k-means con codo, silueta y perfiles.

<!-- Capturas adicionales (opcional):
| Causas de defunción | Comparación Europa |
| --- | --- |
| ![Mapa de causas](docs/causas.png) | ![Mapa de Europa](docs/europa.png) |
-->

## Tecnologías

| Capa | Herramientas |
| --- | --- |
| Lenguaje | R ≥ 4.5 |
| App | Shiny, bslib, bsicons, DT, htmltools |
| Visualización | plotly, leaflet, mapSpain, sf, rnaturalearth |
| Datos | data.table, dplyr, tidyr, tibble, stringi, stringr |
| Modelos | cluster, spdep, lmtest |
| Exportación | writexl |

## Estructura

- `app.R`: entrada (171 líneas).
- `R/global.R`: datos, cachés en `cache/*.rds` y utilidades.
- `R/ui_*` / `R/server_*`: una pestaña por fichero.
- Arranque ~4 s en caliente gracias a las cachés en disco.

## Ejecutar en local

```r
# R ≥ 4.5, trabajar desde la carpeta del proyecto
install.packages("shiny")  # o instalar los Imports de DESCRIPTION
shiny::runApp()
```

Los CSV de origen van en la raíz (`causas_defunciones.csv`, `europa.csv`, …). La
primera ejecución genera `cache/`.

> `funciones.csv` (70 MB) y `defunciones_edad_provincia.csv` (146 MB) superan el
> límite de GitHub y no viajan en el repo: la app arranca igualmente desde
> `cache/*.rds` (incluidos). Solo hacen falta si quieres regenerar las cachés
> desde cero (fuente: INE).

## Métodos

Tasas ponderadas por población; ESP-2013 para estandarizar; Gini ponderado;
z-scores temporales (|z| ≥ 2) y transversales (|z| ≥ 2,5); k-means con semilla
fija; efectos fijos con SE robustas clusterizadas (Arellano). Sin límite <75 en
mortalidad evitable (los ficheros no traen edad): aproximación por capítulos
documentada en la app.

## Tests

```sh
Rscript tests/run.R
```

19 comprobaciones (grano de datos, KPIs 2022, Gini, modelos) sin dependencias
extra. También corren en CI con GitHub Actions.

## Licencia

MIT — ver `DESCRIPTION`.
