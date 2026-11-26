# Metodología — Observatorio del Ciclo Económico Dominicano

Versión del modelo `obs-1.0.0`, del 25-oct-2026. Todo se calcula en Julia desde DuckDB (tabla `observaciones`) y se regenera con `regenerar_todo.jl`. Lo que no se calculó figura como **Por calcular**.

## 1. Módulos
| Módulo | Contenido | Scripts |
|---|---|---|
| Diagnóstico | Evento A (régimen del IMAE) y estado de la cronología B | `publicar_senal.jl`, `src/modelos.jl` |
| Pronóstico | Probabilidad de B a h = 1, 3, 6 y 12 meses | `run_seudotiempo_real.jl` |
| Evidencia | Comparadores, métricas y tiempo real con vintages | `run_comparadores.jl`, `run_tiempo_real_vintages.jl` |
| Auditoría | Pruebas de especificación, fichas, CHANGELOG y vintages | `src/Especificacion.jl`, `run_especificacion.jl`, `data/vintages/` |

## 2. Eventos
**Evento A.** *"Probabilidad estimada de régimen contractivo del IMAE; diagnóstico del último período; no equivale a riesgo de recesión a 12 meses."*
- Modelo: MSIH(2)-AR(2) de Hamilton (1989) sobre el crecimiento 3m/3m del IMAE desestacionalizado (log×100).
- Se usa la probabilidad filtrada (no suavizada) del régimen de menor media en el último mes.
- Ese régimen recoge sobre todo episodios de crisis (2008, 2020) y no desaceleraciones moderadas.

**Evento B: cronología de referencia NO OFICIAL.** Es independiente del Markov, que nunca se evalúa contra sus propias etiquetas.
1. **Dimensiones:**
   - IMAE (SA);
   - empleo formal: cotizantes SIPEN, como proxy (DuckDB no tiene serie TSS de puestos);
   - crédito privado real;
   - importaciones (USD);
   - recaudación real DGA+DGII+Tesorería.
   - Las series no ajustadas se desestacionalizan con el método de razón a media móvil 2×12; el crédito y la recaudación se deflactan por el IPC.
2. **Puntos de giro por dimensión** (Bry-Boschan 1971 / Harding-Pagan 2002, versión mensual):
   - suavizado MM(3) y extremos locales en ±5 meses;
   - alternancia estricta, conservando el extremo más pronunciado;
   - censura de 6 meses en los extremos;
   - fase mínima de 6 meses, salvo caídas de 5 o más log-pts;
   - ciclo mínimo de 15 meses;
   - amplitud de fase de al menos 1 log-pt (con signo).
3. **Agregación:**
   - índice de difusión D_t = proporción de dimensiones disponibles en contracción;
   - B_t = 1 si (D_t ≥ 0,5 y el IMAE está en contracción) o D_t ≥ 0,6, con al menos 3 dimensiones disponibles;
   - se unen huecos de 2 meses o menos y se eliminan episodios de menos de 3 meses.
4. **Resultado** (`resultados/cronologia_B_*.csv`, `figuras/cronologia_B.png`):
   - un único episodio, 2019-11 a 2020-05;
   - 2008-09 no califica, porque solo el IMAE se contrajo entre las dimensiones disponibles (importaciones desde 2010 y recaudación desde 2009 no cubren el período);
   - B está definido hasta 2026-02 por la censura.

**Episodios independientes en el período de evaluación (2011-2026): 1.** Toda métrica de discriminación descansa en ese único episodio, y la mitad de sus meses son COVID.

## 3. Simulador "¿qué habrías dicho entonces?" (seudotiempo real)
- **Origen móvil:** cortes mensuales de 2011-01 a 2026-09.
- **En cada corte:**
  1. cada serie se trunca según la tabla de rezagos;
  2. se recalculan la desestacionalización, la cronología (etiquetas de entrenamiento con la información del corte) y todos los modelos;
  3. se guardan por separado el diagnóstico (h=0: estado del último mes del IMAE) y el pronóstico (h = 1, 3, 6, 12).
- **Es seudotiempo real:** se usan datos actuales, ya revisados, porque no existen vintages de todas las series.
- **Rezagos de publicación** (meses desde el fin del mes de referencia; son SUPUESTOS del calendario habitual y conviene verificarlos):

