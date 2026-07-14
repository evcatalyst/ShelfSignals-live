# ShelfSignals Live Mirror

This repository publishes an independent GitHub Pages mirror of the
[ShelfSignals](https://github.com/gitbrainlab/ShelfSignals) interface for the
Allan Sekula Library.

- Live mirror: <https://evcatalyst.github.io/ShelfSignals-live/>
- Canonical source: <https://github.com/gitbrainlab/ShelfSignals>
- Canonical site: <https://gitbrain.com/ShelfSignals/>
- Last requested upstream revision: `gitbrainlab/ShelfSignals@9a66aa2175b9e48d23e722f35ab42da9b079d49e`

The deployment workflow checks out `gitbrainlab/ShelfSignals@main` and serves
its `docs/` directory without changing the application or catalog data. It runs
after changes to this repository, on an hourly schedule, and on manual request.

No custom domain is configured here. The `github.io` address is intentional so
this deployment remains available independently of `gitbrain.com` DNS or TLS.
