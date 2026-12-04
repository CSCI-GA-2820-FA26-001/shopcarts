# Shopcarts REST API

[![Build Status](https://github.com/CSCI-GA-2820-FA26-001/shopcarts/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/CSCI-GA-2820-FA26-001/shopcarts/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/CSCI-GA-2820-FA26-001/shopcarts/graph/badge.svg?branch=master)](https://codecov.io/gh/CSCI-GA-2820-FA26-001/shopcarts)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)

A RESTful shopping cart management service developed for **CSCI-GA 2820: DevOps and Agile Methodologies** at New York University.

## Overview

The Shopcarts REST API allows customers to manage shopping carts and the products stored in them.

The service supports:

- Creating shopping carts for users
- Retrieving, updating, listing, and deleting shopping carts
- Adding products to shopping carts
- Retrieving, updating, listing, and deleting individual cart items
- Persisting shopping carts and items in PostgreSQL

Each shopcart belongs to a user and can contain multiple items. Each item stores a product ID, name, quantity, and price.

## Technology Stack

- **Python 3.12** — Programming language
- **Flask** — REST API framework
- **Flask-RESTX** — REST resources and Swagger documentation
- **Flask-SQLAlchemy** — Database models and persistence
- **PostgreSQL** — Relational database
- **Pytest and pytest-cov** — Automated testing and coverage
- **Flake8 and Pylint** — Code quality checks
- **Docker and VS Code Dev Containers** — Repeatable development environment

## Getting Started

### Prerequisites

- Git
- Docker
- Visual Studio Code
- VS Code Dev Containers extension

### 1. Clone the repository

```bash
git clone https://github.com/CSCI-GA-2820-FA26-001/shopcarts.git
cd shopcarts
```

### 2. Open the development container

Open the repository in Visual Studio Code.

Use the Command Palette and select **Dev Containers: Reopen in Container**.

The development environment includes the application container and a PostgreSQL database container configured through `.devcontainer/docker-compose.yml`.

### 3. Run the service

From the VS Code Dev Container terminal, run:

```bash
make run
```

The Flask service runs on port **8080**.

Open:

http://localhost:8080/

The root URL serves the Shopcarts admin page, a web page for working with shopcarts without curl or Postman. The buttons get wired up one story at a time (#69–#73, #53, #56); Clear, Create, Search, Retrieve, List All, Update and Delete already work. Create makes an OPEN shopcart for the entered User ID, fills the form with its generated ID, and displays a success or validation message. Search shows the shopcarts of the User ID you enter, or every shopcart when it is empty, and fills the form with the first result. Retrieve fills the form with the shopcart whose ID you enter. List All shows every shopcart and leaves the form alone. Update changes the User ID of the shopcart in the form and keeps its items. Delete removes a shopcart by ID and clears the form.

The Swagger UI at http://localhost:8080/apidocs/ documents the endpoints under `/api` and lets you try them.

### Upgrading an existing database

The service creates its tables with `db.create_all()` when it starts. That creates missing tables but never adds columns to tables that already exist. A database created before the shopcart `status` field was added fails with `column shopcart.status does not exist`. Fresh databases, including the one CI uses, are not affected.

To add the column and keep your data, run this once from the Dev Container terminal:

```bash
python - <<'EOF'
from sqlalchemy import create_engine, text
from service.config import DATABASE_URI

with create_engine(DATABASE_URI).begin() as conn:
    conn.execute(text(
        "ALTER TABLE shopcart ADD COLUMN IF NOT EXISTS status VARCHAR(16) NOT NULL DEFAULT 'OPEN'"
    ))
EOF
```

Existing shopcarts become `OPEN` and keep their items. Running it again does nothing.

If you don't need the local data, `flask db-create` drops and recreates all tables instead.

## PostgreSQL on Kubernetes

Story #38 adds a PostgreSQL StatefulSet, persistent storage, and a headless Service
under `k8s/postgres/`. See the [deployment and persistence-test guide](k8s/postgres/README.md)
for Secret setup, K3D deployment, and a repeatable Pod-recreation test. This can be
validated without deploying the Shopcarts API; API wiring belongs to Story #36.

## REST API Endpoints

The service provides the following endpoints. The Shopcart and Item endpoints are under `/api` and documented at `/apidocs/`. The checkout endpoint is also implemented using Flask-RESTX.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | The Shopcarts admin page |
| GET | `/health` | Health check for Kubernetes probes; returns `{"status": "OK"}` |
| GET | `/apidocs/` | Swagger UI for the `/api` endpoints |
| POST | `/api/shopcarts` | Create a shopping cart |
| GET | `/api/shopcarts` | List all shopping carts, or one customer's with `?user_id=` |
| GET | `/api/shopcarts/{shopcart_id}` | Retrieve a shopping cart |
| PUT | `/api/shopcarts/{shopcart_id}` | Update a shopping cart |
| DELETE | `/api/shopcarts/{shopcart_id}` | Delete a shopping cart |
| POST | `/api/shopcarts/{shopcart_id}/items` | Add an item to a shopping cart |
| GET | `/api/shopcarts/{shopcart_id}/items` | List items in a shopping cart |
| GET | `/api/shopcarts/{shopcart_id}/items/{item_id}` | Retrieve a specific item from a shopping cart |
| PUT | `/api/shopcarts/{shopcart_id}/items/{item_id}` | Update an existing item in a shopping cart |
| DELETE | `/api/shopcarts/{shopcart_id}/items/{item_id}` | Delete an item from a shopping cart |
| PUT | `/api/shopcarts/{shopcart_id}/checkout` | Check out a shopping cart (action) |

### Shopcart Data Model

A shopcart contains:

- `id` — Unique shopcart identifier
- `user_id` — Identifier of the customer
- `status` — `OPEN` or `CHECKED_OUT`. New shopcarts start `OPEN`. The server manages this field, so a `status` sent in a POST or PUT body is ignored
- `created_at` — Creation timestamp
- `last_updated` — Last modification timestamp
- `items` — List of items in the shopcart

### Item Data Model

An item contains:

- `id` — Unique item identifier
- `shopcart_id` — Identifier of its parent shopping cart
- `product_id` — Product identifier
- `name` — Product name
- `quantity` — Number of units
- `price` — Unit price

### Validation and Error Responses

- Shopcart `user_id` must be an integer (not a boolean).
- Item `product_id` must be an integer, and `name` must be a non-empty string.
- Item `quantity` must be a positive integer (`quantity > 0`).
- Item `price` must be a finite, non-negative number (`price >= 0`).
- The service assigns resource IDs; an item cannot be moved to another shopcart by specifying `shopcart_id` in its request body.
- `400 Bad Request` is returned for invalid resource data.
- `404 Not Found` is returned when a requested shopcart or item does not exist, or when an item does not belong to the specified shopcart. DELETE is the exception: it is idempotent, so it returns `204 No Content` even when the resource doesn't exist.
- Every 404 message names the missing ids: `Shopcart with id '<id>' could not be found.` or `Item with id '<item_id>' could not be found in Shopcart '<id>'.`
- Checking out an empty shopcart returns `400 Bad Request`.
- `405 Method Not Allowed` is returned for unsupported HTTP methods; `415 Unsupported Media Type` is returned for unsupported request media types.
- Unknown fields in Shopcart and Item JSON request bodies are rejected with 400 Bad Request. Server-managed fields such as id remain handled according to their existing rules.

## API Usage Examples

These examples assume that the application is running on `localhost:8080`.

### Create a Shopping Cart

```bash
curl -X POST http://localhost:8080/api/shopcarts \
  -H "Content-Type: application/json" \
  -d '{"user_id": 101}'
```

A successful request returns `201 Created` with the new shopcart.

### List Shopping Carts

```bash
curl http://localhost:8080/api/shopcarts
```

A successful request returns `200 OK` with a JSON array of shopcarts.

To list only one customer's shopcarts, add `user_id`:

```bash
curl "http://localhost:8080/api/shopcarts?user_id=101"
```

This returns an empty array if the customer has no shopcarts, and `400 Bad Request` if `user_id` is not an integer.

### Retrieve a Shopping Cart

```bash
curl http://localhost:8080/api/shopcarts/1
```

Replace `1` with an existing shopcart ID.

### Add an Item to a Shopping Cart

```bash
curl -X POST http://localhost:8080/api/shopcarts/1/items \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": 1001,
    "name": "Notebook",
    "quantity": 2,
    "price": 12.99
  }'
```

A successful request returns `201 Created` with the created item.

### List Items in a Shopping Cart

```bash
curl http://localhost:8080/api/shopcarts/1/items
```

### Retrieve a Specific Item

```bash
curl http://localhost:8080/api/shopcarts/1/items/1
```

Replace both IDs with an existing shopcart and an item belonging to that shopcart. A successful request returns `200 OK` with the item's JSON representation.

### Update an Item

```bash
curl -X PUT http://localhost:8080/api/shopcarts/1/items/1 \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": 1001,
    "name": "Large notebook",
    "quantity": 5,
    "price": 9.99
  }'
```

Replace both IDs with an existing shopcart and an item belonging to it. Send all four fields (`product_id`, `name`, `quantity`, and `price`) in the PUT request. A successful update returns `200 OK` with the updated item. The item ID and its parent shopcart stay unchanged; `id` and `shopcart_id` in the request body are ignored. Invalid item data returns `400 Bad Request`, and a missing shopcart, missing item, or item belonging to a different shopcart returns `404 Not Found`.

### Delete an Item

```bash
curl -X DELETE http://localhost:8080/api/shopcarts/1/items/1
```

A successful deletion returns `204 No Content`.

### Check Out a Shopping Cart

```bash
curl -X PUT http://localhost:8080/api/shopcarts/1/checkout
```

No request body is needed. A successful checkout returns `200 OK` with the shopcart and `"status": "CHECKED_OUT"`; its items are unchanged. Checking out a cart that is already checked out returns `200 OK` with the same shopcart. An empty shopcart returns `400 Bad Request`, and a missing shopcart returns `404 Not Found`.

## Testing and Code Quality

### Run Automated Tests

```bash
make test
```

The test suite uses Pytest and enforces a minimum of **95% code coverage**.

### Run Code Quality Checks

```bash
make lint
```

This command runs Flake8 and Pylint against the application and test code.

### Run the BDD Tests

The Behave scenarios in `features/` drive the admin web page in a headless browser with Selenium. The Dev Container is built from `quay.io/rofrano/pipeline-selenium`, which includes Chromium, Firefox and their drivers. If you opened the container before this change, rebuild it with **Dev Containers: Rebuild Container**.

Start the service in one terminal:

```bash
honcho start
```

Then run the scenarios in another:

```bash
behave
```

`behave` exits with a non-zero code if any step fails. These environment variables change how it runs:

| Variable | Default | Purpose |
|---|---|---|
| `BASE_URL` | `http://localhost:8080` | Where the service is running |
| `WAIT_SECONDS` | `30` | How long a step waits for the page |
| `DRIVER` | `chrome` | `chrome` or `firefox` |

Each scenario starts with `Given the following shopcarts`, which deletes every shopcart through the REST API and creates one per table row. `Given the following items in the shopcart of customer "<user_id>"` adds items to that customer's shopcart. These two steps only set up the data: every When and Then step goes through the admin page, so a scenario never checks its result by calling the API. The browser steps in `features/steps/web_steps.py` find fields and buttons by their label: the "User ID" field is `shopcart_user_id` and the "Search" button is `search-btn`. Every button handler on the page empties the `flash_message` when it is pressed and sets it when its request finishes, so `I should not see "<user_id>" in the results` waits for that message before it reads the table.

### Available Development Commands

| Command | Purpose |
|---|---|
| `make help` | Display available commands |
| `make install` | Install Python dependencies |
| `make run` | Start the application |
| `make test` | Run tests with coverage |
| `make lint` | Run Flake8 and Pylint |
| `make build` | Build the `cluster-registry:5000/shopcarts:1.0` image |
| `make cluster` | Create the local K3D cluster with a registry |
| `make push` | Push the image to the cluster registry |
| `make deploy` | Create the Secrets if they don't exist yet, then apply the manifests in `k8s/` |

## Docker and Kubernetes

The `Dockerfile` builds a Python 3.12 image with the runtime dependencies only. It runs gunicorn as a non-root user on `$PORT`, which defaults to 8080:

To try the image from the Dev Container terminal against the development database, stop `make run` first, since both use port 8080:

```bash
make build
docker run --rm --network host -e DATABASE_URI="$DATABASE_URI" cluster-registry:5000/shopcarts:1.0
```

The Dev Container already sets `DATABASE_URI` to its Postgres database, and `--network host` lets the container reach it as `postgres`. To use another database, set it in quotes, for example `-e DATABASE_URI="postgresql+psycopg://postgres:pgs3cr3t@postgres:5432/postgres"`.

`k8s/` deploys the service and its Postgres database to the K3D cluster, reachable at http://localhost:8080 through an Ingress. `make deploy` creates the Secrets the first time it runs, so these commands are all it takes. See [k8s/README.md](k8s/README.md) for the details:

```bash
make cluster
make build push
make deploy
bash k8s/verify.sh
```

## OpenShift

The same manifests deploy the service and Postgres to an OpenShift project (#65). On OpenShift, `k8s/route.yaml` gives the service a public HTTPS URL in place of the K3D Ingress. `make deploy` doesn't apply it, because K3D has no Route kind.

Run these from the repository root after `oc login`, in your own project:

```bash
oc project <your-project>

# 1. The Secrets, once per project. Nothing is printed and no password is committed.
#    Keep an existing postgres-secret: Postgres keeps the password it was first started with.
oc get secret postgres-secret || oc create secret generic postgres-secret   --from-literal=POSTGRES_PASSWORD="$(python3 -c 'import secrets; print(secrets.token_hex(24))')"
oc get secret shopcarts-secret || oc create secret generic shopcarts-secret   --from-literal=SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex())')"

# 2. Build the Dockerfile in the cluster and push the image to the project's internal registry.
#    The build image task of the CD pipeline (#66) automates this step.
oc get bc shopcarts || oc new-build --name shopcarts --binary --strategy docker
oc start-build shopcarts --from-dir . --follow

# 3. Postgres, the service and its Route
oc apply -f k8s/postgres/ -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/route.yaml
oc set image deployment/shopcarts   shopcarts=image-registry.openshift-image-registry.svc:5000/$(oc project -q)/shopcarts:latest

# 4. Check the acceptance criteria
oc get pods -l app.kubernetes.io/part-of=shopcarts
bash k8s/verify-openshift.sh
```

The Deployment builds `DATABASE_URI` from `postgres-secret` and reads `SECRET_KEY` from `shopcarts-secret`, so the same two Secrets work on K3D and OpenShift. It listens on 8080 and uses `/health` for its liveness and readiness probes.

`k8s/verify-openshift.sh` checks that the shopcarts and postgres pods are Ready, that `GET /health` through the Route returns `{"status": "OK"}`, and that a shopcart created through the Route can still be read after the postgres pod is deleted and comes back. It deletes the shopcart it creates. All `PASS` messages must appear and the script must exit with status 0.

To get the Route URL, for example for `BASE_URL` of the CD pipeline:

```bash
echo "https://$(oc get route shopcarts -o jsonpath='{.spec.host}')"
```

OpenShift runs every container with a random user ID instead of the one in the image. The entrypoint of `postgres:15-alpine` is written for this: it creates `PGDATA`, a subdirectory of the volume that OpenShift makes writable for the pod, and runs `initdb` as that user. If `postgres-0` crashes instead, start with `oc logs postgres-0`. If `oc start-build` is refused because Docker builds aren't allowed in your project, build and push with `docker` or `podman` to the registry's public route instead (`oc registry info --public`).

To redeploy after a change, run `oc start-build shopcarts --from-dir . --follow` and `oc rollout restart deployment/shopcarts`.

## CD Pipeline (Tekton)

The single `cd-pipeline` in `.tekton/pipeline.yaml` uses one shared source
workspace and runs these stages:

1. `init`: clears the previous checkout from the workspace (#57).
2. `clone`: checks out `GIT_REPO` at `GIT_REF` using `clone-source` (#61).
3. `lint` and `tests`: run in parallel after clone. Lint runs Flake8 and Pylint;
   tests run Pytest against a temporary Postgres sidecar and enforce 95% coverage
   (#62, #58). Both mount the source read-only and write generated files to `/tmp`.
4. `build`: waits for both checks, builds the Dockerfile, and pushes `IMAGE_NAME`
   using the installed OpenShift `buildah` Task (#66). Its `IMAGE_DIGEST` and
   `IMAGE_URL` results are also returned by the PipelineRun.
5. `deploy`: runs after build, applies the image at
   `$(tasks.build.results.IMAGE_DIGEST)`, and waits for the Deployment to become
   Ready (#100). A rendering, apply, or rollout failure fails the PipelineRun.
6. `bdd`: runs only after deploy succeeds, using the custom `behave` Task and
   `BASE_URL` from this PipelineRun (#101). Any failed scenario fails the run.

```text
init -> clone -> lint  --+
             -> tests --+-> build -> deploy -> bdd
```

### Prerequisites and execution

Use the OpenShift project prepared by #65, with PostgreSQL storage,
`postgres-secret`, `shopcarts-secret`, and the application's Route configured.
The existing PipelineRun service account needs permission to push the image and
apply the application manifests in that project. The cluster resolver must be
enabled and able to read the installed `buildah` and `openshift-client` Tasks:

```bash
oc get task buildah openshift-client -n openshift-pipelines
```

The `openshift-client` Task must expose a `SCRIPT` parameter and a `manifest_dir`
workspace mounted at `/workspace/manifest_dir`. Check the installed Task before
the first run; catalog versions can differ. Deploy neither creates Secrets nor
changes RBAC. Keep those resources outside `k8s/`.

Apply the resources from the same revision that the run will clone:

```bash
oc apply -f .tekton/workspace.yaml -f .tekton/tasks.yaml -f .tekton/pipeline.yaml
```

Set `GIT_REF` to that revision (a branch, tag, or full commit SHA), `IMAGE_NAME`
to the full registry/repository/tag, `BASE_URL` to the test deployment's URL,
and `PIPELINE_SERVICE_ACCOUNT` to the configured service account. Use an isolated
test deployment: the BDD fixtures delete shopcarts between scenarios. For example,
the OpenShift internal image name is
`image-registry.openshift-image-registry.svc:5000/PROJECT/shopcarts:latest`.

```bash
tkn pipeline start cd-pipeline \
  -w name=pipeline-workspace,claimName=pipeline-pvc \
  -p GIT_REF="$GIT_REF" \
  -p IMAGE_NAME="$IMAGE_NAME" \
  -p BASE_URL="$BASE_URL" \
  --serviceaccount "$PIPELINE_SERVICE_ACCOUNT" \
  --use-param-defaults --showlog
```

`GIT_REPO` defaults to this public repository and `APP_NAME` to `shopcarts`.
The clone task has no Git credentials. Do not run two PipelineRuns against the
same `pipeline-pvc` at once: init clears it. Parallel lint/tests also require the
cluster's Tekton workspace scheduling to support the ReadWriteOnce volume.

### Deployment and verification

The deploy stage runs `.tekton/scripts/deploy.sh` from the cloned checkout. It
renders the new image locally before applying any resources, removes only the
final image tag (preserving a registry port), and deploys
`repository@sha256:<build-digest>`. The source manifests are unchanged.
It applies nested manifests such as `k8s/postgres/`, retains Route manifests,
and skips the local K3D `k8s/ingress.yaml`. Credentials and access grants in the
apply directory are rejected. The Deployment and application container must
both match `APP_NAME`; readiness has a 300-second timeout.

`openshift-client` accepts a shell `SCRIPT`. Its application/image parameters
must be trusted pipeline configuration and the digest must come from build;
do not pass arbitrary webhook text into these parameters.

Inspect a specific run rather than relying on PR approval or a green rollout:

```bash
tkn pipelinerun describe "$RUN_NAME"
tkn pipelinerun logs "$RUN_NAME" -t build
tkn pipelinerun logs "$RUN_NAME" -t deploy
tkn pipelinerun logs "$RUN_NAME" -t bdd
oc get deployment shopcarts -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Check that the deployed image matches the PipelineRun's `IMAGE_DIGEST` exactly.
Clone, lint, test, build, or deployment failure must fail the run and prevent
the dependent stages from executing. The script's command-boundary tests run
with `python -m unittest discover -s tests/tekton -v`; they supplement actual
Tekton runs and do not prove OpenShift permissions or networking.

The `behave` Task uses `quay.io/rofrano/pipeline-selenium:sp26` and passes
`BASE_URL` into the runner's environment. `.tekton/scripts/run-bdd.sh` verifies
Pipfile.lock and installs its exact hashed package set in a temporary virtual
environment; source is read-only and caches stay under `/tmp`. It then runs
the existing browser scenarios, preserving Behave's exit status. It does not
require root or change the container's home directory.

Verify both failure paths in a disposable environment: failed deployment must
skip BDD entirely, and a deliberately failing BDD scenario must fail the entire
PipelineRun. A successful build or rollout alone is insufficient.

The Deploy and BDD stories build on the team's #99, #104, #105, #106, and #107
PRs. They now extend `cd-pipeline`; no separate release pipeline is needed.
Remote OpenShift acceptance remains pending until that environment is available.

### Run the pipeline on every push to master

`.tekton/events/` starts `cd-pipeline` automatically when GitHub sends a push event for `master` (#76):

- `event_listener.yaml`: the `cd-listener` EventListener. Its `github` interceptor rejects any request that isn't signed with the webhook secret, and its `cel` interceptor drops pushes to other branches, to other repositories, and branch deletions
- `trigger_binding.yaml`: `cd-binding` takes the repository URL and the SHA of the pushed commit (`after`) from the event, so the run builds exactly that commit
- `project_binding.yaml`: `cd-project-binding` holds `IMAGE_NAME` and `BASE_URL`, which depend on the project
- `trigger_template.yaml`: `cd-template` creates the PipelineRun on the shared `pipeline-pvc` workspace
- `route.yaml`: the public HTTPS URL of the EventListener, for the webhook

Set it up once per project, after `oc apply -f .tekton/` and the Route of the service (see [OpenShift](#openshift)):

```bash
# The secret that GitHub signs each webhook request with
oc get secret github-webhook-secret || oc create secret generic github-webhook-secret   --from-literal=secretToken="$(python3 -c 'import secrets; print(secrets.token_hex(20))')"

oc apply -f .tekton/events/
# project_binding.yaml has placeholders, so apply it again with the values of this project
sed -e "s|<project>|$(oc project -q)|"     -e "s|<route-host>|$(oc get route shopcarts -o jsonpath='{.spec.host}')|"     .tekton/events/project_binding.yaml | oc apply -f -

oc get eventlistener cd-listener          # wait until AVAILABLE is True
echo "https://$(oc get route el-cd-listener -o jsonpath='{.spec.host}')"
oc get secret github-webhook-secret -o jsonpath='{.data.secretToken}' | base64 -d; echo
```

Then add the webhook in GitHub, which needs Admin access to the repository: **Settings > Webhooks > Add webhook**, with the EventListener URL above as the Payload URL, `application/json` as the Content type, the secret above as the Secret, and **Just the push event**. GitHub shows a green check next to each delivery that the EventListener accepted.

To check the trigger without pushing, send a signed push event yourself:

```bash
bash .tekton/events/send-test-push.sh master        # starts a run of the current master commit
bash .tekton/events/send-test-push.sh some-branch   # starts nothing
tkn pipelinerun list
tkn pipelinerun describe --last                     # GIT_REF is the pushed SHA
```

A request without the right signature gets an error back and starts nothing. If a push starts no run, look at `oc logs deployment/el-cd-listener`.

All the runs share `pipeline-pvc`, so two pushes to master in a row start two runs on the same workspace. Wait for the first run to finish, or cancel it with `tkn pipelinerun cancel`, before pushing again.

## Project Structure

```text
shopcarts/
├── .devcontainer/          # VS Code development environment
├── .tekton/                # Tekton CD pipeline, its tasks and workspace
├── service/
│   ├── __init__.py         # Flask application initialization
│   ├── config.py           # Application configuration
│   ├── models.py           # Shopcart and Item models
│   ├── routes.py           # REST API routes
│   ├── static/             # Admin page: index.html, rest_api.js, Bootstrap and jQuery
│   └── common/             # Error handling, logging, utilities
├── features/               # BDD scenarios
│   ├── environment.py      # Browser setup for Behave
│   ├── shopcarts.feature
│   └── steps/              # Data loading and web page steps
├── tests/
│   ├── factories.py        # Test data factories
│   ├── test_cli_commands.py
│   ├── test_models.py
│   └── test_routes.py
├── k8s/                    # Kubernetes manifests for the service and Postgres
├── wsgi.py                 # Application entry point
├── Dockerfile              # Container image for the service
├── Procfile                # Application process configuration
├── Pipfile                 # Python dependencies
├── Makefile                # Development commands
└── README.md               # Project documentation
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

This repository was developed for **CSCI-GA.2820-001: DevOps and Agile Methodologies** at New York University, taught by [John Rofrano](https://cs.nyu.edu/~rofrano/).

The project is based on the NYU DevOps project template, which includes original material copyrighted by John Rofrano.
