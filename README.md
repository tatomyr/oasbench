# OpenAPI Linter Race

[![Last race](https://img.shields.io/github/last-commit/tatomyr/oasbench/main?path=results&label=last%20race)](https://github.com/tatomyr/oasbench/actions/workflows/benchmark.yml)
[![Race status](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Ftatomyr%2Foasbench%2Factions%2Fworkflows%2Fbenchmark.yml%2Fruns%3Fper_page%3D1&query=%24.workflow_runs%5B0%5D.status&label=race)](https://github.com/tatomyr/oasbench/actions/workflows/benchmark.yml)

Speed benchmark of OpenAPI linters on public API descriptions.
Every linter runs at its latest release (Redocly CLI also at its latest snapshot) with its default ruleset; Spectral has none, so it gets [`.spectral.yaml`](.spectral.yaml), which extends `spectral:oas`.

## Results

<!-- BENCHMARK:START -->
Generated 2026-12-14 12:53 UTC by [this workflow run](https://github.com/tatomyr/oasbench/actions/runs/49290614816) on Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz, 4 cores, 15 GB RAM, Linux 7.0.0-1020-azure, Node v24.22.3.
Each command ran 5 times, one after another, after a 5 s pause; the time is wall-clock from process start to exit, as `time` reports it, and the table shows the median. A command that did not finish within 5 minutes was killed and not repeated. ☠️ marks a command that was killed or crashed. 🐎 marks the fastest tool for each API description, and 🐌 the slowest.

| Median lint time, s | Azure Compute<br><small>205 ops<br>2.3 MB</small> | Stripe<br><small>612 ops<br>6.3 MB</small> | DigitalOcean<br><small>989 ops<br>4.9 MB</small> | AWS EC2<br><small>1188 ops<br>5.6 MB</small> | GitHub<br><small>1295 ops<br>11.3 MB</small> | Cloudflare<br><small>4014 ops<br>23.1 MB</small> |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **redocly**<br><small>v0.0.0-snapshot.1797252061</small> | <br>[0.74](results/azure/redocly.1.txt) | 🐎<br>[1.46](results/stripe/redocly.1.txt) | <br>[3.08](results/digitalocean/redocly.1.txt) | <br>[2.15](results/aws-ec2/redocly.1.txt) | 🐎<br>[4.70](results/github/redocly.1.txt) | <br>[8.78](results/cloudflare/redocly.1.txt) |
| **redocly-latest**<br><small>v2.91.0</small> | <br>[0.73](results/azure/redocly-latest.1.txt) | <br>[1.54](results/stripe/redocly-latest.1.txt) | <br>[3.08](results/digitalocean/redocly-latest.1.txt) | 🐎<br>[2.09](results/aws-ec2/redocly-latest.1.txt) | <br>[4.74](results/github/redocly-latest.1.txt) | 🐎<br>[8.67](results/cloudflare/redocly-latest.1.txt) |
| **vacuum**<br><small>v0.43.0</small> | 🐎<br>[0.47](results/azure/vacuum.1.txt) | <br>[2.45](results/stripe/vacuum.1.txt) | <br>[4.61](results/digitalocean/vacuum.1.txt) | <br>[3.38](results/aws-ec2/vacuum.1.txt) | <br>[8.13](results/github/vacuum.1.txt) | <br>[11.94](results/cloudflare/vacuum.1.txt) |
| **speakeasy**<br><small>v1.814.3</small> | <br>[0.55](results/azure/speakeasy.1.txt) | <br>[3.13](results/stripe/speakeasy.1.txt) | 🐎<br>[2.16](results/digitalocean/speakeasy.1.txt) | 🐌<br>[9.12](results/aws-ec2/speakeasy.1.txt) | <br>[6.39](results/github/speakeasy.1.txt) | <br>[12.81](results/cloudflare/speakeasy.1.txt) |
| **spectral**<br><small>v6.17.1</small> | <br>[4.14](results/azure/spectral.1.txt) | 🐌<br>[19.13](results/stripe/spectral.1.txt) | <br>[48.66](results/digitalocean/spectral.1.txt) | <br>[8.79](results/aws-ec2/spectral.1.txt) | 🐌<br>[68.50](results/github/spectral.1.txt) | 🐌<br>[128.54](results/cloudflare/spectral.1.txt) |
| **scalar**<br><small>v2.29.0</small> | 🐌<br>[20.65](results/azure/scalar.1.txt) | ☠️<br>[61.27](results/stripe/scalar.1.txt) | 🐌<br>[288.86](results/digitalocean/scalar.1.txt) | ☠️<br>[300.04](results/aws-ec2/scalar.1.txt) | ☠️<br>[300.07](results/github/scalar.1.txt) | ☠️<br>[300.11](results/cloudflare/scalar.1.txt) |
<!-- BENCHMARK:END -->

## OpenAPI Descriptions

The [workflow](.github/workflows/benchmark.yml) downloads the latest version of each source and bundles it into one file in `openapi/` with `redocly bundle`:

- [Azure Compute](https://github.com/Azure/azure-rest-api-specs/tree/main/specification/compute/resource-manager/Microsoft.Compute/Compute/stable/2026-04-01) (Swagger 2.0, MIT)
- [Stripe](https://github.com/stripe/openapi/blob/master/openapi/spec3.yaml) (MIT)
- [DigitalOcean](https://github.com/digitalocean/openapi/tree/main/specification) (Apache-2.0)
- [AWS EC2](https://github.com/APIs-guru/openapi-directory/blob/main/APIs/amazonaws.com/ec2/2016-11-15/openapi.yaml) (CC0-1.0, converted from the AWS SDK model by APIs.guru)
- [GitHub](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.yaml) (MIT)
- [Cloudflare](https://github.com/cloudflare/api-schemas/blob/main/openapi.yaml) (BSD-3-Clause)

