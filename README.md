# postaai-content

Pool JSON publicados por el pipeline de [PostaAI](https://github.com/bpeco/) (motor en `ai-digest/`).

## Layout

- `latest.json` — Pool más reciente. La app iOS lo fetchea desde este path. Cache-Control: `public, max-age=60`.
- `archive/YYYY-MM-DD-{morning,evening}.json` — histórico inmutable. Cache-Control: `public, max-age=31536000, immutable`.

## Cómo se publica

El cron de GitHub Actions vive en el repo de código (`bpeco/postaai`, workflow `digest`), corre 2x/día (09:00 / 18:00 ART) en modo `--pool-only`, genera el Pool y lo pushea acá vía la fase 10 (`ai-digest/scripts/publish-pool.sh`). Vercel deploya automáticamente cuando aparece un commit nuevo.

> El mismo pipeline también corre local en la Mac de Bauti vía launchd, pero eso se apaga cuando el cron en la nube queda validado (sino se duplican drops).
