# SPEC: pitch memorIA em animação 2D

GOAL:    a banca sente a dor do Roberto, entende que ela é do setor inteiro e vê a memorIA como a resposta natural; sai lembrando "a obra termina, o conhecimento fica".
OUTPUT:  HyperFrames, 1920 x 1080, 30 fps. Narração no ElevenLabs seguindo `../roteiro-narracao-elevenlabs.md`.
TIME:    90 s x 30 = 2700 frames. Atos: história 0–21 s, problema 21–44,5 s, solução 44,5–80 s, equipe 80–90 s.
LOOK:    chão cimento #EDEBE6 com granulação de concreto a 6%; tinta #16181D; acento amarelo de obra #FFC21A só no que importa no quadro (um número, o Memo, o degrau atual); laranja #F08A24 do colete; vermelho #D64532 só para estouro.
         Display: Outfit 700, 96–140 px, tracking -3%. Texto: Inter 400/700, mínimo 32 px.
         Meio: ilustração 2D vetorial com contorno #0E0F12 de 5 px (o mesmo traço do Memo); sombras chapadas de contato a 18%.
OBJECTS: Roberto (capacete branco com faixa amarela, colete laranja com faixa refletiva, bigode, pele morena); o Memo (capacete amarelo com rosto, igual aos slides); planilha de obra (Orçado x Real); celular com conversa de grupo; capacetes do setor (grade de 100); barras de orçamento e prazo; pilha de blocos e caçamba; tela da memorIA; escada de 5 níveis.
MOTION:  entrada: back.out(1.6) em 18 quadros para objetos, power3.out em 15 quadros para texto; troca de cena: empurrão de câmera 24 quadros power2.inOut; expressões passam por um "take" (cabeça achata 7% em 3 quadros, rosto novo, assenta); cabeça lidera, braços seguem 4–6 quadros depois.
SHOTS (versão 2, 13/12/2026, com o diferencial do MPS.BR):
  1  0–5 s       obra, Roberto, 6 obras por ano.
  2  5–11 s      planilha estoura, carimbo "+12% DE NOVO" (ilustrativo).
  3  11–16,5 s   "Carlos saiu do grupo".
  4  16,5–21 s   "Eu pago pra aprender a mesma lição toda obra."
  5  21–23,5 s   1 de 100 capacetes: "O Roberto não é exceção."
  6  23,5–29,5 s barras: orçamento +6,5%, prazo +21% (Costa et al. 2025).
  7  29,5–41,5 s escada do MPS.BR (G a A); Roberto não passa dos degraus G (31%) e F (30%).
  8  41,5–44,5 s "Experiência não falta. Falta memória."
  9  44,5–49 s   Memo, memorIA, "Inspirada no MPS.BR".
  10 49–55,5 s   tela "Nova obra" e alerta (ilustrativo).
  11 55,5–60 s   lição por áudio vira registro.
  12 60–71,5 s   Roberto sobe os 5 níveis da memorIA.
  13 71,5–75,5 s sem ERP caro, sem TI.
  14 75,5–80 s   R$ 300 mil/ano (estimativa).
  15 80–90 s     Matheus Ryan, SENAI CIMATEC, frase final.
BANNED:  fundo escuro vazio com elementos pequenos flutuando; brilho, neon, partículas decorativas; gradientes roxo/azul, cartões de vidro; tudo centralizado; tudo surgindo junto; texto se mexendo enquanto é lido; três cartões em linha; grade de KPIs; logo encostado no canto; rótulos "01/02".
QA:      quadros 0, 3, 10, 17, 23, 27, 33, 40, 45, 48, 52, 58, 64, 70, 74, 78, 84, 89.5.
