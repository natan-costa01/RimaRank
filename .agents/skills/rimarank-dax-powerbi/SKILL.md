
---
name: rimarank-dax-powerbi
description: Criar e validar sete medidas DAX do RimaRank utilizando diretamente o Power BI Modeling MCP e consultas EVALUATE.
---

# Skill: DAX + Microsoft Power BI Modeling MCP

## Responsabilidade deste MCP

Trabalhar no modelo semântico do Power BI Desktop,
realizando conexões, análise de metadados,
criação de medidas e consultas DAX.

Não utilizar este MCP para criar páginas ou gráficos.

## Pré-checagens

- Confirmar a existência da tabela única Batalhas.
- Verificar os nomes e tipos reais das colunas.
- Verificar as ferramentas disponíveis no MCP.
- Listar as medidas existentes antes de criar novas.
- Não criar medidas duplicadas.
- Não criar relacionamentos ou tabelas adicionais.
- Não criar tabela calendário.
- Não utilizar SQL ou linguagem M.
- Solicitar autorização antes de alterar medidas existentes.

## Medidas oficiais

```dax
Total de MCs =
DISTINCTCOUNT(Batalhas[Nome])

Total de Batalhas Disputadas =
SUM(Batalhas[Qtd de Batalhas disputadas])

Total de Batalhas Ganhas =
SUM(Batalhas[Qtd de Batalhas ganhas])

Total de Batalhas Perdidas =
SUM(Batalhas[Qtd de Batalhas perdidas])

Taxa de Vitórias =
DIVIDE(
    [Total de Batalhas Ganhas],
    [Total de Batalhas Disputadas]
)

Total de Títulos =
SUM(Batalhas[Qtd de títulos no ano])

Total de Premiações =
SUM(Batalhas[Premiação anual (R$)])
```

## Formatação

- Total de MCs: número inteiro.
- Total de Batalhas Disputadas: número inteiro.
- Total de Batalhas Ganhas: número inteiro.
- Total de Batalhas Perdidas: número inteiro.
- Total de Títulos: número inteiro.
- Taxa de Vitórias: porcentagem com duas casas decimais.
- Total de Premiações: moeda BRL com duas casas decimais.
- Utilizar DIVIDE para evitar erros de divisão por zero.
- Não multiplicar a taxa de vitórias por 100 quando
  a medida estiver formatada como porcentagem.

## Ordem para automação

1. Utilizar connection_operations para conectar ao Desktop,
   caso a ferramenta esteja disponível.
2. Utilizar measure_operations ou batch_measure_operations
   para criar as medidas faltantes.
3. Utilizar dax_query_operations para validar as medidas.
4. Listar novamente as medidas e seus resultados.
5. Solicitar ao usuário salvar o PBIP no Power BI Desktop
   antes de iniciar a edição externa do PBIR.

## Exemplos de verificação

### Indicadores gerais

```dax
EVALUATE
ROW(
    "MCs", [Total de MCs],
    "Disputadas", [Total de Batalhas Disputadas],
    "Vitorias", [Total de Batalhas Ganhas],
    "Derrotas", [Total de Batalhas Perdidas],
    "Aproveitamento", [Taxa de Vitórias],
    "Titulos", [Total de Títulos],
    "Premiacoes", [Total de Premiações]
)
```

### Ranking dos MCs

```dax
EVALUATE
TOPN(
    10,
    ADDCOLUMNS(
        VALUES(Batalhas[Nome]),
        "Vitorias", [Total de Batalhas Ganhas]
    ),
    [Vitorias], DESC,
    Batalhas[Nome], ASC
)
ORDER BY [Vitorias] DESC
```

### Evolução anual

```dax
EVALUATE
SUMMARIZECOLUMNS(
    Batalhas[Ano],
    "Vitorias", [Total de Batalhas Ganhas],
    "Titulos", [Total de Títulos],
    "Aproveitamento", [Taxa de Vitórias]
)
ORDER BY Batalhas[Ano]
```

## Erros a evitar

- Não utilizar COUNTROWS para calcular MCs distintos.
- Não calcular aproveitamento pela média simples
  das taxas individuais.
- Não somar IDs ou anos.
- Não inventar resultados.
- Não utilizar o Unified MCP como proxy de modelagem
  quando houver incompatibilidade entre versões.
- Não afirmar que as medidas estão persistidas
  antes de salvar o projeto no Desktop.
