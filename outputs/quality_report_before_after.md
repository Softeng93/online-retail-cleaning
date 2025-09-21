# Depuración y validación: Informe antes/después

## Resumen
- Filas de entrada: **        Invoice StockCode                          Description  Quantity  \
0        489434     85048  15CM CHRISTMAS GLASS BALL 20 LIGHTS        12   
1        489434    79323P                   PINK CHERRY LIGHTS        12   
2        489434    79323W                  WHITE CHERRY LIGHTS        12   
3        489434     22041          RECORD FRAME 7" SINGLE SIZE        48   
4        489434     21232       STRAWBERRY CERAMIC TRINKET BOX        24   
...         ...       ...                                  ...       ...   
1067366  581587     22899          CHILDREN'S APRON DOLLY GIRL         6   
1067367  581587     23254         CHILDRENS CUTLERY DOLLY GIRL         4   
1067368  581587     23255      CHILDRENS CUTLERY CIRCUS PARADE         4   
1067369  581587     22138         BAKING SET 9 PIECE RETROSPOT         3   
1067370  581587      POST                              POSTAGE         1   

                InvoiceDate  Price  Customer ID         Country  
0       2009-12-01 07:45:00   6.95      13085.0  United Kingdom  
1       2009-12-01 07:45:00   6.75      13085.0  United Kingdom  
2       2009-12-01 07:45:00   6.75      13085.0  United Kingdom  
3       2009-12-01 07:45:00   2.10      13085.0  United Kingdom  
4       2009-12-01 07:45:00   1.25      13085.0  United Kingdom  
...                     ...    ...          ...             ...  
1067366 2011-12-09 12:50:00   2.10      12680.0          France  
1067367 2011-12-09 12:50:00   4.15      12680.0          France  
1067368 2011-12-09 12:50:00   4.15      12680.0          France  
1067369 2011-12-09 12:50:00   4.95      12680.0          France  
1067370 2011-12-09 12:50:00  18.00      12680.0          France  

[1067371 rows x 8 columns]**
- Filas tras limpiar (ALL): **        Invoice StockCode                          Description  Quantity  \
0        489434     85048  15CM CHRISTMAS GLASS BALL 20 LIGHTS        12   
1        489434    79323P                   PINK CHERRY LIGHTS        12   
2        489434    79323W                  WHITE CHERRY LIGHTS        12   
3        489434     22041          RECORD FRAME 7" SINGLE SIZE        48   
4        489434     21232       STRAWBERRY CERAMIC TRINKET BOX        24   
...         ...       ...                                  ...       ...   
1067366  581587     22899          CHILDREN'S APRON DOLLY GIRL         6   
1067367  581587     23254         CHILDRENS CUTLERY DOLLY GIRL         4   
1067368  581587     23255      CHILDRENS CUTLERY CIRCUS PARADE         4   
1067369  581587     22138         BAKING SET 9 PIECE RETROSPOT         3   
1067370  581587      POST                              POSTAGE         1   

                InvoiceDate  Price  Customer ID         Country  \
0       2009-12-01 07:45:00   6.95      13085.0  United Kingdom   
1       2009-12-01 07:45:00   6.75      13085.0  United Kingdom   
2       2009-12-01 07:45:00   6.75      13085.0  United Kingdom   
3       2009-12-01 07:45:00   2.10      13085.0  United Kingdom   
4       2009-12-01 07:45:00   1.25      13085.0  United Kingdom   
...                     ...    ...          ...             ...   
1067366 2011-12-09 12:50:00   2.10      12680.0          France   
1067367 2011-12-09 12:50:00   4.15      12680.0          France   
1067368 2011-12-09 12:50:00   4.15      12680.0          France   
1067369 2011-12-09 12:50:00   4.95      12680.0          France   
1067370 2011-12-09 12:50:00  18.00      12680.0          France   

         is_cancellation  is_return  
0                  False      False  
1                  False      False  
2                  False      False  
3                  False      False  
4                  False      False  
...                  ...        ...  
1067366            False      False  
1067367            False      False  
1067368            False      False  
1067369            False      False  
1067370            False      False  

[1033036 rows x 10 columns]**
- Filas ventas netas (SALES): **        Invoice StockCode                          Description  Quantity  \
0        489434     85048  15CM CHRISTMAS GLASS BALL 20 LIGHTS        12   
1        489434    79323P                   PINK CHERRY LIGHTS        12   
2        489434    79323W                  WHITE CHERRY LIGHTS        12   
3        489434     22041          RECORD FRAME 7" SINGLE SIZE        48   
4        489434     21232       STRAWBERRY CERAMIC TRINKET BOX        24   
...         ...       ...                                  ...       ...   
1067366  581587     22899          CHILDREN'S APRON DOLLY GIRL         6   
1067367  581587     23254         CHILDRENS CUTLERY DOLLY GIRL         4   
1067368  581587     23255      CHILDRENS CUTLERY CIRCUS PARADE         4   
1067369  581587     22138         BAKING SET 9 PIECE RETROSPOT         3   
1067370  581587      POST                              POSTAGE         1   

                InvoiceDate  Price  Customer ID         Country  \
0       2009-12-01 07:45:00   6.95      13085.0  United Kingdom   
1       2009-12-01 07:45:00   6.75      13085.0  United Kingdom   
2       2009-12-01 07:45:00   6.75      13085.0  United Kingdom   
3       2009-12-01 07:45:00   2.10      13085.0  United Kingdom   
4       2009-12-01 07:45:00   1.25      13085.0  United Kingdom   
...                     ...    ...          ...             ...   
1067366 2011-12-09 12:50:00   2.10      12680.0          France   
1067367 2011-12-09 12:50:00   4.15      12680.0          France   
1067368 2011-12-09 12:50:00   4.15      12680.0          France   
1067369 2011-12-09 12:50:00   4.95      12680.0          France   
1067370 2011-12-09 12:50:00  18.00      12680.0          France   

         is_cancellation  is_return  
0                  False      False  
1                  False      False  
2                  False      False  
3                  False      False  
4                  False      False  
...                  ...        ...  
1067366            False      False  
1067367            False      False  
1067368            False      False  
1067369            False      False  
1067370            False      False  

[1041670 rows x 10 columns]**
- Duplicados exactos eliminados: **34335**
- Duplicados por clave eliminados (en ventas): **33757**


## Indicadores clave (ANTES)
- Cancelaciones (Invoice con 'C' al inicio): **19494**
- Devoluciones (Quantity < 0): **22950**