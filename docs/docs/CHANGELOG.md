# Registro de cambios — Observatorio del Ciclo Económico Dominicano

Las señales publicadas no se sobrescriben en silencio. Cada entrada indica qué cambió y por qué
(nuevos datos, revisión de series, nueva especificación o corrección de errores).

## 2026.10 — 25-oct-2026 (lanzamiento público: 26-oct-2026)
- **Nueva estructura**: el monitor "El Escudo Financiero RD2" pasa a ser el *Observatorio del Ciclo Económico Dominicano*,
  con cuatro módulos: Diagnóstico, Pronóstico, Evidencia y Auditoría, más Fuentes abiertas, Reproducir y Descargas.
- **Evento definido** (camino A): régimen contractivo del IMAE (Markov-switching de Hamilton, 2 estados, IMAE 3m/3m anualizado).
  Etiqueta: "Probabilidad estimada de régimen contractivo del IMAE. Diagnóstico del último período observado; no equivale a riesgo de recesión a doce meses".
- **Cronología de referencia independiente** (no oficial) para evaluar el indicador sin usar sus propias etiquetas.
- **Retirado de la vista pública** (dependía de parámetros de ejemplo o de choques supuestos): prueba de estrés Monte Carlo y frontera de solvencia,
  stress test por escenarios, comparación de generadores, escenarios geopolíticos → banca, respuestas DSGE y modelo distributivo TANK con
  controles de choque, escenarios climáticos de intensidad supuesta, índice IEF con insumos mixtos y lecturas por escuela de pensamiento.
- **Fuentes abiertas**: página dedicada con institución, URL, número de series, último dato, última descarga y huella MD5 del contenido;
  insignia de fuente con enlace en cada tarjeta y gráfico.
- **Datos públicos solo agregados**: la solvencia del sistema se publica desde `data/agregados/solvencia_sistema.csv`; ninguna serie por entidad.
- Archivo de publicaciones con fecha (vintages) desde el 25-oct-2026: la validación previa a esa fecha es en *seudotiempo real*.

## 2026.11 — 16-nov-2026 (actualización de datos y señal)
- **Datos oficiales re-descargados** (ETL 16-nov-2026, 10:26 hora RD, archivos xlsx/xls del CDN del BCRD y demás fuentes):
  IMAE hasta sep-2026 (var. interanual sep-2026: 5.61 %; ago-2026: 3.81 %), IPC hasta oct-2026 (inflación interanual 5.14 %),
  TPM 5.50 % (nov-2026), reservas brutas hasta oct-2026, tipo de cambio hasta 13-nov-2026, crédito privado (archivo armonizado; el modelo usa hasta sep-2026).
- **Sin cambios por falta de publicación nueva**: remesas y llegadas de turistas (último dato sep-2026), recaudación DGII (sep-2026), DIGEPRES (ago-2026),
  cotizantes SIPEN (sep-2026), ENCFT ocupados (trimestre abr-jun 2026), importaciones (mar-2026).
- **Señal re-estimada, mes económico 2026-09**: probabilidad filtrada de régimen contractivo del IMAE (MSIH(2)-AR(2), 3m/3m) = 0.17 %
  (crecimiento 3m/3m del IMAE desestacionalizado 0.39 %). Ficha append-only `src/observatorio/senales/2026-09__2026-11-16T103723.toml`; edición de vintages `data/vintages/2026-11-16_103748`.
- **Encabezado de Auditoría**: la "señal vigente" ya no está escrita a mano; se lee del último cálculo y de la última ficha.
- **Base pública incluida en la imagen** regenerada con el filtro de agregados (`scripts/filtrar_snapshot_publico.py`): 1,061 series, sin series por entidad financiera.
- Pendiente: `run_especificacion.jl` no corre en el paquete público (falta `data/raw/precios/ipc_bcrd_largo.csv`); se mantienen sus resultados del 25-oct.

## Actualización automática — 2026-11-26
- Datos nuevos (series: último mes): imae_indice:2026-09-01->2026-10-01 imae_sa:2026-09-01->2026-10-01 remesas_usd_mill:2026-09-01->2026-10-01.
- Señal re-estimada: mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10). Ficha append-only en `src/observatorio/senales/`.

## Actualización automática — 2026-11-27
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-11-28
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-11-30
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-12-01
- Datos nuevos (series: último mes): reservas_brutas_usd_mill:2026-10-01->2026-11-01 tpm:2026-11-01->2026-12-01.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-12-02
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-12-03
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).

## Actualización automática — 2026-12-04
- Datos nuevos (series: último mes): filas adicionales en el snapshot oficial, sin mes nuevo en las series de señal.
- Señal vigente sin re-estimación (no hubo mes nuevo en IMAE, IPC, SIPEN, importaciones o DIGEPRES): mes 2026-10 | P(contractivo) ficha 0.09% | sitio 0.08% (IMAE 3m/3m -0.14%, 2026-10).
