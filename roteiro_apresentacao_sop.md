# Roteiro — Ciclo de S&OP (Programa de Estágio)

**Duração-alvo:** ~13 min de fala + perguntas
**Slides:** 17 visíveis (o slide 9, versão em texto do fluxo, está oculto e fica de fora)

> Formato: o que falar em cada slide, com o tempo sugerido. Os trechos em **negrito** são as frases que valem decorar; o resto pode ser dito com as suas palavras.

---

## 1. Capa — Ciclo de S&OP · ~20 s

Bom dia, pessoal. Eu sou o Victor, estagiário de Supply, e vou apresentar o meu projeto de estágio: **levar o ciclo de S&OP das planilhas para um app.**

Vou mostrar qual era o problema, como o app foi construído, o que já mudou na prática e o que falta.

---

## 2. Contexto — Problema a ser resolvido · ~1 min

O S&OP é o nosso planejamento mensal de vendas e operações. O problema é que ele dependia de dados espalhados: cada canal, cada operador logístico e cada área tinha a sua parte, e não existia uma base oficial.

Resultado: **a cada ciclo, a maior parte do tempo ia para juntar e conferir dado, e sobrava pouco tempo para analisar e decidir.**

Um exemplo concreto: no fechamento de estoque, eu precisava buscar o arquivo no e-mail, colar em outra planilha e confirmar com outras pessoas se estava certo. E isso se repetia em todas as etapas: fechamento, ocupação dos CDs, inputs, modelagens e o S&OE.

O impacto disso é que a informação chegava atrasada, os problemas apareciam depois do ciclo, e **as decisões acabavam sendo reativas em vez de preventivas.**

---

## 3. Objetivo do projeto · ~45 s

Então o objetivo foi um só: **trocar tempo de consolidação por tempo de análise.** Ter informação confiável mais cedo, para decidir antes.

O meio para isso é um app que junta o ciclo inteiro numa base única e lê os dados direto da fonte: inputs e cenários, ocupação dos CDs, modelagem de produção e operacional, e o S&OE.

Deixei aqui do lado alguns termos que vão aparecer: S&OE é o acompanhamento semanal; DDE são os dias de estoque, quantos dias o estoque cobre; e cada ciclo tem cenários, como Base, Agressiva e Consenso.

---

## 4. Como foi feito — Desenvolvimento · ~1 min

O app foi construído na plataforma interna de apps da Liv Up, desde julho. Como o problema era grande, eu quebrei em etapas, e **cada etapa passa pelos mesmos três passos:**

1. primeiro é só uma prévia, que só lê os dados;
2. depois eu confiro o resultado contra a planilha oficial;
3. **só quando bate** ela passa a gravar.

E em vez de copiar dado, o app lê direto das fontes: o BigQuery, as planilhas Google e os apps dos canais de venda.

A prova de que esse processo funciona está aqui: o motor da modelagem de produção refez um ciclo inteiro da planilha, 154 SKUs por 24 meses, e **deu 3.696 de 3.696 células iguais, sem nenhuma diferença.**

---

## 5. Linha do tempo — Etapas do projeto · ~1 min 15 s

Aqui está a ordem em que as etapas foram entrando:

- **Julho e agosto:** inputs e cenários, com as projeções dos canais num só lugar.
- **Setembro:** ocupação dos CDs, com a projeção de 24 meses por CD vindo direto do BigQuery.
- **Outubro:** fechamento de estoque, que era manual, fonte a fonte, e agora é lido direto das seis fontes.
- **Novembro e dezembro**, e esse está **em atraso**: os canais enviando a projeção pelo próprio app. O que falta é o dado projetado dos canais, e a meta é fechar em dezembro.
- E a **modelagem de produção**, que está em progresso: a lógica está pronta e estamos carregando os dados para o primeiro teste.

