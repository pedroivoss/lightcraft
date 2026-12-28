# Roadmap do fork

O roadmap de paridade com o Lightroom do upstream continua em [ROADMAP.md](../../ROADMAP.md) e
[docs/gaps.md](../gaps.md) e serve de referência de qualidade. Este arquivo define as **fases do fork**. O processo
(como abrir, executar e fechar uma fase) está em [DEVELOPMENT_PROCESS.md](DEVELOPMENT_PROCESS.md).

Status: ⬜ não iniciada · 🔄 em andamento · ✅ concluída · ⏸ bloqueada

| Fase | Nome | Status |
|---|---|---|
| 0 | Fundação: documentação, processo, baseline | ✅ (checkpoint 2026-11-15) |
| 1 | Ambiente verde e reproduzível | 🔄 em execução ([plano](PHASE_1_PLAN.md)): F1.0–F1.6 ✅ (**gate completo verde, 2 rodadas idênticas**, 2026-11-18); faltam F1.7 toolchain, F1.8 web, F1.9 smoke test, F1.10 commit/merge; F1.11 bloqueia releases; F1.12 cobertura com corpus |
| 2 | Validação das três plataformas-alvo | ⬜ |
| 3 | Estratégia de sincronização com o upstream e de CI | ⬜ |
| 4+ | Recursos (motor de edição, LUTs, IA): planejados só depois da Fase 2 | ⬜ |

---

## Fase 0: Fundação
**Objetivo:** base organizada para sessões longas, sem mudar código de produto.
**Entregáveis:** `CLAUDE.md` com a seção do fork; `docs/fork/*`; baseline real em `TEST_RESULTS.md`.
**Critérios de aceite:**
- [x] Instruções existentes auditadas e preservadas (`AGENTS.md` intacto, `@AGENTS.md` mantido).
- [x] Alterações locais preservadas (remoção de `.github/` não foi tocada).
- [x] Context7 e Playwright validados; REA inspecionado sem uso.
- [x] Baseline de testes executado e registrado com números reais.

## Fase 1: Ambiente verde e reproduzível
**Objetivo:** `cargo xtask ci` completo passa nesta máquina, ou cada falha restante está explicada e é do upstream.
**Plano detalhado, tarefas F1.0–F1.10 e evidências:** [PHASE_1_PLAN.md](PHASE_1_PLAN.md).
**Entregáveis:**
- [x] Componentes `rustfmt` e `clippy` e o target `wasm32-unknown-unknown` instalados (autorizado e feito em 2026-11-16).
- [ ] Fixar o toolchain com um `rust-toolchain.toml` (ADR-0007 aprovado com condição cumprida; criar o arquivo é a F1.7).
- [x] Corrigir a falha de `cargo xtask parity`: resolvida pela sincronização (ADR-0008, Execução 01).
- [x] Resolver as duas falhas de teste com causa confirmada (TIFF ZIP: upstream, via sync; golden V1/V2: ADR-0009, Execução 04).
- Opcional: `craft-fonts` clonado e `CRAFT_FONTS_DIR` configurado, para os testes de CJK não serem pulados.
**Critérios de aceite:**
- `cargo xtask ci` termina com todos os passos `ok` ou com falhas listadas em `TEST_RESULTS.md`, cada uma com
  causa confirmada.
- O mesmo comando, rodado duas vezes no mesmo commit, dá o mesmo resultado (sem testes instáveis sem issue).
- O app abre: `cargo run --release -p lightcraft -- --control 18080` e `ui.screenshot` headless funcionam.

## Fase 2: Validação das plataformas-alvo
**Objetivo:** medir o que funciona em cada plataforma antes de construir recursos.
**Entregáveis:**
- macOS: os seis fluxos centrais (importar, triar, revelar, salvar e reabrir, looks em lote, exportar) verificados
  por roteiro do canal de controle, com screenshots.
