# express-docker-app-multibranch

> A TypeScript Express API with a Jenkins multibranch pipeline and a GitHub Actions workflow for branch-based deploy and rollback, built as a workshop exercise.

## Overview

A TypeScript Express API with a Jenkins multibranch pipeline and a GitHub Actions workflow for branch-based deploy and rollback.

This is a workshop exercise. The pipeline comments are teaching notes in Thai.

## Objectives

- Practise a Jenkins Multibranch Pipeline that deploys `develop` to a dev container and `main` to a prod container after approval.
- Practise a manual rollback to an earlier image tag.
- Repeat the same flow as GitHub Actions jobs in `.github/workflows/main.yml`.

## Key Features

- Four GET routes: `/`, `/api/hello`, `/api/health` and `/api/users`.
- Multi-stage Dockerfile: a `builder` stage and a `production` stage.
- Jenkins `ACTION` parameter: `Build & Deploy` or `Rollback`.
- Branch-based image tags: the short Git hash plus `latest` on `main`, `dev-<build number>` on other branches.
- Manual approval before the prod deploy on `main`.
- n8n webhook notifications after a deploy, a rollback or a failure.
- A development setup in `docker-compose.dev.yml`.

## Architecture

The app is one Express process in `src/app.ts`. It listens on port 3000. It has no database; `/api/users` returns a hard-coded list.

```text
Git push (develop or main)
  -> Jenkins (Jenkinsfile) or GitHub Actions (.github/workflows/main.yml)
       -> npm ci and npm test
       -> docker build --target production, push to Docker Hub (DOCKER_REPO:<tag>)
       -> deploy
            Jenkins: containers on the Jenkins agent's Docker
              develop -> express-app-dev  (host port 3001)
              main    -> express-app-prod (host port 3000), after approval
            GitHub Actions: prints deploy values only
       -> n8n webhook
```

## System Workflow

### Jenkins

The `Jenkinsfile` is for a Jenkins Multibranch Pipeline job. It has an `ACTION` parameter (`Build & Deploy` or `Rollback`):

- **Build & Deploy**: checkout, then `npm ci` and `npm test` in `node:22-alpine`, then build and push the image. On `main` the tag is the short Git hash and `latest` is also pushed; on other branches the tag is `dev-<build number>`.
- Branch `develop` deploys the `express-app-dev` container on port 3001.
- Branch `main` waits up to one hour for manual approval, then deploys the `express-app-prod` container on port 3000.
- **Rollback**: runs the image in `ROLLBACK_TAG` on the `dev` or `prod` container from `ROLLBACK_TARGET`.
- After a build it removes the local images. After every run it cleans the workspace. It posts to an n8n webhook after a deploy, a rollback or a failure.

### GitHub Actions

`.github/workflows/main.yml` has the same flow as GitHub Actions jobs. It runs on push and pull request to `develop` and `main`, and on manual dispatch.

```text
build-and-test -> build-and-push-docker -> deploy-dev                   (develop)
build-and-test -> build-and-push-docker -> approval-prod -> deploy-prod (main)
rollback                                                                (manual run with action Rollback)
notify-failure                                                          (runs if a listed job fails)
```

The manual run has three inputs: `action` (`Build & Deploy` or `Rollback`), `rollback_tag`, and `rollback_target` (`dev` or `prod`).

## Tech Stack

- Node.js 22 (`node:22-alpine` image)
- TypeScript 5
- Express 5
- Jest 30, ts-jest and Supertest for tests
- `ts-node` for the development setup
- Docker and Docker Compose
- Jenkins (Multibranch Pipeline) and GitHub Actions
- n8n webhooks for notifications

## Quick Start

Install, test, build and run the app, then build and run the Docker image:

```bash
npm ci && npm test
npm run build && npm start
docker build --target production -t express-docker-app .
docker run -d -p 3000:3000 express-docker-app
docker compose -f docker-compose.dev.yml up --build   # dev setup on port 3002
```

## Configuration

The app reads no environment variables. The port is fixed at 3000 in `src/app.ts`.

