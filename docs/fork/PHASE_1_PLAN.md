# Fase 1: estabilização do ambiente e baseline reproduzível (plano)

**Status:** planejada e investigada em 2026-11-16 · **execução aguardando aprovação do mantenedor**.
Fase no [ROADMAP.md](ROADMAP.md#fase-1-ambiente-verde-e-reproduzível); números em [TEST_RESULTS.md](TEST_RESULTS.md);
decisões em [DECISIONS.md](DECISIONS.md). Nenhuma correção, mudança de CI ou sincronização foi aplicada.

Legenda: **[C]** causa confirmada por experimento ou código · **[H]** hipótese ainda não testada.

---

## A. Auditoria do ambiente (verificada em 2026-11-16)

| Item | Estado |
|---|---|
| Repositório | `main` em `8be5abce` = `origin/main`; único worktree; sem stash. Sem commit: 11 arquivos de `.github/` apagados, `CLAUDE.md` modificado, `docs/fork/` novo |
| Remotes | `origin` = `pedroivoss/lightcraft` (fork público); `upstream` = `storytold/lightcraft`. `git fetch upstream` feito: `upstream/main` = `050a79b0`, **73 commits** à frente (13 merges na primeira linha), 0 atrás |
| Máquina | macOS 26.6.2, Apple Silicon, 8 CPUs, 16 GB de RAM (pouca memória livre durante builds); disco com **71 GB livres** (84% usado); `target/` com 16 GB |
| Toolchain | `stable-aarch64-apple-darwin` (único, padrão), `rustc` 1.99.1 (2026-10-13). MSRV do workspace: `rust-version = 1.95`, edição 2024. Sem `rust-toolchain.toml` |
| Instalados nesta sessão (autorizados) | `rustfmt` 1.10.0 e `clippy` 0.1.99, do mesmo commit do `rustc` (`58cf8f9c35`), e o target `wasm32-unknown-unknown`. O `rustc` não mudou |
| Gate após a instalação | `cargo fmt --all -- --check` ✅. Clippy e wasm: veja [TEST_RESULTS.md](TEST_RESULTS.md) |

### Dependências adicionais (nenhuma instalada)

| Dependência | Versão | Para quê | Licença | Tamanho | Instalação |
|---|---|---|---|---|---|
| `wasm-bindgen-cli` | **0.2.129** (precisa ser idêntica à do `Cargo.lock`; `xtask/src/web.rs:77-97` confere) | `cargo xtask web` (empacota o módulo WASM) | MIT OR Apache-2.0 | build do zero de alguns minutos; binário de dezenas de MB [H] | `cargo install wasm-bindgen-cli --version 0.2.129 --locked` |
| `wasm-opt` (binaryen) | qualquer uma | Opcional: reduz o `.wasm` no build de release (`docs/web.md`) | Apache-2.0 | ~10–20 MB [H] | `brew install binaryen`. Não é necessário para validar |
| HEIF (`craft-heif`) | rev fixada no `Cargo.toml` | Feature `heif` de `lightcraft-codecs`; o passo `heif` do gate a compila e testa | do craft-libs (Rust puro, `heic-rs`) | nenhum download extra: vem como dependência git | nenhuma: o gate usa `--features heif` |
| `craft-fonts` | o pin do gate (`craft-fonts-ref` em `craft-common-actions`) | Faces CJK (`CRAFT_FONTS_DIR`); sem elas, testes de CJK são pulados | Apache-2.0 no repo; as faces são OFL-1.1 | ~50 MB (`gh api`: 50.034 KB) | `git clone https://github.com/storytold/craft-fonts ../craft-fonts` |
| Corpus RAW | 462 arquivos fixados por sha256 (`xtask/src/raw_samples.rs`: 459 de raw.pixls.us, 3 de rawdb.dnglab.org) + 5 arquivos do ColorChecker D750 (`xtask/src/corpus.rs`) | Testes de decodificação, cor e benchmark (`cargo xtask bench`) | CC0-1.0 (raw.pixls.us e `dieli/d750-lightcraft-colorchecker`) | estimado em ~10 GB [H; não medido]; repo D750: ~117 MB | `cargo xtask corpus --download` (para `corpus/`, no `.gitignore`) |
| `cargo-nextest` | — | Opcional (`LIGHTCRAFT_NEXTEST=1`); o `xtask/src/ci.rs:70-75` mostra que é **mais lento** aqui (30 min contra 5 min nos testes de UI) | MIT OR Apache-2.0 | — | Não recomendado |
| `adb` (Android platform-tools) | **já instalado**: 35.0.2 em `~/Library/Android/sdk/platform-tools` | Fase 2: `adb reverse` para o tablet abrir `localhost` | Apache-2.0 | — | nenhuma |

Recomendação: na execução da Fase 1, instalar só o `wasm-bindgen-cli` 0.2.129 (necessário para a Fase 2 web). O
`craft-fonts` e o corpus ficam para quando forem necessários: o corpus custa disco que já está apertado.

---

## B. Análise das falhas de teste

### B.1 `lightcraft-engine` `export::tests::sixteen_bit_zip_tiff_is_never_larger_than_uncompressed`

- **Teste** (`crates/engine/src/export/tests.rs:940-965`, issue #2882): renderiza um gradiente de 512×384 com ruído
  determinístico (`noisy_render`) em 16 bits e exige que o TIFF ZIP nunca fique maior que o sem compressão, para
  ruído de 0 a 0,1.
- **Encoder** (`crates/codecs/src/encode.rs:233-247`): crate `tiff` 0.11.3, `Compression::Deflate(DeflateLevel::Fast)`
  e predictor horizontal para inteiros. O `tiff` comprime com `flate2::write::ZlibEncoder` no nível 1
  (`tiff-0.11.3/src/encoder/compression/deflate.rs`).
- **[C] Causa:** o `craft-psd` (adicionado em `9cd6817c`, merge #4231 `4ed1fc4d`) ativa a feature `zlib-rs` do
  `flate2` (`cargo tree -i zlib-rs -e features`). Pela unificação de features do Cargo, o deflate de **todo** o
  workspace passa para o `zlib-rs`, cujo nível 1 **expande** dados de alta entropia (o predictor horizontal sobre
  ruído gera esses dados). Experimento isolado (scratchpad, mesmo hash de ruído, `flate2` 1.1.10, predictor
  horizontal em u16):

  | ruído | `miniz_oxide` nível 1 | `zlib-rs` nível 1 | `zlib-rs` nível 6 |
  |---|---:|---:|---:|
  | 0,002 | −31,8% | −8,6% | −35,6% |
  | 0,01 | −23,8% | **+4,1%** | −24,2% |
  | 0,03 | −15,9% | **+5,6%** | −15,8% |

- **[C] Cronologia no upstream:** o CI do `main` está verde em `0b64e349` (2026-11-13), vermelho de `4ed1fc4d` até
  `c4b899f9` e verde de novo a partir de `7513dadb`. O baseline `8be5abce` caiu **dentro** dessa janela.
- **[C] Correção do upstream:** `7927090f` "codecs: use DeflateLevel::Balanced for TIFF ZIP compression"
  (2026-11-14, merge #4237 `989735d6`): uma linha. Depois, `25ffe3e5` (#4244) moveu o encoder TIFF para o
  `craft-image-codecs`; o `main` atual do upstream passa nesse teste.
- **Premissa do teste:** a garantia "nunca maior" **não** é uma propriedade de compressão sem perdas em geral. Um
  deflate só garante no máximo ~5 bytes de overhead por bloco de 64 KB quando o encoder cai para *stored blocks*.
  Isso o `zlib-rs` nível 1 não faz, e o nível 6 (Balanced) faz. A premissa vale para o encoder escolhido, não para
  qualquer deflate. O teste está certo em proteger a promessa ao usuário (ZIP é o padrão, issue #2882) e acertou ao
  pegar uma regressão vinda de uma dependência transitiva.
- **Correção proposta (não aplicada):** receber `7927090f` ao sincronizar (seção C). Não alterar o teste.
- **Risco residual [H]:** o nível 6 é mais lento que o 1 no export TIFF. O orçamento é de export ≤ 1 s por JPEG de 24 MP;
  não há orçamento para TIFF. Medir no `cargo xtask bench` depois da sincronização.

### B.2 `lightcraft-pipeline` `tests_light::v1_and_v2_render_as_before_v3`

- **Teste** (`crates/pipeline/src/tests_light.rs:108-145`): hash FNV de todas as renderizações golden (2 cenas × 3
  fontes × configurações × {8 bits 480 px, 16 bits 320 px, float HDR 240 px}) para as versões de processo V1 e V2.
  Compara com `GOLDEN = [0x5bf0_a7c8_579f_3f34, 0x87a3_598c_1597_9e4d]`, capturado em macOS aarch64.
- **[C] A asserção só existe em macOS aarch64** (`if cfg!(all(target_os = "macos", target_arch = "aarch64"))`). Em
  outras plataformas o teste só imprime. O CI do upstream (Linux x64) **nunca** pode falhar nele. A hipótese
  registrada na Fase 0 ("passa no Linux, diferença de ponto flutuante") estava errada e foi corrigida.
- **Valores:** esperado `[0x5bf0a7c8579f3f34, 0x87a3598c15979e4d]`; produzido `[0x483059a3ad92326c, 0x9653aed0ea32aff3]`.
  Determinístico: idêntico em três execuções (suíte completa, teste isolado e cada passo do bisect).
- **[C] Não é ambiente:** em `fc97c728` (o commit que gravou o golden), nesta mesma máquina, OS e `rustc` 1.99.1,
  o teste **passa**. Isso descarta `libm` do sistema, compilador, FMA, vetorização e flags.
- **[C] Primeiro commit ruim (git bisect, 7 passos, worktree temporário):** `56d1cc28` "pipeline: apply 8x8 ordered
  Bayer dithering to prevent display banding" (#3509, 2026-11-05). A partir dele os hashes são exatamente os atuais.
- **[C] Escopo da diferença (hash por profundidade, antes e depois do `56d1cc28`):**

  | Saída | V1 antes → depois | V2 antes → depois |
  |---|---|---|
  | 8 bits (480 px) | `a850f2ff…` → `4a860ab1…` **mudou** | `1409afc0…` → `b5e41b6d…` **mudou** |
  | 16 bits (320 px) | `b40af6ae…` = igual | igual |
  | float HDR (240 px) | `2b612ff0…` = igual | igual |

- **[C] Magnitude** (`crates/pipeline/src/finish.rs`, diff de `56d1cc28`): `enc` passou de `(y + 0.5) as u8` para
  `(y + d) as u8` com `d = (BAYER[i] + 0.5) / 64 ∈ [1/128, 127/128]`. Cada amostra de 8 bits difere do
  arredondamento por no máximo ±1 LSB, com média preservada. Preto e branco exatos não mudam (há teste disso no próprio
  commit). O dithering não depende da versão de processo.
- **Classificação:**
  - Diferença visual: irrelevante (sub-LSB, intencional, reduz banding).
  - Diferença numérica: tolerável, ≤ 1 LSB e só em 8 bits.
  - Regressão real: **não** há regressão de fidelidade. Há um **desvio do contrato** declarado pelo teste ("V1 and V2
    render byte for byte") e pelas versões de processo: edições antigas exportadas em 8 bits mudam em até 1 LSB.
  - Golden: **desatualizado**. O #3509 não atualizou o golden porque o CI não roda essa asserção. O upstream ajustou
    outros testes ao dithering (`eaef01e9` "Light tests allow a level of 8-bit dither") e não este.
  - Não determinismo: **não há**.
- **[C] O upstream atual não corrige isso:** `git diff HEAD upstream/main -- crates/pipeline/src/tests_light.rs` está
  vazio, e o `finish.rs` não mudou. Sincronizar **não** resolve.
- **Opções de correção (escolha do mantenedor; nada aplicado):**
  1. **Atualizar o `GOLDEN`** para os valores atuais, citando esta evidência (o bisect isola a mudança no dithering
     intencional, e 16 bits e HDR ficam idênticos). O comentário do teste pede exatamente isto: "run this exact
     fixture on main and confirm". Mudança mínima, de uma linha. Recomendado.
  2. Fazer o dithering depender da versão de processo (só V ≥ N). Preserva o contrato byte a byte, mas muda o
     comportamento do produto e mexe em CPU e GPU (`crates/gpu/src/wgsl/finish.wgsl`). Desproporcional para ±1 LSB.
  3. Separar o golden em 8 bits sem dither e 16 bits/HDR. Exige um modo de render sem dither só para testes. Rejeitar.
- **Relatar ao upstream** (precisa de autorização, pois é ação externa): uma issue em `storytold/lightcraft` com o bisect e
  a tabela acima. Assim a correção 1 entra no upstream e não diverge no fork.

### B.3 `cargo xtask parity`

- **[C]** `264330d7` "meta: migrate DateTime, gpx, and xmp_merge to craft-metadata" moveu os dois arquivos para o
  crate externo `craft-metadata` (`Cargo.toml`: "Photo metadata: EXIF, IPTC-IIM, XMP packets and GPX track logs").
  Os arquivos não foram renomeados nem continuam no repositório: só os docs ficaram desatualizados.
- **[C] Correção do upstream:** `c6f95d54` "docs: update metadata parity source paths" e `de565ff9` "docs: refresh shared
  metadata and raw parity paths" (merge #1692 `487833ad`) trocam os caminhos por `crates/meta/src/lib.rs` (que
  reexporta o crate). O `upstream/main` não cita mais `xmp_merge.rs` nem `gpx.rs`.
- **Menor correção:** receber esses commits ao sincronizar. Sem arquivos fictícios.

---

## C. Delta do upstream (`8be5abce..050a79b0`, 73 commits, 160 arquivos, +2.712 / −32.662 linhas)

| Pergunta | Resposta (evidência) |
|---|---|
| Corrige os testes que falham? | TIFF ZIP: **sim** (`7927090f`). Parity: **sim** (`c6f95d54`, `de565ff9`). Golden V1/V2: **não** |
| Muda o pipeline de imagem? | **Não** na prática: `crates/pipeline` só tem um `use` em `local_tone.rs` (`6f012c10`) e um exemplo. `develop`, `color` e `gpu` sem mudanças |
| Compatibilidade com macOS? | Nada específico de macOS. `d7191e78` (#4282, "welcome-gpu-settle") mexe no welcome/GPU. Os testes em macOS continuam sem CI no upstream |
| Build web? | `apps/lightcraft-web` sem mudanças; só `xtask/src/ci_quick.rs` |
| LUT? | Nada (não existe código de LUT no projeto) |
| Catálogo e presets? | `crates/catalog`: 4 arquivos, +57 linhas (inclui `stacks.rs`); sem mudanças em presets |
| Interfaces públicas? | **Sim, internas ao workspace:** os decoders raw saem de `crates/raw/src/vendor` para o `craft-raw` (#4234, a maior parte das −32 mil linhas), e TIFF/JPEG/foco passam para o `craft-libs` (#4244), com o encoder TIFF via `craft-image-codecs`. A API de `lightcraft-codecs`/`lightcraft-raw` muda por dentro |
| Dependências novas? | `craft-raw`, `craft-cms`, `craft-image-codecs`, `craft-jpeg`, `craft-xml` (git, craft-libs) e, no lock, `exr`, `qoi`, `md-5`, `multiversion`, `lebe`, `bit_field`, `zune-inflate`, `target-features`. Saem `image`, `jpeg-decoder`, `jpeg-encoder`, `png`, `tiff`, `image-webp` e `quick-xml` como deps diretas. **As licenças das novas precisam ser conferidas contra a allowlist na sincronização** [H: as que conheço são MIT/Apache/BSD; `zune-inflate` é `MIT OR Apache-2.0 OR Zlib`, aceitável porque é um OR] |
| Afeta o roadmap? | Sim, positivamente: o fork herda os decoders consolidados no craft-libs. Risco: o fork depende de mais revs git do `storytold/craft-libs` |
| `.github/` | Sem mudanças no upstream nesse intervalo |

### Opções de sincronização

| | A. Sincronizar antes da Fase 2 | B. Sincronizar depois da estabilização | C. Integrar seletivamente |
|---|---|---|---|
| O que é | Merge do `upstream/main` agora, como primeira tarefa da Fase 1 | Estabilizar em `8be5abce`, merge no fim da Fase 1 | Cherry-pick de `7927090f`, `c6f95d54`, `de565ff9` |
| Benefício | Sai da janela vermelha do upstream; recebe 2 das 3 correções; baseline sobre um `main` verde | Baseline estável antes de mudar a base | Mudança mínima e controlada |
| Risco | Mudança grande nos decoders (−32 mil linhas) antes de termos baseline verde; deps novas para auditar | Estabiliza um commit que o próprio upstream já abandonou; o trabalho de estabilização (fmt/clippy/parity) vira conflito no merge | Os cherry-picks divergem da história: `de565ff9` depende das linhas do #1692 e o `7927090f` toca um arquivo que o #4244 reescreve. O próximo merge fica **mais** difícil |
| Custo | 1 merge + `cargo xtask ci` (~20–30 min, build fria parcial) | igual a A, só que mais tarde, e ainda soma o trabalho da Fase 1 em `8be5abce` | 3 cherry-picks + resolução de conflitos agora e depois |

**Recomendação: A**, como **primeira tarefa da Fase 1**, num branch (`fase-1/sync-upstream`), sem tocar no `main`
até o gate passar. Motivos: (1) o baseline atual é um estado que o upstream já corrigiu; (2) duas das três falhas somem
sem código nosso; (3) o fork ainda não tem código próprio, então não há o que conflitar além de `CLAUDE.md` e
`docs/fork/` (que o upstream não toca) e da remoção de `.github/` (sem commit, ver ADR-0004); (4) quanto mais cedo,
menor o delta. A opção C fica como plano B, se o merge revelar uma regressão grave.

---

## D. Estratégia de CI (proposta, não implementada)

**O que o upstream usa** (lido de `git show HEAD:.github/workflows/*.yml`):

| Workflow | Chama | Precisa de segredo? |
|---|---|---|
| `ci.yml`, `ci-windows.yml` | `storytold/craft-common-actions/.github/workflows/gate.yml@main` (+ `changed-paths.yml`) | Não |
| `freebsd.yml`, `windows-arm64.yml`, `nix.yml`, `house-rules.yml`, `packaging-lint.yml`, `sonarcloud.yml` | workflows reutilizáveis homônimos do mesmo repo | `sonarcloud` sim (token); os outros não [H] |
| `release.yml` | build assinado | **Sim:** `APPLE_*`, `AZURE_*`, `KEYCHAIN_PASSWORD` |

- `storytold/craft-common-actions` é **público**, sem licença declarada no GitHub. Pode ser chamado por qualquer repo,
  mas copiar o código dele exigiria uma licença. Chamar `@main` faz o fork aceitar mudanças de terceiros sem revisão.
- O `gate.yml` usa `rust-cache` + `sccache`, honra o `rust-toolchain.toml` quando existe, faz checkout opcional do
  `craft-fonts` e roda `cargo xtask ci`.
- O fork `pedroivoss/lightcraft` é **público** e tem Actions habilitado (`gh api …/actions/permissions`). Nenhum run
  ainda.

**Custos e limites** [H, a confirmar na documentação do GitHub antes de implementar]: em repositório público, os
runners padrão (Linux, Windows, macOS) não cobram minutos; um job dura no máximo 6 h; o cache é de 10 GB por
repositório com despejo LRU. Tempos esperados pelo nosso baseline: build fria + testes ≈ 16 min de relógio em 8 núcleos
Apple Silicon. Os runners padrão têm 3–4 vCPUs, então espere **30–50 min por leg sem cache** e bem menos com
`rust-cache` [H].

**Proposta: CI mínima própria** (um workflow, sem segredos, actions de terceiros fixadas por SHA):

| Leg | Runner | Comando | Quando |
|---|---|---|---|
| macOS | `macos-latest` (arm64) | `cargo xtask ci` (é a única plataforma em que o golden V1/V2 é verificado) | todo PR e push em `main` |
| Windows | `windows-latest` (x64) | `cargo clippy` + `cargo test` dos crates com `cfg(windows)` (`wincolor`, `ui-egui`, app), como o `ci-windows.yml` do upstream | todo PR e push em `main` |
| Web | Linux | `cargo xtask wasm` (check) | todo PR |
| Linux completo | — | fica com o upstream, que já roda esse leg | — |

- Cache: `Swatinem/rust-cache` fixado por SHA, com chave por SO e `Cargo.lock`.
- Fontes: checkout do `storytold/craft-fonts` num commit fixado (público, ~50 MB) no leg macOS.
- Corpus: **fora** da CI no início (~10 GB estimados e o cache não comporta). Os testes que dependem dele pulam com
  `testkit::skip!`.
- Alternativa: chamar o `gate.yml@<sha>` do upstream com uma matriz `macos-latest`/`windows-latest`. Menos código,
  mas depende de um repo sem licença e dos inputs dele.

Decisão pendente: ADR-0004.

---

## E. Plano de execução da Fase 1

Cada tarefa num branch `fase-1/<nome>`, commit `F1.<n>: …`, **somente com autorização**. Ordem:

| # | Tarefa | Depende de | Critério de aceite | Risco |
|---|---|---|---|---|
| F1.0 | ✅ Instalar `rustfmt`, `clippy` e `wasm32-unknown-unknown` | — | Versões do mesmo commit do `rustc`; `cargo fmt --check` ✅ | — |
| F1.1 | ✅ (2026-11-16) Restaurar `.github/` na cópia local (`git restore`) só para que o merge não misture a remoção com o upstream | aprovação | `git status` limpo em `.github/` | Baixo: é reversível |
| F1.2 | ✅ (2026-11-16) Sincronizar no branch `fase-1/sync-upstream`, por fast-forward (sem commit; veja Execução 01) | F1.1 | Merge sem conflito | Médio: −32 mil linhas nos decoders |
| F1.3 | ✅ (Execução 03) ADR-0010 aceito, opção C, com as 6 condições verificadas ([LICENSE_AUDIT.md](LICENSE_AUDIT.md)) | F1.2 | Critérios 1–4 do ADR-0010 | Nenhuma violação pela lista canônica; dívida de atribuição em F1.11 |
| F1.4 | ✅ Rodada (Execução 03): tudo ✅ menos o golden V1/V2 (como esperado). `cargo xtask ci` completo no branch sincronizado | F1.3 | `fmt`, `clippy`, `heif`, `parity`, `layers`, `assets`, `roots` e `wasm` ✅; `test` só com a falha do golden V1/V2 | Médio: build fria parcial e disco (**58 GB** livres em 2026-11-16) |
| F1.5 | ✅ (Execução 04) Golden V1/V2: `GOLDEN` atualizado com o `tests_light.rs` **idêntico ao PR upstream #3801**, mais a nota em `docs/process-versions.md` (ADR-0009, opção A) | F1.4, decisão | `cargo test -p lightcraft-pipeline --lib tests_light` ✅ 16/16; lib inteira 340 ✅ / 0 ❌ | Baixo |
| F1.6 | ✅ (Execução 05) `cargo xtask ci` duas vezes no mesmo estado: as duas **pass** (9/9 passos), 6.059 ✅ / 0 ❌ / 62 ignorados cada, 961 s e 500 s | F1.5 | Resultados idênticos; nenhuma falha intermitente | Baixo |
| F1.7 | `rust-toolchain.toml` (ADR-0007), se aprovado | — | O gate passa com o arquivo; o CI o honra | Baixo |
| F1.8 | Instalar o `wasm-bindgen-cli` 0.2.129 (precisa de autorização) e rodar `cargo xtask web` | aprovação | Bundle gerado em `target/web-site/` | Baixo |
| F1.9 | Smoke test do app: `cargo run --release -p lightcraft -- --control 18080` e um `ui.screenshot` headless | F1.4 | Screenshot olhado; `ui.inspect` → `perf` registrado | Baixo |
| F1.10 | Checkpoint: `TEST_RESULTS.md`, `CURRENT_STATE.md`, `ROADMAP.md` e merge do branch no `main` via PR no fork | tudo | Critérios da Fase 1 no ROADMAP marcados | — |
| F1.11 | ⬜ **Registrada (Execução 03); bloqueia releases.** Especificação: [LICENSE_AUDIT.md §6](LICENSE_AUDIT.md#6-f111-avisos-de-licença-nos-artefatos-distribuídos-registrada-em-2026-11-16-execução-03). Dívida de atribuição: `NOTICE` com a frase IJG, o aviso Unicode-3.0, o texto CDLA-Permissive-2.0 e os avisos das deps distribuídas. De preferência com uma ferramenta (`cargo about`, licença a verificar antes de instalar) e levado ao upstream | decisão ADR-0010 | Nenhuma distribuição binária sem esses avisos; **não** bloqueia o gate local | Baixo técnico; jurídico [H] |
| F1.12 | ⬜ *(proposta na Execução 04)* Cobertura de decodificação com arquivos reais: nenhum CI (LightCraft ou craft-libs) roda os testes com corpus RAW. A cada sincronização, conferir o `Workspace` do craft-libs na revisão fixada (`gh run list -R storytold/craft-libs --commit <rev>`) e, quando o disco permitir (Fase 2), rodar `cargo xtask corpus --download` + os testes `crates/raw/tests/it` localmente | — | Revisão do craft-libs com o `Workspace` ✅ registrada em cada sync; uma execução local com corpus registrada antes da Fase 2 fechar | Médio: regressões de decoder em arquivos reais passam sem detecção |

A CI (ADR-0004) **não** está na Fase 1: ela vem depois da decisão e de um baseline verde, como a primeira tarefa da
Fase 2 ou numa fase própria.

### Como a Fase 2 vai testar cada ambiente (preparação)

- **macOS:** os seis fluxos centrais por roteiro do canal de controle (`docs/control-protocol.md`,
  `docs/showcase/run.py`), screenshots headless, `LIGHTCRAFT_PROFILE=1` para tempos por estágio e `cargo xtask bench`
  (precisa do corpus).
- **Windows:** sem máquina local. Via o leg Windows da CI (ADR-0004) ou uma máquina Windows física. Rodar os mesmos
  roteiros de controle e conferir o perfil de monitor (`crates/wincolor`) e o DX12.
- **Galaxy Tab S10 FE (web):**
  - Servir: `cargo xtask web --serve` (escuta **só** em `127.0.0.1`, `xtask/src/web.rs:222`) + USB +
    `adb reverse tcp:8080 tcp:8080`. Assim o tablet abre `http://localhost:8080/`, que é contexto seguro, como
    OPFS e module workers exigem (`docs/web.md`). Acessar o IP da rede local **não** funciona: ele não é contexto
    seguro e o servidor não escuta nele.
  - **Importação JPEG/RAW:** *File ▸ Import Photos…* usa o seletor de arquivos do navegador. Conferir o seletor de
    mídia do Android, arquivos RAW grandes (24–50 MB) e o limite de originais em memória (≤ 768 MB, `docs/web.md`).
  - **OPFS:** a biblioteca persiste no OPFS (Chrome tem `createWritable`). Testar reabrir a aba, trocar de app e o
    Android matando a aba em segundo plano.
  - **WebGL2:** o renderer é o `glow`. Conferir `chrome://gpu` no tablet e se o pipeline GPU cai para CPU.
  - **Toque e S Pen:** pinch e pan (`docs/hardware-parity.md`: 🟡 fora do macOS); força da caneta via Pointer Events
    para tamanho e fluxo do pincel; sem inclinação. Conferir alvos de toque nos sliders.
  - **Sliders:** orçamento ≤ 16 ms em draft. Medir com `?bench` (`docs/web.md`, seção de bench) e
    `performance.now()`.
  - **Exportação:** download pelo navegador; conferir JPEG/TIFF e o destino no Android.
  - **Memória e desempenho:** wasm32 limita o heap a 4 GB; o Android mata abas sob pressão. Registrar o pico em
    `chrome://inspect` (DevTools remoto via USB).

---

## F. Registro de decisões

| Decisão | Status | Precisa de você? |
|---|---|---|
| Instalar `rustfmt`, `clippy` e `wasm32-unknown-unknown` | **Feito** (autorizado nesta sessão) | — |
| ADR-0003: web/WASM primeiro no Tab S10 FE, sem shell webview, suporte só declarado após teste no aparelho | Proposta, alinhada com a sua preferência | **Sim: aceitar** |
| ADR-0004: CI mínima própria (macOS + Windows + check wasm), sem segredos, actions fixadas por SHA | Proposta (seção D) | **Sim: aceitar e escolher entre CI própria e `gate.yml@sha`** |
| ADR-0007: `rust-toolchain.toml` com `channel = "1.99.1"`, `components = ["rustfmt", "clippy"]`, `targets = ["wasm32-unknown-unknown"]` | Proposta | **Sim** |
| ADR-0008: sincronizar com o upstream por merge (opção A) no início da Fase 1 | Proposta | **Sim** |
| ADR-0009: golden V1/V2, atualizar a constante com a evidência (opção 1) e relatar ao upstream | Proposta | **Sim, e autorizar a issue externa** |
| Restaurar `.github/` localmente antes do merge (F1.1) | Proposta | **Sim** (mexe nas suas alterações locais) |
| Instalar `wasm-bindgen-cli` 0.2.129 | Proposta | **Sim** |
| Baixar `craft-fonts` / corpus | Adiada | Mais tarde (disco) |

---

## G. Próxima ação

**Primeiro incremento recomendado: F1.1 + F1.2 + F1.4, ou seja, sincronizar num branch e rodar o gate.** Com
aprovação de ADR-0008 e F1.1:

```sh
git restore .github                      # devolve os 11 arquivos (decisão ADR-0004 continua aberta)
git switch -c fase-1/sync-upstream
git merge --no-ff upstream/main          # sem rebase; conflitos esperados: nenhum ou só CLAUDE.md
cargo xtask ci                           # esperado: tudo ✅ menos o golden V1/V2 (B.2)
```

Resultado esperado: o gate para só no golden V1/V2, a única falha que é nossa decisão (F1.5).

---

## Execução 01 (2026-11-16): sincronização

Autorizadas: F1.1–F1.4. Feitas: F1.1 e F1.2. **Parada em F1.3** por uma licença fora da allowlist (ADR-0010), antes
do gate, como manda a regra da execução e a regra 9 do `AGENTS.md`.

### Checkpoint de segurança
- Estado inicial igual ao documentado: `main` @ `8be5abce`; 11 arquivos de `.github/` apagados; `CLAUDE.md` modificado;
  `docs/fork/` não rastreado; `upstream/main` local = `050a79b0`; um worktree; sem stash. Única novidade:
  `.claude/settings.local.json` (configuração local do Claude Code, ignorada pelo git, fora do merge).
- O upstream remoto já está em `41d68830` (`git ls-remote`). **Propositalmente não foi buscado:** o merge usou o
  `050a79b0` analisado e aprovado. Os commits mais novos ficam para a próxima sincronização.
- **Backup** em `../../backups/lightcraft-fase1-exec01-20261116/`, relativo à raiz do repo: `local-changes.patch`
  (diff binário: `CLAUDE.md` e as 11 remoções), `github-deleted-inventory.txt` (modo, blob e caminho de cada arquivo
  removido), `untracked-and-modified.tar.gz` (`CLAUDE.md` + `docs/fork/`), `status-porcelain.txt`, `refs.txt`,
  `SHA256SUMS`. Verificado: os checksums batem; o tar extraído é idêntico; o patch aplica ao contrário na cópia atual e,
  aplicado sobre a árvore do `HEAD`, reproduz o estado local.

### Sincronização
- `.github/` restaurado com `git restore --source=HEAD --worktree -- .github`. Os 11 arquivos voltaram com os mesmos
  blobs do inventário, e nada mais mudou.
- Antes do merge: o upstream não toca em `CLAUDE.md`, `docs/fork/` nem `.claude/`, e o
  `git merge-tree --write-tree HEAD 050a79b0` termina sem conflitos.
- **Desvio do plano:** a base do merge era o próprio `8be5abce`, então o merge foi um fast-forward. Usamos
  `git merge --ff-only 050a79b0` em vez de `--no-ff`: não precisa de commit (a autorização cobria só o commit de merge
  *necessário*), e a história fica idêntica à do upstream.
- Resultado: `fase-1/sync-upstream` @ `050a79b0` (73 commits incorporados, os da seção C); `main` continua em
  `8be5abce`; **nenhum commit criado**. `CLAUDE.md` e `docs/fork/` estão idênticos ao backup.
- Para desfazer: `git switch main` (as alterações locais acompanham) e depois `git branch -D fase-1/sync-upstream`.

### Auditoria de dependências (`cargo metadata --locked`, 777 pacotes)

Mudanças no `Cargo.lock`: +15 pacotes, −3. As revs do craft-libs passam de `430a908f`, `68b8171b`, `d61671b6` e
`f3b62ec6` para `f0f4758c`, `b77af389` e `9dcbd90c`.

| Pacote | Versão | Licença declarada | Allowlist | `unsafe` | Origem e observação |
|---|---|---|---|---|---|
| `craft-raw`, `craft-cms`, `craft-image-codecs` | 0.1.0 | `MIT OR Apache-2.0` (workspace do craft-libs; `LICENSE-*`, `NOTICE` e `licenses/` presentes) | ✅ | `forbid(unsafe_code)`, 0 ocorrências | git `storytold/craft-libs` @ `f0f4758c` |
| `craft-jpeg`, `craft-xml` | 0.1.0 | idem | ✅ | sem `forbid`, mas 0 ocorrências | idem |
| `exr` | 1.74.3 | BSD-3-Clause | ✅ | `forbid` (1 menção) | crates.io |
| `lebe` | 0.5.3 | BSD-3-Clause | ✅ | 22 (reinterpretação de bytes) | dep do `exr` |
| `qoi` | 0.4.1 | MIT/Apache-2.0 | ✅ | `forbid` | crates.io |
| `md-5`, `bit_field`, `multiversion(-macros)`, `target-features` | — | MIT OR Apache-2.0 | ✅ | `md-5` 2, `multiversion` 3, os outros 0 | crates.io |
| `zune-inflate` | 0.2.54 | `MIT OR Apache-2.0 OR Zlib` | ✅ pela leitura usual de `OR`; ❓ pela leitura literal | 0 | crates.io (ADR-0010 §3) |
| **`jpeg-encoder`** | **0.6.1** (era 0.7.1) | **`(MIT OR Apache-2.0) AND IJG`** | ❌ **`IJG` fora da allowlist** | `cfg_attr(not(feature = "simd"), forbid(unsafe_code))`; só `default`/`std` ativas, então o `forbid` vale | via `craft-image-codecs`; o pacote não traz o `LICENSE-IJG` (ADR-0010 §1) |
| Saíram | — | `jpeg-decoder` 0.3.2, `jpeg-encoder` 0.7.1, `moxcms` 0.9.1 (fica o 0.8.1) | — | — | — |

- O `unsafe` das dependências não fere a regra do `AGENTS.md`, que vale para os crates **deste** repositório.
  `cargo xtask roots` ✅ (34 crate roots com `forbid(unsafe_code)` e a lista de deny).
- APIs: os decoders raw saem de `crates/raw/src/vendor/` para o `craft-raw` (#4234), e TIFF/JPEG/foco vão para o
  craft-libs (#4244). As APIs públicas dos crates `lightcraft-*` mudam por dentro. Como o fork não tem código próprio,
  não há quem as chame.
- Licenças **pré-existentes** fora da allowlist estão no ADR-0010 §2. Não vieram com o merge.

### Golden V1/V2: comparação para a próxima execução (nada implementado)
O teste não foi rodado depois do merge (gate bloqueado). Ainda assim o resultado deve seguir o bisect:
`crates/pipeline/src/finish.rs` e `tests_light.rs` não mudam em `8be5abce..050a79b0` (seção C).

| | A. Atualizar o `GOLDEN` (aceitar ±1 LSB em 8 bits) | B. Preservar byte a byte nas versões antigas |
|---|---|---|
| Como | Mudar a constante para os valores atuais e acrescentar ao `docs/process-versions.md` uma nota "landed in place", como as do tone map (#1945) e das bordas de máscara (#3272) | Fazer o dithering depender da versão de processo (V ≥ 9, por exemplo) no CPU (`finish.rs`) e no GPU (`finish.wgsl`) |
| Promessa histórica | O `docs/process-versions.md:23` diz "V1 is frozen", mas o próprio arquivo registra correções aplicadas no lugar que mudaram a saída de todas as versões. A diferença é de quantização (±1 LSB, média preservada), não de look | Cumpre a regra à risca |
| Custo e risco | Uma constante + uma nota. Risco: abre precedente se não for documentado | Código no CPU e no GPU, uma versão de processo nova, testes de paridade. Edições V1–V8 em 8 bits voltariam a ter banding |
| Divergência do upstream | Nenhuma, se aceito upstream; o fork não deveria aplicar sozinho | Grande, se feito só no fork |

**Recomendação:** A, **proposta primeiro ao upstream** (issue, com autorização), porque o #3509 entrou sem a nota que
a própria política pede. No fork, aplicar A só depois de uma resposta do upstream, ou de 14 dias sem resposta.

---

## Execução 02 (2026-11-16): investigação do ADR-0010

Só investigação: nenhuma mudança em dependências, no `Cargo.lock`, em código ou no `AGENTS.md`; nenhum gate, merge,
commit ou push. Estado conferido: `fase-1/sync-upstream` @ `050a79b0`, `main` @ `8be5abce`, alterações locais
preservadas. O dossiê completo está em [LICENSE_AUDIT.md](LICENSE_AUDIT.md). Resumo:

- A allowlist do `AGENTS.md` está **desatualizada** em relação à fonte que ele indica (`craft-contrib` @ `f7502233`,
  RFC-0026/0027). A lista canônica inclui `IJG`, `Unicode-3.0`, `Zlib`, `BSL-1.0`, `NCSA` e `CDLA-Permissive-2.0`,
  e permite MPL-2.0 sem modificação.
- Com um avaliador SPDX correto: **0 violações** pela lista canônica (744 pacotes; o `colored` MPL-2.0 é dependência de
  teste) e 41 pela cópia local (todas já no baseline).
- `jpeg-encoder`: 0.6.1 e 0.7.1 têm a mesma licença. O `IJG` é obrigatório (`AND`; `src/fdct.rs` é sempre
  compilado). O 0.6.1 não traz o `LICENSE-IJG` porque é anterior ao commit que criou o arquivo, e é o escolhido porque o
  `craft-image-codecs` pede `"0.6"`.
- Problema real: **atribuição nas distribuições binárias** (frase IJG, aviso Unicode, texto CDLA, avisos MIT/BSD/
  Apache), que falta também no upstream. Proposta de tarefa: F1.11, bloqueante para releases e não para o gate.
- Recomendação: **opção C** do ADR-0010, com critérios objetivos de encerramento no próprio ADR.

---

## Execução 03 (2026-11-16): ADR-0010 aceito e gate completo

- **ADR-0010 → Aceita (opção C)**, com as 6 condições do mantenedor verificadas (ver ADR). F1.3 ✅. **F1.11**
  registrada e bloqueante para releases ([LICENSE_AUDIT.md §6](LICENSE_AUDIT.md#6-f111-avisos-de-licença-nos-artefatos-distribuídos-registrada-em-2026-11-16-execução-03)).
- **F1.4 ✅:** `cargo xtask ci` em `050a79b0`: `fmt`, `clippy` e `heif` ✅; `test` ❌ só no golden V1/V2. Os passos
  pulados, rodados à parte (doctests, `parity`, `layers`, `assets`, `roots`, `wasm`), deram todos ✅. Números em
  [TEST_RESULTS.md](TEST_RESULTS.md).
- **Confirmado pelo resultado:** TIFF ZIP ✅ e parity ✅ foram corrigidos pelo merge do upstream.
- **ADR-0007:** a condição "compatível após o merge" está cumprida (o gate passa com 1.99.1, salvo o golden, que não
  depende do compilador). O `rust-toolchain.toml` não foi criado e fica para a F1.7.
- **Risco novo:** −440 (corrigido na Execução 04: **−353**) `#[test]` saíram da árvore com os decoders que foram para o `craft-raw`. A cobertura deles
  depende do CI do craft-libs. Na F1.6 ou na Fase 3: decidir se o fork roda os testes do craft-libs na revisão fixada.

### Golden V1/V2: a menor correção justificável (não aplicada; decisão do ADR-0009)
1. Hashes depois do merge: `[0x483059a3ad92326c, 0x9653aed0ea32aff3]`, os mesmos do bisect (`56d1cc28`). O
   `finish.rs` e o `tests_light.rs` não mudaram no merge.
2. Política (`docs/process-versions.md`): "A change that alters how existing settings render ships as a new process.
   V1 is frozen". O mesmo arquivo registra mudanças que "landed in place as a bug fix" em todas as versões (tone map
   neutro 255→254, #1945; bordas de máscaras de IA, #3272). O dithering (#3509) é uma mudança de quantização
   (±1 LSB, média preservada, só 8 bits) que entrou no lugar **sem** essa nota.
3. **Menor correção:** num único commit,
   - `crates/pipeline/src/tests_light.rs:145`: `GOLDEN = [0x4830_59a3_ad92_326c, 0x9653_aed0_ea32_aff3]` e uma linha
     no comentário (`:132-137`) dizendo que os hashes foram regravados depois do #3509, com a evidência do bisect;
   - `docs/process-versions.md`: um parágrafo "**8-bit output dithering** … landed in place", no padrão dos
     precedentes (o que mudou, o tamanho da mudança, por que não é um look).
   Sem tocar no pipeline CPU/GPU nem em tolerâncias. A alternativa B (dithering por versão de processo) fica
   documentada no ADR-0009 e não é recomendada.
4. Por ser uma interpretação da política do upstream, o ideal é que a nota entre **lá**. Precisa de autorização para a
   issue.

---

## Execução 04 (2026-11-17): golden V1/V2, compatibilidade histórica e cobertura

### Golden (F1.5 ✅, ADR-0009 aceito)
- Experimento decisivo no HEAD `050a79b0`, num worktree temporário (já removido): com o offset do dither fixo em 0,5,
  o fixture dá **exatamente** o `GOLDEN` original de `e2d18b5fb`; com o dither, os hashes do gate. Nos 324 renders:
  máx |Δ| = 1 nível em 8 bits, ≈14,2% dos canais RGB mudam, 0 amostras de 16 bits ou float mudam. Não há outra
  mudança de processamento em V1/V2, nem antes nem depois do merge.
- O upstream já tinha a issue #3788 e o PR #3801 com a mesma constante. O fork adotou o `tests_light.rs` do PR
  **sem alterações** (blob `dd38bbf0`) e acrescentou só a nota em `docs/process-versions.md`.
- Validação: `tests_light` 16/16 ✅; lib inteira do `pipeline` 340 ✅ / 0 ❌ / 12 ignorados.

### Cobertura dos decoders depois da migração para o `craft-raw`
| Pergunta | Resposta (evidência) |
|---|---|
| Quantos testes saíram | **−353 líquidos** (6.371 → 6.018, contados por arquivo). Saíram 377 de `crates/raw` (351) e `crates/meta` (26); entraram 24 em `engine`, `ui-egui`, `catalog`, `codecs` e `xtask`. O −440 da Execução 03 vinha de uma contagem errada |
| Estão no `craft-raw`? | **Sim.** Arquivo a arquivo, pelo nome, os equivalentes em `craft-raw`/`craft-metadata` @ `f0f4758` têm **422** testes contra os 377 removidos (`craft-raw` tem 463 no total). Os 16 sem arquivo de mesmo nome foram achados pelo nome da função: os 10 de `meta/src/cr3.rs` em `craft-metadata/src/cr3.rs`, os 6 de `raw/src/vendor.rs` em `craft-raw/src/shared.rs` |
| Rodam no CI do upstream? | **Sim**, no `Workspace` do craft-libs (`cargo test --workspace --locked` e `--all-features`, via `gate.yml`, em **ubuntu, windows e macos**). Na revisão fixada `f0f4758`: `Workspace: success` |
| Dependem de corpus RAW? | Parte deles: os testes com corpus/env de `craft-raw` (`sr2`, `orf`, `srw`, `crx`, `cr2`, `crw`, `arw_lens_rm6`; `tests/` com 50) pulam sem corpus. O CI do craft-libs só baixa PSD/ATN/EXR/HEIF/PngSuite, **sem RAW**. No LightCraft ficaram os testes de integração `crates/raw/tests/it/*` (`*_corpus.rs`, `robust`, `vendor_robust`, `crx_properties`…), que usam o `craft-raw` através do `lightcraft-raw`. O `ci.yml` do upstream e o FreeBSD noturno **não** baixam corpus |
| Perda real? | **Não nos testes unitários** (só mudaram de repositório, e há mais testes do que antes). **Lacuna antiga, não causada pela migração:** os testes com arquivos RAW reais não rodam em nenhum CI (no gate local, 148 skips de corpus) |
| Como detectar regressões sem duplicar | (1) A cada sync, conferir o `Workspace` do craft-libs na revisão fixada no `Cargo.lock`. (2) Manter os testes de integração do LightCraft, que exercitam o decoder pelo caminho do produto. (3) Rodar o corpus localmente ou numa CI própria com cache (ADR-0004) quando houver disco. O `cargo test -p craft-raw` não roda a partir deste workspace: é dependência git, não membro |
| Responsabilidades | **Upstream (craft-libs):** os testes unitários e de robustez dos decoders. **Upstream (LightCraft):** a integração `crates/raw/tests/it`. **Fork:** verificar o CI da revisão fixada a cada sync, rodar o corpus (F1.12) e não duplicar testes |

Pendência registrada: **F1.12** (tabela de tarefas).

### Avaliação das três possíveis issues (nada publicado)
| Tema | Existe no upstream? | Recomendação |
|---|---|---|
| Golden V1/V2 | **Sim:** issue #3788 (aberta, `bug`/`macos`) e PR #3801 (aberto, mergeable, confirmado por terceiros em 2026-11-16) | **Não abrir issue.** No máximo um comentário no #3801 com a nossa confirmação (M1 Pro, macOS 26.6.2, rustc 1.99.1), a prova do HEAD com o dither neutralizado e a sugestão da nota em `docs/process-versions.md` |
| Allowlist desatualizada no `AGENTS.md` | Nenhuma issue achada. O workflow `house-rules` do craft-common-actions **só avisa** quando a cópia está intacta mas desatualizada (último run no `main` do LightCraft: success, 2026-11-16), e a RFC-0027 prevê a atualização "in each repository's next change" | **Prioridade baixa.** Se for o caso, um PR pequeno no upstream recopiando o bloco do craft-contrib, e não uma issue |
| Avisos de atribuição ausentes no `NOTICE` (IJG, Unicode-3.0, CDLA, avisos de deps) | Nenhuma issue achada em `lightcraft` nem em `craft-contrib` | **Recomendada**, em `storytold/lightcraft`, citando a RFC-0027 ("`ATTRIBUTION.md` and `NOTICE` already carry those obligations") e o [LICENSE_AUDIT.md §3](LICENSE_AUDIT.md#3-inventário-das-licenças-questionadas). É a única das três que traz informação nova ao upstream |

---

## Execução 05 (2026-11-18): backup e primeiro gate integral verde (F1.6)

### Backup
`backups/lightcraft-fase1-exec05-20261117/` (o da Execução 01 foi preservado). Contém `refs.txt` (branch, HEAD,
remotes, worktrees), o inventário (`status-porcelain*.txt`, `tracked-index.txt`), `local-changes.patch`
(`git diff --binary HEAD`), um tar com os 12 arquivos modificados e não rastreados (inclui `docs/fork/`), os SHA-256 por
arquivo e o `SHA256SUMS` do backup. Ficaram de fora `target/`, `.claude/` e `.DS_Store`. **Restauração testada**: em
um diretório isolado, `git archive 050a79b0` + `git apply` do patch + o tar dão uma árvore idêntica ao worktree (`diff -rq`
e os 12 hashes conferem). Depois foram acrescentadas as evidências do gate em `gate-evidence/`, com `SHA256SUMS`
próprio.

### Gate (F1.6 ✅)
Duas rodadas completas de `cargo xtask ci`, ambas **pass** (exit 0), 9/9 passos `ok`, com **6.059 ✅ / 0 ❌ / 62
ignorados** e 186 skips idênticos. Os números estão em [TEST_RESULTS.md](TEST_RESULTS.md). É o primeiro gate
integralmente verde do fork, e é reproduzível em duas rodadas na mesma máquina e no mesmo estado.

Critérios de aceite da Fase 1: o gate verde ✅ e a repetição idêntica ✅. Falta o smoke test do app (F1.9).

### F1.7: recomendação sobre o `rust-toolchain.toml` (o arquivo não foi criado)
- O Rust 1.99.1 continua compatível: as duas rodadas passaram com `clippy -D warnings`, o MSRV declarado é 1.95 e a
  edição é 2024.
- Conteúdo proposto, sem mudanças em relação ao ADR-0007:

  ```toml
  [toolchain]
  channel = "1.99.1"
  components = ["rustfmt", "clippy"]
  targets = ["wasm32-unknown-unknown"]
  profile = "minimal"
  ```

- **macOS:** é o toolchain atual, então não muda nada.
- **Windows:** o rustup instala o 1.99.1 com o host MSVC nativo; não é preciso declarar target.
- **WASM / Tab S10 FE:** o target vem junto. O `wasm-bindgen-cli` continua separado (F1.8) e precisa casar com a crate
  `wasm-bindgen` do `Cargo.lock` (0.2.129), não com o compilador.
- **CI:** o `ci-windows.yml` do upstream já lista `rust-toolchain.toml` entre os caminhos que disparam o job Windows, e
  o `gate.yml` compartilhado honra o arquivo. Num PR do fork, o arquivo ativa o job Windows, o que é desejável.
- **Upstream:** o upstream não tem o arquivo e acompanha o stable. Se o upstream subir o MSRV ou usar recursos mais
  novos que o 1.99.1, o fork precisa atualizar o `channel` na sincronização. Isso é uma linha, verificada com o gate.
  O arquivo é só do fork: não deve ir para o upstream sem discussão.
- **Recomendação:** criar o arquivo na Execução 06 e rodar `cargo xtask ci --quick`. Como o compilador é o mesmo, um
  gate completo só é necessário antes do merge no `main`.
