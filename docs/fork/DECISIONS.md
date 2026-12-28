# Decisões técnicas do fork

Cada decisão tem um número fixo. Status: **Proposta**, **Aceita**, **Substituída por ADR-N** ou **Rejeitada**.
Não apague decisões antigas: marque como substituídas.

Modelo:

```
## ADR-NNNN: título
- Status: … · Data: AAAA-MM-DD
- Contexto: o problema e as restrições
- Decisão: o que foi escolhido
- Consequências: o que fica mais fácil ou mais difícil, o que precisa ser feito
```

---

## ADR-0001: Documentação do fork separada da do upstream
- Status: Aceita · Data: 2026-11-15
- Contexto: o fork vai divergir do `storytold/lightcraft`, mas ainda deve receber atualizações dele. Os documentos
  do upstream (`AGENTS.md`, `ROADMAP.md`, `docs/gaps.md`, `docs/parity-checklist.md`) mudam em quase todo PR.
- Decisão: a documentação do fork fica em `docs/fork/`. `AGENTS.md` não é editado. O `CLAUDE.md` mantém o
  `@AGENTS.md` na primeira linha e acrescenta uma seção curta do fork.
- Consequências: merges do upstream conflitam no máximo no `CLAUDE.md`, que é pequeno. Os números de paridade do
  upstream continuam válidos como referência, mas o fork tem um roadmap próprio de fases
  ([ROADMAP.md](ROADMAP.md)).

## ADR-0002: As regras não negociáveis do upstream continuam valendo
- Status: Aceita · Data: 2026-11-15
- Contexto: o `AGENTS.md` define clean room (sem ler binários da Adobe, sem código GPL), produto em Rust puro,
  "nunca crashar" (sem `unwrap`/`panic`/`unsafe` fora de `sysmem` e `wincolor`), "tudo é um comando" e as regras
  de assets. Elas protegem a licença (MIT OR Apache-2.0) e a confiabilidade do produto.
- Decisão: o fork adota todas essas regras sem exceção. Mudar alguma exige um novo ADR.
- Consequências: a engenharia reversa de apps da Adobe continua proibida (veja ADR-0005). Recursos novos (IA,
  LUTs, motor de edição) precisam de modelos, dados e assets com licença da allowlist.

## ADR-0003: Caminho para o Samsung Galaxy Tab S10 FE (Android)
- Status: **Aceita para a estratégia inicial** (2026-11-16): web/WASM primeiro, validado em aparelho real na Fase 2. A
  escolha definitiva entre web e Android nativo depende desses resultados. Sem shell webview, e sem declarar o suporte
  Android antes de testar no aparelho. · Data: 2026-11-15
- Contexto: o upstream não tem build Android. Há o app web (`apps/lightcraft-web`, WASM + WebGL2 via `glow`,
  armazenamento em OPFS; veja [docs/web.md](../web.md)). A regra 4 das regras Rust proíbe Tauri, Electron e
  shells webview nos apps nativos. A entrada de caneta é parcial (`docs/hardware-parity.md`: força da caneta onde o
  winit repassa evento de toque, sem inclinação).
- Opções:
  1. **Web/WASM no Chrome do Android.** Já existe. Custo baixo para validar. Limites: WebGL2 em vez de wgpu/Vulkan,
     memória do navegador, sem acesso direto ao sistema de arquivos, suporte à S Pen depende de Pointer Events.
  2. **App Android nativo em Rust** (eframe/winit com `android-activity` e wgpu sobre Vulkan). Respeita a regra
     "Rust puro". Custo alto: empacotamento (APK/AAB), SAF para arquivos, ciclo de vida, entrada por toque e caneta,
     CI própria.
  3. ~~Shell webview (Tauri Mobile, Capacitor)~~: proibido pela regra 4. Rejeitada.
- Recomendação: validar a opção 1 no tablet na Fase 2 (medir abertura, sliders, memória, S Pen) antes de investir
  na opção 2. A decisão definitiva vem com os números da Fase 2.
