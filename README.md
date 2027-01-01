# DevOps

Trace a change from a local process to a deployment. Start with the command guides or run either Go service independently. Each service has its own build context, test suite and GitHub Actions workflow.

| Topic | What to try |
| --- | --- |
| [Linux](01-linux/) | Compare links and inspect services. Capture a local snapshot with the [shell script](01-linux/shell-scripting/script.sh). |
| [Networking](02-networking/) | Trace DNS, routes and HTTP responses. |
| [Git](git/) | Compare tracked changes and cherry-pick a commit. |
| [Docker](03-docker/) | Compare container builds, layers and runtime networking. |
| [Kubernetes](04-kubernetes/) | Inspect controllers, service selectors and ingress. |
| [CI/CD](06-ci-cd/rollout-planner/) | Test a rollout planner and verify its image in an isolated kind cluster. |
| [DevSecOps](07-devsecops/release-catalog/) | Trace source and container security checks before image publication. |
| [Integrated projects](capstones/) | Follow Helm, GitOps, monitoring and infrastructure code across two applications. |

## Running the APIs

Use Go 1.27.1 or later. From either service directory run `go test ./...` followed by `go run ./cmd/server`. Stop one service before starting the other on the same port. The workflows use path filters so each service builds independently.

## Compare two deployment paths

Follow the application from its tests to the deployment files in [Typeahead](https://github.com/vimalyad/typeahead/tree/main/deploy) or [StockPilot](https://github.com/vimalyad/stockpilot/tree/main/deploy). Compare the readiness checks and the services each application needs before it can accept traffic.

## Sources

The foundational examples draw on my contributions to the devops-heros project. The [original MIT license and copyright notice](LICENSE) are included.
