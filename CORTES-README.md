# Gerador de Cortes (NeonClipping) — guia em português

Este projeto é o **NeonClipping**, alternativa open-source e gratuita ao OpusClip, incluída na pasta `neonclipping/`.
Você cola um link (YouTube, Twitch, Kick ou um MP4 seu) e ele gera clipes verticais 9:16 com legendas queimadas, título e gancho (hook) para cada corte.

- Projeto original: https://github.com/iamajmeena/neonclipping (licença AGPL-3.0, mantida em `neonclipping/LICENSE`)
- Tudo roda no seu computador: sem conta, sem assinatura, sem upload.

## O que ele faz

1. Baixa só o áudio do vídeo (modo rápido) e pega a transcrição das próprias legendas do YouTube (ou usa Whisper local como fallback).
2. Ponta os melhores momentos: mudanças bruscas de volume, voz alterada (2–4 kHz) e frases de impacto.
3. Um LLM local (Ollama) avalia cada momento, escreve título e gancho, e ajusta início/fim em fronteiras de frase.
4. Baixa só os trechos escolhados e renderiza clipes 1080x1920 com legendas queimadas.

## Requisitos

- Python 3.10 a 3.13
- FFmpeg
- Windows, macOS ou Linux
- (Opcional, para os títulos/ganchos com IA local) [Ollama](https://ollama.com) rodando com um modelo pequeno, ex.: `ollama pull qwen2.5:1.5b`

## Instalação — Windows (mais fácil)

1. Baixe este repositório (Code → Download ZIP) e extraia.
2. Entre na pasta `neonclipping/` e execute `NeonClipping-Setup.bat` (instala e abre o app no navegador).

## Instalação — macOS / Linux

```bash
cd neonclipping
./install.sh
./run.sh
```

O app abre em `http://127.0.0.1:8000`.

## Como gerar cortes

1. Abra o app no navegador.
2. Cole o link do vídeo (ex.: link do YouTube) na caixa principal.
3. Ajuste **Min / Max** para o tamanho desejado dos cortes (ex.: 30–80 s).
4. Clique em **Make clips** e aguarde — os clipes aparecem um a um, com preview e botão de download do MP4.
5. Escolha o estilo de legenda, layout de facecam (para lives/gameplay) e baixe os cortes prontos para TikTok, Reels e Shorts.

## Próximos passos

- Para melhor seleção de momentos com IA, instale o Ollama e um modelo pequeno (o app detecta automaticamente).
- Suas avaliações (1–5 estrelas) nos resultados treinam o ranqueador local — nada sai do seu PC.
