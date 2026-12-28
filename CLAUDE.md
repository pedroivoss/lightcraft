@AGENTS.md

# Fork pedroivoss/lightcraft

Fork do `storytold/lightcraft` (remote `upstream`; `origin` é o fork), que está sendo evoluído para um editor
fotográfico profissional para **macOS, Windows e Samsung Galaxy Tab S10 FE**. Todas as regras do `AGENTS.md`
acima continuam valendo (clean room, Rust puro, nunca crashar, tudo é um comando, assets). Os desvios do fork
são só os registrados em `docs/fork/DECISIONS.md`.

## Início de toda sessão
1. Leia `docs/fork/CURRENT_STATE.md` (fase atual, bloqueios, próxima ação).
2. Rode `git status`, `git worktree list` e `git log --oneline -5`. Não desfaça alterações locais que você não fez.
3. Trabalhe só dentro da fase ativa em `docs/fork/ROADMAP.md`, seguindo `docs/fork/DEVELOPMENT_PROCESS.md`.

## Comandos
- Gate completo: `cargo xtask ci` (fmt, clippy, testes, parity, layers, assets, roots, wasm; para na primeira falha).
- Iteração: `cargo xtask ci --quick`. Passos avulsos: `cargo xtask layers | assets | roots | parity | wasm`.
- Testes: `cargo test --workspace`, ou `cargo test -p <crate>` (ex.: `-p lightcraft-pipeline`).
- App: `cargo run --release -p lightcraft -- --control 18080` (use uma porta de 18000–19999, não a 7980).
- Headless: `lightcraft-cli snapshot --demo --script tour.jsonl -o out.png --size 1600x1000`.
- Web (base do Tab S10 FE hoje): `cargo xtask web --serve` (precisa do target `wasm32-unknown-unknown`).

## Convenções do fork
- Documentação do fork: só em `docs/fork/`. Não edite `AGENTS.md` para fins do fork.
- Ao fechar uma fase ou marco: atualize `docs/fork/CURRENT_STATE.md`, acrescente uma linha a
  `docs/fork/TEST_RESULTS.md` com números que rodaram de fato e registre as decisões em `docs/fork/DECISIONS.md`.
- Commit, push, PR, instalação de ferramentas e git destrutivo: só com autorização explícita do mantenedor.
- Commits e PRs sem atribuição a agente (regra 15; ADR-0006).
- O REA nunca é usado em binários da Adobe (ADR-0005). Context7 serve para consultar a documentação de bibliotecas
  (egui 0.37: `/emilk/egui`).
