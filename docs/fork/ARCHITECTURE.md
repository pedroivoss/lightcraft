# Arquitetura do ponto de vista do fork

A arquitetura do código é a do upstream, documentada em [docs/architecture.md](../architecture.md) e imposta por
`cargo xtask layers`. Este arquivo não repete esse documento. Ele registra o que o fork precisa saber para evoluir
o projeto como editor fotográfico profissional em **macOS, Windows e Samsung Galaxy Tab S10 FE**.

## Camadas (resumo)

```
L0  geom, color, raster, tiff, fetch, sysmem*, wincolor*      (*únicos com unsafe)
L1  raw, codecs, meta, develop, denoise(-core), faces, scenes, heif
L2  pipeline            ← referência de CPU (o "oráculo") do processamento
L3  catalog, gpu, preview, merge, segment
L4  engine              ← sessão, comandos, histórico, jobs de render/export
L5  ui-egui, mcp        ← únicas camadas que podem depender de egui/eframe/winit/rfd
L6  apps/lightcraft (desktop), apps/lightcraft-cli, apps/lightcraft-web (WASM), xtask, testkit
```

Princípios que todo trabalho novo segue:

- **Tudo é um comando** (`crates/engine`). UI, CLI, canal de controle e MCP despacham pelo id do comando.
- **Edição não destrutiva:** `develop::Settings` por foto, em coordenadas normalizadas (independe da resolução).
- **CPU é a referência:** `pipeline` define o resultado. `gpu` (wgpu) é um gêmeo que precisa bater com ela.
- **Tarefas longas aparecem na pilha de atividades** (`docs/background-tasks.md`).

## Onde entra cada recurso futuro (sem implementar agora)

| Recurso futuro | Onde vive | Restrições |
|---|---|---|
| Motor de edição (novos ajustes) | `develop` (modelo + specs de controle), `pipeline` (CPU), `gpu` (twin) | Cada slider é uma spec de controle; preview = export |
| LUTs | `develop` + `pipeline`; leitura de `.cube`/HALD em `codecs` | Sem LUTs, perfis ou presets da Adobe (regra de assets); LUTs de exemplo só originais ou CC0 |
| IA (máscaras, denoise, remoção) | `segment`, `denoise`, `inpaint`, `faces`; download por `fetch` | Pesos com licença da allowlist, nunca commitados (`*.safetensors` no `.gitignore`) |

## Plataformas-alvo

| Plataforma | Estado hoje no upstream | Como roda | Pendências para o fork |
|---|---|---|---|
| macOS (Apple Silicon) | App desktop principal; gate do alpha verificado em macOS | `apps/lightcraft` (eframe + wgpu/Metal) | CI do upstream não roda testes em macOS: o gate local é a verificação |
| Windows | Compila; `wincolor` lê o perfil do monitor; DX12/Vulkan | `apps/lightcraft` | Sem máquina Windows nesta configuração: precisa de máquina ou CI (ADR-0004) |
| Galaxy Tab S10 FE (Android) | **Sem build Android.** Existe o app web | Hoje: `apps/lightcraft-web` no Chrome (WASM + WebGL2) | Decisão em aberto: ADR-0003. Caneta: força parcial, sem inclinação (`docs/hardware-parity.md`) |

## Ambiente de desenvolvimento de referência

Registrado na Fase 0 (veja [CURRENT_STATE.md](CURRENT_STATE.md) para o estado atual):

- macOS 26.6.2, Apple Silicon (aarch64), 8 CPUs, 16 GB de RAM.
- Rust 1.99.1 stable (o workspace exige `rust-version = 1.95`, edição 2024). Sem `rust-toolchain.toml` no repo.
- `egui`/`eframe` 0.37 a partir do fork `storytold/egui` (patch fixado por `rev` no `Cargo.toml`), `wgpu` 30.
- Consulta de documentação: Context7 tem `/emilk/egui` (versões 0.36/0.37) e `/websites/rs_egui`.
