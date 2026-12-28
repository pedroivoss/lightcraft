# Resultados de testes

Só resultados de execuções reais (regra 7 do `AGENTS.md`). Uma entrada por checkpoint, a mais recente no topo.
Para cada uma: commit, data, máquina, comando, resultado por passo, falhas com causa (confirmada ou não) e skips.

---

## 2026-11-18 · Fase 1 / Execução 05 · F1.6 gate completo ×2 · `fase-1/sync-upstream` @ `050a79b0` + mudanças locais

Árvore: `050a79b0` mais as mudanças da Execução 04 (`tests_light.rs` blob `dd38bbf0`, idêntico ao PR #3801;
`docs/process-versions.md`; `CLAUDE.md`; `docs/fork/`). Máquina: macOS 26.6.2, Apple M1 Pro (Metal), 8 CPUs, 16 GB
(4,3 GB disponíveis). rustc 1.99.1 / cargo 1.99.1, aarch64. Sem corpus, sem `CRAFT_FONTS_DIR`. Backup antes:
`backups/lightcraft-fase1-exec05-20261117/` (restauração testada). Logs e `target/ci` das duas rodadas em
`gate-evidence/` desse backup.

| Passo | Rodada 1 | Rodada 2 |
|---|---|---|
| `fmt` | ok, 5,1 s | ok, 4,1 s |
| `clippy` (`-D warnings`) | ok, 37,1 s | ok, 1,0 s |
| `heif` | ok, 11,4 s | ok, 7,3 s |
| `test` (inclui os doctests, 30 seções: 1 ✅, 3 ignorados) | ok, 14 min 00 s | ok, 7 min 58 s |
| `parity` | ok, 1 min 02 s | ok, 5,6 s |
| `layers` / `assets` / `roots` | ok | ok |
| `wasm` (`cargo check --target wasm32-unknown-unknown`) | ok, 0,6 s | ok, 0,6 s |
| **`cargo xtask ci`** | **pass, exit 0, 961 s** | **pass, exit 0, 500 s** |
| Testes (97 binários) | **6.059 ✅ / 0 ❌ / 62 ignorados** | **6.059 ✅ / 0 ❌ / 62 ignorados** |
| Skips do testkit | 186 (corpus 148, fonts 29, model 8, gpu 1) | 186, lista idêntica |
| `tests_light` | 16/16 ✅ (`v1_and_v2_render_as_before_v3 ... ok`) | 16/16 ✅ |
| Disco livre (início → fim) | 29,7 → 26,7 GiB | 26,7 → 24,7 GiB |

- **Reprodutibilidade:** as duas rodadas têm o mesmo resultado por passo, os mesmos totais, o mesmo conjunto de 5.962
  nomes de teste e a mesma lista de skips. Nenhum teste instável observado. Comparado com a Execução 03 (6.058 ✅,
  1 ❌): +1 é o golden, agora verde.
- Não executado: `cargo xtask web` (falta o `wasm-bindgen-cli`, F1.8); testes com corpus, craft-fonts, modelos e o teste
  de memória da GPU (skips acima); Windows e Linux.
- O disco caiu de 37 GB (fim da Execução 04) para 29,7 GiB antes do gate, por atividade fora do repo. Durante as rodadas
  o `target/` foi de 32 para 34 GB.

---

## 2026-11-17 · Fase 1 / Execução 04 · F1.5 golden V1/V2 · `fase-1/sync-upstream` @ `050a79b0` + mudanças locais

Gate completo **não** reexecutado (fora do escopo). Disco: 39 GB livres no início, **37 GB** no fim.

| Comando / experimento | Resultado | Tempo |
|---|---|---|
| Worktree temporário em `050a79b0` + interruptor diagnóstico `DIAG_NO_DITHER` (offset fixo 0,5) no `finish.rs` do worktree; `cargo test -p lightcraft-pipeline --lib tests_light::diag_dither_explains_golden` | ✅ Sem dither: `[0x5bf0a7c8579f3f34, 0x87a3598c15979e4d]` = **GOLDEN original**. Com dither: `[0x483059a3ad92326c, 0x9653aed0ea32aff3]`. 324 renders: 119.439.360 amostras de 8 bits (RGBA), 12.717.470 mudam (10,65%; ≈14,2% dos canais RGB), **máx \|Δ\| = 1**, Δ médio +0,00098 LSB, **0** saídas 16 bits/float diferentes | ~2 min com build (713 MB de target temporário, removido) |
| `cargo test -p lightcraft-pipeline --lib tests_light` (com a minha 1ª versão do comentário) | ✅ 16/16 | 70 s com recompilação |
| `cargo test -p lightcraft-pipeline --lib` (lib inteira) | ✅ **340 passaram, 0 falharam, 12 ignorados** (no gate: 339 e 1 falha) | 28 s |
| `cargo test -p lightcraft-pipeline --lib tests_light` com o `tests_light.rs` **idêntico ao PR upstream #3801** (blob `dd38bbf0`) | ✅ 16/16, incluindo `v1_and_v2_render_as_before_v3 ... ok` | 18 s |
| `cargo fmt --all -- --check` | ✅ | — |

