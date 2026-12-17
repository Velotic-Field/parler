# Parler

**ThingWorx chat widget** — **`parler-ui`** (`<parler-ui>` Lit component) packaged as **`parler-ui-widget`** for Composer. Wire protocol and UI state: **`CONTRACTS/`** (start with **`CONTRACTS/API_CONTRACT.md`**, **`CONTRACTS/UI_CLIENT_PROTOCOL.md`**) and narrative **`docs/architecture/agent-alwayson.md`**.

## What is 'parler'

Please see [**`parler-introduction.md`**](./parler-introduction.md).

## Repo layout

| Path | Purpose |
|------|---------|
| **`parler-ui/`** | Lit component, AlwaysOn wiring, charts; **`npm run build:tw`** |
| **`parler-ui-widget/`** | Extension metadata + sync from `parler-ui`; **mub** packaging |
| **`parler-agent/`** | Java ThingWorx agent extension (Gradle); build and **offline `twx-lib`** flow: **`parler-agent/README.md`** |
| **`CONTRACTS/`** | Normative wire / UI contracts |
| **`docs/`** | Design and reference documentation (agent, UI, architecture, operations) |
| **`training/`** | Training course (mdBook) and staged workshop material for the SCPA utilization sample: **`training/README.md`** |
| **`dev_data/`** | **`ParlerAgentBasic.xml`** (base entities) and the complete SCPA utilization sample: **`sample_scpa_utilization_entities.xml`**, **`sample_scpa_utilization_agent_configuration/`**, **`sample_scpa_utilization_data/`** and **`sample_scpa_utilization_design/`**; import plans for **`load.py`** (`parler-*.yaml`) |
| **`load.py`** | Standalone import tool for the **`dev_data/parler-*.yaml`** plans (see training chapter 4) |
| **`test_scripts/`** | Dev helpers: **`uv run reset-dev`**, **`uv run import-dev`**, **`uv run agent-eval`**, **`uv run parler-collect-live`** (see root **`pyproject.toml`**) |
| **`scripts/`** | Repository checks and the release-pair build script |
| **`twx-wc-sdk-utility/`** | Velotic Web Component SDK utility (**mub**) used by local widget builds |


## How to build

Please see [**`how-to-build.md`**](./how-to-build.md).




## Reporting issues

Issues and suggestions can be reported at [**Issues**](https://github.com/thingworx-field-work/parler/issues). They will be resolved if there is time available.


<!-- VELOTIC-LEGAL-START (INTERIM) -->
## Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

## License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->

I acknowledge that I am not entitled to support assistance with respect to the software, and Velotic will have no obligation to maintain the software or provide bug fixes or security patches or new releases.

The software is provided “As Is” and with no warranty, indemnitees or guarantees whatsoever, and Velotic will have no liability whatsoever with respect to the software, including with respect to any intellectual property infringement claims or security incidents or data loss.
