# Estado atual

> Reescreva este arquivo a cada fase ou marco concluído e ao fim de cada sessão longa
> ([rotina](DEVELOPMENT_PROCESS.md#4-rotina-do-current_statemd)). Datas absolutas.

**Atualizado em:** 2026-11-18 (depois da Execução 05) · **Fase:** 1 🔄. F1.0–F1.6 ✅: **gate completo verde em duas
rodadas idênticas**. Faltam F1.7–F1.10. · Fase 0 ✅ (docs ainda sem commit)

## Repositório
- **Branch atual: `fase-1/sync-upstream` @ `050a79b0`**, sem commits próprios. `main` @ `8be5abce`. Nada enviado por push.
- Upstream remoto à frente (`41d68830` em 2026-11-16; não buscado).
- **Alterações sem commit** (as mesmas desde a Execução 04):
  - `CLAUDE.md` (seção do fork) e `docs/fork/` (não rastreado);
  - `crates/pipeline/src/tests_light.rs`: **idêntico ao head do PR upstream #3801** (blob `dd38bbf0`), com
    `GOLDEN = [0x4830_59a3_ad92_326c, 0x9653_aed0_ea32_aff3]`;
  - `docs/process-versions.md`: parágrafo "**8-bit output dithering**".
- Backups, relativos à raiz:
  - `../../backups/lightcraft-fase1-exec05-20261117/` (**atual**, com a restauração testada e as evidências do gate em
    `gate-evidence/`);
  - `../../backups/lightcraft-fase1-exec01-20261116/` (preservado).
- Um único worktree; sem stash.

## Ambiente
- macOS 26.6.2, Apple M1 Pro, 16 GB de RAM.
- **Disco: 24,7 GiB livres**, caindo também por atividade fora do repo. `target/` tem ~34 GB.
- Rust 1.99.1 com `rustfmt`, `clippy` e `wasm32`. Não instalados: `wasm-bindgen-cli` 0.2.129, `craft-fonts` e o corpus.

## Testes
- **Execução 05:** `cargo xtask ci` ×2, as duas **pass**, 9/9 passos.
- Resultado de cada rodada: **6.059 ✅ / 0 ❌ / 62 ignorados**, 186 skips idênticos (corpus 148, fonts 29, model 8,
  gpu 1).
- Duração: 961 s e 500 s.
- Detalhes em [TEST_RESULTS.md](TEST_RESULTS.md).

## Decisões
- Aceitas: ADR-0003, 0008, 0009 (opção A, alinhada ao PR #3801) e 0010 (opção C).
- Direção aprovada: ADR-0004.
- ADR-0007: a condição está cumprida e reconfirmada na Execução 05; falta criar o arquivo (F1.7).

## Pendências
- **F1.11:** atribuição de licenças nos artefatos. **Bloqueia releases**; não bloqueia o gate.
- **F1.12:** os testes unitários migrados estão no craft-libs (`Workspace` ✅ em `f0f4758`). A decodificação com
  arquivos RAW reais não roda em nenhum CI e ainda precisa de validação com o corpus.
- Commit das mudanças: nada commitado ainda; precisa de autorização.
- **Disco apertado (24,7 GiB):** uma rodada incremental gasta ~2–3 GiB; uma build fria exigiria limpar o `target/`, o
  que precisa de autorização.

## Próxima ação (Execução 06)
1. F1.7: criar o `rust-toolchain.toml` (1.99.1, `rustfmt`, `clippy`, `wasm32`, profile `minimal`) e rodar
   `cargo xtask ci --quick`.
2. Commits por tarefa no branch `fase-1/sync-upstream`, com autorização: o golden mais a nota (F1.5); a documentação do
   fork; o toolchain (F1.7).
3. F1.9: smoke test do app (control 18080, `ui.screenshot` headless).
4. Decidir a liberação de disco: limpar só os artefatos antigos do `target/`, com autorização.
5. Opcional, com autorização: comentar no #3801 e abrir a issue do `NOTICE` no upstream.
