# Calendario y rezagos típicos de publicación

Fecha de elaboración: 2026-10-25. Rezago = días entre el **fin del mes de referencia** y la
publicación. Ninguna de estas fuentes publica un calendario oficial de difusión de
estadísticas (el único calendario BCRD hallado es el de reuniones de política monetaria,
`Calendario_reuniones_PM-2026.pdf`); por eso los rezagos son **observados**, no oficiales.

Evidencia usada:
- **CDN BCRD `Last-Modified`** (consultado 2026-10-25): fecha real de la última edición del archivo.
- **Wayback Machine** (`data/vintages/historico_imae/manifest.csv`): la fecha del snapshot es una
  **cota superior** de la fecha de publicación (el archivo pudo publicarse antes).
- **Notas de prensa** oficiales o de medios con fecha.
- **DuckDB**: último `fecha` en `observaciones` vs `fecha_descarga` (2026-10-25 12:40, hora RD).

| Serie | Frecuencia | Último dato en DuckDB (descarga 2026-10-25) | Evidencia de publicación | Rezago típico | Confianza |
|---|---|---|---|---|---|
| IMAE (`imae_*`) | Mensual | 2026-08 | Ago-2026 publicado 28-sep-2026 (nota BCRD 6671, replicada por SECMCA; `Last-Modified` 28-sep-2026 20:26 GMT). Snapshots Wayback: jun-2021 visto 13-ago-2021; jul-2021 → 10-sep-2021; ago-2021 → 3-oct-2021; ago-2025 → 3-oct-2025 | **~28–35 días** (fin de mes siguiente / inicio del subsiguiente) | Alta para 2026; snapshots = cota superior |
| IPC (`ipc_*`) | Mensual | 2026-09 | Ago-2026 anunciado 10-sep-2026 (nota BCRD 6653); `Last-Modified` del xls = 13-oct-2026 17:34 GMT (dato de sep) | **~10–13 días** | Alta |
| Crédito privado (`credito_privado_*`) | Mensual + corte parcial | 2026-10 (**dato parcial**: columna '19-oct-26*') | `Last-Modified` 23-oct-2026 15:00 GMT; portada BCRD muestra var. a sep-2026 | Mes cerrado: **~2–3 semanas** (estimado). Corte parcial: **~4 días** tras la fecha de corte | Media (no hay nota de prensa con fecha del mes cerrado) |
| TSS (cotizantes) | Mensual | — (sin conector: tss.gob.do responde 403) | Página TSS de tablas dinámicas: "La fecha de publicación de este boletín es dos meses después [del] corte"; boletín a jun-2026 difundido 7-sep-2026 (LinkedIn TSS) | **~60–70 días** | Media (declarado por la fuente; no medido en nuestros datos) |
| DGA (comercio) | Mensual | 2025-12 (archivo manual anual) | Revista de Comercio jun-2026: "datos preliminares, generados al 15 de julio del 2026" | **~15 días** para preliminares DGA; el boletín ONE con datos DGA trimestrales sale ~2–3 meses después | Media; nuestro dato está atrasado porque la carga es manual |
| DGII (recaudación) | Mensual | 2026-09 | Sep-2026 informado 9-oct-2026 (Hoy) / 10-oct-2026 (El Seis); portal DGII: informe junio mod. 15-jul, mayo 19–22-jun, julio 20–26-ago-2026 | **~9–25 días** (nota de prensa ~10 días; informe detallado ~15–25 días) | Alta |

Notas:
- La columna `fecha_publicacion` de la tabla `vintages` queda **NULL** en las cargas diarias
  porque ningún conector actual entrega la fecha de publicación de la fuente; solo las ediciones
  históricas del IMAE la tienen (fecha del snapshot Wayback o `Last-Modified` del CDN).
- Los valores de rezago son estimaciones a partir de pocos puntos; se refinarán con los
  manifiestos diarios de `data/vintages/AAAA-MM-DD/` (el primer día en que cambia el SHA-256 de
  un archivo es su fecha efectiva de publicación, con resolución de un día).

Fuentes:
- https://www.bancentral.gov.do/a/d/6671-economia-dominicana-registra-crecimiento-interanual-promedio-de-45–en-eneroagosto-de-2026 ; https://www.secmca.org/imae-de-republica-dominicana-57/
- https://bancentral.gov.do/a/d/6653-bcrd-informa-que-la-variacion-del-ipc-en-agosto-2026-fue-de-038-
- https://cdn.bancentral.gov.do/documents/politica-monetaria/documents/Calendario_reuniones_PM-2026.pdf
- https://tss.gob.do/estadisticas/tablas-dinamicas/ ; https://es.linkedin.com/posts/tesoreria-de-la-seguridad-social_bolet%C3%ADn-estad%C3%ADstico-tss-activity-7502796101754789888-t0RR
- https://www.aduanas.gob.do/media/l5siaeeq/revista-de-comercio-junio-2026.pdf ; https://www.one.gob.do/publicaciones/2026/
- https://hoy.com.do/economia/cuanto-recaudo-dgii-septiembre-2026_1105052.html ; https://elseis.do/noticias/dgii-recauda-rd-79-290-5-millones-en-septiembre-y-supera-la-meta ; https://www.dgii.gov.do/estadisticas/informeRecaudacionMensual/Paginas/default.aspx
- Wayback CDX: https://web.archive.org/cdx/search/cdx?url=cdn.bancentral.gov.do/documents/estadisticas/sector-real/documents/imae&matchType=prefix
