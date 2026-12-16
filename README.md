# ci-templates

CI/CD **reutilizável** do laboratório: *reusable workflows* (`workflow_call`) + *composite actions* por stack,
consumidos pelos repositórios de aplicação.

## Estrutura

GitHub exige que *reusable workflows* fiquem **flat** em `.github/workflows/` (subpastas não são suportadas
para o arquivo chamado). Por isso os **gates por stack** ficam flat e a lógica reutilizável mora em **pastas
reais** sob `actions/<stack>/` (composite actions).

```
.github/workflows/        # reusable workflows (workflow_call) — FLAT
  ci-dotnet.yml           # test (unit+integração) + format + docker build
  ci-node.yml             # lint + test + docker build (vite/next/express)
  ci-python.yml           # ruff+bandit + pytest + docker build (fastapi)
  ci-docker.yml           # só docker build (repos docker-only)
  api-contract.yml        # contrato OpenAPI: oasdiff + spec em dia + Schemathesis
  release.yml             # semantic-release → tag vX.Y.Z + GitHub Release; expõe a versão
  build-push.yml          # build + push da imagem no registry
  promote.yml             # re-tag de uma versão já publicada como latest (sem rebuild)
  gitops-bump.yml         # bump do newTag no repo de GitOps, via GitHub App, com PR em auto-merge
actions/                  # composite actions — PASTAS reais por stack
  dotnet/{test,format}/   node/{lint,test}/   python/{lint,test}/   docker/build/
```

As actions de terceiros são referenciadas pela tag de versão maior que o publicador mantém (ex.: `actions/checkout@v7`)
e as composite actions deste repo, pela tag `v2`. Todo job tem `timeout-minutes`.

## Gates de qualidade (PR) — por stack

| Workflow | Faz | Inputs principais |
|---|---|---|
| `ci-dotnet.yml` | `dotnet test` (unit+integração, coverage) + `dotnet-format` + docker build | `solution`, `dotnet-version` (`5.0.x`), `test_filter`, `run_format` (`true`), `build_args` |
| `ci-node.yml` | `npm run <lint>` + `npm test --coverage` + docker build | `node-version` (`20`), `prisma` (`false`), `run_tests` (`true`), `lint_script` (`lint`), `build_args` |
| `ci-python.yml` | `ruff check`/`format --check` + `bandit` + `pytest --cov` + docker build | `python-version` (`3.12`), `extras` (`dev`), `lint_paths` (`app/ tests/`), `package` (`app`), `test_path` (`tests/`), `run_tests` |
| `ci-docker.yml` | só `docker build` (sem push) | `context`, `dockerfile`, `build_args` |

Cada job faz checkout do repo **chamador** e usa as composite actions de `actions/<stack>/`. Nenhum gate dá push
nem precisa de secret.

## Contrato de API (PR)

`api-contract.yml` compara a spec OpenAPI versionada do PR com a da base e testa a API contra ela. Cada job liga
conforme as entradas:

| Job | Liga quando | Faz |
|---|---|---|
| `oasdiff: no breaking changes` | sempre (só em `pull_request`) | `oasdiff/oasdiff-action` `changelog` (resumo do job) e `breaking` com `fail-on`. A spec da base vem do git (`<sha da base>:<spec-path>`); se a base não a versiona, sai de `base-spec-command` (stdout, rodado num checkout da base); sem esse comando, o job só avisa. Serve para qualquer linguagem |
| `spec: <spec-path> up to date with the code` | `export-command` informado | roda o comando e reprova se `spec-path` difere do commitado (`git diff --exit-code`) |
| `schemathesis: API conforms to the spec` | `start-command` e `health-url` informados | sobe a API, espera `health-url` responder e roda `schemathesis/action` com `--checks all` contra `base-url` |

| Input | Padrão | Uso |
|---|---|---|
| `spec-path` | `openapi.json` | spec versionada |
| `fail-on` | `ERR` | severidade do oasdiff que reprova (`ERR`, `WARN`, `INFO`) |
| `base-spec-command` | — | imprime a spec da base quando ela não a versiona |
| `export-command` | — | regenera `spec-path` a partir do código |
| `start-command` / `health-url` | — | sobem a API e dizem quando ela está no ar |
| `base-url` | esquema, host e porta de `health-url` | URL que o Schemathesis chama |
| `runtime` | — | obrigatório quando há comando; só `python-uv` (setup-uv + `uv sync --locked`) |
| `uv-version` | `0.8.22` | versão do uv |

As actions entram pela tag de versão maior que o publicador mantém: `actions/checkout@v7`,
`oasdiff/oasdiff-action/*@v0` e `schemathesis/action@v3`. A `astral-sh/setup-uv` não publica tag maior desde a v8 e
entra pela tag imutável `@v10.4.2`, como o publicador recomenda. O Schemathesis e o uv ficam fixados nas entradas
(`version` da `schemathesis/action` e `uv-version`). O oasdiff não tem entrada de versão: vem da imagem que a
`oasdiff-action` constrói, e acompanha a tag `v0`. As actions do oasdiff rodam com `review: false`, então nenhuma
spec sai do CI e nenhum comentário é postado.

```yaml
on: { pull_request: {} }
permissions: { contents: read }
jobs:
  contract:
    uses: victor-ln/ci-templates/.github/workflows/api-contract.yml@<sha>
    with:
      runtime: python-uv
      export-command: uv run --locked python -m app.export_openapi
      start-command: uv run --locked uvicorn app.main:app --host 127.0.0.1 --port 8000
      health-url: http://127.0.0.1:8000/health
```

## CD / GitOps

