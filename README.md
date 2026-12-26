<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/banner-dark-theme.svg">
    <img src="logo/banner-light-theme.svg" alt="dbdcx" width="180">
  </picture>
</p>
<p align="center"><strong>EIA: U.S. Petroleum Terminals</strong></p>

---

A [dbdcx](https://github.com/dbdcx/dbdc-extension-sdk) extension. The petroleum terminals of the United States with
their products and connections, from the U.S. Energy Information Administration. [More](docs/eia.md).

```sql
SELECT * FROM eia_petroleum_terminals(ARRAY[-95.6, 29.4, -94.8, 30.0]) LIMIT 10
```

```sh
bazel build //:eia   # bazel-bin/eia.wasm
bazel test //...
```

`dbdcx.yaml` declares the extension. A tag `v<version>` publishes a signed release, with the workflow of the SDK.