- Atualização 2026-11-16: o mantenedor prefere a opção 1 e quer que o suporte Android só seja declarado depois de testar
  no aparelho; aguarda confirmação para mudar o status para Aceita. O roteiro de teste no tablet (`adb reverse` para
  contexto seguro em `localhost`) está em
  [PHASE_1_PLAN.md](PHASE_1_PLAN.md#como-a-fase-2-vai-testar-cada-ambiente-preparação).

## ADR-0004: CI do fork
- Status: **Direção aprovada** (2026-11-16): CI mínima própria para macOS, Windows e WASM, sem segredos, com as
  dependências de CI fixadas por SHA. Ainda não implementada. `.github/` foi restaurado localmente em 2026-11-16 só
  para preparar o merge (o inventário da remoção original está no backup da Execução 01). · Data: 2026-11-15
- Contexto: no início da Fase 0, `.github/` estava apagado na cópia de trabalho (11 arquivos: 9 workflows, o template
  de PR e o dependabot), ainda **sem commit**. A análise dos workflows e a proposta de CI mínima própria estão em
  [PHASE_1_PLAN.md, seção D](PHASE_1_PLAN.md#d-estratégia-de-ci-proposta-não-implementada). Os workflows do upstream chamam `storytold/craft-common-actions@main` e
  segredos do upstream, que podem não funcionar num fork pessoal.
- Opções: (a) restaurar os workflows e desativar o que não roda no fork; (b) fazer commit da remoção e usar só o gate
  local `cargo xtask ci`; (c) escrever uma CI mínima própria (fmt, clippy, testes em macOS e Windows).
- Recomendação: até decidir, o gate local `cargo xtask ci` é o único gate. A remoção **não foi desfeita nem
  commitada**: fica como está até o mantenedor decidir. Note que a regra 11 do `AGENTS.md` (CI via
  craft-common-actions) foi escrita para o upstream. Se o fork adotar (b) ou (c), registre aqui que o fork se afasta
  dela.

## ADR-0005: Uso do REA (Reverse Engineer Anything)
- Status: Aceita · Data: 2026-11-15
- Contexto: há um clone do REA (`morluto/rea`, MIT, `rea-agents` 6.9.0) num diretório irmão do workspace. O REA
  serve para analisar binários e o comportamento de aplicativos em tempo de execução.
- Decisão: o REA **não** pode ser usado contra o Lightroom, o Camera Raw nem qualquer outro binário, bundle,
  perfil ou plug-in da Adobe. Isso violaria a regra de clean room (ADR-0002). Qualquer outro uso no projeto exige um
  ADR próprio dizendo o alvo, a licença do alvo e o que será registrado. Nesta fase, ele foi apenas inspecionado.
- Consequências: a observação permitida do Lightroom continua sendo a do `AGENTS.md`: só layout e comportamento
  visíveis, e somente leitura.

## ADR-0006: Atribuição de agente em commits e PRs
- Status: Aceita · Data: 2026-11-15
- Contexto: a regra 15 do `AGENTS.md` diz que um PR não informa que foi escrito por um agente.
- Decisão: seguir o `AGENTS.md`. Commits e PRs não levam linha de atribuição a agente.

## ADR-0007: Fixar o toolchain com `rust-toolchain.toml`
- Status: **Aprovada condicionalmente** (2026-11-16): fixar o Rust 1.99.1 se o gate continuar compatível depois do
  merge. O arquivo ainda não foi criado. · Data: 2026-11-16
- Execução 03: condição **cumprida**. O gate em `050a79b0` com 1.99.1 passa em `fmt`/`clippy`/`heif`/doctests/`parity`/
  `layers`/`assets`/`roots`/`wasm`; a única falha (golden) não depende do compilador. Criar o arquivo é a F1.7.
- Execução 05 (2026-11-18): o gate completo **passou duas vezes** com o 1.99.1 (todos os passos, incluindo o `clippy
  -D warnings`). A recomendação de conteúdo e de impacto está no [PHASE_1_PLAN.md, Execução 05](PHASE_1_PLAN.md#f17-recomendação-sobre-o-rust-toolchaintoml-o-arquivo-não-foi-criado). O arquivo continua sem ser criado.
- Contexto: o workspace declara MSRV 1.95 (`rust-version`) e não tem `rust-toolchain.toml`; o upstream acompanha o
  stable. Hoje a máquina usa 1.99.1. Um `rustup update` muda o compilador e o clippy sem aviso, e lints novos do clippy
  quebram o `-D warnings`. O `gate.yml` do `craft-common-actions` honra o `rust-toolchain.toml` quando ele existe.
- Proposta:
  ```toml
  [toolchain]
  channel = "1.99.1"
  components = ["rustfmt", "clippy"]
  targets = ["wasm32-unknown-unknown"]
  ```
  `profile = "minimal"`. Sem targets Windows: no runner Windows o target do host é nativo.
- Consequências: macOS, Windows, a CI e os agentes usam o mesmo compilador; o rustup instala os componentes
  sozinho. Atualizar vira uma decisão explícita (uma linha, com `cargo xtask ci`). Risco: o upstream passar a exigir um
  compilador mais novo (o MSRV dele subir) ou adicionar o próprio arquivo, o que dá conflito trivial. Não muda o MSRV.

## ADR-0008: Sincronização com o upstream
- Status: **Aceita** (2026-11-16): merge num branch isolado, sem rebase nem cherry-pick. Executado na Execução 01 como
  **fast-forward** (`--ff-only`) para `050a79b0` no branch `fase-1/sync-upstream`: a base do merge era o próprio
  `8be5abce` (o fork não tem commits próprios), então não houve commit de merge. · Data: 2026-11-16
- Contexto e opções: [PHASE_1_PLAN.md, seção C](PHASE_1_PLAN.md#c-delta-do-upstream-8be5abce050a79b0-73-commits-160-arquivos-2712--32662-linhas).
- Proposta: **merge** (não rebase nem cherry-pick) do `upstream/main` num branch, como primeira tarefa da Fase 1, com o
  gate completo antes de levar ao `main`. Depois disso, sincronizar a cada fase (Fase 3 formaliza a rotina).
- Consequências: o fork sai da janela em que o upstream estava vermelho e recebe as correções do TIFF ZIP e do parity.
  As dependências novas precisam de auditoria de licença.

## ADR-0009: Golden V1/V2 desatualizado pelo dithering de 8 bits
- Status atual: **Aceita — opção A** (2026-11-17, Execução 04). Histórico: Proposta → Pendente (2026-11-16) → Aceita.
- Execução 03: depois do merge, os hashes são `[0x483059a3ad92326c, 0x9653aed0ea32aff3]`, idênticos ao bisect; é a
  **única** falha do gate. A menor correção está em [PHASE_1_PLAN.md, Execução 03](PHASE_1_PLAN.md#execução-03-2026-11-16-adr-0010-aceito-e-gate-completo).
- **Decisão (2026-11-17, Execução 04): Aceita, opção A**, aprovada condicionalmente pelo mantenedor. As 7 condições
  foram verificadas:
  1. Teste e constante: `crates/pipeline/src/tests_light.rs:138` (teste) e `:146` (`GOLDEN`). ✅
  2. Bisect (Fase 1): primeiro commit ruim `56d1cc28` (#3509); `fc97c728` passa nesta máquina. ✅
  3–5. Experimento decisivo no **HEAD `050a79b0`** (worktree temporário; offset do dither fixo em 0,5 por um
     interruptor só de diagnóstico): reproduz **exatamente** o `GOLDEN` original. Com o dither: os hashes do gate.
     Nos 324 renders do fixture: máx |Δ| = **1** nível em 8 bits, 10,65% das amostras RGBA mudam (≈14,2% do RGB),
     Δ médio +0,00098 LSB, **0** saídas de 16 bits ou float diferentes. ✅
  6. Nenhuma outra mudança de processamento: com o dither neutralizado, o HEAD atual, que inclui o merge do upstream,
     dá o golden de `e2d18b5fb`. O `enc` atual, com `d = 0,5`, é algebricamente igual ao antigo (inclusive a guarda
     `y ≥ 254,9 → 255`). ✅
  7. Política: o `docs/process-versions.md` registra mudanças "landed in place" em todas as versões (#1945, #3272,
     #1889). O #3509 entrou do mesmo jeito, mas sem a nota. ✅ Não se afirma compatibilidade byte a byte em 8 bits.
- **Upstream já tratava o mesmo problema:** a issue **#3788** (aberta em 2026-11-05) isolou a mesma causa, e o **PR #3801**
  ("refresh legacy goldens after dithering", aberto, mergeable, head `61d37393`) troca a constante para os mesmos
  valores. Pela regra 6 do `AGENTS.md`, o fork **adotou o `tests_light.rs` do #3801 sem alterações** (blob
  `dd38bbf0`, idêntico ao head do PR): quando o PR entrar, o merge não terá conflito nesse arquivo. Falha de processo
  registrada: a busca por PRs existentes (regra 2) deveria ter vindo **antes** da primeira edição. A primeira versão do
  comentário foi substituída pela do PR na mesma execução.
- **Acréscimo do fork:** um parágrafo "**8-bit output dithering**" em `docs/process-versions.md`, no formato dos
  precedentes, que o #3801 não inclui. É candidato a sugestão no #3801 (precisa de autorização).
- Status anterior: **Pendente** (2026-11-16): não alterar o golden; não abrir issue nem PR no upstream sem nova autorização. As
  opções A e B estão comparadas em [PHASE_1_PLAN.md, Execução 01](PHASE_1_PLAN.md#execução-01-2026-11-16-sincronização). ·
  Data: 2026-11-16
- Contexto: [PHASE_1_PLAN.md, seção B.2](PHASE_1_PLAN.md#b2-lightcraft-pipeline-tests_lightv1_and_v2_render_as_before_v3).
  O `56d1cc28` (#3509) mudou a quantização de 8 bits de todas as versões de processo em até ±1 LSB; 16 bits e HDR
  ficaram idênticos. A asserção só roda em macOS aarch64, então o CI do upstream não percebeu.
- Proposta: atualizar `GOLDEN` para `[0x4830_59a3_ad92_326c, 0x9653_aed0_ea32_aff3]` citando o bisect, sem ampliar
  tolerância nem mudar o render, e relatar ao upstream numa issue (ação externa: precisa de autorização).
- Alternativa rejeitada por ora: fazer o dithering depender da versão de processo. Preserva o byte a byte das edições
  V1/V2 antigas, mas mexe em CPU e GPU por uma diferença de ±1 LSB.

## ADR-0010: Licenças de dependências fora da allowlist
- Status: **Aceita — opção C** (2026-11-16, Execução 03; aprovação condicional do mantenedor, com as condições
  verificadas abaixo). Histórico: bloqueante na Execução 01 e investigado na Execução 02 · Data: 2026-11-16
- **Verificação das condições de aceite (Execução 03):**
  1. O `AGENTS.md` aponta a fonte canônica: linha 4 (core: "The source is `standards/house-rules-core.md`… Propose
     changes there, not in a copy") e linha 25 (bloco Rust: "The source is `standards/house-rules-rust.md`"). O bloco
     "Licence allowlist" local é **idêntico byte a byte** ao da revisão canônica `48ae9e42` (anterior às RFC-0026/0027;
     copiado em `0b23cc63`, 2026-11-06). É uma cópia, não uma "shorter list" que o repositório tenha escolhido.
     Nenhuma regra posterior do LightCraft restringe licenças de **dependências**: as restrições extras (`AGENTS.md`
     §Assets, linhas 72–97) valem para assets no repositório; a de GPL vale para copiar código. ✅
  2. A `craft-contrib` @ `f7502233` contém os 21 identificadores relatados (incluindo `IJG`, `Unicode-3.0`, `Zlib`,
     `BSL-1.0`, `NCSA`, `CDLA-Permissive-2.0`) e a cláusula do MPL-2.0 "used unmodified". ✅
  3. O avaliador foi extraído do apêndice do [LICENSE_AUDIT.md](LICENSE_AUDIT.md) e rodado sobre metadados regenerados
     (`cargo metadata --locked --offline`; `Cargo.lock` sha256 `df4d07af…`). Mesmo resultado: 777 pacotes, 744 de
     terceiros, 1 não satisfeito pela lista geral. ✅
  4. O único caso é o `colored` 2.2.0 (MPL-2.0), tratado pela cláusula do MPL. ✅
  5. Condições da RFC-0027 para MPL-2.0: dependência de terceiros (crates.io, checksum no lock), só `[dev-dependencies]`
     (`ui-egui` → `egui_kittest` → `dify`), sem `[patch]`, sem `vendor/` nem substituição de fonte, e nenhum uso ou
     cópia de código no workspace. ✅ Nota: o `packaging/linux/flatpak/cargo-sources.json` lista o crate para
     download, sem modificação, no build do Flatpak. Isso é uma questão de distribuição e foi para a F1.11.
  6. `jpeg-encoder` e `colored` vêm do crates.io sem `[patch]`. Os `[patch]` são só do egui/`winit` (forks
     `storytold`), e a avaliação de metadados já os cobre. ✅
- **Decisão:** a allowlist de referência do fork é a `craft-contrib` @ `f7502233`, com semântica SPDX (`WITH` >
  `AND` > `OR`; `AND` exige todos os termos; `OR` exige ao menos uma alternativa permitida). Sem exceções por
  repositório. O `AGENTS.md` não é editado. Ao mudar o `Cargo.lock` ou a revisão do `craft-contrib`, reavaliar.
  A atribuição nas distribuições é a **F1.11** (bloqueia releases).
- Contexto: a auditoria da Execução 01 (`cargo metadata --locked`, 777 pacotes) encontrou:
  1. **`jpeg-encoder` 0.6.1: `(MIT OR Apache-2.0) AND IJG`.** O `IJG` não está na allowlist e, num `AND`, todos os
     identificadores precisam estar. Ele já estava no baseline (o 0.7.1 também era `AND IJG`), mas agora vem do
     `craft-image-codecs` (craft-libs `f0f4758c`), que **rebaixou** a versão de 0.7.1 para 0.6.1. O pacote 0.6.1 **não**
     traz o `LICENSE-IJG` (o 0.7.1 trazia). O `crates/codecs/README.md:88` do upstream o declara aceito ("IJG:
     permissive, attribution in docs"), o que contraria a regra da allowlist ("A repository may not add an identifier
     here by editing its own copy").
  2. **Pré-existentes no baseline** (não vieram com o merge): `Unicode-3.0` (ICU4X: `icu_*`, `zerovec`, `yoke`,
     `tinystr`, `litemap`, `writeable`…), `Zlib` (`foldhash`, `slotmap`, `zlib-rs`), `BSL-1.0` (`clipboard-win`,
     `error-code`), `MPL-2.0` (`colored`) e `CDLA-Permissive-2.0` (`webpki-roots`, `webpki-root-certs`).
  3. **Interpretação de `OR`:** `zune-inflate` (novo) é `MIT OR Apache-2.0 OR Zlib`. Com a leitura usual de SPDX (basta
     uma alternativa permitida), passa; com a leitura literal da allowlist ("every identifier"), não passa.
- Opções: (a) aceitar como exceções documentadas do fork o que o upstream já aceita, cada uma com o texto de licença e
  a atribuição em `NOTICE`; (b) exigir a allowlist estrita e tratar com o upstream/craft-libs (trocar ou isolar as deps);
  (c) aceitar só os `OR` com uma alternativa permitida e decidir caso a caso os demais.
- Consequência imediata: o gate da Execução 01 **não foi rodado**. Retomar depois desta decisão.
- **Atualização 2026-11-16 (Execução 02, investigação; nada alterado).** Evidências em [LICENSE_AUDIT.md](LICENSE_AUDIT.md).
  - A allowlist do `AGENTS.md` local é uma **cópia desatualizada**. A fonte que ele mesmo indica
    (`craft-contrib/standards/house-rules-rust.md` @ `f7502233`, RFC-0026 + RFC-0027 de 2026-11-15) inclui `IJG`,
    `Unicode-3.0`, `Zlib`, `BSL-1.0`, `NCSA`, `CDLA-Permissive-2.0` e outras, e permite `MPL-2.0` em dependência
    usada sem modificação.
  - Contra a lista canônica: **0 violações** (744 pacotes; o único caso residual, `colored` MPL-2.0, é dependência de
    teste e não é modificado). Contra a cópia local: 41 (todos já no baseline; a contagem de 38 da Execução 01 estava
    incompleta).
  - Problema real, que vale para o upstream também: **atribuição nas distribuições binárias**. Falta a frase do IJG
    ("this software is based in part on the work of the Independent JPEG Group"), o aviso Unicode-3.0, o texto CDLA
    e, em geral, um conjunto de avisos das dependências (MIT/BSD/Apache). Isso pesa para releases, não para o gate
    local.
  - Opções reavaliadas:

    | | A. Exceções documentadas do fork | B. Allowlist local estrita (trocar deps) | **C. Lista canônica + SPDX correto** |
    |---|---|---|---|
    | `AGENTS.md` | Contraria "may not add an identifier… by editing its own copy" | Cumpre a cópia, mas ela já foi superada pela fonte | Cumpre: o `AGENTS.md` aponta a fonte canônica, e a RFC-0027 manda as cópias convergirem para ela |
    | Upstream | Diverge sem necessidade | Diverge muito (ICU4X via `url`/`idna`, `hashbrown`, `zlib-rs`, `webpki-roots`) | Alinhado com o upstream e com a org |
    | Risco jurídico | Igual ao de hoje (não resolve a atribuição) | Baixo no uso, mas não resolve a atribuição das MIT/BSD | Igual ao de hoje até corrigir a atribuição, que é tarefa separada |
    | Risco técnico | Nenhum | **Alto**: trocar ou forkar dezenas de crates centrais | Nenhum |
    | Manutenção | Lista paralela para manter | Contínua e cara | Acompanhar o `craft-contrib` (fixar o commit de referência) |
    | Mudanças | Seção de exceções no `docs/fork` | `Cargo.lock`, forks de deps, upstream | Registrar a referência canônica no ADR; tarefa separada de atribuição |

  - **Recomendação: C.** Adotar a lista canônica `craft-contrib` @ `f7502233` como referência do fork (sem editar o
    `AGENTS.md`, cuja cópia o upstream deve atualizar), com a semântica SPDX usual (precedência `WITH` > `AND` >
    `OR`; `AND` exige todos os termos). Sem exceções individuais. Tratar a **atribuição** como uma tarefa própria
    (F1.11 proposta), **bloqueante para qualquer distribuição binária** (release, bundle web publicado, APK) e **não**
    para o gate local. Se autorizado, levar ao upstream: (1) a cópia do `AGENTS.md` está desatualizada; (2) a frase
    IJG e o aviso Unicode faltam no `NOTICE`, o que contradiz a RFC-0027.
  - **Critérios para encerrar o ADR-0010:**
    1. O mantenedor aceita a opção C e o commit de referência (`f7502233`).
    2. O avaliador do LICENSE_AUDIT, rodado no `Cargo.lock` do commit do gate, dá 0 pacotes não satisfeitos, ou só
       `MPL-2.0` com `cargo tree -i <crate> -e normal` vazio (não vai no binário) e sem `[patch]`/vendor desse crate.
    3. Nenhuma dependência com `IJG`/`MPL-2.0` modificada, vendorizada ou copiada (`[patch]` só para MIT/Apache).
    4. A dívida de atribuição está registrada como F1.11, com o critério "nenhuma distribuição binária sem `NOTICE`
       com a frase IJG, o aviso Unicode-3.0, o texto CDLA-Permissive-2.0 e os avisos MIT/BSD/Apache das deps
       distribuídas".
    5. Quando 1–4 estiverem feitos, o status passa a **Aceita** e o gate (F1.4) é liberado.
