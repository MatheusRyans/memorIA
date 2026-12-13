# Plataforma de aprendizado e maturidade para construtoras PME (rascunho v1)

Nome de trabalho: **a definir** (sugestões: Obra que Aprende, Memória de Obra, Maturar).

Legenda: **[dado]** vem de fonte do canvas (ver `canvas-problema.html`, fontes 1 a 6). **[hipótese]** é ideia do grupo, ainda sem validação. **[ilustrativo]** é exemplo inventado para explicar, não é dado real.

---

## 1. Descrição completa do produto

### Em uma frase
Um sistema que transforma cada obra concluída em conhecimento para a próxima e mostra à construtora, em níveis claros, quão madura é a sua gestão e o que fazer para subir de nível.

### Problema que resolve
- O conhecimento de cada obra se perde em planilhas, WhatsApp, e-mails e na cabeça das pessoas **[hipótese a validar em entrevista; o contexto geral de falta de processos está nas fontes 1, 4 e 6]**.
- PMEs planejam pouco: só 31% dizem que praticamente todos os projetos começam com detalhamento bem definido **[dado, fonte 1, p. 25]**.
- Há correlação entre maturidade de planejamento e previsibilidade de custos **[dado, fonte 1, p. 25]**.
- Muitas pequenas empresas admitem problema de custo mas não o ligam a falhas de planejamento **[dado, fonte 1, p. 31]**. Por isso o produto precisa **mostrar** o problema, não só pedir que o usuário o procure.
- Só 30% têm indicadores e metas em todas as equipes com reuniões de acompanhamento **[dado, fonte 4, p. 13]**.
- Tecnologia sem gestão madura decepciona: 51% estão pouco ou muito insatisfeitos com o retorno **[dado, fonte 4, p. 11]**.

### Público-alvo
- **Cliente que paga:** dono ou diretor de construtora de pequeno e médio porte (a pesquisa CBIC usa pequena abaixo de R$ 25 milhões e média de R$ 25 a 99 milhões de faturamento anual, fonte 1, p. 10).
- **Usuários:** engenheiro de obra, orçamentista/planejador, financeiro, mestre de obras.
- **Primeiro nicho sugerido:** obras residenciais e comerciais de pequeno porte, onde há muitas obras parecidas (condição para o histórico servir de comparação) **[hipótese]**.

### Diferenciais
1. **Aprende com o histórico da própria empresa**, não com médias genéricas.
2. **Modelo de maturidade em níveis**, com plano de evolução. Ninguém precisa entender de gestão para saber o próximo passo.
3. **Entrada de dados sem atrito**: importa planilhas e conversas de WhatsApp e pede poucos campos. Justificativa: na adoção de tecnologia (BIM), 83% das barreiras são pessoas e só 10% são custo de software **[dado, fonte 1, p. 44]**.
4. **Feito para PME**: preço, implantação e linguagem simples.

### Benefícios
Orçamentos mais realistas, menos retrabalho e desperdício, decisões mais cedo, memória que não sai da empresa quando um engenheiro sai.

### Como gera valor financeiro
- Reduz o estouro de orçamento. Referência: estouro médio de 6,52% no orçamento e 21,26% no prazo em 100 construtoras brasileiras **[dado, fonte 3; porte não informado]**.
- Reduz desperdício de material. Referência: 10% a 30% dos materiais comprados para uma obra são descartados **[dado secundário, fonte 2]**.
- **Conta para validar [ilustrativo]:** numa construtora que executa R$ 10 milhões em obras por ano, cada 1 ponto percentual de custo evitado vale R$ 100 mil por ano.

---

## 2. Os sete módulos

### Módulo 1. Planejamento inteligente de obras
**Cadastro:** obras anteriores, orçamento previsto e custo real, cronograma previsto e real, produtividade por equipe, consumo de materiais, fornecedores.
**Ao criar uma obra nova**, o sistema:
- Procura obras parecidas (tipo, área, padrão, região, época).
- Sugere uma faixa de orçamento e de prazo, mostrando de quais obras veio.
- Lista riscos que aconteceram em obras parecidas.
- Mostra desvios históricos por etapa.

