
---
name: rimarank-visualizacao
description: Definir layout, títulos, gráficos, campos, indicadores e identidade visual do dashboard RimaRank para execução pelo Power BI Unified MCP.
---

# Skill: Visualização do RimaRank

## Escopo

Criar uma única página de relatório utilizando
preferencialmente os visuais nativos do Power BI.

O Unified MCP é responsável pela autoria PBIR.

## Identidade visual

Título: RIMARANK // BATALHAS DE RIMA

Subtítulo: Desempenho, conquistas e evolução dos MCs

Período da base: 2021 a 2025.

Paleta de cores:

- Fundo: #121212
- Painéis: #242424
- Destaque principal: #FFCC00
- Texto principal: #FFFFFF
- Texto secundário: #A3A3A3
- Indicadores positivos: #22C55E
- Indicadores negativos: #EF4444

Utilizar uma identidade inspirada na cultura
hip-hop, no rap e nas batalhas de rima.

Evitar excesso de efeitos, fontes pequenas,
sobreposição e elementos decorativos desnecessários.

## Layout recomendado

### Cabeçalho

- Título do dashboard.
- Subtítulo.
- Período analisado.
- Aviso visível: Dados fictícios para fins educacionais.

### Cartões de indicadores

1. Total de MCs
   Medida: [Total de MCs]

2. Total de Vitórias
   Medida: [Total de Batalhas Ganhas]

3. Aproveitamento
   Medida: [Taxa de Vitórias]

4. Total de Títulos
   Medida: [Total de Títulos]

### Gráfico de linha

Título: Evolução anual das vitórias

Eixo X: Batalhas[Ano]
Valores: [Total de Batalhas Ganhas]

Ordenar os anos cronologicamente.

### Gráfico de barras horizontais

Título: Top 10 MCs por vitórias

Eixo: Batalhas[Nome]
Valores: [Total de Batalhas Ganhas]

Aplicar filtro Top 10 pela medida de vitórias.
Ordenar do maior para o menor.

### Gráfico de colunas

Título: Vitórias por região

Eixo: Batalhas[Região (simulada)]
Valores: [Total de Batalhas Ganhas]

### Tabela comparativa

Título: Desempenho dos MCs

Campos:

- Batalhas[Nome]
- [Total de Batalhas Disputadas]
- [Total de Batalhas Ganhas]
- [Total de Batalhas Perdidas]
- [Taxa de Vitórias]
- [Total de Títulos]
- [Total de Premiações]

Ordenar por quantidade de vitórias.

### Segmentações de dados

- Batalhas[Ano]
- Batalhas[Região (simulada)]
- Batalhas[Nome]

## Vinculação e testes

- Utilizar os campos corretos nos eixos.
- Utilizar medidas DAX nos valores.
- Verificar os papéis disponíveis em cada visual.
- Confirmar que os gráficos apresentam resultados.
- Verificar se os filtros afetam cartões e gráficos.
- Ordenar os anos cronologicamente.
- Ordenar rankings pela medida correspondente.
- Manter contraste adequado entre textos e fundo.
- Não comparar valores de premiação e vitórias
  no mesmo eixo sem escala apropriada.

## Conclusão didática

O agente deve construir uma estrutura organizada,
mas o usuário deverá verificar os cálculos,
os gráficos e a renderização no Power BI Desktop.
