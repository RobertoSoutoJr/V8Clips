# PROGRESSO — V8 Clips

> Arquivo de rastreamento do estado do desenvolvimento entre sessões.
> **Atualização:** a cada etapa significativa concluída.
> **Plano mestre:** `C:\.Workspace Geral\PLANO_DESENVOLVIMENTO_V8CLIPS.md`

---

## Estado atual

**Dia em andamento:** Day 0 — Pré-requisitos
**Última atualização:** 2026-04-10
**Próxima ação:** Iniciar Day 1 após aprovação do usuário

---

## Day 0 — Pré-requisitos ✅

- [x] Verificar ferramentas instaladas
- [x] Instalar **pnpm 10.33.0** (via npm global)
- [x] Instalar **Rust 1.94.1** (rustup via winget, target `x86_64-pc-windows-msvc`)
- [x] Baixar binários para `tools/`:
  - [x] `yt-dlp.exe` 2026.03.17 (18MB)
  - [x] `ffmpeg.exe` 8.1 essentials (97MB)
  - [x] `ffprobe.exe` 8.1 essentials (97MB)
- [x] Criar repo GitHub público `RobertoSoutoJr/V8Clips` (MIT)
- [x] Criar `LICENSE` (MIT)
- [x] Criar `.gitignore`
- [x] Criar `README.md`
- [x] Criar `PROGRESSO.md` (este arquivo)
- [ ] `git init` + primeiro commit + push

### Ambiente confirmado

| Ferramenta | Versão |
|---|---|
| Node.js | 20.14.0 |
| pnpm | 10.33.0 |
| Rust (rustc) | 1.94.1 |
| Cargo | 1.94.1 |
| MSVC target | x86_64-pc-windows-msvc |
| VS 2022 C++ | 14.44 Community |
| Python | 3.12.3 |
| Git | 2.49.0 |
| WebView2 | 146.0.3856.109 |

---

## Day 1 — Setup + Layout base ⏳

- [ ] `pnpm-workspace.yaml` + estrutura monorepo
- [ ] `pnpm create tauri-app` (Next.js + TS template)
- [ ] Configurar Tailwind 4 + shadcn (New York, Cyan)
- [ ] Importar paleta Cyan Neon no `globals.css`
- [ ] Layout: Sidebar + TopBar + área de conteúdo
- [ ] Rotas vazias: `/`, `/achar`, `/original`, `/historico`, `/config`
- [ ] Gerar logo SVG (V8 estilizado, glow cyan)
- [ ] Componentes base: Button, Input, Select, Card, Toast (Sonner)
- [ ] Animações de entrada (Framer Motion)

---

## Day 2 — Download completo (com trim integrado) ⏳

- [ ] Tauri command `get_video_info(url)` → título, thumbnail, duração, resoluções
- [ ] Tauri command `download_video(url, quality, format, output_dir, trim_start?, trim_end?)`
- [ ] Wrapper Rust yt-dlp
- [ ] Trim via `--download-sections` / fallback ffmpeg
- [ ] UI completa da tela Download
- [ ] Toggle "Cortar trecho" + inputs HH:MM:SS
- [ ] Progress bar em tempo real
- [ ] Persistência da última pasta

---

## Day 3 — Polish + Configurações + setup sidecar ⏳

- [ ] Polish UX geral
- [ ] Tela Configurações com API key criptografada
- [ ] Setup `packages/whisper-sidecar/`
- [ ] Smoke test sidecar.py standalone

---

## Day 4 — Whisper sidecar + Achar Momento ⏳

- [ ] PyInstaller build → `whisper-sidecar.exe`
- [ ] Tauri command `transcribe_audio(audio_path)`
- [ ] Cliente Claude API em Rust (`reqwest`)
- [ ] Tauri command `find_moment(url, query, margin)`
- [ ] UI tela Achar com lista de resultados

---

## Day 5 — Achar Original + Polish final ⏳

- [ ] Tauri command `find_original(clip_url, episode_url, margin, quality)`
- [ ] Wrapper yt-dlp para `.vtt`
- [ ] `compress_vtt()` em Rust
- [ ] Cache de .vtt e títulos (TTL 7d)
- [ ] Pipeline 13 etapas com eventos
- [ ] UI tela Achar Original
- [ ] Tela Histórico

---

## Day 6 — Build + Release ⏳

- [ ] Ícone .ico
- [ ] `tauri build` → MSI installer
- [ ] Testar instalação limpa
- [ ] Release v1.0.0 no GitHub
- [ ] README com screenshots

---

## Notas e decisões tomadas durante o dev

_(Atualizar conforme aparecem)_

- **Python 3.12 em vez de 3.11** — funciona com `openai-whisper`, sem motivo pra downgrade
- **Binários em `tools/` (gitignored)** — ffmpeg tem 97MB, não entra em git. Script de download será criado no Day 1
