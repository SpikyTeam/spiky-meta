# spiky-meta

The generator that produces the SpikyMC launcher metadata — the trees the
launcher reads from `https://mc.spiky.team/meta/v1`.

Run daily by `.github/workflows/meta.yml` (04:17 UTC), and by hand from the
Actions tab. A run:

1. runs `update.sh` from the [PrismLauncher/meta] generator, which downloads
   the upstream manifests and writes `meta/index.json` and `meta/v1/**`;
2. publishes `meta/` here and pushes the result to
   [`spiky-meta-staging`](../spiky-meta-staging), which bundles it as
   `meta-v1.zip` and republishes [mc.spiky.team](https://mc.spiky.team).

The generator caches everything it downloads, so a run that fails part-way is
resumed by the next one and the published tree keeps its last complete state.

[PrismLauncher/meta]: https://github.com/PrismLauncher/meta