Exemplos de mensagens **[ilustrativo, números inventados]**: "Nas 6 obras residenciais de até 500 m² da empresa, o concreto custou em média 18% acima do orçado." "Em obras parecidas, a entrega de esquadrias atrasou em média 23 dias."

**Regra de ouro:** sempre mostrar de quantas obras a sugestão vem. Com 3 obras, a mensagem diz "baseado em 3 obras, pouca confiança".

### Módulo 2. Maturidade organizacional

**Inspiração:** o MPS.BR e o CMMI, que são modelos de maturidade de processos de software. Para a construção, o modelo equivalente conhecido é o PBQP-H/SiAC, de qualidade na construção habitacional **[verificar a estrutura atual dos níveis do SiAC antes de comparar]**. A nossa proposta é um modelo próprio, mais leve, feito para PME e apoiado em dados.

| Nível | Nome | Como a empresa se parece | Critérios para subir |
|---|---|---|---|
| 1 | Inicial | Sem padrão, depende de pessoas, controle em planilhas soltas | Cadastrar as obras e ter orçamento e custo real de cada uma |
| 2 | Gerenciado | Processos básicos definidos, indicadores básicos acompanhados | Cronograma e orçamento por obra; comparação mensal previsto x realizado em todas as obras |
| 3 | Padronizado | Histórico reutilizado, processos documentados | Orçamento de obra nova usa o histórico; lições aprendidas registradas ao fim de toda obra |
| 4 | Medido | Decisões orientadas por dados, metas por equipe | Metas e indicadores em todas as áreas; causas dos desvios analisadas |
| 5 | Otimizado | Previsões e aprendizado contínuo | Previsões validadas contra o realizado; melhorias testadas e medidas |

**Como funciona o diagnóstico:** questionário curto de entrada (10 a 15 minutos) mais medição automática a partir dos dados que a empresa vai lançando. O resultado é uma nota por área (planejamento, orçamento, suprimentos, controle, pessoas) e as 3 ações com maior ganho.
**Comparação com o mercado:** só depois de haver dados agregados e anonimizados de vários clientes. A pesquisa CBIC pode servir de referência inicial **[fonte 1]**.

### Módulo 3. Inteligência de custos
Perguntas que o sistema responde, com a fonte de cada resposta:
- Por que esta obra está mais cara? (decomposição do desvio por etapa, insumo, fornecedor e preço x quantidade)
- Qual atividade gera mais custo extra?
- Em qual etapa há mais desperdício?
- Quais fornecedores têm mais desvio de preço ou prazo?
- Quais equipes têm melhor produtividade?
- Que padrões se repetem nas obras com prejuízo?

**Indicadores:** desvio de custo (%), custo por m², curva S prevista x realizada, produtividade (horas por unidade de serviço), índice de perda de material, % de compras emergenciais, prazo médio de entrega por fornecedor.

### Módulo 4. Lições aprendidas
Ao fechar a obra, um formulário guiado de 10 minutos registra: problema, etapa, causa raiz (lista fixa, para permitir análise), solução, impacto financeiro e de prazo, recomendação. As lições aparecem automaticamente como alertas quando uma obra nova tem características parecidas.
**Cuidado de adoção:** se ninguém preencher, o sistema não aprende. Por isso o preenchimento é curto, pode ser por áudio ou texto livre, e o sistema sugere o preenchimento a partir dos dados da obra **[hipótese]**.

### Módulo 5. Gestão de desperdícios
Detecta: perda de material, retrabalho, atraso, ociosidade de equipe, compra emergencial, desvio de orçamento. Para cada ocorrência calcula o impacto em reais, aponta causa provável (com nível de confiança) e sugere ação. Inspirado no Lean Construction (classificação de perdas). A classificação de perdas usada na ferramenta deve vir de bibliografia (a buscar).

### Módulo 6. Analytics e IA
Ver a seção 5, "Aplicações de IA", e a limitação de dados no item 5 de "Riscos".

