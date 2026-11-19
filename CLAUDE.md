## Learning project

Type: portfolio. The code-mentor plugin is active: the learner writes the solution, AI gives hints, explanations and reviews.

Project: scooter-dispatch, a learning project for one week (19-23 November 2026). Two Node.js services for scooter rentals in Tallinn in one pnpm workspace, with a web UI built on the free Frontend Mentor design "IP Address Tracker". The Frontend Mentor design archive stays local and in `.gitignore`; its license forbids sharing it.

### apps/rides

- **Versions**: Node.js 26 LTS, TypeScript 7, Fastify, MySQL 8.4.13 (schema kept TiDB-compatible), mysql2, Kysely, kysely-ctl, @platformatic/kafka, pino, prom-client. Kafka 4.2.2 in KRaft mode.
- **Test command**: `pnpm --filter rides test`; one file: `pnpm vitest run <path>`. Testcontainers needs Docker running.
- **Test framework**: Vitest with real MySQL in Testcontainers, Fastify `inject()` for HTTP, AAAAA steps (Arrange, Anticipate, Act, Assert).
- **Docs**: https://nodejs.org/docs/latest/api/ , https://www.typescriptlang.org/docs/ , https://fastify.dev/docs/latest/ , https://kysely.dev/docs/intro , https://node.testcontainers.org/ , https://dev.mysql.com/doc/refman/8.4/en/ , https://kafka.apache.org/documentation/
- **The learner's**: `src/`, `test/`, `tests/`, `migrations/`.
- **Open to AI**: `fixtures/` for fakes, stubs and test data; `seeds/` for seed data and seed scripts that call the learner's code (for example `registerScooter`); `dev/` for local scripts.

### apps/geo-search

- **Versions**: Node.js 26 LTS, TypeScript 7, Fastify, Elasticsearch 9.5.6 with the official client, @platformatic/kafka, pino, prom-client.
- **Test command**: `pnpm --filter geo-search test`; one file: `pnpm vitest run <path>`.
- **Test framework**: Vitest, fake Elasticsearch client and fake Kafka messages on the Anticipate step, Fastify `inject()` for HTTP.
- **Docs**: https://nodejs.org/docs/latest/api/ , https://fastify.dev/docs/latest/ , https://www.elastic.co/docs/reference/elasticsearch/clients/javascript , https://www.elastic.co/docs/reference/elasticsearch , https://kafka.apache.org/documentation/
- **The learner's**: `src/`, `test/`, `tests/`, `migrations/`.
- **Open to AI**: `fixtures/` for fakes, stubs and test data; `seeds/` for seed data and seed scripts that call the learner's code; `dev/` for local scripts.

### packages/contracts

- **Versions**: TypeScript 7, ts-json-schema-generator, Ajv (through Fastify).
- **Test command**: `pnpm --filter contracts test`; schema generation: `pnpm gen`. The generated schema file is committed.
- **Test framework**: Vitest.
- **Docs**: https://www.typescriptlang.org/docs/ , https://github.com/vega/ts-json-schema-generator , https://ajv.js.org/
- **The learner's**: `src/`, `test/`, `tests/`, `migrations/`.
- **Open to AI**: `fixtures/` for test data, `dev/` for local scripts.

### packages/platform (Monday, optional)

- **Versions**: Node.js 26 LTS, TypeScript 7, Fastify, mysql2, Kysely, pino, prom-client.
- **Test command**: `pnpm --filter platform test`.
- **Test framework**: Vitest.
- **Docs**: https://nodejs.org/docs/latest/api/ , https://fastify.dev/docs/latest/
- **The learner's**: `src/`, `test/`, `tests/`, `migrations/`.
- **Open to AI**: `fixtures/` for test data, `dev/` for local scripts.

### apps/web

- **Versions**: React 19, Vite 8, react-leaflet 5, Leaflet, TanStack Query 5, TypeScript 7. Vite proxies both services instead of CORS.
- **Test command**: `pnpm --filter web test`.
- **Test framework**: Vitest and Testing Library. No browser end-to-end tests this week.
- **Docs**: https://react.dev/reference/react , https://vite.dev/guide/ , https://react-leaflet.js.org/ , https://leafletjs.com/reference.html , https://tanstack.com/query/latest/docs/framework/react/overview , https://www.frontendmentor.io/challenges/ip-address-tracker-I8-0yYAH0
- **The learner's**: `src/`, `app/`, `tests/`, `e2e/`.
- **Open to AI**: `mocks/` for MSW handlers and fake APIs, `fixtures/` for test data, `dev/` for scripts and seeds.

### Repo-wide files that belong to the learner

- Infrastructure: `compose.yaml`, `compose.yml`, `docker-compose.yaml`, `docker-compose.yml`, `infra/**` (Prometheus rules, Grafana provisioning).
- CI: `.github/workflows/**`.
- Design and write-up: `DESIGN.md`, `docs/adr/**`, `README.md`, `LEARNING.md`.
- Scripts: `scripts/**` (the `pnpm smoke` script on Bash, curl and jq).

Root `seeds/` (for example `seeds/places.tallinn.json` from OpenStreetMap and the 300-scooter seed) is open to AI.

Files in the learner's folders change only by the learner's hand, terminal included: shell commands such as echo, sed or cp leave them alone.

AI-written code goes in its own commits with a Co-Authored-By trailer naming the model; the README section "What I wrote and where AI helped" is built from them.

Commands: `/code-mentor:review`, `/code-mentor:compare`, `/code-mentor:teachback`.
