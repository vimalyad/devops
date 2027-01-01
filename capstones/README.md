# Integrated deployments

| Application | Packaging | Operations |
| --- | --- | --- |
| [StockPilot](https://github.com/vimalyad/stockpilot) | [Helm](https://github.com/vimalyad/stockpilot/tree/main/deploy/helm) | [Inventory API, workers and database](https://github.com/vimalyad/stockpilot/tree/main/deploy) |
| [Typeahead](https://github.com/vimalyad/typeahead) | [Helm](https://github.com/vimalyad/typeahead/tree/main/deploy/helm) | [Search and ingestion services](https://github.com/vimalyad/typeahead/tree/main/deploy) |

Compare how each chart defines health checks, resource limits and storage. Follow the image references into GitOps and inspect the monitoring configuration before deploying.
