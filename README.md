# V8 Clips

> **Professional desktop app for YouTube clip extraction with AI-powered moment search.**
> Built for content creators who need speed, precision, and a beautiful UI.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)

---

## Features (v1)

- **⬇️ Download** — Baixe vídeos do YouTube em qualquer resolução disponível, com opção de cortar trecho específico na mesma tela.
- **🎯 Achar Momento** — Cole a URL de um vídeo longo, descreva o momento em texto, e a IA localiza o timestamp exato.
- **🔍 Achar Original** — Cole a URL de um corte/shorts + URL do podcast original e descubra instantaneamente de que ponto do vídeo o corte foi feito.

## Stack

- **Frontend:** Next.js 15 + React 19 + TypeScript + Tailwind 4 + shadcn/ui + Framer Motion
- **Desktop shell:** Tauri 2 (Rust)
- **Transcrição:** Whisper via sidecar Python (PyInstaller)
- **IA:** Anthropic Claude API
- **Binários:** yt-dlp + ffmpeg

## Status

🚧 Em desenvolvimento ativo. Veja [`PROGRESSO.md`](./PROGRESSO.md) para o estado atual.

## License

[MIT](./LICENSE) © 2026 Roberto Souto Jr
