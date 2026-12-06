# Informe: mercados BTC 5 min de Polymarket

Generado: 2026-12-06 14:25 UTC. Simulación con datos históricos públicos; no es asesoramiento financiero.

## Datos
- Mercados resueltos: 16134 (2026-09-30 18:15 → 2026-12-06 14:10 UTC)
- Con precio de Polymarket y de BTC al inicio: 15428
- Exploración: 11294 mercados hasta 2026-11-19 18:50; prueba: 4840 mercados posteriores
- Frecuencia histórica de 'Up': 49.0%

## Supuestos de coste
- Comisión taker: 0.07 × p × (1 − p) por acción (≈ 1.75 céntimos a p = 0,50).
- Deslizamiento: 1 céntimo por acción sobre el precio de referencia.
- Cada operación: 1 acción; paga 1 USDC si acierta.
- Ejecución: primer precio de Polymarket igual o posterior a la señal (retraso medio: 20 s). Nunca se usa un precio anterior a la señal.

## Criterio de aprobado (fijado antes de ver los datos)
Una estrategia pasa solo si en el periodo de prueba tiene ≥ 200 operaciones y el límite inferior del IC 95% del P&L medio por operación es > 0. Se prueban 8 reglas, así que alguna puede salir bien por azar: un aprobado aislado y por poco no basta.

## Resultados — Prueba (lo que cuenta)

Acierto con IC 95%; 'Necesario' = acierto mínimo para cubrir precio, comisión y deslizamiento; P&L en céntimos por operación (IC 95%); total en USDC.

| Estrategia | n | Acierto | Necesario | P&L medio (¢) | Total |
|---|---|---|---|---|---|
| siempre_up | 4460 | 48.9% (47.4%–50.3%) | 51.6% | -2.77 (-4.18 a -1.35) | -123.4 |
| momentum_prev5 | 4457 | 51.0% (49.5%–52.5%) | 54.3% | -3.29 (-4.71 a -1.88) | -146.7 |
| reversion_prev5 | 4457 | 49.0% (47.5%–50.5%) | 51.0% | -1.97 (-3.38 a -0.55) | -87.8 |
| continuacion_m1 | 4366 | 67.5% (66.1%–68.9%) | 69.3% | -1.73 (-3.03 a -0.44) | -75.6 |
| continuacion_m2 | 4201 | 73.0% (71.6%–74.3%) | 74.8% | -1.84 (-3.03 a -0.64) | -77.1 |
| continuacion_m3 | 3365 | 76.1% (74.6%–77.5%) | 76.9% | -0.83 (-2.06 a +0.41) | -27.8 |
| favorito_m2 | 4196 | 77.2% (75.9%–78.4%) | 78.6% | -1.39 (-2.59 a -0.19) | -58.5 |
| desfavorito_m2 | 4197 | 22.8% (21.6%–24.1%) | 25.7% | -2.85 (-4.05 a -1.66) | -119.8 |

## Resultados — Exploración

Acierto con IC 95%; 'Necesario' = acierto mínimo para cubrir precio, comisión y deslizamiento; P&L en céntimos por operación (IC 95%); total en USDC.

| Estrategia | n | Acierto | Necesario | P&L medio (¢) | Total |
|---|---|---|---|---|---|
| siempre_up | 10970 | 49.0% (48.1%–50.0%) | 52.3% | -3.27 (-4.17 a -2.37) | -358.5 |
| momentum_prev5 | 10954 | 51.9% (50.9%–52.8%) | 55.0% | -3.08 (-3.98 a -2.18) | -337.3 |
| reversion_prev5 | 10954 | 48.1% (47.2%–49.1%) | 50.3% | -2.21 (-3.11 a -1.30) | -241.6 |
| continuacion_m1 | 10522 | 66.8% (65.9%–67.7%) | 68.1% | -1.31 (-2.14 a -0.47) | -137.3 |
| continuacion_m2 | 10417 | 72.7% (71.9%–73.6%) | 74.6% | -1.86 (-2.62 a -1.09) | -193.5 |
| continuacion_m3 | 8678 | 75.9% (75.0%–76.8%) | 77.4% | -1.47 (-2.24 a -0.71) | -127.8 |
| favorito_m2 | 10492 | 76.4% (75.6%–77.2%) | 78.3% | -1.90 (-2.66 a -1.14) | -199.2 |
| desfavorito_m2 | 10493 | 23.6% (22.8%–24.4%) | 25.9% | -2.37 (-3.14 a -1.61) | -249.0 |

## Veredicto
Ninguna regla supera el criterio. Con estos costes, no hay ventaja demostrable.

## Calibración del mercado (minuto 2)
Si la frecuencia real de 'Up' coincide con el precio, el mercado está bien calibrado y es difícil ganarle con reglas simples.

| Tramo de precio Up | n | Precio medio | Frecuencia real Up |
|---|---|---|---|
| [0.0, 0.1) | 1929 | 5.2% | 4.9% |
| [0.1, 0.2) | 1811 | 14.8% | 15.0% |
| [0.2, 0.3) | 1523 | 24.8% | 22.3% |
| [0.3, 0.4) | 1348 | 34.8% | 34.7% |
| [0.4, 0.5) | 1251 | 44.9% | 44.8% |
| [0.5, 0.6) | 1260 | 54.9% | 54.4% |
| [0.6, 0.7) | 1316 | 65.0% | 63.2% |
| [0.7, 0.8) | 1443 | 75.1% | 75.4% |
| [0.8, 0.9) | 1647 | 85.1% | 87.0% |
| [0.9, 1.0) | 1854 | 94.9% | 95.6% |

## Estrategias
- `siempre_up` (entrada minuto 0): Control: comprar siempre Up al inicio
- `momentum_prev5` (entrada minuto 0): Lado del movimiento de BTC en los 5 min previos
- `reversion_prev5` (entrada minuto 0): Lado contrario al movimiento de BTC en los 5 min previos
- `continuacion_m1` (entrada minuto 1): Lado del movimiento de BTC en el 1er minuto de la ventana
- `continuacion_m2` (entrada minuto 2): Lado del movimiento de BTC en los 2 primeros minutos
- `continuacion_m3` (entrada minuto 3): Lado del movimiento de BTC en los 3 primeros minutos
- `favorito_m2` (entrada minuto 2): Lado que el mercado da como favorito en el minuto 2
- `desfavorito_m2` (entrada minuto 2): Lado que el mercado da como no favorito en el minuto 2

## Limitaciones
- El precio histórico de Polymarket es un precio de referencia, no el precio al que realmente se habría ejecutado; el deslizamiento lo aproxima.
- El histórico tiene ~1 precio por minuto, así que la ejecución simulada llega ~20 s después de la señal. Un bot más rápido vería otros precios; esa ventaja de velocidad es justo la que tienen los bots de alta frecuencia.
- No se modela la profundidad del libro: con importes grandes el coste sería mayor.
- Las señales usan BTC-USD de Coinbase; el mercado resuelve con Chainlink. El resultado sí es el oficial de Polymarket.
- Mercados consecutivos no son del todo independientes; los IC pueden ser algo optimistas.
