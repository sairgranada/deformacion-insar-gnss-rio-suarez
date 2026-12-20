# Deformación superficial, cuenca media y baja del río Suárez

Trabajo de grado de Mariana Paredes Galindo y Sair Granada Garzón, Geología UIS, 2026.

## Notebooks

Se corren en orden:

1. `01_procesamiento_insar`: imágenes Sentinel-1 (HyP3) y MintPy.
2. `02_procesamiento_gnss`: estaciones GNSS.
3. `03_integracion_gnss_insar`: comparación GNSS e InSAR.

## Carpetas

- `01_datos`: datos de entrada.
- `03_resultados`: velocidades y tablas.

Los productos de HyP3 y MintPy pesan mucho y no se suben; el notebook 1 los vuelve a generar.

## Entorno

OpenSARLab, Python 3 y `requirements.txt`. MintPy va en un entorno conda aparte. ERA5 pide el archivo `~/.cdsapirc`.
