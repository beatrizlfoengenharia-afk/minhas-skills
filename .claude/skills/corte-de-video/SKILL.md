---
name: corte-de-video
description: Corte "limpo" de vídeo falado de quem usa a skill — tira pausas, tomadas repetidas, "ééé"/"hmm" e estalos, normaliza o volume para -14 LUFS e exporta uma prévia. Use quando mandarem um vídeo para editar, pedir "só o corte", "corta as pausas", "limpa o vídeo" ou citar originais/ e estilo/meu-estilo.md. Também agenda a publicação pelo HubPost quando pedirem. Sem legenda e sem efeito, a não ser que peçam.
---

# Corte de vídeo (meu estilo)

Fale em português simples. Nunca altere o arquivo original.

## Pastas do projeto

- `originais/NOME.mp4` — vídeo original (só leitura)
- `estilo/meu-estilo.md` — regras de estilo. **Leia antes de tudo.** Se algo ali contradizer este passo a passo, siga o que foi dito na mensagem; na dúvida, pergunte.
- `_tecnico/` — arquivos de trabalho (WAV, transcrição, lista de pausas, lista de cortes)
- `previas/NOME-corte.mp4` — resultado

`NOME` = nome do arquivo sem extensão. Se o nome não vier, pergunte.

## Ferramentas

- FFmpeg / ffprobe
- `whisper-cli` com o modelo `ggml-small.bin` (nesta máquina: `~/tools/whisper.cpp/models/ggml-small.bin`)
- Se algo faltar, avise e peça ok antes de instalar.

## Passo a passo

### 1. Transcrever (local)

```bash
mkdir -p _tecnico previas
ffmpeg -i originais/NOME.mp4 -vn -ac 1 -ar 16000 -c:a pcm_s16le _tecnico/NOME.wav
whisper-cli -m MODELO -f _tecnico/NOME.wav -l pt -ml 1 -sow -oj -ojf -of _tecnico/NOME
```

`-ml 1 -sow` dá o tempo de cada palavra. A transcrição fica em `_tecnico/NOME.json`.

### 2. Medir pausas

```bash
ffmpeg -i _tecnico/NOME.wav -af silencedetect=noise=-35dB:d=0.25 -f null - 2> _tecnico/NOME-pausas.txt
```

Ajuste `noise` se o ruído de fundo for alto (veja o nível com `astats`/`volumedetect`).

Regras:
- Toda pausa de **0,25 s ou mais** sai.
- Em cada emenda fica **0,12 s de respiro** (a pausa vira 0,12 s; ponto de corte no meio do silêncio).
- **Nunca cortar no meio de uma palavra**: confira cada ponto de corte contra os tempos de palavra do whisper e contra o silêncio medido; se cair dentro de uma palavra, empurre para fora dela.

### 3. Tomadas repetidas

Procure na transcrição frases recomeçadas/repetidas (mesmas palavras iniciais, frase interrompida e dita de novo). Fique com a **última tomada inteira**; tire as anteriores, cortando em pausas.

### 4. "ééé", "hmm", estalos

Tire os que estiverem **dentro de uma pausa** (entre frases): hesitações transcritas ("é", "éé", "hum", "hmm", "ãh") e ruídos curtos sem palavra (estalos de boca) no meio do silêncio. Não mexa em hesitações coladas na fala.

### 5. Mostrar a lista e ESPERAR o ok

Antes de cortar, mostre a lista em tempos simples e o total:

```
00:12 a 00:14 — pausa
00:31 a 00:38 — tomada repetida
01:05 a 01:06 — "ééé" na pausa
Duração: 03:20 → 02:41 (encurta 39 s)
```

Salve a lista também em `_tecnico/NOME-cortes.txt` (com tempos precisos em segundos). **Não corte nada antes do ok.**

### 6. Cortar, juntar, normalizar, exportar

- Monte os trechos que ficam e junte com `trim`/`atrim` + `concat` (reencode; corte preciso ao quadro, imagem e som sempre juntos).
- Vídeo: `libx264 -crf 18 -preset medium`, mesma resolução e fps do original. Áudio: `aac 192k`, mesma taxa de amostragem.
- Volume: `loudnorm` em **duas passadas** para **-14 LUFS** (`I=-14:TP=-1:LRA=11`).
- Saída: `previas/NOME-corte.mp4`.

### 7. Conferir antes de dizer que terminou

- Duração da **imagem** e do **som medidas separadamente** (decodificando cada fluxo, ex.: `ffmpeg -i X -map 0:v -f null -` e `-map 0:a`); diferença menor que 1 quadro.
- Som vai do começo ao fim (sem buraco nem silêncio artificial no início/fim).
- Rodar `silencedetect` com `d=0.25` no resultado: **nenhuma pausa acima de 0,25 s** pode sobrar. Se sobrar, corrija e confira de novo.
- Medir o volume final (`ebur128`) e confirmar ≈ -14 LUFS.
- Original intacto.

Só diga que terminou depois de conferir, mostrando os números.

## Depois do corte: agendar a publicação (HubPost)

Só quando pedirem para publicar ou agendar. O HubPost é um conector do claude.ai e precisa estar conectado na sessão.

1. Liste as contas conectadas no HubPost. Se a rede desejada não estiver lá ou estiver desconectada, mande ligar em https://hubpost.co/connections e liste de novo depois.
2. Envie o vídeo pronto (`previas/NOME-corte.mp4`) para a biblioteca do HubPost pela URL de upload. Se o envio desta máquina falhar, mostre o widget de upload para a pessoa subir o arquivo.
3. Escreva o texto do post e mostre: **conta, rede, texto, vídeo e dia/hora** (com fuso horário).
4. **Só crie ou agende o post depois do ok.** Post publicado não pode ser editado nem apagado.
5. Depois de agendar, confirme consultando o post e mostre o status.
