# Depuración y validación — Online Retail II (UCI)

## Objetivo. 
Limpieza y control de calidad de datos minoristas:
asignación del tipo de dato dentro de las columnas, detección de nulos/duplicados, identificación de
cancelaciones (facturas que comienzan con `C`) y devoluciones (`Quantity < 0`), por último
generación de un informe antes/después.

## Implementación en el documento
- Carga de datos y unificación del dataset original (UCI)
    Cargas el Excel con dos hojas (2009–2010 y 2010–2011) y las concat en un solo DataFrame.
- Tipado y coerción de campos clave
    Conviertes InvoiceDate a datetime y Quantity/Price a numérico con errors="coerce".
- Estandarización de texto y limpieza básica
    Invoice, Country, Description → strip/upper para evitar falsos duplicados y valores “sucios”.
- Condiciones de calidad de dato/negocio
    is_cancellation: facturas que empiezan por “C” (notas de crédito).
    is_return: cantidades < 0 es decir que sean negativas.
- Detección y eliminación de duplicados
    - Duplicado exacto (df.duplicated) y
    - Duplicado por clave de negocio (Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country) 
        manteniendo el primer registro.
- Filtrado de “ventas válidas”
    Excluyes cancelaciones/devoluciones y registros con Quantity/Price ≤ 0.
- Informe antes/después
  Calculo de métricas base (filas, nulos, duplicados, nº de cancelaciones/devoluciones) y
  generas un informe before/after.
  
## Dataset
- **Fuente:** Online Retail II — UCI Machine Learning Repository
- **Periodo:** 2009–2011 (dos hojas en el Excel original)
- **Nota:** No subo el `.xlsx` original ni CSV son mayores a 100 MB; los outputs se publican **comprimidos** (`.csv.zip`).

## Estructura
```
online-retail-cleaning/
├─ 01_load_and_check.ipynb # Notebook principal (pandas)
├─ .gitignore
├─ outputs/
│ ├─ cleaned_all.csv.zip # Histórico sin duplicados exactos + condiciones
│ ├─ cleaned_sales_only.csv.zip # Solo ventas válidas (sin cancel., qty/price > 0)
│ ├─ cleaned_all.xlsx # Versión Excel
│ └─ quality_report_before_after.md # Informe antes/después
```
## Cómo reproducir
1. Requisitos: `pandas`, `openpyxl`  
   pip install pandas openpyxl
