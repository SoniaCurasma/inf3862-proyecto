# Datos del proyecto: Presupuesto de la cena

Archivos utilizados:

| Fuente | Archivos | Origen |
|------------------------|------------------------|------------------------|
| Recetas (Food.com) | `recipes.parquet` (en `foodcom.rar`) | Canvas; Kaggle "Food.com - Recipes and Reviews" (CC0) |
| Reseñas (Food.com) | `reviews.parquet` (en `foodcom.rar`) | Canvas |
| Wearable | `dispositivos.csv`, `mediciones/AAAA-MM-DD/HH.jsonl.gz`, `sesiones.jsonl`, `comidas.csv`, `LEEME.md` | Canvas, archivo `wearable.rar` (datos sintéticos del curso) |

## Cómo ubicarlos:

Debe quedar así:

```         
datos/
  README.md
  foodcom/
    recipes.parquet
    reviews.parquet
  wearable/
    LEEME.md
    dispositivos.csv
    comidas.csv
    sesiones.jsonl
    mediciones/
      2007-12-16/05.jsonl.gz … 23.jsonl.gz   (el primer día empieza a las 05 UTC)
      …  (61 carpetas, una por día de recepción; 1.449 archivos)
```

## Volumen de referencia

| Archivo                      | Filas      | Tamaño                          |
|------------------------|------------------------|------------------------|
| recipes.parquet              | 522.517    | 179 MB                          |
| reviews.parquet              | 1.401.982  | 174 MB                          |
| mediciones/ (1.449 archivos) | 15.540.132 | 116 MB comprimido; 2,2 GB JSON |
| sesiones.jsonl               | 4.840      | 0,8 MB                          |
| comidas.csv                  | 22.106     | 1,0 MB                          |
| dispositivos.csv             | 315        | 20 KB                           |

## Muestra usada en la E2 y la E3

No hay que preparar archivos aparte: los notebooks `entregas/E2/src/pipeline_E2.ipynb` y `entregas/E3/src/pipeline_E3.ipynb` leen los datos completos ubicados como se indica arriba y **seleccionan la muestra ellos mismos**. Toman el 50 % de los usuarios (152 de 300; 162 relojes), estratificado por modelo de reloj y zona horaria, con sus 61 días completos. La selección es reproducible: dentro de cada estrato se ordena por `md5(AuthorId)`. Para usar todos los usuarios, cambiar `FRACCION_MUESTRA = 1.0` en la celda de parámetros.

## Lakehouse generado por la E2 y la E3

Al ejecutarse, el pipeline crea `datos/lake/` (≈1,4 GB, no se sube al repositorio):

```
datos/lake/
  bronce/   mediciones/fecha_recepcion=AAAA-MM-DD/HH.jsonl.gz; app/; catalogo/   (copia del crudo)
  plata/    mediciones/fecha_local=AAAA-MM-DD/parte_0.parquet; sesiones, comidas, comidas_cuarentena, recetas, resenas, dispositivos (.parquet)
  oro/      fct_balance_diario/mes=AAAA-MM/; fct_comida/mes=AAAA-MM/; dim_usuario, dim_fecha, dim_receta, dim_actividad (.parquet)
            ml_gasto_18h.parquet (tabla de modelamiento, E3); snapshots/ml_gasto_18h_v1/ (versión inmutable del dataset, E3)
  tmp_duckdb/   (archivos temporales de DuckDB cuando una consulta no cabe en la RAM; E3)
  comparacion/mediciones.csv   (solo para la medición CSV vs. Parquet de la sección 5.3 del Enunciado; ≈0,8 GB)
```

Se puede borrar `datos/lake/` en cualquier momento: el notebook lo reconstruye completo.
