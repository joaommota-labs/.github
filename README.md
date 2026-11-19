# joaommota-labs/.github

Ficheiros partilhados por todos os repositórios da organização:

- `SECURITY.md` e `.github/pull_request_template.md`: predefinições do GitHub para os repositórios que não tenham os seus.
- `default.json`: preset partilhado do Renovate. Num repositório, usa `"extends": ["github>joaommota-labs/.github"]` no `renovate.json`.

O resto da configuração comum (Claude Review bloqueante, rulesets, Dependabot) vem do template `joaommota-labs/project-bootstrap` e do script de baseline.
