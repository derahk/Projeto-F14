# F14 CORE — Componentes Principais

Visão resumida dos componentes centrais do Projeto F14 (núcleo aplicacional e infraestrutura mínima exigida).

- Autenticação
  - Gestão de usuários, roles e permissões para acesso às APIs e à interface.
  - Suporte a SSO/OAuth2 e tokens de API para integrações.

- Configurações
  - Armazenamento versionado das configurações do sistema (feature flags, parâmetros de discretização, thresholds).
  - Preferência por armazenar configurações críticas em DB e/ou configuração centralizada (ex.: Vault/Consul).

- Banco PostgreSQL
  - Repositório primário dos dados: concursos, linhas, colunas, cenários, ocorrências, agregados, hipóteses, UCs, pipeline_runs.
  - Estruturas de particionamento, índices e materialized views conforme Modelo Físico.

- API
  - Endpoints REST/GraphQL para ingestão, consulta de cenários, execução de análises, consulta de hipóteses e geração de palpites.
  - Controle de versão da API e contratos claramente documentados.

- Cache
  - Camada de cache (Redis) para resultados frequentemente acessados: perfis, matrizes de transição, UCs populares.
  - Estratégias de invalidação ligadas a pipeline_runs e refresh de materialized views.

- Logs
  - Logs estruturados (JSON) para auditoria e rastreabilidade: ingestões, execuções de motores, decisões do Knowledge Engine.
  - Centralização via ELK/EFK ou serviço gerenciado (Cloud Logging).

- Atualizações
  - Pipeline de ingestão e jobs periódicos (cron/airflow) para reprocessamento incremental e recomputação de agregados.
  - Versionamento de discretizações, regras e pipelines (registro em pipeline_runs).

- Versionamento
  - Versionamento de esquemas (migrations), código e definições de discretização/regras.
  - Cada execução de análise grava scripts_hashes e params para garantir reprodutibilidade.

---

Próximo passo: gravar este resumo em docs/00_F14_CORE.md no repositório (recomendo branch de trabalho `docs/update-volume1`). Deseja que eu salve agora e em qual branch?