- Windows: build e testes rodando numa máquina Windows ou numa CI (depende do ADR-0004).
- Tab S10 FE: `cargo xtask web --serve` aberto no Chrome do tablet. Medir carga inicial, tempo de slider, memória,
  importação de JPEG/RAW e S Pen (força). Registrar em `TEST_RESULTS.md`.
**Critérios de aceite:** uma tabela por plataforma em `TEST_RESULTS.md`, e o ADR-0003 passa de Proposta para Aceita
com a opção escolhida e os números que a justificam.

## Fase 3: Sincronização com o upstream e CI
**Objetivo:** receber correções do upstream sem perder o trabalho do fork.
**Entregáveis:** rotina documentada (`git fetch upstream`, merge num branch, `cargo xtask ci`, PR no fork); decisão
de CI (ADR-0004 aceito).
**Critérios de aceite:** um merge real do upstream feito pela rotina, com o gate verde.

## Fase 4+: Recursos
Não planejados em detalhe nesta etapa. Cada recurso (motor de edição, LUTs, IA) vira uma fase própria com objetivo,
entregáveis, critérios de aceite mensuráveis (incluindo orçamentos de desempenho do `AGENTS.md`: slider ≤ 16 ms em
draft, loupe ≤ 60 ms em ~2,5 MP, export ≤ 1 s por JPEG de 24 MP) e um ADR para as escolhas de licença de modelos e
dados.

### Requisitos futuros registrados (2026-11-16; não implementar antes da Fase 2)

Regra comum: só formatos documentados publicamente e arquivos que o usuário tem direito de usar. Nunca analisar
binários, bundles, perfis (DCP), LCPs, presets proprietários ou plug-ins da Adobe (ADR-0002, ADR-0005). Antes de
planejar, conferir em `docs/parity-checklist.md` e `docs/gaps.md` o que já existe.

1. **Biblioteca e álbuns profissionais:** partir do que o `crates/catalog` já tem (álbuns, smart albums, pilhas,
   cópias virtuais, journal). Levantar as lacunas no checklist antes de propor algo novo.
2. **Importação de LUTs `.cube` e `.3dl` e de presets XMP compatíveis:** parsers em `codecs`/`meta` (entrada
   hostil: limites de tamanho de LUT e de número de entradas, sem panic), aplicação em `develop` + `pipeline` (CPU como
   referência) com gêmeo em `gpu`. O plano precisa definir:
   - **espaço de cor** de entrada e saída de cada LUT (o arquivo `.cube` não declara; precisa de uma escolha
     explícita e salva nas configurações);
   - **domínio de entrada** (`DOMAIN_MIN`/`DOMAIN_MAX` no `.cube`; a escala inteira do `.3dl`) e o comportamento fora
     dele;
   - **interpolação** (trilinear e tetraédrica) e **1D contra 3D**;
   - **ordem** na cadeia do pipeline (antes ou depois da curva de tom e do perfil de saída) e se é scene- ou
     display-referred;
   - **precisão** (f32 interno; tolerância CPU/GPU com teste de paridade);
   - **gamut e clipping** (o que fazer com valores fora de [0,1] e com HDR);
   - **paridade CPU/GPU** com teste e orçamento de desempenho.
   Presets XMP: só os campos documentados `crs:` que o projeto já lê e escreve (`docs/xmp-interop.md`).
3. **Smart Batch Color Match:** casar cor/tom de um lote com uma referência. É uma estimativa estatística que vira
   ajustes do `develop` (não destrutiva, um comando).
4. **AI Denoise:** partir de `crates/denoise`/`denoise-core` (`docs/denoise.md`). Os pesos só com licença da allowlist,
   baixados por `fetch`, nunca commitados.
5. **Extração aproximada de estilo de JPEG/PNG:** produz uma **estimativa estatística** (por exemplo, histogramas,
   curva de tom, matiz e saturação por faixa) que vira um preset editável. Ela **não** recupera os parâmetros originais
   de quem editou a imagem, e a UI deve dizer isso. A recuperação exata é, em geral, impossível (vários ajustes levam
   ao mesmo pixel) e fica fora do escopo.
