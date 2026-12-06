# Informe individual — Auditoría de mediciones de campo

**Autor/a:** [Micaela De bon]  
**Fecha:** [Diciembre 2026]  
**Versión de los datos:** `datos/datos.csv`

## 1. Problema de negocio

Evaluar la calidad de las medidas recolectadas por la estación científica, identificando cantidad de valores ausentes para garantizar la transparencia de los datos antes de su publicación. 

## 2. Unidad de observación y alcance

Cada registro del dataset representa un individuo (pingüino) medido en el archipiélago Palmer durante las campañas de 2007 a 2009. Se trata de medidas realizadas en determinados años en un lugar especifico por lo cual no permite estimar ni generalizar sobre estas especies.

## 3. Calidad de datos

CALIDAD DE LOS DATOS: 
La calidad general de los datos es buena pero se observan ausencia de datos en 5 de las 8 variables: -Sex: 11 valores ausentes (3,20%)
           -Bill, flipper y body mass 2 valores ausentes (0,58%) 

## 4. Clasificación NOIR

- Specie (Nominal)
- Island (Nominal) 
- Sex (Nominal) 
- Year (Intervalo) 
- Bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g (Razón)

- See Etapa 03 - Notebook_eda

## 5. EDA univariante

### Cualitativas

El análisis muestra que la especie Adelie predomina en el muestreo (44,19%). La Isla Biscoe concentra casi la mitad de las observaciones (48,84%). La distribución por sexo se encuentra equilibrada entre machos y hembras (ratio 1:1 entre observaciones válidas).

### Cuantitativas

- Masa corporal (body_mass_g): mediana de 4.050 g y una media de 4.201,75 g (std: 801,95 g). La presencia de la especie Gentoo, cuyos pesos máximos (hasta 6.300 g) elevan la media poblacional.
- Longitud de aleta (flipper_length_mm): Varía entre 172 mm y 231 mm, con una mediana de 197 mm y un IQR de 23 mm.
- Dimensiones del pico (bill_length_mm y bill_depth_mm): La longitud del pico tiene una media de 43,92 mm, mientras que la profundidad presenta una gran concentración en torno a los 17,15 mm (std: 1,97 mm).

## 6. Gráficos

Los graficos revelan que la especie Gentoo es significativamente más grande que Adelie y Chinstrap tanto en masa corporal como en longitud de aleta.

## 7. Hallazgos principales

**Hallazgo 1:** Calidad alta de datos, 344 de registros, con completitud del 100% en especie, isla y año. Solo 11 nulos en sexo (3,20%) y 2 en mediciones físicas (0,58%), conservados sin quitar
**Hallazgo 2:** Predominio de la especie Adelie y mayores muestras en Isla Biscoe  
**Hallazgo 3:** La especie Gentoo es ampliamente mas mayor que Adelie y Chinstrap

## 8. Recomendación y límites

**Recomendación prudente:** No se pueden utilizar estos datos como estimacion poblacional
**Limitaciones y datos que faltan:** Ausencia de datos ambientales, 11 registros ausentes de sexo

## 9. Control de versiones

- Finalizada la auditoría univariante completa (definición del problema, calidad, tabla NOIR, descriptivos, gráficos y conclusiones).
- **Siguiente iteración:** La próxima iteración buscaria cruzar variables para entender las causas (analisis bivariante): verificar si las diferencias de tamaño se deben a la especie, al sexo del animal o a la isla donde habitan.
