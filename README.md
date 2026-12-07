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

`.tekton/` holds the CD pipeline that deploys the service to OpenShift (#57):

- `workspace.yaml`: the `pipeline-pvc` PersistentVolumeClaim that every task shares
- `pipeline.yaml`: the `cd-pipeline` Pipeline, with the params `GIT_REPO`, `GIT_REF`, `APP_NAME`, `IMAGE_NAME` and `BASE_URL`, and the `pipeline-workspace` workspace
- `tasks.yaml`: our custom tasks that aren't on Tekton Hub
- `scripts/`: the scripts that `deploy` and `bdd` run from the cloned source code
- `events/`: the EventListener, TriggerBinding, TriggerTemplate and Route that start a run on every push to master

Each task was added by its own story. The pipeline has these tasks:

1. `init`: empties the workspace, because the PVC keeps the files of the last run
2. `clone`: clones `GIT_REPO` at `GIT_REF` into the root of the workspace (#61). It uses our `clone-source` task from `tasks.yaml`, so there is nothing to install from Tekton Hub
3. `lint`: installs the dev dependencies of `Pipfile.lock` and runs `make lint` (Flake8 and Pylint) on the cloned source code (#62). It runs right after `clone`, in parallel with `tests`
4. `tests`: runs `make test` on the cloned source code against a Postgres 15 sidecar (#58). It also starts right after `clone`, so it runs at the same time as `lint`
5. `build`: builds the `Dockerfile` from the cloned source code with the `buildah` task of OpenShift Pipelines and pushes the image to `IMAGE_NAME` (#66). It runs only when both `lint` and `tests` pass
6. `deploy`: applies the manifests of `k8s/` with the image that `build` pushed, by its digest, and waits until the Deployment is Ready (#100). It runs only when `build` passes
7. `bdd`: runs the BDD scenarios of `features/` against `BASE_URL` with the `behave` task from `tasks.yaml` (#101). It runs only when `deploy` passes

```text
init -> clone -> lint  --+
              -> tests --+-> build -> deploy -> bdd
```

To apply the files and start a run from your OpenShift project:

```bash
oc apply -f .tekton/
tkn pipeline start cd-pipeline \
  -w name=pipeline-workspace,claimName=pipeline-pvc \
  -p IMAGE_NAME=image-registry.openshift-image-registry.svc:5000/$(oc project -q)/shopcarts:latest \
  -p BASE_URL=https://<your-route-host> \
  --serviceaccount pipeline \
  --use-param-defaults --showlog
tkn pipelinerun list
```

`GIT_REPO`, `GIT_REF` and `APP_NAME` default to this repository, `master` and `shopcarts`. Without `--use-param-defaults`, `tkn` asks for each of them. After changing a file in `.tekton/`, run `oc apply -f .tekton/` again before the next run.

The run uses the `pipeline` ServiceAccount that OpenShift Pipelines creates in each project, the same one the webhook trigger uses. It can push to the project's registry and apply the manifests of `deploy`. With another ServiceAccount, give it those permissions first.

Start only one run at a time: every run shares `pipeline-pvc`, and `init` of a new run empties it while the other run still reads it. Wait for the last run to finish, or cancel it with `tkn pipelinerun cancel`.

`GIT_REF` can be a branch, a tag or a full commit SHA (not a short one). The repository must be public, because the pipeline has no Git credentials. To build another branch, add `-p GIT_REF=<branch>` to the command.

To check the clone of the last run:

```bash
tkn pipelinerun describe --last        # every task succeeded
tkn pipelinerun logs --last -t clone
```

The log ends with the commit that was checked out and the files of the repository. Compare the commit with `git ls-remote https://github.com/CSCI-GA-2820-FA26-001/shopcarts.git master`.

To check that a bad repository or revision stops the pipeline, start a run with `-p GIT_REF=no-such-branch` or `-p GIT_REPO=https://github.com/CSCI-GA-2820-FA26-001/no-such-repo.git`. `clone` and the run both fail, and the tasks that run after `clone` are skipped.

A later task reads the source code with `runAfter: [clone]` and `pipeline-workspace` bound to its own workspace. The repository is at the root of that workspace. The commit is available to it as `$(tasks.clone.results.commit)`.

To see the results of the lint checks of the last run:

```bash
tkn pipelinerun logs --last -t lint
```

Any Flake8 or Pylint finding fails `lint` and the run. `build` has `runAfter: [lint, tests]`, so a `lint` failure skips `build`, `deploy` and `bdd`. To try a failure, push a branch with an unused import and start a run with `-p GIT_REF=<branch>`.

To see the results of the unit tests of the last run:

```bash
tkn pipelinerun logs --last -t tests
```

`tests` runs the same command as CI, `make test`, so a failed test or a coverage below 95% fails the task and the run. The tests use a `postgres:15-alpine` sidecar in the same pod, with the `testdb` database on `localhost:5432`, so they need no Secret and leave no data behind. Like `lint`, the task gets the workspace read-only and writes its virtual environment, `.coverage` and caches to `/tmp`. To try a failure, push a branch with a broken assertion and start a run with `-p GIT_REF=<branch>`; `tests` fails and the tasks after it are skipped.

To check the image of the last run:

```bash
tkn pipelinerun describe --last         # the IMAGE_DIGEST and IMAGE_URL results
tkn pipelinerun logs --last -t build
oc get imagestream shopcarts            # the new image, tagged latest
oc get istag shopcarts:latest -o jsonpath='{.image.metadata.name}'   # the same digest
```

`build` uses the `buildah` Task that OpenShift Pipelines installs in the `openshift-pipelines` namespace, through the cluster resolver, so there is nothing to install. Check that it is there with `oc get task buildah -n openshift-pipelines`. With `IMAGE_NAME` set to `image-registry.openshift-image-registry.svc:5000/$(oc project -q)/shopcarts:latest`, it pushes to the internal registry of your own project, and the registry creates the `shopcarts` ImageStream on the first push. The `pipeline` ServiceAccount that runs the tasks can already push to its own project, so no push Secret is needed.

The pipeline returns the `IMAGE_DIGEST` and `IMAGE_URL` results of `build`. The deploy task (#100) reads the digest as `$(tasks.build.results.IMAGE_DIGEST)` and deploys that exact image instead of the `latest` tag.

If `lint` or `tests` fails, `build` is skipped and no image is pushed. If the Dockerfile doesn't build, `build` and the run fail and the tasks after it are skipped.

To check the deployment of the last run:

```bash
tkn pipelinerun logs --last -t deploy
tkn pipelinerun describe --last         # the IMAGE_DIGEST result
oc get deployment shopcarts -o jsonpath='{.spec.template.spec.containers[0].image}'; echo   # ends with the same digest
oc get pods -l app=shopcarts            # both replicas are Ready
```

`deploy` uses the `openshift-client` Task of OpenShift Pipelines, through the cluster resolver like `build`. Check that both are there with `oc get task buildah openshift-client -n openshift-pipelines`. It runs `.tekton/scripts/deploy.sh` from the cloned source code, which applies `k8s/` (with `k8s/postgres/` and the Route of [OpenShift](#openshift), but without the K3D `ingress.yaml`) and sets the image to the repository of `IMAGE_NAME` at `IMAGE_DIGEST`, so it deploys exactly the image of this run and not whatever `latest` points to. It never creates Secrets or changes permissions: it fails before applying anything if `k8s/` holds a Secret, a ServiceAccount, a Role or a RoleBinding (or their cluster versions) or a Namespace, so the Secrets of [OpenShift](#openshift) have to exist first. If the apply fails or the Deployment isn't Ready within 300 seconds, `deploy` and the run fail and `bdd` is skipped. The tests in `tests/tekton/` check these cases without a cluster, and `make test` runs them with the other unit tests.

`openshift-client` runs its `SCRIPT` parameter as a shell script, and `deploy` puts `APP_NAME`, `IMAGE_NAME` and the digest of `build` into it. Never pass text from a webhook into these values. The trigger (#76) only takes `GIT_REPO` and `GIT_REF` from the push event, and `deploy.sh` also rejects values with unexpected characters.

To see the results of the BDD tests of the last run:

```bash
tkn pipelinerun logs --last -t bdd
```

`bdd` uses `quay.io/rofrano/pipeline-selenium:sp26`, the same image as `lint` and `tests`. `.tekton/scripts/run-bdd.sh` installs the hashed packages of `Pipfile.lock` in a virtual environment in `/tmp` and runs `behave` with `BASE_URL`, so any failed scenario fails `bdd` and the run. The scenarios delete all shopcarts before each one, so `BASE_URL` should point to a deployment whose data we don't need to keep.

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
├── .github/
│   ├── ISSUE_TEMPLATE/     # Templates for stories and bugs
│   └── workflows/ci.yml    # CI: lint and unit tests for master and its pull requests
├── .tekton/
│   ├── pipeline.yaml       # The cd-pipeline Pipeline
│   ├── tasks.yaml          # Our custom tasks: clone-source, lint, tests and behave
│   ├── workspace.yaml      # The pipeline-pvc workspace that every task shares
│   ├── scripts/            # deploy.sh and run-bdd.sh, run by the deploy and bdd tasks
│   └── events/             # Webhook trigger: EventListener, bindings, template and Route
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
│   ├── test_routes.py
│   ├── test_update_item.py
│   └── tekton/             # Tests for deploy.sh and run-bdd.sh, without a cluster
├── k8s/
│   ├── deployment.yaml     # The shopcarts Deployment
│   ├── service.yaml        # Its ClusterIP Service
│   ├── ingress.yaml        # K3D only: http://localhost:8080
│   ├── route.yaml          # OpenShift only: the public HTTPS URL
│   ├── postgres/           # The Postgres StatefulSet and Service
│   ├── verify.sh           # Checks the deployment on K3D
│   └── verify-openshift.sh # Checks the deployment on OpenShift
├── config/                 # K3D registry settings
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
