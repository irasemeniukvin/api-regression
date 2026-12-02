# api-regression-ai-api-testing

API regression suite for the public [Swagger Petstore](https://petstore3.swagger.io/) (OpenAPI 3, v1.0.27).

- API base URL: `https://petstore3.swagger.io/api/v3`
- OpenAPI spec: <https://petstore3.swagger.io/api/v3/openapi.json>

## What it tests

`collections/petstore-collection.json` (Postman Collection v2.1) runs one full lifecycle of a pet:

1. **Create pet** – `POST /pet` (200)
2. **Get pet after create** – `GET /pet/{petId}` (200)
3. **Update pet** – `PUT /pet` (200)
4. **Get pet after update** – `GET /pet/{petId}` (200)
5. **Delete pet** – `DELETE /pet/{petId}` (200)
6. **Verify deletion** – `GET /pet/{petId}` (404)

Every request checks the documented status code, the response against the `Pet` schema (where a body is returned),
and data consistency (id, name, status, category, photoUrls, tags match what was sent / updated).

Design notes:
- `baseUrl` is a collection variable; override it to point at another environment.
- `petId` is generated in the pre-request script of step 1 (`Date.now()*100 + random`), so there is no fixed test data
  and parallel runs do not collide. Name variables are derived from it.
- The collection cleans up after itself: step 5 deletes the created pet, step 6 confirms it is gone.
  If a run is aborted between steps 1 and 5, a `regr-pet-<id>` record may remain on the shared public server.

## Run

Postman: import `collections/petstore-collection.json` and use *Run collection*.

CLI with [Newman](https://github.com/postmanlabs/newman):

```powershell
npm install -g newman
newman run collections/petstore-collection.json `
  --reporters cli,json `
  --reporter-json-export results/newman-run.json
```

Override the base URL if needed: `--env-var baseUrl=https://example.com/api/v3`

## CI and reports

`.github/workflows/newman.yml` ("API regression (Newman)") runs the collection with Newman 6 on every push to `main`
that changes `collections/**` or the workflow, and manually via *Actions → Run workflow*.

- Reporters: `cli`, `json` and [`htmlextra`](https://github.com/DannyDainton/newman-reporter-htmlextra).
- Artifacts (kept even when assertions fail): `newman-report` (`results/newman-run.json`) and `htmlextra-report` (`index.html`).
- On `main` the HTML report is published to GitHub Pages by a separate `deploy-pages` job (`actions/deploy-pages`),
  also when assertions fail: <https://irasemeniukvin.github.io/api-regression/>.
  One-time setup: *Settings → Pages → Source: GitHub Actions*. Pages for a private repository needs a paid GitHub plan.
- The workflow job is still marked failed when assertions fail.

## Layout

```
collections/   Postman collection
results/       raw run output (git-ignored, folder kept)
reports/       generated reports (git-ignored, folder kept)
```

## Caveat

The Petstore is a shared public demo server: data is reset periodically and occasional flakiness is possible.
