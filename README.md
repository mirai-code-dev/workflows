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