Uma coisa que quero destacar: **o projeto envolveu muita gente.** Supply, Logística, Dados, Tecnologia, Growth, Comercial, Varejo, Market Place, Food Service, Generosa e os operadores logísticos. Cada canal tem o seu app e o seu jeito de nomear CD e categoria, então boa parte do trabalho foi alinhar isso.

---

## 6. Principais desafios · ~1 min

Agora, o que foi mais difícil. Foram três desafios.

**O primeiro: a projeção muda a cada ciclo.** Olhem esse número: a receita prevista para janeiro de 2027 era R$ 39,6 milhões no ciclo de setembro e virou R$ 49,6 milhões no ciclo de novembro. **Mais 25% em dois ciclos**, para o mesmo mês. E nos CDs menores a mudança chega a mais de 50%.

Como estou resolvendo: o app vai alertar quando o share de um CD mudar 2 pontos percentuais ou mais entre ciclos.

Deixa eu mostrar um caso real para ficar mais concreto.

---

## 7. Oscilação dos inputs — Juiz de Fora · ~1 min

Esse é o CD de Juiz de Fora. Cada linha é a previsão feita num ciclo diferente, e a linha do realizado vai até novembro.

Dois pontos:

- A previsão de maio de 2027 caiu de **R$ 278 mil no ciclo de setembro para R$ 171 mil no de novembro: menos 38%.**
- E quando a gente compara com o realizado: o ciclo de setembro previu R$ 235 mil para outubro, e **veio R$ 151 mil.** A previsão ficou 56% acima do que aconteceu.

Ou seja, o número que entra no ciclo muda muito, e isso afeta tudo que vem depois: ocupação, produção, estoque.

O próximo passo no app é **comparar cada envio com o ciclo anterior e destacar o CD que mudou, antes de o envio entrar no ciclo.**

---

## 8. Principais desafios (continuação) · ~45 s

Voltando aos desafios, os outros dois são consequência desse primeiro.

**O segundo: mudanças na operação aumentam o erro.** Nos CDs que mais oscilam, o realizado fica mais de 20% longe do projetado. Em novembro, o CD de Saúde encostou no teto sem nenhum alerta. A solução é **alertar a partir de 90% de ocupação projetada, e não só a partir de 120%.**

**O terceiro é o impacto no negócio:** quando o CD estoura antes do previsto, falta espaço para repor, o IPA cai e a loja vende menos. É aqui que o app ajuda: **informação confiável antes do estouro.**

---

## 9. Fluxo do ciclo S&OP e S&OE · ~1 min

Esse é o fluxo do ciclo como ele está no app.

No **primeiro dia útil**, o fechamento do mês, com estoque e realizado do mês anterior. **Até o dia 15**, cada canal envia a sua projeção. **Depois do dia 15**, a avaliação de cenários: ciclo contra ciclo e venda real contra projeção. Em paralelo, a gente monta o cenário, cruzando vendas e produção para chegar no DDE, e roda a ocupação dos CDs e o planejamento operacional. Na **terça antes do consenso** sai a prévia do S&OP, e no **dia do consenso** fecha o cenário acordado por canal.

E embaixo está o S&OE, **toda segunda-feira**: o fechamento de estoque, a receita do mês até ontem por canal, a projeção de fechamento e o plano do mês, que vem do consenso.

*(Se der tempo, apontar na tela o que já está no app e o que ainda não está.)*

---

## 10. O app na prática — Inputs · ~45 s

Agora o app na prática, etapa por etapa.

Inputs: **de 9 horas para 4 horas por mês.**

Antes, eu montava à mão, canal por canal, as tabelas de diferença entre um ciclo e outro. Hoje o app compara ciclos e cenários sozinho e mostra faturamento, volume, produção e DDE em gráficos, como esse aqui.

*(Apontar na tela a comparação entre ciclos.)*

---

## 11. O app na prática — Ocupação dos CDs · ~45 s

Ocupação dos CDs: **de 13 horas para 3 horas por mês.**