### Módulo 7. Dashboards
| Perfil | O que vê |
|---|---|
| Diretoria | Lucro e margem por obra, ROI, obras de maior risco, evolução do nível de maturidade |
| Gerente de obras | Cronograma, custos, produtividade, alertas da semana |
| Financeiro | Fluxo de caixa, previsto x realizado, compras a pagar |
| Engenharia | Execução por serviço, retrabalho, consumo de materiais |

---

## 3. Proposta de valor

> Para donos de construtoras de pequeno e médio porte que perdem dinheiro repetindo os mesmos erros de obra em obra, a plataforma é o sistema que transforma o histórico da empresa em orçamento mais realista e em um plano claro de evolução de gestão. Diferente de ERPs e softwares de planejamento, não só registra as obras: aprende com elas.

---

## 4. Diferencial estratégico frente a outras soluções

**Aviso:** a tabela abaixo descreve o foco principal de cada produto a partir de conhecimento geral. Antes de apresentar, o grupo deve conferir nos sites e demos atuais, porque esses produtos têm módulos de análise e mudam rápido.

| Solução | Foco principal (a conferir) | Onde a nossa proposta é diferente |
|---|---|---|
| Sienge | ERP e gestão de obras para construtoras | Nosso foco é o ciclo de aprendizado e a maturidade, com entrada de dados leve |
| Mega, TOTVS Construção | ERPs/gestão do setor | Idem; podem ser fonte de dados que nós importamos |
| SAP, Oracle | Gestão corporativa para grandes empresas | Custo e complexidade fora do alcance de PME |
| Oracle Primavera | Planejamento e controle de cronograma de grandes projetos | Não cobre aprendizado organizacional de PME |
| Autodesk Construction Cloud | Colaboração em projeto, BIM e campo | Exige BIM, que ainda é restrito a empresas grandes (BIM só em 38% da amostra CBIC; ver fonte 1, p. 42) |

**Posicionamento seguro:** não competir como "mais um ERP". Posicionar como **camada de inteligência e maturidade que roda sobre as planilhas e sistemas que a empresa já usa**. Isso reduz o custo de entrada e evita briga direta com os ERPs; a longo prazo, é possível integrar com eles.

---

## 5. Aplicações de IA e machine learning

Princípio: **comece com regras e estatística simples, use ML quando houver dados suficientes.**

| Caso de uso | Como funciona | Quando é viável |
|---|---|---|
| Obras parecidas (similaridade) | Compara características da obra nova com as antigas | Desde ~5 obras da empresa |
| Estimativa de custo | Regressão sobre custo por m² e por serviço, ajustada por índice de preços | Dezenas de obras ou dados agregados entre clientes |
| Risco de estouro | Classificação com variáveis de obra e fornecedor | Dezenas de obras |
| Previsão de atraso | Sobre a curva S real da obra em andamento | Com medição semanal |
| Recomendação de fornecedor | Ranking por histórico de preço e prazo | Com histórico de compras |
| Detecção de desperdício | Detecta consumo de material acima do padrão do serviço | Com apropriação de material |
| IA generativa: ler dados bagunçados | Extrai custos e fatos de planilhas, PDFs e conversas | Pronto agora; é o que dá o diferencial de baixo atrito |
| IA generativa: resumos e perguntas | "Por que a obra X estourou?" em linguagem natural, citando os dados | Pronto agora |
| IA generativa: lições aprendidas | Transforma áudio ou texto livre em registro estruturado | Pronto agora |

**Exemplos práticos [ilustrativos]:**
- "A obra do Edifício Alfa está com 14% de desvio na etapa de estrutura. Em 4 de 5 obras parecidas, o desvio dessa etapa passou de 10% e vinha de preço de aço."
- "O fornecedor B atrasou em 7 das últimas 9 entregas. O fornecedor C teve prazo médio 6 dias menor."

---

## 6. MVP para o hackathon (escopo mínimo que demonstra a tese)

