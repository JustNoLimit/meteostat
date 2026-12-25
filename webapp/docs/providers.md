---
sidebar_position: 5
---

# Data Providers

Below is a table listing all available data providers integrated into Meteostat, along with their descriptions, supported granularities, input requirements, and parameters.

The **Input** column shows what a provider needs to return data: **Station** providers serve observations for a specific weather station, so they require a station (or its identifiers). **Point** providers accept a geographical point (latitude and longitude) directly. Passing a `Point` to a station-based provider returns no data; use [`stations.nearby`](./python/stations/nearby.md) and interpolation instead, or pick a point-based provider.

::providers-table
