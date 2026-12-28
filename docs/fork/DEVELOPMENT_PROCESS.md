# Processo de desenvolvimento do fork

Complementa as regras do `AGENTS.md`. Em caso de conflito, o `AGENTS.md` vale, a menos que um ADR em
[DECISIONS.md](DECISIONS.md) diga outra coisa.

## 1. Trabalho por fases

Toda frente de trabalho é uma fase do [ROADMAP.md](ROADMAP.md). Uma fase tem:

- **Objetivo**: uma frase.
- **Entregáveis**: o que existe no fim (código, docs, medições).
- **Critérios de aceite**: verificáveis por comando, teste ou screenshot. "Funciona" não é critério.
- **Checkpoints**: pontos intermediários em que o estado é registrado (no máximo a cada marco relevante).

Uma fase só abre depois que a anterior foi fechada ou explicitamente pausada no `CURRENT_STATE.md`.

## 2. Ciclo de uma tarefa

1. **Ler o estado:** `docs/fork/CURRENT_STATE.md`, depois `git status`, `git worktree list` e `git log -5`.
2. **Verificar antes de afirmar** (regras 2 e 3 do `AGENTS.md`): abrir as definições usadas, confirmar a causa de
   um bug no código.
3. **Branch:** `fase-N/descricao-curta` a partir de `main`. Nunca trabalhar direto em `main` (regra 8).
4. **Implementar com teste:** todo recurso ou correção tem um teste que falha sem a mudança.
5. **Iterar com** `cargo xtask ci --quick`; **antes de fechar**, `cargo xtask ci` completo.
6. **Mudança visível na UI:** rodar o app com `--control <porta 18000–19999>`, tirar `ui.screenshot` e olhar.
7. **Commit** só com o gate verde e só com autorização do mantenedor. Mensagem: `F<N>.<k>: descrição`.

## 3. Checkpoint (fim de fase ou marco relevante)

No mesmo commit, ou no commit de fechamento do marco:

1. Rodar `cargo xtask ci` e acrescentar uma linha em [TEST_RESULTS.md](TEST_RESULTS.md) com o commit, a data, o
   resultado por passo, a contagem de testes e os skips. Só números que rodaram de fato (regra 7).
2. Atualizar [CURRENT_STATE.md](CURRENT_STATE.md) (rotina abaixo).
3. Marcar os critérios de aceite no [ROADMAP.md](ROADMAP.md) e mudar o status da fase.
4. Registrar em [DECISIONS.md](DECISIONS.md) toda decisão tomada no caminho.
5. Se o recurso existe no checklist do upstream, atualizar `docs/parity-checklist.md` / `docs/gaps.md` como o
   `AGENTS.md` pede.

## 4. Rotina do CURRENT_STATE.md

Atualize **ao concluir cada fase ou marco relevante**, ao encontrar um bloqueio e **antes de encerrar uma sessão
longa** (mesmo sem marco), para a próxima sessão retomar sem reconstruir contexto.

- Reescreva as seções; não acumule histórico nelas. O histórico fica em `TEST_RESULTS.md`, `DECISIONS.md` e no git.
- Mantenha: fase atual e status, último checkpoint (commit + data), estado do ambiente, alterações locais não
  commitadas, bloqueios, decisões pendentes, próxima ação concreta.
- Datas absolutas (AAAA-MM-DD), nunca "ontem" ou "semana passada".
- Se algo não foi verificado, escreva "não verificado".

## 5. Sessões longas

- Commits pequenos e frequentes (com autorização), para um crash perder minutos e não horas.
- Ao retomar depois de um crash: `git status`, `git worktree list` e, em cada worktree, `git log main..HEAD`.
- Agentes em paralelo: worktree próprio, `CARGO_TARGET_DIR=target/agent-<nome>`, porta de controle própria
  (18000–19999), pasta de rascunho própria. Apague o target dir ao terminar (o disco é compartilhado).
- Só um `cargo xtask ci` por vez na máquina (há uma trava em `xtask/src/ci_lock.rs`).

## 6. O que sempre exige autorização

Commit, push, PR, releases, um remote novo, instalar ferramentas ou componentes, dependências com licença fora da
allowlist, segredos, gastos, git destrutivo (`reset --hard`, `push --force`, `clean`, apagar branches) e qualquer
coisa difícil de desfazer.
