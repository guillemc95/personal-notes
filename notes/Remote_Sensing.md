# Remote Sensing

**Summary**: Notes on satellite and aerial imagery, Earth observation data products and the methods used to analyse them.
**Last updated**: 2026-12-21

---

- [The Technical Debt of Earth Embedding Products](https://cloudnativegeo.org/blog/2026/02/the-technical-debt-of-earth-embedding-products/): Isaac Corley (Feb 2026) compares Earth embedding products (Clay, Major TOM, Earth Index, Copernicus-Embed, Presto, Tessera, AlphaEarth). Each uses different grids, CRSs and file formats, so they are hard to combine. He recommends GeoParquet for patch embeddings, COG/Zarr for pixel embeddings, and shipping provenance and benchmarks. See [[Embeddings]], [[Data]].
  *Keywords*: earth embeddings, foundation models, GeoParquet, Zarr, interoperability, AlphaEarth

## Related notes

- [[Climate_Change]]: TC Chakraborty on why satellite land surface temperature (LST) misleads when used to quantify heat hazard.
- [[Agriculture]]: agribound, a toolkit for delineating field boundaries from satellite imagery.
