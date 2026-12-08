# Hello World CDE content pack

This content pack is the source material for the **Hello World** demo package on
CDE Workbench. It shows how a launchable CDE combines three pieces:

- A **public GitHub repository** (`https://github.com/broadinstitute/cde-hello-world`)
  with small Python scripts in `scripts/`.
- A **read-only GCS dataset** at `gs://broad-voa-cde-hello-world`. `iris.csv` is listed under
  `stage` in `cde.yaml`, so each session starts with a copy at
  `~/data/broad-voa-cde-hello-world/iris.csv`.
- A **cloud coding agent** that can run those scripts against that copy and
  save figures under `~/experiments`.

The `bucket/` directory holds files intended for the GCS bucket (`iris.csv` and
`README.md`). The scripts default to the staged copy above; pass `--csv` when running
locally against `bucket/iris.csv`. Run them through `uv` so their inline dependencies
are installed automatically:

```console
uv run scripts/summarize_iris.py --csv bucket/iris.csv
uv run scripts/plot_iris.py --csv bucket/iris.csv
```

This pack is a **platform demo**, not an authoring template for building your own CDE.