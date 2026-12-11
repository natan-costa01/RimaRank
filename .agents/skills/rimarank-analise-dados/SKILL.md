
---
name: rimarank-analise-dados
description: Investigar a tabela única Batalhas do RimaRank, validar sua granularidade e propor perguntas de análise utilizando o Power BI Modeling MCP.
---

# Skill: Análise de dados RimaRank

## Quando usar

Antes da criação das medidas, durante a exploração
dos dados e na fase de análise dos resultados.

## Origem

Uma única tabela Batalhas importada de
data/Batalhas_de_Rima.xlsx.

A base contém 200 registros, 16 colunas e 40 MCs,
distribuídos entre 2021 e 2025.

## Colunas

- ID
- Nome
- Data de referência
- Ano
- Qtd de Batalhas ganhas
- Qtd de Batalhas disputadas
- Qtd de Batalhas perdidas
- Ano que mais ganhou
- Batalha que mais ganhou
- Título mais importante (simulado)
- Região (simulada)
- Local de origem (simulado)
- UF (simulada)
- Qtd de títulos no ano
- Premiação anual (R$)
- Natureza dos dados

Chave natural da linha: Nome + Ano.

## Regras de interpretação

- Cada registro representa o desempenho anual de um MC.
- O mesmo MC pode aparecer em diferentes anos.
- Utilizar contagem distinta para calcular o total de MCs.
- As batalhas ganhas não podem superar as disputadas.
- Conferir se vitórias mais derrotas correspondem ao total
  de batalhas disputadas.
- A taxa de vitórias deve considerar o total de vitórias
  dividido pelo total de batalhas disputadas.
- As premiações representam valores monetários em BRL.
- Ano que mais ganhou é um atributo histórico simulado
  e não deve ser somado.
- Os dados estatísticos, títulos e localidades são fictícios.
- Não apresentar os resultados como fatos reais sobre os MCs.

## Perguntas de análise

1. Quais são os dez MCs com mais vitórias?
2. Quais MCs possuem maior taxa de vitórias?
3. Qual região concentra mais vitórias?
4. Como as vitórias evoluíram ao longo dos anos?
5. Quais MCs conquistaram mais títulos?
6. Quais MCs receberam maiores premiações?
7. Qual a diferença entre quantidade de vitórias
   e aproveitamento?

## Como consultar

- Utilizar diretamente o Power BI Modeling MCP.
- Confirmar a conexão com o Power BI Desktop.
- Verificar os nomes e tipos reais das colunas.
- Utilizar consultas DAX reais.
- Utilizar SUMMARIZECOLUMNS ou ADDCOLUMNS com VALUES
  para análises por dimensão.
- Validar períodos e filtros ativos.
- Não inventar resultados de consultas não executadas.

## Didática

Apresentar hipóteses antes das análises e utilizar
evidências do modelo para confirmar os resultados.

Explicar os indicadores de maneira simples.