---

## 2026-11-16 · Fase 1 / Execução 03 · gate completo · `fase-1/sync-upstream` @ `050a79b0`

Árvore: `050a79b0`, mais `CLAUDE.md` e `docs/fork/` sem commit (não afetam o build). `Cargo.lock` sha256 `df4d07af…`.
Máquina: macOS 26.6.2, Apple M1 Pro (Metal), 8 CPUs, 16 GB de RAM (4,7 GB livres no fim). Rust 1.99.1. Sem corpus,
sem `CRAFT_FONTS_DIR`, sem modelos.

### `cargo xtask ci` (15:23:43 → 16:15:35; **real 3.112 s ≈ 52 min**, user 3.980 s, sys 401 s)

| Passo | Resultado | Observação |
|---|---|---|
| fmt | ✅ ok | |
| clippy | ✅ ok | `--workspace --all-targets -D warnings` |
| heif | ✅ ok | |
| test | ❌ FAIL | **1 falha**: `lightcraft-pipeline` `tests_light::v1_and_v2_render_as_before_v3`. Os doctests foram pulados (encadeados por `and_then`, `xtask/src/ci.rs:298`) |
| parity, layers, assets, roots, wasm | ⏭ pulados pelo gate | rodados à parte (abaixo) |

### Passos pulados, rodados à parte (sem repetir a suíte)

| Comando | Resultado | Tempo |
|---|---|---|
| `cargo test --no-fail-fast --workspace --doc` | ✅ 1 passou, 0 falhas, 3 ignorados (30 crates) | 30 s |
| `cargo xtask parity` | ✅ "every command, control and path referenced… exists". Breadth ponderado 83,2% de 546 | 142 s |
| `cargo xtask layers` | ✅ 33 crates, sem violações | <1 s |
| `cargo xtask assets` | ✅ 42 assets, todos com atribuição | <1 s |
| `cargo xtask roots` | ✅ 34 crate roots | <1 s |
| `cargo xtask wasm` | ✅ exit 0. Os mesmos warnings de código morto em `ui-egui`/`engine`/`preview` no wasm32 que já estavam no baseline (`wasm.log` da investigação) | 24 s |

### Contagens do passo `test` (`--lib --bins --tests`, 67 binários) + doctests
- **6.058 passaram** (6.057 + 1 doctest), **1 falhou**, **62 ignorados** (59 + 3).
- **186 skips do `testkit`** (passaram sem rodar as checagens): corpus 148, fontes 29, modelos 8, GPU 1
  (`target/ci/report.json`).
- **TIFF ZIP:** `export::tests::sixteen_bit_zip_tiff_is_never_larger_than_uncompressed ... ok` ✅ (corrigido pelo
  upstream: `7927090f`, depois `craft-image-codecs`).
- **Golden V1/V2:** `[0x483059a3ad92326c, 0x9653aed0ea32aff3]`, **idênticos** aos do bisect da investigação da Fase 1
  (os valores depois do `56d1cc28`).
- Por que o total caiu (6.379 → 6.058): os `#[test]` na árvore foram de 6.473 em `8be5abce` para 6.033 em `050a79b0`
  (−440), quase todos em `crates/raw/src/vendor/*` e `crates/raw/src/preview/tests.rs`, que foram para o `craft-raw`.
  > **Correção (Execução 04):** o `git grep -c` superestimou os totais. Por arquivo (`git show <rev>:<f> | grep -c`),
  > somando a árvore ou só os arquivos alterados: **6.371 → 6.018 (−353)**. Saíram 377 de `crates/raw` e
  > `crates/meta`, e entraram 24 em outros crates. Detalhes na Execução 04.
  Esses testes rodam no craft-libs, não no nosso gate.

### Disco
53 GB livres no início e **42 GB** no fim (o build somou ~11 GB em `target/`).

---

## 2026-11-16 · Fase 1 / Execução 02 · `fase-1/sync-upstream` @ `050a79b0` · auditoria de licenças (sem testes)