| Workflow | Faz | Inputs | Secrets | Outputs |
|---|---|---|---|---|
| `release.yml` | semantic-release no repo chamador → tag `vX.Y.Z` + GitHub Release. Usa o `GITHUB_TOKEN` (`contents: write`); não commita na branch, não comenta nem rotula issues/PRs | `release_branches` (`["main"]`) | — | `published` (`true`/`false`), `version` (`X.Y.Z`) |
| `build-push.yml` | build + push (tags via metadata-action) | `registry` (`docker.io`), `project`, `app`, `tags`, `version` | `REGISTRY_USERNAME`, `REGISTRY_PASSWORD` | `digest` |
| `promote.yml` | confere que `<imagem>:<version>` existe e re-tageia o mesmo digest como `latest`; falha se a imagem não existe (não rebuilda) | `registry` (`docker.io`), `project`, `app`, `version` | `REGISTRY_USERNAME`, `REGISTRY_PASSWORD` | `version` |
| `gitops-bump.yml` | troca o `newTag` de `projects/<project>/<app>/overlays/<env>/kustomization.yaml`, abre PR com a label `ci-bump` e liga o auto-merge (squash) | `project`, `app`, `env`, `new_tag`, `gitops_repo` (`dono/nome`), `gitops_branch` (`main`), `app_id` | `APP_PRIVATE_KEY` | — |

### Como o `gitops-bump` age

- Gera um token do GitHub App (`app_id` + `APP_PRIVATE_KEY`) restrito ao repo de GitOps, com `contents` e
  `pull_requests` de escrita. Nenhum token pessoal entra no fluxo.
- Cria a branch `bump/<app>-<env>-<tag>` a partir da ponta de `gitops_branch` e commita pela mutation GraphQL
  `createCommitOnBranch`: o commit sai com o bot do app como autor e assinado pelo GitHub ("Verified").
- Altera só a linha `newTag:` do overlay, para o diff passar no guarda do repo de GitOps.
- Liga o auto-merge pela mutation `enablePullRequestAutoMerge`, que nunca mescla na hora: se a branch de destino
  não exige aprovação e check, o auto-merge não liga, o job falha e o PR fica aberto. Quem aprova é o guarda do
  repo de GitOps, com outro GitHub App.
- O app precisa estar instalado no repo de GitOps e o repo precisa ter o auto-merge habilitado.

## Consumo — gate de PR (exemplos)

```yaml
jobs:
  ci:
    uses: victor-ln/ci-templates/.github/workflows/ci-python.yml@v2
```

```yaml
jobs:
  ci:
    uses: victor-ln/ci-templates/.github/workflows/ci-node.yml@v2
    with: { run_tests: false, build_args: "VITE_API_URL=https://api.example.test" }
```

## Consumo — CD num workflow só (release → build → bump)

O build e o bump são jobs seguintes do mesmo workflow, ligados por `needs`. Por isso o `GITHUB_TOKEN` basta
para o release: nada depende de a tag disparar outro workflow. A promoção para prod é um disparo manual com a
versão.

```yaml
on:
  push: { branches: [main] }
  workflow_dispatch:
    inputs:
      version: { type: string, required: true }

permissions: {}

jobs:
  release:
    if: github.event_name == 'push'
    permissions: { contents: write }
    uses: victor-ln/ci-templates/.github/workflows/release.yml@v2

  build-image:
    needs: release
    if: needs.release.outputs.published == 'true'
    permissions: { contents: read }
    uses: victor-ln/ci-templates/.github/workflows/build-push.yml@v2
    with:
      project: <namespace>
      app: <app>
      tags: type=raw,value=${{ needs.release.outputs.version }}
      version: ${{ needs.release.outputs.version }}
    secrets:
      REGISTRY_USERNAME: ${{ secrets.REGISTRY_USER }}
      REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}

  deploy-dev:
    needs: [release, build-image]
    permissions: {}
    uses: victor-ln/ci-templates/.github/workflows/gitops-bump.yml@v2
    with:
      project: <project>
      app: <app>
      env: dev
      new_tag: ${{ needs.release.outputs.version }}
      gitops_repo: <dono>/<repo-gitops>
      app_id: ${{ vars.CI_BOT_APP_ID }}
    secrets:
      APP_PRIVATE_KEY: ${{ secrets.CI_BOT_PRIVATE_KEY }}

  promote:
    if: github.event_name == 'workflow_dispatch'
    permissions: {}
    uses: victor-ln/ci-templates/.github/workflows/promote.yml@v2
    with: { project: <namespace>, app: <app>, version: "${{ inputs.version }}" }
    secrets:
      REGISTRY_USERNAME: ${{ secrets.REGISTRY_USER }}
      REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}

  deploy-prod:
    needs: promote
    permissions: {}
    uses: victor-ln/ci-templates/.github/workflows/gitops-bump.yml@v2
    with:
      project: <project>
      app: <app>
      env: prod
      new_tag: ${{ needs.promote.outputs.version }}
      gitops_repo: <dono>/<repo-gitops>
      app_id: ${{ vars.CI_BOT_APP_ID }}
    secrets:
      APP_PRIVATE_KEY: ${{ secrets.CI_BOT_PRIVATE_KEY }}
```

Os segredos vão por nome, não por `secrets: inherit`: cada workflow recebe só o que usa.

## Versionamento

Os chamadores usam a tag de versão maior: `@v2` é o contrato atual (`GITHUB_TOKEN` no release e GitHub App no
bump). A `v2` anda para a frente a cada mudança compatível, e quem chama recebe a mudança sem editar nada; mudança
que quebra quem chama sai numa tag maior nova. Os `ci-*.yml` também chamam as composite actions deste repo por
`@v2`. A `v1` fica no contrato antigo (tokens pessoais) e não é movida.
