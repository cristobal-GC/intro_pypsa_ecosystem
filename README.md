# Introduction to the PyPSA ecosystem

Jupyter notebooks introducing the different elements of the [PyPSA](https://pypsa.org) ecosystem: `pypsa`, `atlite`, `linopy`, etc. Each element has its own folder.


## Visual Guide to Technology Representation in PyPSA-Eur

The folder [`visual_guide/`](visual_guide) contains the *Visual Guide to Technology Representation in PyPSA-Eur* ([PDF](visual_guide/PyPSA-Eur_Visual_Guide.pdf)), a slide deck that shows, one technology per slide, how PyPSA-Eur represents each technology with PyPSA components (buses, generators, links, stores, loads) and their efficiencies.

The guide is published on Zenodo (CC BY 4.0). To cite it, use the DOI of all versions, [10.5281/zenodo.19437723](https://doi.org/10.5281/zenodo.19437723), which always resolves to the latest version, or the DOI of a specific version.

Versions:

- **v0.0** (2026-04, 105 slides): [10.5281/zenodo.19437724](https://doi.org/10.5281/zenodo.19437724).
- **v0.1** (2026-11, 111 slides): [10.5281/zenodo.24449365](https://doi.org/10.5281/zenodo.24449365). Based on PyPSA-Eur commit [`4b282210`](https://github.com/PyPSA/pypsa-eur/commit/4b2822102a3b4b2c90be1b48bf221a2bb59e0d06), default configuration with 2040 as the planning horizon. The [PDF](visual_guide/PyPSA-Eur_Visual_Guide.pdf) in this repository is this version.


## Environment

The environment is defined in [`pixi.toml`](pixi.toml) using [pixi](https://pixi.sh):

```bash
pixi install     # create the environment
pixi run lab     # launch JupyterLab
```

## References

- PyPSA user guide: <https://docs.pypsa.org/latest/user-guide/user-guide/>
