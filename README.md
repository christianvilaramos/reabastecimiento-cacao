# Reabastecimiento de inventarios en una exportadora de cacao

Pronóstico de demanda y política de reposición para ocho productos. Parte de mi trabajo de bachillerato en Ingeniería
Industrial (Universidad de Lima), presentado como póster en el Congreso de Ingeniería Industrial 2026. Aquí la empresa
es ficticia y los datos son simulados.

La regla actual revisa el inventario cada 4 semanas y pide hasta cubrir 10 semanas de demanda promedio. No considera
que la demanda se concentra entre agosto y octubre. La propuesta usa un pronóstico por producto, stock de seguridad,
punto de reorden y lote económico.

![Resumen](outputs/powerbi/01_resumen.jpg)

## Resultados de la simulación 2025

| | Actual | Propuesta |
|---|---:|---:|
| Fill rate | 99.9 % | 99.9 % |
| Inventario promedio | USD 892K | USD 428K |
| Días de inventario | 35 | 17 |
| Rotación anual | 10.4 | 21.7 |
| Pedidos al año | 104 | 172 |
| Costo total | USD 207K | USD 131K |

Las dos políticas enfrentan la misma demanda y los mismos lead times. Repetí la simulación con coberturas de 6, 8, 10
y 12 semanas para la regla actual y la propuesta siempre tuvo menor costo.

En el grano orgánico el fill rate baja a 99.6 %: el método elegido no capta que el producto está creciendo y subestima
la demanda en 9 %. Es lo primero que cambiaría.

![Pronóstico](outputs/powerbi/03_pronostico.jpg)

## Método

- Clasificación ABC para definir el nivel de servicio: A 98 %, B 95 %, C 90 %.
- Cuatro métodos de pronóstico; para cada producto se usa el de menor WAPE en 2024.
- Stock de seguridad: `z × √(LT × σ² + d² × σLT²)`, con σ como error del pronóstico.
- Lote económico: `√(2DS/H)`, con USD 250 por pedido y 20 % anual de costo de mantener.

## Archivos

- `powerbi/`: tablero (`.pbix` y `.pbip`), con su [guía](powerbi/GUIA_POWERBI.md).
- `excel/`: modelo con fórmulas.
- `sql/` y `src/`: indicadores en SQLite, pronóstico y simulación en Python.
- `notebooks/`: exploración, pronóstico y política.

```bash
pip install -r requirements.txt
python src/run_all.py
python -m pytest
```

Christian Vila Ramos · [LinkedIn](https://www.linkedin.com/in/christianvilaramos/)
