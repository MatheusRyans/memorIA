# MPS.BR como base da memorIA (pesquisa)

Pesquisado em 13/12/2026. Só entra aqui o que foi lido no documento original.

## O que é o MPS.BR
- Programa brasileiro de melhoria de processos, criado em dezembro de 2003 e coordenado pela Softex. Objetivo: aumentar a competitividade das organizações **pela melhoria de seus processos** (Guia Geral 2024, p. 3).
- Dá **especial atenção às micro, pequenas e médias empresas** (p. 4). Cerca de 70% das avaliações publicadas até 2012 eram de PMEs (iMPS 2012, prefácio).
- Tem 7 níveis, e cada um acumula o anterior (p. 10):

| Nível | Nome | O que começa a ser cobrado |
|---|---|---|
| G | Parcialmente Gerenciado | Gerência de Projetos, Engenharia de Requisitos, Capacitação |
| F | Gerenciado | Medição, Aquisição, Gerência de Processos, Gerência de Decisões, Verificação e Validação, entre outros |
| E | Parcialmente Definido | Evolui Capacitação e Gerência de Processos |
| D | Definido | Evolui os processos de projeto |
| C | Totalmente Definido | Evolui Medição e Aquisição |
| B | Gerenciado Quantitativamente | Gestão por números |
| A | Em Otimização | Melhoria contínua |

## O que acontece com quem não sobe de nível
O CMMI, modelo com o qual o MPS.BR é compatível (Guia Geral, p. 8), descreve a empresa no nível 1 (CMMI-DEV 1.2, p. 38):
- processos improvisados e caóticos;
- o sucesso depende do "heroísmo" das pessoas, não do processo;
- com frequência estoura o orçamento e não cumpre o prazo;
- abandona o processo na crise;
- **não consegue repetir os próprios sucessos.**

## O que ganha quem sobe (iMPS 2012, Softex e COPPE/UFRJ, 132 empresas de software)
- Quanto mais alto o nível, melhor o desempenho em produtividade, qualidade e precisão de estimativa (p. 34).
- Mais precisão de prazo: no pior caso, 0,70 nos níveis E a A, contra 0 em quem está começando (p. 22).
- Menos defeitos após a entrega: mediana de 0,17 por ponto de função nos níveis E a A, contra 0,51 em quem está começando (p. 23). Amostra pequena: 4 a 7 empresas por grupo.
- 95% se dizem total ou parcialmente satisfeitas com o modelo (p. 23).

## A ponte com a construção civil
As construtoras tropeçam no que o MPS.BR cobra já nos **dois primeiros degraus**:

| O MPS.BR cobra | Nível | O que os dados mostram na construção |
|---|---|---|
| Gerência de Projetos | G | Orçamento passa 6,5% e prazo 21,3% do planejado (Costa et al., 2025) |
| Engenharia de Requisitos (escopo claro) | G | Só 31% dizem que praticamente todos os projetos começam bem detalhados (CBIC, p. 25) |
| Capacitação | G | 54% não têm programa de capacitação (CBIC, p. 21) |
| Medição | F | Só 30% têm indicadores em todas as equipes (Falconi, p. 13) |
| Aquisição | F | Fornecedores e suprimentos estão entre os fatores ligados aos desvios (Costa et al., 2025) |
| Gerência de Processos | F | O que se aprende se perde no WhatsApp e nas planilhas [hipótese] |

Também a favor: a CBIC vê relação entre planejamento maduro e custo previsível (p. 25), e uma revisão de 2026 da UFPR mostra que os modelos de maturidade da construção convergem para a escala do CMM, a mesma família do MPS.BR (Sarolli et al., RECIMA21, v. 7, n. 11, DOI 10.47820/recima21.v7i11.9345; lido só o resumo).

## Cuidados (o que não dá para afirmar)
1. **O MPS.BR é para software, serviços de TI e gestão de pessoas.** Não existe avaliação oficial para construtoras. Diga "inspirado no MPS.BR", nunca "certificado" ou "nível G do MPS.BR". A marca é da Softex.
2. **A tabela acima é leitura nossa.** Ninguém avaliou construtoras pelo MPS.BR. Os ganhos medidos são de empresas de software; na construção são a nossa aposta.
3. **Pergunta provável da banca: "e o PBQP-H?"** Há um slide só para isso. Resposta curta: "O PBQP-H certifica o sistema de gestão da qualidade da construtora, nos níveis B e A, com auditoria todo ano. A memorIA não substitui isso: ela desenvolve a gestão no dia a dia, em degraus menores, usando o histórico da própria empresa." Que isso prepara a empresa para a certificação é hipótese nossa.
4. O deck usa **5 níveis próprios** (decisão de 13/12/2026), inspirados nos 7 do MPS.BR.

## Fontes
- Softex. [MPS.BR: Guia Geral MPS de Software, 2024](https://mpsbr.softex.br/download/guia-geral-mps-de-software2024/).
- Travassos, G. H.; Kalinowski, M. [iMPS 2012: evidências sobre o desempenho das empresas que adotaram o modelo MPS-SW desde 2008](https://www.inf.puc-rio.br/~kalinowski/publications/TravassosK12c.pdf). Softex. ISBN 978-85-99334-44-7.
- SEI. [CMMI para Desenvolvimento, versão 1.2, em português](https://wiki.tce.go.gov.br/lib/exe/fetch.php/acervo_digital:cmmi_dev_1_2.pdf).
- Governo federal. [Regimento Geral do SiAC, PBQP-H](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/habitacao/programa-brasileiro-de-qualidade-e-produtividade-do-habitat-pbqp/arquivos/Regimento_Geral_SiNAT_AnexoPortaria_5772021.pdf), Portarias 75 e 577 de 2021.
- CBIC, Falconi e Costa et al.: ver `canvas-problema.html`.
