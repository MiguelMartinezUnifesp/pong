# Roteiro de narração do vídeo

Leia com ritmo natural, sem correr. Faça uma pausa curta entre cada frase.

> Olá! Este é o Pong, um jogo para dois jogadores desenvolvido em Python com Qt e Programação Orientada a Objetos.
>
> Na tela, cada jogador controla uma raquete vertical. O jogador um usa as teclas W e S. O jogador dois usa as setas para cima e para baixo.
>
> Ao clicar em Iniciar Jogo, a bola começa a se mover. Ela rebate nas bordas superior e inferior e muda de direção quando toca uma raquete.
>
> Quando a bola ultrapassa uma raquete, o adversário marca um ponto e a bola retorna ao centro da quadra. O primeiro jogador a alcançar cinco pontos vence.
>
> O botão Pausar Jogo interrompe a partida, e o botão Reiniciar Jogo zera o placar e reposiciona todos os elementos.
>
> A movimentação e a pontuação são processadas em uma thread separada. Sinais Qt enviam os estados para a interface sem congelar a janela.
>
> Nesta demonstração, o Jogador 1 vence por cinco a três.

## Gravação rápida no Linux

1. Feche outros aplicativos que estejam usando o microfone.
2. Fique a aproximadamente um palmo do microfone.
3. Grave em um ambiente silencioso, sem música ou ventilador próximo.
4. Execute o comando abaixo:

```bash
pw-record --rate 44100 --channels 1 --format s16 ~/Videos/narracao_pong.wav
```

5. Leia o roteiro inteiro.
6. Pressione `Ctrl+C` para encerrar a gravação.

## Preparar o áudio

```bash
ffmpeg -y -i ~/Videos/narracao_pong.wav \
  -af "highpass=f=70,lowpass=f=12000,loudnorm=I=-16:TP=-1.5:LRA=7" \
  -ar 24000 -ac 1 ~/Videos/narracao_pong_pronta.wav
```

## Colocar a voz no vídeo

```bash
ffmpeg -y \
  -i docs/video-demonstrativo.mp4 \
  -i ~/Videos/narracao_pong_pronta.wav \
  -map 0:v:0 -map 1:a:0 \
  -c:v copy -c:a aac -b:a 160k -shortest \
  ~/Videos/pong-com-minha-voz.mp4
```

O arquivo final ficará em `~/Videos/pong-com-minha-voz.mp4` e a gravação original permanecerá em `~/Videos/narracao_pong.wav`.