Antes era um bloco de planilha para cada CD. Agora a projeção de 24 meses por CD sai direto do app, com estoque pico, capacidade e a ocupação, que é o pico dividido pela capacidade.

*(Apontar um CD na tela e a linha de ocupação.)*

---

## 12 e 13. O app na prática — Fechamento rápido · ~1 min (os dois slides)

**Slide 12:** O fechamento de estoque virou um fluxo de três passos. *(Descrever os passos conforme a tela.)*

**Slide 13:** E aqui está o ponto que eu acho mais importante: **o app não só faz o trabalho, ele aponta o que está estranho.** Num dos operadores terceiros, a entrada esperada era de cerca de 50 toneladas, e o estoque ficou parado em 31 toneladas por três fechamentos seguidos. Na planilha isso passava; no app fica visível.

Resultado: o fechamento foi **de 10 horas para 2 horas por mês.**

---

## 14. Aderência da projeção · ~1 min

Uma pergunta justa é: a projeção que está no app é boa? Aqui está a resposta.

Peguei a receita da Liv Up projetada três ciclos antes, no Consenso, e comparei com o realizado:

- setembro: **99,2%** de aderência;
- outubro: **94,6%**;
- novembro: **92,8%**.

**Nos três meses, R$ 122,3 milhões projetados contra R$ 116,7 milhões realizados: 95,4% de aderência.**

Ou seja, no total da empresa a projeção é boa. O problema que eu mostrei antes está na abertura por CD, que é onde o app precisa alertar.

---

## 15. Resultados preliminares · ~1 min

Juntando tudo até dezembro: **70% do escopo concluído e 23 horas por mês de trabalho manual a menos, de 79 para 56 horas.**

São 8 horas no fechamento de estoque, 10 na ocupação dos CDs e 5 nos inputs.

E tem potencial para mais: com os canais pelo app, a modelagem de produção, a rotina de S&OE e a modelagem operacional, a estimativa é chegar a cerca de 18,5 horas por mês. Esses números entre colchetes ainda são estimativas que vou validar quando cada etapa entrar.

Mas reforço: **o ganho não é só de hora, é enxergar o problema antes**, como no caso das 50 toneladas que viraram 31.

---

## 16. Próximos passos · ~1 min

Para fechar, as prioridades:

1. **Modelagem de produção:** falta o input para testar o cálculo e aposentar a planilha.
2. **Todos os canais pelo app:** faltam os dados da tabela de projeção. Com isso, **o ciclo de 2027 já começa no app.**
3. **Rotina de S&OE semanal**, previsão janeiro: é o maior ganho, justamente por ser semanal.
4. **Modelagem operacional**, que está no backlog: depende da integração com o Planejamento operacional, com a Amanda Córdoba, para o app enviar o ciclo e receber o plano num lugar oficial.

E um ponto de atenção: as vendas de todos os canais já estão consolidadas no banco de dados, mas **falta a projeção de venda nesse formato.** Sem ela a rotina semanal não avança, e boa parte do potencial de cerca de 60 horas por mês a menos depende disso.

---

## 17. Obrigado · ~10 s

É isso, pessoal. Obrigado! Fico à disposição para perguntas.

---

## Respostas prontas para perguntas prováveis

**"Por que o time ainda não usa só o app?"**
Porque cada etapa roda em paralelo com a planilha até bater. Só depois de conferir é que passa a gravar e a planilha sai. E parte dos canais ainda não envia pelo app.

**"Por que o S&OE vem antes da modelagem operacional?"**
Porque o S&OE é semanal, então é o maior ganho de tempo, e o fechamento de estoque, que é o que destrava ele, já está pronto.

**"Como você sabe que o app calcula certo?"**
Cada etapa foi conferida contra a planilha oficial antes de gravar. Na modelagem de produção, foram 3.696 de 3.696 células iguais.

**"De onde vêm as horas economizadas?"**
Do tempo que eu levava em cada etapa antes e depois do app. As que estão entre colchetes no slide 15 ainda são estimativas.
