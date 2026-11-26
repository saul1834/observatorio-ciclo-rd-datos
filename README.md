# Datos públicos del Observatorio del Ciclo Económico Dominicano

Sitio público (GitHub Pages, plan gratuito): https://saul1834.github.io/observatorio-ciclo-rd-datos/

Snapshot agregado diario (`escudo.duckdb`) y `pib_mundial.json` en el release [`datos-diarios`](https://github.com/saul1834/observatorio-ciclo-rd-datos/releases/tag/datos-diarios). Solo series agregadas, sin datos por entidad financiera.

Para actualizar el sitio después de una señal nueva:

```bash
bash /workspace/obs-deploy/tools/publicar_github_pages.sh
```