Nenhum teste ou gate rodado (fora do escopo da execução). Rodou apenas análise de metadados, com detalhes em
[LICENSE_AUDIT.md](LICENSE_AUDIT.md):

| Verificação | Resultado |
|---|---|
| Avaliador SPDX × allowlist **canônica** (`craft-contrib` @ `f7502233`) sobre `cargo metadata --locked` | 1 de 744 não satisfeito: `colored` (MPL-2.0, só dev, sem modificação), coberto pela cláusula do MPL |
| Avaliador SPDX × cópia local do `AGENTS.md` | 41 de 744 (todos já em `8be5abce`) |
| Autoteste do avaliador (6 expressões conhecidas) | ✅ |
| `cargo tree -e normal` por target (macOS, Windows, wasm32) | Vão no binário: `jpeg-encoder` (IJG), ICU4X (Unicode-3.0), `webpki-roots` (CDLA; não no wasm), `clipboard-win` (BSL; só Windows). Não vão: `colored`, `libfuzzer-sys` |

---

## 2026-11-16 · Fase 1 / Execução 01 · branch `fase-1/sync-upstream` @ `050a79b0` (HEAD anterior: `8be5abce`)

**O gate não foi rodado:** a auditoria de licenças parou a execução (ADR-0010). Detalhes em
[PHASE_1_PLAN.md, Execução 01](PHASE_1_PLAN.md#execução-01-2026-11-16-sincronização).

| Comando | Resultado |
|---|---|
| `git merge-tree --write-tree HEAD 050a79b0` | ✅ sem conflitos |
| `git merge --ff-only 050a79b0` (no branch novo) | ✅ fast-forward, 73 commits, nenhum commit criado |
| `cargo metadata --format-version 1 --locked` | ✅ 777 pacotes resolvidos (baixou as revs git novas) |
| auditoria de licenças | ❌ `jpeg-encoder` 0.6.1 `(MIT OR Apache-2.0) AND IJG`; outras pré-existentes no ADR-0010 |
| `cargo xtask roots` | ✅ 34 crate roots |
| `fmt`, `clippy`, `heif`, `test`, `parity`, `layers`, `assets`, `wasm` | **não rodados** |

Disco: 59 GB livres no início e **58 GB** depois do `cargo metadata`. `target/`: 19 GB.

---

## 2026-11-16 · Fase 1 (investigação) · commit `8be5abce` (mesmo estado local da Fase 0)

**Mudança no ambiente:** instalados `rustfmt` 1.10.0, `clippy` 0.1.99 (ambos do commit `58cf8f9c35` do `rustc`
1.99.1) e o target `wasm32-unknown-unknown`. A suíte completa **não** foi reexecutada: só os passos do gate que nunca
tinham rodado e testes direcionados. Detalhes e evidências em [PHASE_1_PLAN.md](PHASE_1_PLAN.md#b-análise-das-falhas-de-teste).

| Comando | Resultado | Tempo |
|---|---|---|
| `cargo fmt --all -- --check` | ✅ | — |
| `cargo clippy --workspace --all-targets --keep-going -- -D warnings` | ✅ sem lints (só avisos do Cargo: 3 patches de egui não usados e craft-fonts ausente) | 91 s (deps já compiladas) |
| passo `heif`: `cargo clippy -p lightcraft-codecs --features heif --all-targets -- -D warnings` + testes `codecs --features heif` + `engine … heic` | ✅ clippy; testes 1 + 68 (1 ignorado) + 94 + 3 passaram | 19 s de clippy |
| `cargo xtask wasm` | ✅ | 71 s |
| `cargo test -p lightcraft-engine --lib export::tests::sixteen_bit_zip_tiff_is_never_larger_than_uncompressed` | ❌ (igual à Fase 0) | — |
| `cargo test -p lightcraft-pipeline --lib tests_light::v1_and_v2_render_as_before_v3` em `8be5abce` | ❌ (igual à Fase 0, hashes idênticos) | — |
| o mesmo teste em `fc97c728` (worktree temporário) | ✅ **passa** nesta máquina | ~50 s com build |
| `git bisect run` `fc97c728..8be5abce` (caminhos de render) | primeiro ruim: `56d1cc28` (dithering Bayer, #3509) | 7 passos |
| hash por profundidade em `56d1cc28~1` e `56d1cc28` | só 8 bits muda; 16 bits e HDR idênticos | — |
| experimento `flate2` 1.1.10 (scratchpad): `zlib-rs` contra `miniz_oxide`, níveis 1 e 6 | `zlib-rs` nível 1 expande +4,1% (ruído 0,01) e +5,6% (0,03); os outros comprimem | — |

**Estado do gate em `8be5abce`:** `fmt` ✅ · `clippy` ✅ · `heif` ✅ · `test` ❌ (2) · `parity` ❌ · `layers` ✅ ·
`assets` ✅ · `roots` ✅ · `wasm` ✅. O `cargo xtask ci` completo ainda para em `test`.

---

## 2026-11-15 · Fase 0 · baseline · commit `8be5abce` (+ remoção local de `.github/` sem commit)

> **Correção (2026-11-16):** a linha do golden V1/V2 abaixo estava errada. O teste só faz a asserção em macOS
> aarch64, então "passa no CI Linux" não prova nada, e a causa não é ponto flutuante: é o dithering de 8 bits do
> `56d1cc28`. Veja a entrada de 2026-11-16. A falha do TIFF ZIP tem causa confirmada: o backend `zlib-rs` no nível 1.

**Máquina:** macOS 26.6.2, Apple Silicon (aarch64), 8 CPUs, 16 GB de RAM (~3 GB livres durante a execução),
Rust 1.99.1 stable. Sem `CRAFT_FONTS_DIR`, sem corpus (`corpus/` vazio: 0 de 462 raws fixados), build fria.

### `cargo xtask ci` (gate completo)
Parou no primeiro passo:

| Passo | Resultado | Observação |
|---|---|---|
| fmt | ❌ não rodou | `cargo-fmt` não instalado no toolchain (`rustup component add rustfmt`) |
| clippy, heif, test, parity, layers, assets, roots, wasm | ⏭ pulados pelo gate | O gate para na primeira falha |

Componentes instalados no toolchain: só `cargo`, `rustc`, `rust-std` (aarch64-apple-darwin). Faltam `rustfmt`,
`clippy` e o target `wasm32-unknown-unknown`.

### Passos rodados à parte (sem dependências ausentes)

| Comando | Resultado | Detalhe |
|---|---|---|
| `cargo xtask layers` | ✅ | 33 crates, sem violação de camadas |
| `cargo xtask assets` | ✅ | 42 assets, todos com atribuição |
| `cargo xtask roots` | ✅ | 34 crate roots com `forbid(unsafe_code)` e a lista de deny |
| `cargo xtask parity` | ❌ | 2 caminhos citados não existem: `docs/parity-checklist.md:172` → `crates/meta/src/xmp_merge.rs`; `:743` → `crates/meta/src/gpx.rs`. Desatualização da documentação do upstream; não corrigido. Breadth ponderado: 83,2% de 546 linhas |
| `cargo test --workspace --no-fail-fast` | ❌ 2 falhas | **6.379 passaram, 2 falharam, 61 ignorados**, 91 binários de teste. 975 s de relógio (inclui build fria; 4.359 s de CPU de usuário). `target/` ficou com 13 GB |

### Falhas de teste

| Teste | Reprodução | Causa |
|---|---|---|
| `lightcraft-engine` `export::tests::sixteen_bit_zip_tiff_is_never_larger_than_uncompressed` (`crates/engine/src/export/tests.rs:962`) | Determinística (falha de novo isolada) | **Do upstream:** o mesmo teste falha no CI Linux do upstream nesse commit (`ci.yml` no push de `8be5abce`). Com ruído 0,01, o TIFF ZIP de 16 bits sai com 1.214.454 B, maior que o sem compressão (1.180.486 B) |
| `lightcraft-pipeline` `tests_light::v1_and_v2_render_as_before_v3` (`crates/pipeline/src/tests_light.rs:142`) | Determinística (falha de novo isolada) | **Só aqui:** passa no CI Linux x64 do upstream. Hash golden diferente em macOS aarch64. Hipótese **não confirmada**: diferença de ponto flutuante entre plataformas (FMA/vetorização). O CI do upstream não roda testes em macOS |

### Skips
Os skips do `testkit` (GPU, fontes, corpus) são listados por `cargo xtask ci` só quando o passo de teste roda dentro do
gate, o que não aconteceu aqui. Sem `CRAFT_FONTS_DIR` e sem corpus, os testes que dependem deles foram pulados.
**Contagem exata: não verificada.**

### Estado do upstream no momento
`storytold/lightcraft` `main` já está cerca de 50 PRs à frente (#4282, CI verde em 2026-11-15). O fork não foi
sincronizado (o ref `upstream/main` não foi buscado localmente).
