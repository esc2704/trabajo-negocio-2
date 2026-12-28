<!-- LOGO -->
<h1>
<p align="center">
  <img src="assets/logo.svg" alt="Logo" width="220">
  <br>Anomalías en Spotify
</h1>
  <p align="center">
    ¿Las canciones raras son menos populares? 
    <br />
    Detección de anomalías sobre ~84.000 canciones de Spotify.
    <br />
    <a href="#el-dataset">Dataset</a>
    ·
    <a href="#variables">Variables</a>
    ·
    <a href="#resultados">Resultados</a>
    ·
    <a href="#cómo-ejecutarlo">Ejecutar</a>
  </p>
</p>


## Sobre el proyecto

La idea de este proyecto es buscar canciones con características
musicales atípicas usando **Isolation Forest** y **Local Outlier Factor**, sin mirar la popularidad,
y después comprobamos si esas canciones son más o menos populares que el resto.

| Fase | Cuaderno | Qué hace |
| :--: | -------- | -------- |
| 1 | [`Fase_1_Preparacion_Exploracion_Spotify.ipynb`](Fase_1_Preparacion_Exploracion_Spotify.ipynb) | Limpieza, consolidación por canción y exploración |
| 2 | [`Fase_2_Deteccion_Anomalias_Spotify.ipynb`](Fase_2_Deteccion_Anomalias_Spotify.ipynb) | Detección de anomalías y relación con la popularidad |

## El dataset

[**Spotify Tracks Dataset**](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
(Maharshi Pandya, Kaggle): ~114.000 registros de 114 géneros con metadatos y características de audio (supuestamente calculadas por Spotify).

Tras eliminar registros corruptos y géneros no representativos, y unir los duplicados de una misma
pista en varios géneros, quedan **84.168 canciones únicas**. La popularidad (0–100) se reserva para el
final. Se considera *alta popularidad* el percentil 90.

<p align="center">
  <img src="assets/popularidad.png" alt="Distribución de la popularidad" width="70%">
</p>

## Variables

El detector usa 12 características: `duration_ms` (en log), `danceability`, `energy`, `loudness`,
`tempo`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `explicit` y `mode`.

<p align="center">
  <img src="assets/variables_continuas.png" alt="Distribuciones de las variables continuas" width="90%">
  <img src="assets/variables_binarias.png" alt="Variables binarias" width="90%">
</p>

## Resultados

Se marca como atípico el **10 %** de canciones con mayor consenso entre los dos detectores (8.418 canciones).

| | Atípicas | Normales |
| --- | :---: | :---: |
| Popularidad mediana | **25,5** | **34** |
| % con alta popularidad | 7,85 % | 10,43 % |

- Las canciones atípicas tienen **8,5 puntos menos** de popularidad mediana (Mann–Whitney, p ≈ 10⁻⁶⁸), aunque el efecto es pequeño (r = −0,12).
- Cuanto más rara es una canción, menos popular: la popularidad mediana cae de 38 a 25,5 entre el decil menos y el más raro.
- Ese efecto **desaparece al medir la rareza dentro de cada género**: la diferencia se explica sobre todo por el género, no por la rareza en sí.
- Las atípicas son más instrumentales, acústicas y habladas, y menos enérgicas, bailables y alegres.

<p align="center">
  <img src="assets/popularidad_grupo.png" alt="Popularidad por grupo y rareza frente a popularidad" width="90%">
  <img src="assets/deciles.png" alt="Popularidad por decil de rareza" width="90%">
  <img src="assets/perfil_atipicas.png" alt="Perfil de las canciones atípicas" width="70%">
</p>

## Cómo ejecutarlo

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Ejecuta primero la Fase 1 (descarga el CSV o lo lee de `data/dataset_raw.csv`) y después la Fase 2.
Los resultados se guardan en `data/dataset_scored.csv` y `data/canciones_anomalas.csv`.
