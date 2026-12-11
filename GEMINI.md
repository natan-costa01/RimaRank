
# RimaRank - Dashboard Power BI

## Contexto do projeto

O RimaRank é um dashboard de análise de desempenho
de MCs em batalhas de rima brasileiras.

O projeto utiliza Power BI Desktop, Antigravity,
Power BI Modeling MCP e Power BI Unified MCP.

A base contém 200 registros de 40 MCs, distribuídos
entre os anos de 2021 e 2025.

Os nomes dos MCs representam artistas reais, porém
as estatísticas utilizadas são fictícias e possuem
finalidade exclusivamente educacional.

## Objetivos

- Analisar o desempenho dos MCs.
- Identificar os MCs com mais vitórias.
- Comparar resultados entre regiões.
- Analisar a evolução das vitórias ao longo dos anos.
- Identificar os MCs com maior aproveitamento.
- Analisar títulos e premiações.

## Base de dados

Arquivo: data/Batalhas_de_Rima.xlsx

Regras:
- Utilizar uma única tabela.
- Não criar relacionamentos.
- Não inventar colunas ou registros adicionais.
- Não modificar os dados originais.
- Verificar os nomes e tipos das colunas antes
  de criar medidas ou gráficos.

## Modeling MCP

Utilizar o powerbi-modeling-mcp para:

- Conectar ao modelo do Power BI Desktop.
- Identificar tabelas e colunas.
- Analisar os dados disponíveis.
- Criar medidas DAX.
- Executar consultas.
- Validar os resultados das medidas.

## Medidas DAX

Criar, no mínimo, as seguintes medidas:

- Total de Batalhas Disputadas.
- Total de Batalhas Ganhas.
- Total de Batalhas Perdidas.
- Taxa de Vitórias.
- Total de Títulos.
- Total de Premiações.
- Total de MCs.

Não criar medidas duplicadas.
Validar todos os cálculos antes de prosseguir.

## Unified MCP

Utilizar o powerbi-unified-mcp para:

- Identificar o projeto PBIP.
- Verificar a estrutura PBIR.
- Criar a página do dashboard.
- Criar e configurar os elementos visuais.
- Aplicar a identidade visual.
- Validar a estrutura do relatório.

Diretório dos relatórios:

D:\Natan - Antigravity\MCP_Server\RelatoriosPowerBI

## Elementos do dashboard

### Cartões

- Total de MCs.
- Total de Batalhas Ganhas.
- Taxa de Vitórias.
- Total de Títulos.

### Gráficos

- Gráfico de linha: evolução anual das vitórias.
- Gráfico de barras: Top 10 MCs por vitórias.
- Gráfico de colunas: vitórias por região.

### Tabela comparativa

Apresentar os MCs, batalhas disputadas, vitórias,
derrotas, aproveitamento, títulos e premiações.

### Filtros interativos

- Ano.
- Região.
- Nome do MC.

## Identidade visual

Utilizar uma identidade inspirada na cultura
hip-hop e nas batalhas de rima.

- Fundo escuro.
- Destaques em amarelo.
- Textos em branco.
- Elementos secundários em cinza.
- Layout moderno, organizado e legível.
- Evitar excesso de elementos decorativos.

## Skills

Consultar as skills antes de executar cada etapa:

- rimarank-analise-dados
- rimarank-dax-powerbi
- rimarank-visualizacao
- rimarank-pbir-unified

## Regras gerais

- Executar uma etapa de cada vez.
- Aguardar autorização para avançar.
- Não inventar resultados.
- Não alterar arquivos fora do projeto.
- Não sobrescrever arquivos sem autorização.
- Informar erros encontrados.
- Validar os cálculos e os elementos visuais.
- Solicitar que o usuário salve o Power BI após
  a criação das medidas DAX.
- Identificar os dados como fictícios no dashboard.
- Priorizar soluções simples e funcionais.
