# Análise de Vendas | Simulação Scrum

Análise de **200 transações de duas lojas** no Google Planilhas. O grupo preparou a base, comparou a receita de cinco categorias e criou um painel interativo com filtro por loja e evolução mensal da margem de lucro.

## Resultados

| Indicador | Store A | Store B | Total |
| --- | ---: | ---: | ---: |
| Transações | 108 | 92 | **200** |
| Vendas | £37.836,10 | £27.467,47 | **£65.303,57** |
| Lucro | £7.244,38 | £5.338,00 | **£12.582,38** |
| Margem de lucro | 19,15% | 19,43% | **19,27%** |

A **Store A** teve a maior receita em quatro das cinco categorias. A **Store B** liderou em **Books**, com £7.014,64 contra £6.803,56 da Store A. Somando as duas lojas, **Toys** foi a categoria com maior receita, com **£14.801,44**.

## Gráficos e interpretação

### Vendas por categoria e loja

![Gráfico de colunas com as vendas em libras da Store A e da Store B nas cinco categorias](assets/vendas-por-categoria-e-loja.png)

Cada par de colunas compara a receita das duas lojas na mesma categoria. A maior diferença aparece em **Electronics**, com **£8.924,44** na Store A e **£4.413,80** na Store B. **Books** é a única categoria em que a Store B vendeu mais.

### Margem de lucro por mês

![Gráfico de linhas da margem de lucro mensal de janeiro a dezembro](assets/margem-de-lucro-por-mes.png)

Cada ponto mostra a proporção das vendas do mês que virou lucro, considerando as duas lojas. No agrupamento atual da planilha, **setembro** teve a maior margem (**21,16%**) e **dezembro** a menor (**13,13%**). As datas ambíguas ainda precisam ser validadas antes de concluir que essa diferença ocorreu nesses meses.

## Como o trabalho foi feito

| Etapa | Entrega |
| --- | --- |
| **Limpeza de dados** | Preservação da base original, conferência de campos vazios e duplicatas exatas e padronização das datas que estavam em texto. |
| **Análise exploratória** | Tabelas dinâmicas com vendas por loja e categoria e totais mensais de vendas e lucro. |
| **Visualização** | Gráfico de colunas agrupadas para comparar as lojas e gráfico de linhas para acompanhar a margem mensal. |
| **Revisão da Sprint** | Registro das entregas, dos resultados, do ajuste no indicador de margem e da validação de datas que ficou pendente. |

Os valores monetários foram apresentados em **libras esterlinas (GBP)**, conforme a unidade indicada na base. O filtro **Location** permite comparar as duas lojas ou analisar uma delas.

### Como a margem foi calculada

**Margem de lucro (%) = (soma do lucro ÷ soma das vendas) × 100**

A tabela dinâmica inicialmente somava os percentuais de cada transação. O grupo corrigiu o indicador usando os totais de lucro e vendas do período e da loja selecionados. Assim, o resultado leva em conta o valor de cada venda.

## Como explorar a planilha

1. Abra a aba **Dados Limpos** para conferir a base usada na análise. A aba **Dados** contém os registros originais.
2. Abra **Tabela dinâmica 1** para ver os totais e os gráficos. No filtro **Location**, escolha **Todos**, **Store A** ou **Store B**.
3. Abra **Revisão da Sprint** para consultar o resumo dos resultados e o próximo passo.

## Organização da Sprint

O grupo trabalhou em uma planilha compartilhada no **Google Planilhas**. O trabalho foi dividido em três frentes: **Limpeza de Dados**, **Análise Exploratória** e **Visualização**. Essas frentes servem como cartões no **GitHub Projects**, com responsáveis e status de andamento. A revisão reuniu as entregas e as descobertas da análise.

## Validação pendente

A base combinava datas em texto com datas já interpretadas pela planilha. A ordem de dia e mês das datas ambíguas precisa ser confirmada na fonte antes de interpretar a tendência mensal. Os totais gerais e a comparação por loja e categoria independem do agrupamento por mês.
