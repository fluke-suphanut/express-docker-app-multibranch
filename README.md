# express-docker-app-multibranch

![Banner: a railway splits into two tracks, each with a container car, and the lower track ends at a barrier gate](docs/banner.png)

A TypeScript Express API with a Jenkins multibranch pipeline and a GitHub Actions workflow for branch-based deploy and rollback.

Portfolio: https://suphanut.pages.dev

## What it is

This is a workshop exercise. The pipeline comments are teaching notes in Thai.
The app listens on port 3000 and has four GET routes: `/`, `/api/hello`, `/api/health` and `/api/users`.

The `Jenkinsfile` is for a Jenkins Multibranch Pipeline job. It has an `ACTION` parameter (`Build & Deploy` or `Rollback`):

- **Build & Deploy**: checkout, then `npm ci` and `npm test` in `node:22-alpine`, then build and push the image. On `main` the tag is the short Git hash and `latest` is also pushed; on other branches the tag is `dev-<build number>`.
- Branch `develop` deploys the `express-app-dev` container on port 3001.
- Branch `main` waits up to one hour for manual approval, then deploys the `express-app-prod` container on port 3000.
- **Rollback**: runs the image in `ROLLBACK_TAG` on the `dev` or `prod` container from `ROLLBACK_TARGET`.
- After a build it removes the local images. After every run it cleans the workspace. It posts to an n8n webhook after a deploy, a rollback or a failure.

`.github/workflows/main.yml` has the same flow as GitHub Actions jobs. It runs on push and pull request to `develop` and `main`, and on manual dispatch.

## Files

| File | Purpose |
| --- | --- |
| `src/app.ts` | Express app and routes. |
| `tests/app.test.ts` | Jest and Supertest test for `GET /api/hello`. |
| `Dockerfile` | `builder` stage compiles TypeScript; `production` stage runs `dist/app.js`. |
| `docker-compose.dev.yml` | Runs the `builder` stage with `ts-node`, with `src` mounted, on host port 3002. |
| `Jenkinsfile` | Multibranch pipeline described above. |
| `Jenkinsfile_single_pipeline` | Earlier single-branch pipeline. It is the same as the `Jenkinsfile` in `express-docker-app-day6`. |
| `.github/workflows/main.yml` | GitHub Actions CI/CD workflow. |

## How to run

```bash
npm ci && npm test
npm run build && npm start
docker build --target production -t express-docker-app .
docker run -d -p 3000:3000 express-docker-app
docker compose -f docker-compose.dev.yml up --build   # dev setup on port 3002
```

Jenkins needs the credentials `dockerhub-cred` (username and password) and `n8n-webhook` (secret text). GitHub Actions needs the secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` and `N8N_WEBHOOK_URL`, and the environments `development`, `production-approval` and `production`.

## Example

```bash
curl http://localhost:3001/api/health     # DEV container
# {"status":"UP"}
```

## Limits

- The test builds its own Express app. It does not import `src/app.ts`, so it does not test the real routes.
- In the GitHub Actions workflow, the deploy and rollback steps only print values. The `docker` commands are commented out.
- The approval job in GitHub Actions only waits if you add a required reviewer to the `production-approval` environment.
- In the Jenkins rollback stage, the `post` notification uses variables that are defined inside the `steps` block. This can fail.
- `ts-node` in the compose setup does not reload on file changes. Restart the container after you edit `src`.
- `DOCKER_REPO` is hard-coded in both pipelines. Replace it with your own Docker Hub repository.
- The `develop` branch on the remote adds a `/api/products` route and more sample users. This README describes `main`.

## Licence

This repository has no licence file, so default copyright applies.
