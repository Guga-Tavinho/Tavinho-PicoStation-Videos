# Tavinho PicoStation Videos

Vídeos e capas de jogos de PS1 para o menu da custom firmware Tavinho PicoStation. No menu, a capa do jogo é trocada por um vídeo que toca quando o cursor para em cima dele; L2 e R2 alternam entre o vídeo e a capa.

- **2.581 vídeos** na pasta [`videos/`](videos), em MP4 (H.264, 320x240).
- **4.889 capas** na pasta [`capas/`](capas), em JPG (frente da caixa, 2D).
- Cada arquivo tem o **nome do jogo no padrão Redump**, por exemplo `Crash Bandicoot (USA).mp4` e `Crash Bandicoot (USA).jpg`. É o mesmo nome do `.cue` no cartão SD, para que o vídeo e a capa sejam achados sem configurar nada.

## Como usar no PicoStation

O PicoStation não toca MP4 direto. Antes, cada vídeo precisa ser convertido para o formato `.vid` da firmware: 128x96, 15 quadros por segundo, 256 cores por quadro. O conversor `video_to_vid.py` vem com a firmware e precisa do Python 3 e do ffmpeg.

```
python video_to_vid.py "Crash Bandicoot (USA).mp4" "Crash Bandicoot (USA).vid"
```

Opções do conversor:

| Opção | Padrão | O que faz |
|---|---|---|
| `--segundos` | 30 | Duração do vídeo |
| `--inicio` | 0 | Pula os primeiros segundos |
| `--fps` | 15 | Quadros por segundo |
| `--largura` / `--altura` | 128 / 96 | Tamanho do vídeo |
| `--ffmpeg` | (do PATH) | Caminho do `ffmpeg.exe` |

Depois coloque o `.vid` no cartão SD, na mesma pasta e com o mesmo nome do `.cue` do jogo:

```
SD:/
  Crash Bandicoot (USA)/
    Crash Bandicoot (USA).cue
    Crash Bandicoot (USA).bin
    Crash Bandicoot (USA).vid   <- vídeo no menu
    Crash Bandicoot (USA).cov   <- capa (usada quando não há .vid)
```

Se o jogo não tiver `.vid`, o menu mostra a capa `.cov`, como na firmware original.

As capas também precisam ser convertidas: cada `.jpg` vira um `.cov` de 128x128 com 256 cores. A ferramenta Multi Tools PicoStation faz isso sozinha ao escolher a imagem de um jogo ("Capa de imagem...").

O espaço no cartão depende da duração: cerca de 6,5 MB por jogo com 30 s e 3,3 MB com 15 s.

## Firmware

A custom firmware (código do firmware do Pico e do menu do PS1) será publicada em um repositório próprio.

## Aviso

Os vídeos mostram trechos de jogos cujos direitos pertencem às respectivas empresas. Eles estão aqui apenas para identificar os jogos no menu.
