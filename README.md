# FreeTPU Cloud

Clean-room open-source Cloud TPU (`v5e` / `v6e` / `tpu7x`) bare-metal `/dev/vfio/*` runtime, PJRT/StableHLO `llama.cpp` backend, FreeTile Mosaic emitter, container ops, and serving router.

> Looking for the **Google Tensor EdgeTPU (Pixel Tensor G5 / G6+)** C library linked by upstream `ggml-freetpu`? See [freesilicon/freetpu](https://github.com/freesilicon/freetpu).

## Components

| Directory | Description |
| --- | --- |
| [`libopentpu/`](libopentpu/README.md) | Clean-room C11/C++17 `/dev/vfio/*` Cloud TPU runtime & host mock PJRT implementation (`v5e`, `v6e`, `tpu7x` prep) |
| [`llama-cpp-cloudtpu/`](llama-cpp-cloudtpu/README.md) | `ggml-cloudtpu` PJRT/StableHLO backend overlay & host mock test suite for `llama.cpp` |
| [`freetile/`](freetile/README.md) | Zero-dependency C++17 Tile IR, Mosaic emitter, and `select_tree` LUT helpers |
| [`ops/`](docs/cloud-tpu/ops-container-telemetry.md) | Zero-dep Prometheus [`tpu-exporter`](ops/tpu-exporter/README.md) & CNCF CDI `v0.6.0` [`freetpu-cdi`](ops/tpu-cdi/README.md) |
| [`router/`](docs/router/README.md) | OpenAI-compatible multi-device & Cloud TPU serving router |
| [`tools/`](docs/cloud-tpu/colab-headless-tooling.md) | Colab TPU harness, Ironwood Day-1 scripts, `select_tree` LUT & KV-breakeven benchmarks |
| [`docs/`](docs/cloud-tpu-vfio/m1_hardware_survey.md) | Cloud TPU VFIO protocol surveys, IMEM boot stub spec, ops & Ironwood runbooks |
| [`proof/`](proof/cloud-tpu-v6e8/PROOF.md) | Reproducible Cloud TPU `v6e-8` & `IQ4_XS` `select_tree` proof packets |

## Quickstart (Host Mock Build & Tests)

```sh
# 1. Build & test freetile
cmake -S freetile -B build-freetile -DCMAKE_BUILD_TYPE=Release
cmake --build build-freetile -j
ctest --test-dir build-freetile --output-on-failure

# 2. Build & test llama-cpp-cloudtpu (Host Mock PJRT)
cmake -S llama-cpp-cloudtpu -B build-cloudtpu -DCMAKE_BUILD_TYPE=Release
cmake --build build-cloudtpu -j
ctest --test-dir build-cloudtpu --output-on-failure

# 3. Build & test libopentpu (Host Mock VFIO)
cmake -S libopentpu -B build-opentpu -DCMAKE_BUILD_TYPE=Release
cmake --build build-opentpu -j
ctest --test-dir build-opentpu --output-on-failure

# 4. Ops, router & tooling self-tests
python3 ops/tpu-exporter/test_tpu_exporter.py -v
python3 ops/tpu-cdi/test_freetpu_cdi.py -v
python3 router/freetpu_router.py --self-test --verbose
python3 tools/ironwood-day1/test_ironwood_day1.py -v
```

## License

Licensed under the [Apache License 2.0](LICENSE).