**Objetivo da demo:** mostrar em 3 minutos o ciclo "obras antigas viram alerta numa obra nova" e "a empresa vê seu nível de maturidade".

**Entra:**
1. Importar uma planilha de obras antigas (orçamento previsto e custo real por etapa).
2. Diagnóstico de maturidade em formulário curto, com nota por área e nível 1 a 5.
3. Cadastrar uma obra nova e receber: obras parecidas, faixa de custo por etapa, 3 riscos históricos.
4. Tela de "por que estourou" numa obra com dados de exemplo.
5. Registro de lição aprendida por texto livre, estruturado por IA generativa.

**Fica de fora:** ERP, financeiro completo, BIM, app de campo, ML complexo.

**Dados para a demo:** 8 a 12 obras de exemplo **claramente marcadas como fictícias**, ou, melhor, dados reais anonimizados cedidos por uma construtora conhecida. Evite apresentar números inventados como se fossem reais.

**Como medir sucesso na demo:** o júri entende em 30 segundos qual dinheiro a empresa evita perder.

---

## 7. Funcionalidades prioritárias (MoSCoW)

- **Deve ter:** importação de planilha, histórico de obras, diagnóstico de maturidade, sugestão de custo por obras parecidas, lições aprendidas.
- **Deveria ter:** dashboard do dono, alerta de desvio durante a obra, ranking de fornecedores.
- **Poderia ter:** previsão de atraso, importação de WhatsApp, app do mestre de obras.
- **Fica para depois:** integração com ERPs, BIM, benchmark entre clientes, fluxo de caixa completo.

---

## 8. Roadmap de 12 meses (hipótese)

| Período | Foco | Resultado esperado |
|---|---|---|
| Meses 1 a 2 | Entrevistas (15 a 20 donos/engenheiros de PME), protótipo clicável, definir o modelo de maturidade | Problema e disposição a pagar validados |
| Meses 3 a 4 | MVP funcional com 2 a 3 construtoras-piloto | Primeiros dados reais; primeiro caso de economia medida |
| Meses 5 a 6 | Módulos de custos e desperdício; dashboards; importação melhorada | Piloto ampliado; primeiros clientes pagantes |
| Meses 7 a 9 | Alertas durante a obra, IA generativa para lições e perguntas | Retenção e uso semanal medidos |
| Meses 10 a 12 | Benchmark anônimo entre clientes, integrações com 1 ou 2 ERPs, parceria institucional (ex.: Sistema S, entidades do setor) | Base para escala. A CBIC aponta o Sistema S como canal de difusão de boas práticas (fonte 1, p. 65) |

---

## 9. Arquitetura de alto nível

```
Fontes de dados -> Ingestão -> Camada de dados -> Inteligência -> Aplicação
(Excel, ERP,     (importação,  (obras, custos,    (regras,        (web app,
 PDF, WhatsApp)   IA para       cronogramas,       estatística,    dashboards,
                  extrair e     materiais,         ML,             alertas,
                  limpar)       lições)            IA generativa)  API)
```

- **Multi-tenant**: cada construtora tem seus dados isolados; benchmark só com dados anonimizados e com consentimento.
- **Padronização**: catálogo de serviços e insumos, com mapeamento para tabelas de referência (por exemplo SINAPI) para tornar obras comparáveis.
- **Segurança e LGPD**: dados financeiros são sensíveis; criptografia, controle de acesso por perfil e trilha de auditoria.
- **Tecnologia sugerida** (a decidir com a equipe): aplicação web, banco relacional, armazenamento de arquivos, serviço de IA generativa via API.

---

## 10. Modelo de negócio SaaS (hipótese, a validar)