Jenkins needs the credentials `dockerhub-cred` (username and password) and `n8n-webhook` (secret text). GitHub Actions needs the secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` and `N8N_WEBHOOK_URL`, and the environments `development`, `production-approval` and `production`.

`DOCKER_REPO` is hard-coded in both pipelines. Replace it with your own Docker Hub repository.

The Jenkins `environment` block also sets the container names and host ports: `express-app-dev` on 3001 and `express-app-prod` on 3000.

## Usage

### Example

```bash
curl http://localhost:3001/api/health     # DEV container
# {"status":"UP"}
```

### Rollback

- Jenkins: run the branch job with **Build with Parameters**, set `ACTION` to `Rollback`, and fill in `ROLLBACK_TAG` and `ROLLBACK_TARGET`.
- GitHub Actions: run the workflow by hand with `action` set to `Rollback`, and fill in `rollback_tag` and `rollback_target`.

## Project Structure

| File | Purpose |
| --- | --- |
| `src/app.ts` | Express app and routes. |
| `tests/app.test.ts` | Jest and Supertest test for `GET /api/hello`. |
| `Dockerfile` | `builder` stage compiles TypeScript; `production` stage runs `dist/app.js`. |
| `docker-compose.dev.yml` | Runs the `builder` stage with `ts-node`, with `src` mounted, on host port 3002. |
| `Jenkinsfile` | Multibranch pipeline described in [System Workflow](#system-workflow). |
| `Jenkinsfile_single_pipeline` | Earlier single-branch pipeline. It is the same as the `Jenkinsfile` in `express-docker-app-day6`. |
| `.github/workflows/main.yml` | GitHub Actions CI/CD workflow. |
| `package.json`, `package-lock.json` | Dependencies and scripts: `build`, `start`, `start:ts`, `test`. |
| `tsconfig.json`, `jest.config.js` | TypeScript and Jest settings. |
| `.dockerignore`, `.gitignore` | Files left out of the Docker build context and of Git. |

## Testing & Evaluation

```bash
npm test
```

`tests/app.test.ts` has one test for `GET /api/hello`. The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.

Both pipelines run `npm test` before they build the image. `npm test` runs `jest` without `--coverage`, so it writes no coverage report.

## Deployment

- Jenkins deploys with `docker run` on the Jenkins agent itself: `express-app-dev` on port 3001 from `develop`, and `express-app-prod` on port 3000 from `main` after approval.
- In the GitHub Actions workflow, the deploy and rollback steps only print values. The `docker` commands are commented out.
- To run the image by hand, see [Quick Start](#quick-start).

## Monitoring & Observability

- `GET /api/health` returns `{"status":"UP"}`. It does not check anything else.
- The app logs one line at start-up: `Application is running on port 3000`.
- The Dockerfile has no `HEALTHCHECK`.
- Both pipelines post a JSON message to an n8n webhook after a deploy, a rollback or a failure. A failed webhook call does not fail the run.

## Security

- Docker Hub and n8n values come from Jenkins credentials (`dockerhub-cred`, `n8n-webhook`) and GitHub secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `N8N_WEBHOOK_URL`). None are stored in the repository.
- `.gitignore` and `.dockerignore` exclude `.env` files.
- The prod deploy waits for a manual approval.
- The API has no authentication.
- The Dockerfile has no `USER` line, so the app runs as root inside the container.

## Troubleshooting

- **The Jenkins deploy stages do not run.** The stages use `branch 'develop'` and `branch 'main'`, which need a Multibranch Pipeline job.
- **A rollback stops at once.** Set the rollback tag. GitHub Actions prints `Error: ROLLBACK_TAG is required when action is Rollback`. Jenkins stops with a Thai error message that asks for `ROLLBACK_TAG`.
- **The GitHub Actions approval job does not wait.** Add a required reviewer to the `production-approval` environment.
- **Code changes do not show in the compose setup.** `ts-node` does not reload. Restart the container after you edit `src`.

## Known Limitations

- The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.
- In the GitHub Actions workflow, the deploy and rollback steps only print values. The `docker` commands are commented out.
- The approval job in GitHub Actions only waits if you add a required reviewer to the `production-approval` environment.
- In the Jenkins rollback stage, the `post` notification uses variables that are defined inside the `steps` block. This can fail.
- `ts-node` in the compose setup does not reload on file changes. Restart the container after you edit `src`.
- `DOCKER_REPO` is hard-coded in both pipelines. Replace it with your own Docker Hub repository.
- The `develop` branch on the remote adds a `/api/products` route and more sample users. This README describes `main`.

## Contributing

This is a workshop exercise. Open an issue to report a bug or suggest a change.

## Documentation

Portfolio: https://suphanut.pages.dev

This README is the only documentation in the repository.

## License & Ownership

No licence file; all rights reserved by the author. `package.json` sets `"license": "UNLICENSED"` and `"private": true` to match.

Maintained by fluke-suphanut.
