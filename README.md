# memorIA

**A obra termina. O conhecimento fica.**

A memorIA é uma plataforma para construtoras pequenas e médias. Ela guarda o que cada obra ensinou e usa esse histórico na próxima. O diferencial é a evolução por níveis: inspirada no MPS.BR, a construtora sobe de nível de gestão, um degrau de cada vez.

Projeto da disciplina Ideação e Criatividade, do SENAI CIMATEC, com a prof.ª Talita de Oliveira Costa Silva.
Ideia, pesquisa, produto e apresentação: Matheus Ryan.

**[Ver a apresentação online](https://memoria-pitch-theta.vercel.app)** (setas para avançar, `F` para tela cheia)

**[Assistir ao vídeo pitch no YouTube](https://youtu.be/mRCgM5X816I)** (1min30, com narração)

## O que tem aqui

| Arquivo | O que é |
|---|---|
| [`pitch/index.html`](pitch/index.html) | Apresentação, com 21 slides animados |
| [`pitch/video-pitch/renders/pitch-memoria-narrado.mp4`](pitch/video-pitch/renders/pitch-memoria-narrado.mp4) | Vídeo pitch final, com narração (1min30) |
| [`pitch/roteiro-narracao-elevenlabs.md`](pitch/roteiro-narracao-elevenlabs.md) | Roteiro da narração |
| [`pitch/video-pitch/`](pitch/video-pitch) | Código do vídeo, feito em HyperFrames |
| [`canvas-problema.html`](canvas-problema.html) | Canvas do problema |
| [`proposta-de-valor.html`](proposta-de-valor.html) | Canvas da proposta de valor |
| [`solucao-plataforma.md`](solucao-plataforma.md) | Descrição da solução |
| [`pesquisa-mpsbr.md`](pesquisa-mpsbr.md) | Pesquisa sobre o MPS.BR e as fontes |

## Ver a apresentação no seu computador

Com o Python instalado, rode na raiz do projeto:

```
python -m http.server 8765 -d pitch
```

Depois abra http://localhost:8765. Use as setas do teclado para avançar e voltar, e `F` para tela cheia.

## Gerar o vídeo

Com o Node.js instalado:

```
cd pitch/video-pitch
npm run render
```

## Créditos e uso de IA

- Apresentação, vídeo e textos feitos com apoio de inteligência artificial (Claude).
- Narração gerada no [ElevenLabs](https://elevenlabs.io), plano gratuito, para uso não comercial.
- A memorIA se inspira no MPS.BR, da Softex, mas não é certificada por ele nem equivalente.
- O logotipo do SENAI CIMATEC pertence à instituição.
