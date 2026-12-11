# Painel de Acompanhamento de Portfólio de Projetos (PMO)

Dashboard em Power BI para acompanhar **prazo, custo e gargalos** de um portfólio de 12 projetos de uma rede de atacarejo: inaugurações e reformas de lojas, implantação de sistemas e expansão do centro de distribuição.

> Base de dados **fictícia**, criada para estudo. Data de corte da análise: 30/11/2026.

![Painel](painel_PMO.png)

---

## Problema de negócio

A diretoria precisava de uma visão única do portfólio para responder três perguntas:

1. Quais projetos estão atrasados?
2. Quais projetos estão acima do orçamento?
3. Em que etapa os atrasos começam?

## Ferramentas

- **Power BI Desktop**: Power Query (ETL), modelagem e DAX
- **Excel**: base de dados de origem

## Dados

| Tabela | Conteúdo | Linhas |
|---|---|---|
| Projetos | Projeto, tipo, cidade, gerente, datas planejadas e orçamento | 12 |
| Tarefas | Etapas de cada projeto, com datas planejadas e reais e % concluído | 71 |
| Custos | Lançamentos de custo por projeto, data e categoria | 296 (após tratamento) |

## Etapas do projeto

### 1. Tratamento dos dados (Power Query)

Problemas de qualidade encontrados e tratados:

| Problema | Tratamento |
|---|---|
| Categorias de custo escritas de formas diferentes ("Obra", "OBRA", "obra ") | Remoção de espaços (Cortar) e padronização de maiúsculas |
| Valores de custo salvos como texto com vírgula | Conversão para número decimal usando a localidade Português (Brasil) |
| 5 lançamentos de custo duplicados | Remoção de duplicatas pelo id do lançamento |
| Tarefas com 110% de conclusão | Correção para 100% |
| Colunas de data importadas com o tipo errado | Conversão para o tipo Data |

### 2. Colunas criadas

- **Status da tarefa**, com coluna condicional: Concluída, Atrasada, Em andamento ou Não iniciada
- **Dias de atraso**: data real de fim (ou data de corte, se não terminou) menos a data planejada

### 3. Modelagem

Modelo em estrela: a tabela **Projetos** é a dimensão, ligada às tabelas fato **Tarefas** e **Custos** pela chave `id_projeto`, em relacionamentos de um para muitos.

### 4. Medidas DAX

```DAX
Orçamento Previsto = SUM(Projetos[orcamento_previsto])
Custo Realizado = SUM(Custos[valor])
Desvio de Custo = [Custo Realizado] - [Orçamento Previsto]
Desvio de Custo % = DIVIDE([Desvio de Custo], [Orçamento Previsto])
Total de Tarefas = COUNTROWS(Tarefas)
Tarefas Atrasadas = CALCULATE([Total de Tarefas], Tarefas[Status] = "Atrasada")
% Concluídas = DIVIDE(CALCULATE([Total de Tarefas], Tarefas[Status] = "Concluida"), [Total de Tarefas])
Atraso Médio (dias) = CALCULATE(AVERAGE(Tarefas[dias_atrasado]), Tarefas[dias_atrasado] > 0)
```

### 5. Dashboard

- Cartões com orçamento, custo realizado, desvio de custo, % de tarefas concluídas e tarefas atrasadas
- Tabela de projetos com formatação condicional (vermelho para desvio acima do orçamento)
- Custo realizado por mês
- Atraso médio por etapa (as 10 etapas com maior atraso)
- Filtros por tipo de projeto, gerente e projeto

## Principais descobertas

1. **O novo sistema de frente de caixa terminou 28% acima do orçamento**, cerca de R$ 448 mil a mais. É o maior desvio do portfólio.
2. **O desvio de −18% do portfólio não representa economia.** Vários projetos ainda estão em andamento e não gastaram todo o orçamento. A Inauguração Loja Sete Lagoas, por exemplo, já consumiu 84% do orçamento com só 57% das tarefas concluídas, o que indica risco de estouro.
3. **O atraso nasce na etapa de aprovação e licenças.** O gráfico de atraso médio por etapa mostra o atraso acumulado, por isso as etapas finais, como instalações, aparecem no topo: elas herdam o atraso das anteriores. Comparando a duração real com a planejada de cada etapa concluída, a de aprovação e licenças é a que mais atrasa por conta própria, cerca de 29 dias a mais que o previsto, e empurra todas as etapas seguintes.

## Recomendação

Antecipar o processo de licenças, iniciando-o em paralelo com o projeto executivo, e fazer uma análise de causa raiz (diagrama de Ishikawa) com o jurídico para entender o que trava as aprovações.

## Limitações

- O **% Concluídas** conta tarefas, sem ponderar pelo tamanho de cada uma: uma obra civil pesa o mesmo que um treinamento.
- O **Desvio de Custo %** compara o custo realizado com o orçamento total. Em projetos ainda em andamento, um desvio negativo não significa economia.

## Próximos passos

- Incluir no painel o **% do orçamento consumido**, para comparar com o % concluído
- Incluir no painel o **atraso próprio de cada etapa**, separado do atraso herdado das etapas anteriores
- Calcular o avanço físico ponderado de cada projeto e compará-lo com o planejado (curva S)
- Criar uma projeção de custo final por projeto

## Arquivos do repositório

| Arquivo | Conteúdo |
|---|---|
| `Case_Projetos.pbix` | Painel em Power BI |
| `Teste pratico Power BI - Projetos Atacarejo.xlsx` | Base de dados fictícia |
| `painel_PMO.png` | Imagem do painel |
| `README.md` | Esta documentação |

## Autora

**Marina Andrade Silva**, analista de projetos e planejamento, engenheira de produção com MBA em Gestão de Projetos.

[[LinkedIn](COLE-AQUI-O-LINK-DO-SEU-LINKEDIN](https://www.linkedin.com/in/marinaaandrade/))
