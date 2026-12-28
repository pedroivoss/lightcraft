# Auditoria de licenças (ADR-0010)

**Data:** 2026-11-16 · **Árvore auditada:** branch `fase-1/sync-upstream` @ `050a79b0` (`Cargo.lock` inalterado) ·
**Escopo:** conformidade com a política interna (allowlist) e obrigações de atribuição. **Isto não é parecer
jurídico.** Os pontos marcados com [H] são interpretação e merecem revisão de quem responde juridicamente pelas
distribuições.

Legenda: **[C]** confirmado por metadado, arquivo ou fonte citada · **[H]** interpretação ou hipótese.

---

## 1. Qual allowlist vale

| Fonte | Lista | Status |
|---|---|---|
| `AGENTS.md` deste repo (bloco "Licence allowlist") | 12 identificadores | **Cópia desatualizada** [C]: o próprio arquivo diz "The source is `standards/house-rules-rust.md` in storytold/craft-contrib. Propose changes there, not in a copy". O `AGENTS.md` do `main` do upstream lightcraft (último commit `b3188d18`, 2026-11-16) também não tem `IJG`, `Zlib` nem `Unicode-3.0` |
| **`storytold/craft-contrib` `standards/house-rules-rust.md` @ `f7502233`** (2026-11-15) | 21 identificadores + cláusula do MPL-2.0 | **Fonte canônica** [C]. Mudou com a RFC-0026 (`0f6cc484`, 2026-11-08: `Unicode-3.0`) e a RFC-0027 (`f7502233`, PR #41: `Zlib`, `BSL-1.0`, `0BSD`, `Unlicense`, `IJG`, `NCSA`, `CDLA-Permissive-2.0`, `Apache-2.0 WITH LLVM-exception`) |

A RFC-0027 (`rfcs/0027-allowlist-matches-dependencies.md`) levantou as licenças dos `Cargo.lock` das 17 apps (1.598
versões de crates) e diz:
- "Each is permissive: keep the notice, and in IJG's case say the software is based in part on the IJG's work.
  `ATTRIBUTION.md` and `NOTICE` already carry those obligations." No LightCraft a segunda frase **não** confere (§5).
- "`MPL-2.0` is allowed for third-party dependencies used unmodified; vendoring, patching or copying its code needs a
  maintainer's approval."
- "Once this merges, local lists may only narrow the shared list" e as cópias locais "are reduced to the shared list or
  a subset of it, in each repository's next change to those files".
- Fora do escopo dela: um `cargo deny` compartilhado no `craft-common-actions`.

### Como a regra é aplicada de fato
- [C] **Não há verificação automática de licenças de dependências** no LightCraft: não existe `deny.toml` nem
  `about.toml`, e o `cargo xtask assets` só cobre assets (imagens, fontes, sons, ICC, XMP…). Na organização, só
  PdfCraft, Craft Anything, AniCraft e craft-ai-integrations têm `deny.toml` (busca de código no GitHub). A regra é
  aplicada só na revisão.
- **`OR`:** o texto diz "every identifier is in this list". A RFC-0027 conta só "packages whose licence expression no
  listed licence satisfies", o que indica a semântica SPDX usual (basta uma alternativa permitida) [H]. Isso não
  importa hoje: o único `OR` com um termo fora da lista local (`zune-inflate`: `MIT OR Apache-2.0 OR Zlib`) tem todos
  os termos na lista canônica.
- **`AND`:** todos os termos precisam estar na lista. Sem exceção.
- **Transitivas:** a regra não as distingue; vale para todo o `Cargo.lock`, incluindo build, teste e todas as
  plataformas. A única distinção é o MPL-2.0 "used unmodified".
- **Exceções:** não há mecanismo por repositório. A regra diz "It may not add an identifier here by editing its own copy";
  a via formal é uma RFC no `craft-contrib`, que foi o que aconteceu.
- **Atribuição:** o `AGENTS.md` exige `assets/ATTRIBUTION.md` para assets. Para dependências, a RFC-0027 aponta
  `ATTRIBUTION.md` e `NOTICE`, mas não há regra mecânica.

## 2. Resultado contra cada lista (744 pacotes de terceiros de 777)

Avaliador SPDX próprio (apêndice), com precedência `WITH` > `AND` > `OR`, parênteses e `/` legado como `OR`, aplicado
ao campo `license` do `cargo metadata --format-version 1 --locked`:

| Lista | Pacotes não satisfeitos |
|---|---|
| Cópia local do `AGENTS.md` | **41** (todos já no baseline `8be5abce`; nenhum veio com o merge) |
| Canônica `f7502233` | **1**: `colored` 2.2.0 `MPL-2.0`, coberto pela cláusula do MPL (só teste, sem modificação; §3) |

> Correção da Execução 01: a heurística de lá contou 38 e deixou passar `unicode-ident` e `unicode-normalization`
> (`(MIT OR Apache-2.0) AND Unicode-3.0`) e `libfuzzer-sys` (`(MIT OR Apache-2.0) AND NCSA`). O número certo é 41.

## 3. Inventário das licenças questionadas

"Vai no binário" = aparece em `cargo tree -e normal --target <t> -p lightcraft -p lightcraft-cli -p lightcraft-web`.

| Licença | Pacotes | Vai no binário? | Canônica | Obrigação principal | Atendida hoje? |
|---|---|---|---|---|---|
| `IJG` (com `MIT OR Apache-2.0`) | `jpeg-encoder` 0.6.1 (via `craft-image-codecs`) | Sim: macOS, Windows, web | ✅ | Binário: a documentação deve dizer "this software is based in part on the work of the Independent JPEG Group". Fonte: manter o aviso IJG e indicar mudanças | ❌ nem o `NOTICE` nem outro arquivo menciona o IJG (`git grep -i "independent jpeg\|IJG"`) |
| `Unicode-3.0` | ICU4X: `icu_*` (13), `zerovec*`, `yoke*`, `zerofrom*`, `tinystr`, `litemap`, `writeable`, `potential_utf`, `zerotrie`, `fixed_decimal`; e `unicode-ident`/`unicode-normalization` com `AND` | Sim (`icu_provider` em todos os targets) | ✅ (RFC-0026) | O aviso de copyright e de permissão vai nas cópias ou na documentação associada [H: o ICU4X é software, e a licença trata "data files and software"] | ❌ sem aviso Unicode no `NOTICE` |
| `Zlib` | `foldhash` 0.1/0.2, `slotmap`, `zlib-rs` | Sim | ✅ | Não remover o aviso dos **fontes**; marcar versões alteradas. Atribuição no produto é "appreciated but not required" | ✅ (sem obrigação para o binário) |
| `BSL-1.0` | `clipboard-win`, `error-code` | Só Windows | ✅ | O aviso acompanha cópias dos fontes; **não** é exigido no código objeto executável | ✅ |
| `CDLA-Permissive-2.0` | `webpki-roots`, `webpki-root-certs` (dados de certificados raiz TLS) | macOS e Windows (via `ureq`/`fetch`); não no web | ✅ | Ao compartilhar os dados, disponibilizar o texto da licença [H: o binário embute os dados, e o conservador é tratar isso como compartilhar] | ❌ sem texto CDLA nos pacotes |
| `MPL-2.0` | `colored` 2.2.0 | **Não**: só `[dev-dependencies]` via `egui_kittest` → `dify` (`cargo tree -i colored -e all`) | ✅ condicional ("used unmodified") | Nenhuma: não é distribuído. Os `[patch]` do workspace são só do fork do egui (MIT/Apache) | ✅ |
| `NCSA` (com `MIT OR Apache-2.0`) | `libfuzzer-sys` 0.4.13 | **Não**: `rav1e` só o declara em `[target."cfg(fuzzing)".dependencies]` | ✅ | Nenhuma nos builds normais | ✅ |
| `MIT OR Apache-2.0 OR Zlib` | `zune-inflate` 0.2.54 (novo) | Sim | ✅ (todos os termos) | MIT ou Apache: manter o aviso | ver nota |

**Nota geral [C + H]:** os pacotes de release levam `NOTICE`, `LICENSE-*` e as licenças das fontes
(`packaging/env.sh:53`, `packaging/windows/package.ps1:120-162`, Flatpak `install … NOTICE`), mas **nenhum conjunto
de avisos das dependências Rust**. Como MIT, BSD-3-Clause (`exr`, `lebe`) e Apache-2.0 (arquivos `NOTICE` de
dependências) também pedem que o aviso vá junto da distribuição binária [H], o problema é maior que o IJG, e é do
upstream. É o caso típico de `cargo about`, que o Craft Anything já usa.

## 4. `jpeg-encoder` 0.6.1 contra 0.7.1

| | 0.6.1 | 0.7.1 |
|---|---|---|
| SPDX (Cargo.toml e crates.io) | `(MIT OR Apache-2.0) AND IJG` | `(MIT OR Apache-2.0) AND IJG` |
| Publicado em (crates.io) | 2025-03-23 | 2026-07-27 |
| Commit de origem (`.cargo_vcs_info.json`) | `d85bc4c3` | `baf40191` |
| Arquivos de licença no pacote | `LICENSE-APACHE`, `LICENSE-MIT` | `LICENSE-APACHE`, `LICENSE-MIT`, **`LICENSE-IJG`** |
| Por que `LICENSE-IJG` falta no 0.6.1 | O arquivo foi adicionado ao repo em `212605f7` "Add missing LICENSE-IJG file" (2026-05-11), depois do 0.6.1 | Já incluso |
| Código IJG (cabeçalho com o aviso completo do IJG) | `src/fdct.rs` ("Ported from mozjpeg… This file was part of the Independent JPEG Group's software", © 1991-1996 Thomas G. Lane; © 2015, 2020 D. R. Commander) **sempre compilado**; `src/avx2/fdct.rs` ("Based on the x86 SIMD extension for IJG JPEG library") só com a feature `simd` | igual |
| Derivado de mozjpeg/libjpeg, sem o aviso no arquivo | `quantization.rs` (tabelas de `jcparam.c`), `image_buffer.rs` (coeficientes do libjpeg) | os mesmos + `encoder.rs` (`h2v2_downsample`, viés de `jcsample.c`) |
| Cobertura segundo o `LICENSE-IJG` do 0.7.1 | — | "at least" `src/fdct.rs` e `src/avx2/fdct.rs`; o resto é MIT OR Apache-2.0. O texto se descreve como "Chromium-local file", um arquivo documental e não um texto do autor |
| Features ativas no LightCraft | `default`, `std`; **sem `simd`**, então vale `forbid(unsafe_code)` | — |
| Quem traz | `craft-image-codecs` (craft-libs `f0f4758c`, `crates/image-codecs/Cargo.toml:31`: `jpeg-encoder = "0.6"`) | Antes: `lightcraft-codecs` direto (`jpeg-encoder = "0.7"` no `Cargo.toml` do `8be5abce`), removido pelo upstream no #4244 |
| Por que o 0.6.1 | `"0.6"` = `^0.6` (≥0.6.0, <0.7.0); 0.6.1 é a mais alta compatível. Para o Cargo, 0.6 e 0.7 são incompatíveis | — |
| Podem coexistir? | **Sim.** O `Cargo.lock` do craft-libs tem as duas; no LightCraft só resta a 0.6.1 porque nada mais pede 0.7 | — |
| Repositório | `vstroebel/jpeg-encoder` (ativo, último push 2026-10-25); hoje tem `LICENSE-IJG` na raiz | — |

- [C] O `IJG` **não é opcional**: está ligado por `AND`, e o código IJG (`src/fdct.rs`) é compilado em todo build.
- [C] As duas versões têm a mesma licença. A diferença é só o arquivo de texto no pacote; o cabeçalho de
  `src/fdct.rs` traz os termos completos nas duas.
- [H] O `craft-image-codecs` (MIT OR Apache-2.0) **reimplementa** a curva de qualidade do IJG
  (`crates/image-codecs/src/source_settings.rs:7,55,75`: "libjpeg's `jpeg_quality_scaling`"). Uma fórmula, em geral,
  não carrega copyright. Mesmo assim, a frase de atribuição ao IJG cobriria também esse caso.
- [C] O `crates/codecs/README.md:88` do upstream já descrevia a dependência como "(MIT OR Apache-2.0) AND IJG — IJG:
  permissive, attribution in docs". A atribuição, porém, não existe nos docs.

### Obrigações do IJG (texto em `src/fdct.rs` e no `LICENSE-IJG` do 0.7.1)
1. Distribuir **fontes**: incluir o README/aviso do IJG sem alterações, com o copyright e a isenção de garantia, e
   indicar mudanças nos arquivos originais. O cabeçalho de `src/fdct.rs` cumpre isso para o crate como ele é publicado;
   o Flatpak (que vendoriza crates via `cargo-sources.json`) o leva junto [H].
2. Distribuir **só o executável**: a documentação deve dizer **"this software is based in part on the work of the
   Independent JPEG Group"**. ❌ Não cumprida hoje.
3. Isenção de responsabilidade aceita pelo usuário. Proibido usar os nomes dos autores e do IJG em publicidade.

## 5. Conformidade jurídica e política interna

| Questão | Política interna (allowlist canônica) | Jurídica [H] |
|---|---|---|
| Usar o `jpeg-encoder` (IJG) | ✅ permitido (RFC-0027) | Permitido; licença permissiva |
| Distribuir binários sem a frase IJG | — | ❌ Descumpre a condição (2) do IJG |
| ICU4X sem o aviso Unicode | ✅ permitido | ❌ provável descumprimento da obrigação de aviso |
| `webpki-roots` sem o texto CDLA | ✅ permitido | ❌ provável descumprimento |
| MIT/BSD/Apache sem conjunto de avisos | ✅ permitido | ❌ provável descumprimento (problema geral do upstream) |
| `cargo xtask ci` local | Não distribui nada | Nenhuma obrigação de licença é acionada por compilar e testar localmente |

**Conclusão:** pela política, o ADR-0010 **não tem violação** (a lista canônica cobre tudo). O problema real é de
**atribuição na distribuição**. Ele afeta releases e binários publicados, não o gate local, e existe igual no upstream.

## Apêndice: como reproduzir

```sh
cargo metadata --format-version 1 --locked > meta.json
python3 -I spdx_audit.py meta.json      # o script está abaixo
cargo tree -i <crate> --locked -e all --target all            # quem traz e por que tipo de dependência
cargo tree --locked -e normal --target <triple> -p lightcraft -p lightcraft-cli -p lightcraft-web --prefix none
ls ~/.cargo/registry/src/*/jpeg-encoder-0.6.1 ~/.cargo/registry/src/*/jpeg-encoder-0.7.1
gh api repos/storytold/craft-contrib/contents/standards/house-rules-rust.md -q .content | base64 -d
gh api repos/storytold/craft-contrib/contents/rfcs/0027-allowlist-matches-dependencies.md -q .content | base64 -d
```

```python
import json, re, sys
CANON = {"ISC","MIT","BSD-2-Clause","BSD-3-Clause","Apache-2.0","Unicode-3.0","OFL-1.1","Ubuntu-font-1.0",
         "Bitstream-Vera","CC0-1.0","CC-BY-4.0","CC-BY-SA-4.0","Zlib","BSL-1.0","0BSD","Unlicense","IJG","NCSA",
         "CDLA-Permissive-2.0","Apache-2.0 WITH LLVM-exception","LicenseRef-Public-Domain"}  # craft-contrib @ f7502233
def tokens(s): return re.findall(r"\(|\)|[A-Za-z0-9.+\-]+", s.replace("/", " OR "))
def ok(ts, allow):
    pos = 0
    def atom():
        nonlocal pos
        if ts[pos] == "(":
            pos += 1; v = expr(); pos += 1; return v
        lid = ts[pos]; pos += 1
        if pos < len(ts) and ts[pos] == "WITH":
            exc = ts[pos + 1]; pos += 2; return f"{lid} WITH {exc}" in allow
        return lid in allow
    def conj():
        nonlocal pos
        v = atom()
        while pos < len(ts) and ts[pos] == "AND": pos += 1; v = atom() and v
        return v
    def expr():
        nonlocal pos
        v = conj()
        while pos < len(ts) and ts[pos] == "OR": pos += 1; v = conj() or v
        return v
    return expr()
m = json.load(open(sys.argv[1]))
bad = sorted({(p["name"], p["version"], p.get("license")) for p in m["packages"]
              if p.get("source") and not (p.get("license") and ok(tokens(p["license"]), CANON))})
print(len(bad), "not satisfied"); [print(*b) for b in bad]
```

---

## 6. F1.11: avisos de licença nos artefatos distribuídos (registrada em 2026-11-16, Execução 03)

**Status:** ⬜ aberta. **Bloqueia** qualquer release, bundle web publicado, pacote de loja ou APK. **Não** bloqueia o
gate local, o desenvolvimento nem os testes. Nada foi alterado no `NOTICE` nem no empacotamento nesta execução.

### O que cada artefato leva hoje (scripts lidos, não executados)
Todos levam `README.md`, `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE` e as licenças das fontes (Inter e craft-fonts),
via `copy_docs` em `packaging/env.sh:51-58` ou o equivalente no Windows. **Nenhum** leva um conjunto de avisos das
dependências Rust.

| Artefato | Script | Avisos de terceiros que entram no binário (`cargo tree -e normal --target …`) |
|---|---|---|
| macOS `.app` / `.dmg` / `.zip` | `packaging/macos/package.sh` (`:130`, avisos dentro do bundle) | IJG (`jpeg-encoder`), Unicode-3.0 (ICU4X), CDLA-Permissive-2.0 (`webpki-roots`), Zlib, MIT/BSD/Apache |
| Windows MSI + portátil | `packaging/windows/package.ps1:120-162`, `lightcraft.wxs:174-177` | as mesmas + BSL-1.0 (`clipboard-win`, `error-code`; aviso não exigido no binário) |
| Web (bundle `.zip` / site) | `packaging/web/package.sh:53` | IJG, Unicode-3.0, Zlib, MIT/BSD/Apache (sem `webpki-roots`) |
| Linux `.deb` / `.rpm` / `.tar.gz` | `packaging/linux/package.sh` | como o macOS [H: não medido para o target Linux nesta execução] |
| Flatpak | `packaging/linux/flatpak/ai.storyteller.lightcraft.yml:65` (só `NOTICE`); `cargo-sources.json` baixa os crates (inclusive o `colored`, MPL-2.0, só dev) no build | como Linux; ver a nota do MPL |
| FreeBSD `.tar.gz` | `packaging/freebsd/package.sh` | como Linux [H] |
| Android (futuro, ADR-0003) | não existe | Herdará os avisos do web ou do nativo; tem que nascer já com eles |

### Escopo da tarefa
1. O `NOTICE` (ou um `THIRD-PARTY-NOTICES` distribuído ao lado dele) deve ter:
   - a frase **"This software is based in part on the work of the Independent JPEG Group."** (IJG, condição 2);
   - o aviso de copyright e de permissão do **Unicode-3.0** (ICU4X);
   - o texto da **CDLA-Permissive-2.0** (dados de `webpki-roots`) nos artefatos que o embutem;
   - os avisos das demais dependências **efetivamente distribuídas** por artefato (MIT, BSD-2/3, Apache-2.0 com os
     `NOTICE` das deps, ISC, Zlib), a partir do `cargo tree -e normal` de cada target.
2. Preferência por **geração automática** (por exemplo `cargo about`, como o Craft Anything faz com o `about.toml`),
   para que o arquivo acompanhe o `Cargo.lock`. A licença e a versão da ferramenta precisam ser verificadas antes de
   instalar (instalação precisa de autorização).
3. Mudança nos scripts de empacotamento para copiar o arquivo em cada artefato da tabela.
4. Uma verificação (teste ou `xtask`) que falha se um artefato sair sem o arquivo ou se o arquivo não cobrir o
   `Cargo.lock` atual. Mudar a CI segue o ADR-0004.
5. Levar ao upstream (o problema é de lá; precisa de autorização): a RFC-0027 afirma que o `NOTICE` já carrega essas
   obrigações, e no LightCraft isso não é verdade.

### Critérios de aceite
- Cada artefato da tabela tem o arquivo, conferido por listagem do pacote gerado.
- O arquivo menciona o IJG com a frase exata, o Unicode-3.0 e a CDLA-Permissive-2.0 (onde se aplica), e cobre 100%
  dos pacotes de `cargo tree -e normal` do target.
- A licença da ferramenta de geração está na allowlist canônica.
- Revisão humana do texto por quem responde juridicamente pela distribuição.