| Serie | Rezago (meses) |
|---|---|
| IMAE | 1 |
| Cotizantes | 2 |
| Crédito | 1 |
| Importaciones | 2 |
| Recaudación | 1 |
| IPC | 1 |
| TPM | 0 |

- En la cola, un predictor con más rezago se rellena con su último valor publicado (máximo 6 meses).
- **Tiempo real histórico parcial:** se usan las 11 ediciones del IMAE SA de la tabla `vintages` (Wayback, 2021-08 a 2026-09); ver `run_tiempo_real_vintages.jl`. Límites:
  - solo el IMAE tiene vintages;
  - las fechas son irregulares;
  - hay cambio de base en 2025;
  - no hay ningún episodio de B en 2021-2026, así que mide revisiones y estabilidad de la señal, no aciertos.
- **Hacia adelante:** `data/vintages/archivar_vintage.jl` guarda un snapshot fechado con hash SHA-256 en cada publicación (append-only).

## 4. Comparadores (mismo evento B, horizonte y período)
**Modelos:**
- constante: frecuencia histórica con Laplace;
- regla IMAE: 3m/3m < 0, en dos versiones:
  - calibrada: frecuencia de B condicional a la regla;
  - binaria;
- logit con ridge (λ = 1), en tres versiones: solo IMAE; multivariable con las 5 dimensiones; multivariable con dummy COVID;
- Markov;
- combinación: promedio de Markov y logit multivariable.
- Las probabilidades se recortan a [0,01, 0,99].

**Métricas:**
- Brier con descomposición de Murphy (10 intervalos), log score y AUROC;
- episodios omitidos;
- falsas alarmas: rachas de alerta (p ≥ 0,5) sin intersección con B, con tolerancia de ±3 meses;
- retraso: fecha de emisión de la primera alerta menos el inicio del episodio;
- duración media de las alertas;
- Diebold-Mariano sobre la pérdida de Brier frente a la constante (HAC, corrección HLN);
- curva de calibración (`figuras/calibracion_por_horizonte.png`);
- sensibilidad COVID: incluye; excluye objetivos 2020-03 a 2021-06; dummy en el logit.
- Resultados en `resultados/comparadores_metricas.csv`.

## 5. Framework de especificación (`src/Especificacion.jl`)
**Raíz unitaria y estacionariedad:**
- ADF con AIC o BIC (críticos de MacKinnon 2010);
- KPSS (críticos de 1992);
- PP Z_t;
- Zivot-Andrews, modelos A y C.

**Cointegración:**
- Engle-Granger (MacKinnon, N variables);
- traza de Johansen (Osterwald-Lenum).

**Variables instrumentales:**
- 2SLS con F de primera etapa, Cragg-Donald contra Stock-Yogo (10% de tamaño máximo), Sargan y DWH;
- GMM en dos etapas con J de Hansen.

**Diagnóstico de residuos y estabilidad:**
- Ljung-Box, Breusch-Godfrey, Breusch-Pagan, White, Jarque-Bera, RESET;
- CUSUM (Brown-Durbin-Evans) y Chow.

Para cada modelo, `reporte()` genera un markdown y un CSV en `especificacion/`.

## 6. Publicación y auditoría
- **Ficha** (`senales/<mes>__<timestamp>.toml/.md`):
  - mes económico;
  - fecha y hora de cálculo (RD);
  - último mes incorporado de cada serie;
  - versión del modelo;
  - estado: preliminar es la primera señal del mes, revisado (versión n) las siguientes.
- **CHANGELOG.md:** solo agrega líneas; no se sobrescribe ninguna señal.

## 7. Limitaciones
- Hay un solo episodio de B, así que las métricas no permiten conclusiones estadísticas robustas.
- Es seudotiempo real, sin vintages de todas las series.
- Los rezagos de publicación son supuestos.
- **Por calcular:**
  - ENCFT trimestral (2014+) no entra en la agregación;
  - cronología trimestral alternativa;
  - DM entre pares de modelos que no sean la constante;
  - intervalos bootstrap de las métricas.
