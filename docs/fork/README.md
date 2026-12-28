# Documentação do fork

Este diretório guarda a documentação **específica do fork** (`pedroivoss/lightcraft`). A documentação do
upstream (`storytold/lightcraft`) continua onde está (`AGENTS.md`, `ROADMAP.md`, `docs/*.md`) e não é editada
para fins do fork. Assim os merges do upstream não geram conflitos aqui.

| Arquivo | Para que serve | Quando atualizar |
|---|---|---|
| [CURRENT_STATE.md](CURRENT_STATE.md) | Onde o projeto está agora: fase, ambiente, bloqueios, próxima ação | Ao fim de cada fase ou marco, e ao fim de toda sessão longa |
| [DEVELOPMENT_PROCESS.md](DEVELOPMENT_PROCESS.md) | Como trabalhamos: fases, critérios de aceite, checkpoints, rotina de sessão | Quando o processo mudar |
| [ROADMAP.md](ROADMAP.md) | Fases do fork, com entregáveis e critérios de aceite; requisitos futuros | Ao abrir, fechar ou replanejar uma fase |
| [LICENSE_AUDIT.md](LICENSE_AUDIT.md) | Auditoria de licenças das dependências: allowlist canônica, inventário, obrigações, script reproduzível | A cada sincronização com o upstream ou mudança no `Cargo.lock` |
| [PHASE_1_PLAN.md](PHASE_1_PLAN.md) | Plano e investigação da Fase 1: ambiente, falhas, upstream, CI, tarefas | Durante a Fase 1; congela quando ela fechar |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Arquitetura vista pelo fork: plataformas-alvo e onde cada uma entra no código | Quando uma decisão de arquitetura for tomada |
| [DECISIONS.md](DECISIONS.md) | Registro de decisões técnicas (ADRs curtos) | A cada decisão relevante, inclusive as rejeitadas |
| [TEST_RESULTS.md](TEST_RESULTS.md) | Histórico de execuções reais do gate e dos testes | A cada checkpoint de fase, com números reais |