- **Receita:** assinatura mensal por empresa, com faixas por número de obras ativas ou faixa de faturamento.
- **Faixas sugeridas:** Essencial (diagnóstico + histórico), Profissional (+ custos, desperdício, alertas), Avançado (+ integrações, benchmark).
- **Extras:** implantação e importação assistida de dados antigos; consultoria de maturidade; relatórios para financiamento (a CBIC aponta que a falta de governança trava o crédito, fonte 5).
- **Canais:** entidades do setor e Sistema S, contadores e escritórios de engenharia, conteúdo e eventos.
- **Métricas:** número de obras cadastradas, uso semanal, economia medida por cliente, retenção, custo de aquisição.
- **Preços e metas de receita:** não definir sem entrevistas; não há dado no levantamento atual para estimar mercado.

---

## 11. Pitch de 2 minutos (modelo)

> Toda construtora pequena ou média já pagou caro para aprender uma lição de obra. E depois perde essa lição: ela fica numa planilha, num grupo de WhatsApp ou na cabeça de um engenheiro que um dia sai da empresa.
>
> A pesquisa da CBIC mostra que o problema é de maturidade: só 31% das empresas dizem que quase todos os projetos começam bem detalhados, e as pequenas admitem custo imprevisível mas nem sempre ligam isso a falhas de planejamento. Um estudo brasileiro recente mediu estouro médio de 6,5% no orçamento e de 21% no prazo.
>
> Nós criamos uma plataforma que transforma cada obra concluída em conhecimento para a próxima. Quando a empresa cria uma obra nova, o sistema mostra obras parecidas, onde elas estouraram e por quê. E ela vê em que nível de maturidade de gestão está e o que fazer para subir.
>
> Não somos mais um ERP. Funcionamos sobre as planilhas e sistemas que a empresa já usa, com entrada de dados leve, feita para quem não tem tempo nem equipe de TI.
>
> Cada ponto percentual de custo evitado vale, numa construtora de R$ 10 milhões por ano, R$ 100 mil. Cobramos uma fração disso por assinatura. [Inserir aqui o resultado do piloto, quando houver.]

---

## 12. Diferenciais competitivos (resumo)
1. Aprendizado com o histórico da própria empresa.
2. Modelo de maturidade com plano de evolução.
3. Entrada de dados sem atrito, apoiada por IA generativa.
4. Preço e implantação para PME.
5. A longo prazo: benchmark anônimo entre clientes (efeito de rede e base de dados proprietária).

---

## Riscos e pontos fracos (leia antes de apresentar)

1. **Pouca obra por empresa.** Uma PME pode ter poucas obras por ano; "centenas de obras" só existe agregando clientes. Sem dados agregados, a IA é fraca no início. Resposta: começar com regras, similaridade simples e importação de histórico; criar o benchmark entre clientes aos poucos.
2. **Obras não são iguais.** Comparar obras exige padronização de serviços e insumos. É trabalho de produto e a principal dificuldade técnica.
3. **Disciplina de preenchimento.** Lições aprendidas e apropriação de custo dependem de gente registrando. Se for pesado, ninguém usa. O mesmo princípio vale para PMEs com baixa capacitação (54% sem programa, fonte 1, p. 21).
4. **O cliente não sente o problema.** Pequenas empresas tendem a achar que vão bem (60% de sucesso total declarado nas pequenas, mas práticas de gestão menos adotadas; fonte 1, p. 34 e 63). A venda começa pelo diagnóstico e por uma dor concreta (custo), não pelo conceito de maturidade.
5. **Concorrentes grandes podem copiar.** A defesa está em dados acumulados, simplicidade e relação com o segmento PME.
6. **Evidência de impacto.** Nenhuma fonte levantada mede se subir de maturidade reduz custo em PMEs (só correlação na fonte 1). O piloto precisa medir isso.
7. **"MPS.BR da construção" é metáfora.** MPS.BR é um modelo de software. Use como inspiração e não afirme equivalência ou certificação oficial.

## Próximos passos sugeridos
1. Entrevistar 5 a 10 donos ou engenheiros de PME para validar: onde guardam dados, quanto estouram, o que pagariam.
2. Conseguir uma construtora parceira com dados reais anonimizados para a demo.
3. Definir o modelo de maturidade final (níveis e critérios) com apoio de bibliografia.
4. Atualizar o canvas do problema com a versão mais afiada da solução.
