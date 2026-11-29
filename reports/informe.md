# Informe: mercados BTC 5 min de Polymarket

Generado: 2026-11-29 14:14 UTC. Simulación con datos históricos públicos; no es asesoramiento financiero.

## Datos
- Mercados resueltos: 14116 (2026-09-30 18:15 → 2026-11-29 14:00 UTC)
- Con precio de Polymarket y de BTC al inicio: 13619
- Exploración: 9881 mercados hasta 2026-11-14 21:05; prueba: 4235 mercados posteriores
- Frecuencia histórica de 'Up': 49.2%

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
| siempre_up | 4021 | 48.7% (47.2%–50.3%) | 51.5% | -2.81 (-4.30 a -1.31) | -112.9 |
| momentum_prev5 | 4018 | 51.1% (49.6%–52.7%) | 54.3% | -3.11 (-4.61 a -1.61) | -125.0 |
| reversion_prev5 | 4018 | 48.9% (47.3%–50.4%) | 51.0% | -2.17 (-3.67 a -0.67) | -87.1 |
| continuacion_m1 | 3927 | 68.0% (66.5%–69.4%) | 69.3% | -1.32 (-2.68 a +0.04) | -51.8 |
| continuacion_m2 | 3786 | 73.4% (72.0%–74.8%) | 75.1% | -1.70 (-2.97 a -0.43) | -64.3 |
| continuacion_m3 | 3067 | 75.9% (74.3%–77.4%) | 77.4% | -1.53 (-2.83 a -0.22) | -46.8 |
| favorito_m2 | 3783 | 76.8% (75.4%–78.1%) | 78.5% | -1.68 (-2.95 a -0.41) | -63.5 |
| desfavorito_m2 | 3783 | 23.2% (21.9%–24.6%) | 25.8% | -2.57 (-3.84 a -1.31) | -97.4 |

## Resultados — Exploración

Acierto con IC 95%; 'Necesario' = acierto mínimo para cubrir precio, comisión y deslizamiento; P&L en céntimos por operación (IC 95%); total en USDC.

| Estrategia | n | Acierto | Necesario | P&L medio (¢) | Total |
|---|---|---|---|---|---|
| siempre_up | 9600 | 49.2% (48.2%–50.2%) | 52.4% | -3.22 (-4.18 a -2.26) | -309.1 |
| momentum_prev5 | 9584 | 51.8% (50.8%–52.8%) | 55.1% | -3.23 (-4.19 a -2.26) | -309.1 |
| reversion_prev5 | 9584 | 48.2% (47.2%–49.2%) | 50.2% | -2.06 (-3.02 a -1.09) | -197.3 |
| continuacion_m1 | 9183 | 66.7% (65.7%–67.7%) | 68.0% | -1.25 (-2.15 a -0.35) | -114.6 |
| continuacion_m2 | 9127 | 72.6% (71.6%–73.5%) | 74.4% | -1.84 (-2.66 a -1.02) | -167.9 |
| continuacion_m3 | 7634 | 75.9% (75.0%–76.9%) | 77.3% | -1.36 (-2.17 a -0.55) | -103.9 |
| favorito_m2 | 9203 | 76.4% (75.5%–77.3%) | 78.2% | -1.83 (-2.64 a -1.01) | -168.2 |
| desfavorito_m2 | 9204 | 23.6% (22.7%–24.5%) | 26.0% | -2.45 (-3.27 a -1.63) | -225.6 |

## Veredicto
Ninguna regla supera el criterio. Con estos costes, no hay ventaja demostrable.

## Calibración del mercado (minuto 2)
Si la frecuencia real de 'Up' coincide con el precio, el mercado está bien calibrado y es difícil ganarle con reglas simples.

| Tramo de precio Up | n | Precio medio | Frecuencia real Up |
|---|---|---|---|
| [0.0, 0.1) | 1664 | 5.2% | 5.3% |
| [0.1, 0.2) | 1581 | 14.8% | 15.1% |
| [0.2, 0.3) | 1344 | 24.8% | 22.1% |
| [0.3, 0.4) | 1197 | 34.8% | 34.3% |
| [0.4, 0.5) | 1107 | 44.9% | 44.8% |
| [0.5, 0.6) | 1121 | 54.9% | 53.9% |
| [0.6, 0.7) | 1181 | 65.0% | 63.3% |
| [0.7, 0.8) | 1282 | 75.1% | 75.9% |
| [0.8, 0.9) | 1455 | 85.1% | 87.1% |
| [0.9, 1.0) | 1629 | 94.9% | 95.3% |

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
