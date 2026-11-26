# Nota ejecutiva — Observatorio del Ciclo Económico Dominicano (25-oct-2026)

## Señal actual
Mes económico 2026-08, estado *revisado v2*; ver `senales/2026-08__2026-10-25T164502.md` y `CHANGELOG.md`.
- **Evento A:** Probabilidad estimada de régimen contractivo del IMAE; diagnóstico del último período; no equivale a riesgo de recesión a 12 meses: **0,2%**.
- **Evento B** (cronología de referencia no oficial), probabilidad de estar en contracción:

| Modelo | Hoy (h=0) | A 12 meses (h=12) |
|---|---|---|
| Markov | 1,0% | 4,3% |
| Logit multivariable | 2,3% | 3,1% |
| Constante | 3,4% | 3,6% |

- Tres de las cinco dimensiones muestran giros recientes (no confirmados todavía, por la censura de 6 meses):
  - recaudación real: pico 2025-05, valle 2025-11;
  - importaciones: pico 2025-06;
  - crédito real: pico 2025-09.
- El IMAE no muestra pico.

## Evidencia (seudotiempo real, cortes mensuales 2011-2026)
- **Episodios independientes de B: 1** (2019-11 a 2020-05). Ninguna métrica es estadísticamente concluyente.
- Ningún modelo supera a la probabilidad constante en Brier en ningún horizonte.
- Los modelos que detectan el episodio (Markov y la regla binaria) lo hacen al costo de 13 a 21 falsas alarmas.
- Ver la tabla en `resultados/comparadores_metricas.csv` y la calibración en `figuras/calibracion_por_horizonte.png`.
- **Tiempo real con 11 vintages del IMAE:**
  - revisión media absoluta del 3m/3m: 0,50 pp (máximo 1,21 pp);
  - la regla 3m/3m<0 habría dado señal en las ediciones de 2023-03 y 2023-04, que luego se revisaron a crecimiento positivo;
  - la probabilidad de Evento A no cambió en ninguna edición (siempre menor que 0,3%).

## Especificación (`especificacion/*.md`)
- **Traspaso de combustibles a alimentos:**
  - ambas series son I(1) y no hay cointegración (Engle-Granger y Johansen), así que solo es interpretable el corto plazo;
  - impacto de 0,015 pp por 1% del WTI en RD$, en el mes y también al mes siguiente (t ≈ 2,2);
  - los residuos no son ruido blanco: autocorrelación, heterocedasticidad, no normalidad y RESET rechazado. Hacen falta errores robustos y una especificación más rica;
  - es estable (CUSUM); el Chow en 2020-03 queda en el límite (p = 0,054).
- **Crédito real:**
  - es I(1) y cointegra con el IMAE (Engle-Granger y Johansen, r = 1);
  - la sensibilidad de su variación a 12 meses a cambios de la TPM a 6 y 12 meses no es significativa (t ≤ 0,5);
  - el Chow detecta quiebre en 2020-03;
  - la autocorrelación es inherente a las variaciones a 12 meses solapadas.
- **Regla de Taylor (QPM, trimestral):**
  - MCO: ρ = 0,93, π = 0,105, brecha = 0,041, todos significativos;
  - 2SLS y GMM dan coeficientes cercanos;
  - DWH no rechaza la exogeneidad, así que MCO es consistente;
  - el instrumento de la brecha es débil (Cragg-Donald 7,0 frente a un crítico de Stock-Yogo de 16,9);
  - Sargan y Hansen J rechazan en el límite (p ≈ 0,05 y 0,04);
  - hay estabilidad (CUSUM y Chow).

## Pendiente / Por calcular
- ENCFT dentro de la cronología.
- DM entre pares de modelos, aparte de la comparación con la constante.
- Intervalos bootstrap de las métricas.
- Verificar la tabla de rezagos contra el calendario oficial.
- Vintages de las series distintas del IMAE: se archivan desde hoy en `data/vintages/`.
