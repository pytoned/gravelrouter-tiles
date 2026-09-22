# gravelrouter-tiles

Routing data for [gravelrouter.cc](https://gravelrouter.cc), published as GitHub release
assets so the self-hosted BRouter instance can download them at build time.

Each release holds BRouter segment files (`*.rd5`, one per 5°×5° square) for the Nordic
countries. Inside Norway the roads carry surface data from NVDB and elevation from
Kartverket's 1 m terrain model; elsewhere the data is OpenStreetMap with 3-arc-second
elevation. The build scripts live in the `infra/brouter/data` directory of the main
gravelrouter repository.

## Sources and licences

- © OpenStreetMap contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/)
- NVDB © Statens vegvesen, [NLOD 2.0](https://data.norge.no/nlod/en/2.0)
- Høydedata © Kartverket, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Elevation outside Norway: Jonathan de Ferranti, [viewfinderpanoramas.org](http://viewfinderpanoramas.org/dem3.html)

The segment files are a derived database of the sources above and are published under
the ODbL.
