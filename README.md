# workflows

Workflows reutilizáveis da Mirai Code (`workflow_call`). Repositório privado, com acesso liberado para os repositórios da organização
(Settings → Actions → General → Access).

## `seguranca.yml`

SAST (Semgrep), Trivy e gitleaks. O repositório que chama mantém no próprio `seguranca.yml` os gatilhos (push, PR, semanal), o `concurrency`
e o que é da sua linguagem (audit de dependências, imagem).

```yaml
jobs:
  varreduras:
    uses: mirai-code-dev/workflows/.github/workflows/seguranca.yml@<sha-do-commit> # v1
    with:
      semgrep-configs: p/owasp-top-ten p/typescript p/react
      semgrep-excludes: node_modules dist docs
      trivy-skip-dirs: node_modules,dist
```

Fixe sempre por SHA (o Dependabot do chamador atualiza). Os digests das imagens ficam só neste arquivo e são trocados à mão.

## `seguranca-imagem.yml`

Para repositórios com Dockerfile em vários alvos (`api`, `worker`...): constrói cada alvo e varre a imagem com o Trivy.

```yaml
  imagens:
    uses: mirai-code-dev/workflows/.github/workflows/seguranca-imagem.yml@<sha-do-commit>
    with:
      targets: '["api","worker","migrate"]'
      prefix: kane
```

## `publicar-worker.yml`

Constrói e publica um site estático num Cloudflare Worker. O chamador decide quando rodar (só `main`, depois do CI) e passa os segredos
(`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, e `UI_REPO_TOKEN` quando `link-ui: true`), um a um: `secrets: inherit` entregaria todos os
segredos do repositório. O job usa o environment `prd`, e as variáveis de `build-vars` são lidas dentro dele.

```yaml
  publicar:
    needs: [qualidade, testes, build]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: mirai-code-dev/workflows/.github/workflows/publicar-worker.yml@<sha-do-commit>
    with:
      build: bun run build
      deploy: bun run deploy
      build-vars: '{"VITE_API_URL":"KANE_API_URL"}'
      link-ui: true
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
      UI_REPO_TOKEN: ${{ secrets.UI_REPO_TOKEN }}
```

## `publicar-imagem.yml`

Constrói cada alvo do Dockerfile e publica em `ghcr.io/<org>/<prefix>-<alvo>`: `latest` e o SHA curto na `main`, a versão numa tag `vX.Y.Z`.
Chame depois da varredura de `seguranca-imagem.yml`, e o job chamador precisa de `permissions: packages: write`.

```yaml
  publicar:
    needs: [imagens]
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/v')
    permissions: { contents: read, packages: write }
    uses: mirai-code-dev/workflows/.github/workflows/publicar-imagem.yml@<sha-do-commit>
    with:
      targets: '["api","worker","migrate"]'
      prefix: kane
```
