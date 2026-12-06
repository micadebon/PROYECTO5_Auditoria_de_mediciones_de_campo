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

[Incluye o referencia los gráficos del notebook y escribe una lectura de cada uno.]

## 7. Hallazgos principales

**Hallazgo 1:** [completar]  
**Hallazgo 2:** [completar]  
**Hallazgo 3:** [opcional]

## 8. Recomendación y límites

**Recomendación prudente:** [completar]  
**Limitaciones y datos que faltan:** [completar]

## 9. Control de versiones

[Resume brevemente qué avances has registrado y qué cambiarías en la siguiente iteración.]
