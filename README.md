
<div align="center">

# RIMARANK

### Projeto de Business Intelligence — SENAI 2026

**Dashboard de Análise de Batalhas de Rima**

Power BI • Análise de Dados • Inteligência Artificial

DAX • Antigravity • Modeling MCP • Unified MCP

</div>

---

## Desenvolvedor

Projeto desenvolvido individualmente para o curso Técnico em Desenvolvimento de Sistemas do SENAI.

| Integrante | Turma |
|---|---|
| Natan Silva da Costa | TDS CPTM B |

---

## 1. Sobre o projeto

O **RimaRank** é um projeto acadêmico de Business Intelligence desenvolvido para analisar o desempenho de MCs nas batalhas de rima brasileiras.

A proposta consiste na utilização de ferramentas de análise e visualização de dados para identificar padrões de desempenho, comparar resultados entre participantes e regiões e acompanhar a evolução das vitórias ao longo dos anos.

O dashboard foi desenvolvido utilizando o Microsoft Power BI Desktop, integrado ao Antigravity por meio de dois servidores Model Context Protocol (MCP).

A implementação utiliza uma base de dados estruturada em Excel, medidas DAX e elementos visuais interativos, permitindo a exploração dinâmica dos indicadores.

O projeto foi desenvolvido com base nos conhecimentos adquiridos durante o projeto PlayRank, realizado em sala de aula, utilizando uma temática e identidade visual próprias.

**Importante:** os nomes utilizados correspondem ou fazem referência a artistas conhecidos. Entretanto, os resultados, títulos, premiações e informações geográficas são simulados e não representam estatísticas oficiais.

---

## 2. Objetivos

### Objetivo geral

Desenvolver um dashboard interativo de Business Intelligence para analisar o desempenho de MCs em batalhas de rima, aplicando conceitos de análise de dados, modelagem semântica, inteligência artificial e visualização de indicadores.

### Objetivos específicos

- Estruturar uma base de dados para análise.
- Identificar os MCs com maior quantidade de vitórias.
- Analisar o desempenho dos participantes por região.
- Acompanhar a evolução anual das vitórias.
- Calcular indicadores de aproveitamento.
- Comparar títulos e premiações.
- Desenvolver medidas utilizando DAX.
- Implementar filtros interativos.
- Integrar servidores MCP ao Antigravity.
- Automatizar a construção de elementos visuais.
- Validar os indicadores e a estrutura do relatório.
- Desenvolver uma identidade visual própria.

---

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Microsoft Power BI | Desenvolvimento do dashboard |
| Microsoft Excel | Armazenamento da base de dados |
| Power Query | Importação e tratamento dos dados |
| DAX | Desenvolvimento de medidas e indicadores |
| Antigravity | Ambiente de desenvolvimento assistido por IA |
| Model Context Protocol | Comunicação entre o agente e ferramentas externas |
| Power BI Modeling MCP | Interação com o modelo semântico |
| Power BI Unified MCP | Construção e edição dos elementos visuais |
| PBIP | Formato de projeto editável do Power BI |
| PBIR | Estrutura de definição do relatório |
| TMDL | Representação textual do modelo semântico |
| JSON | Configuração e estruturação dos elementos visuais |
| Markdown | Documentação e instruções para o agente |
| Git | Controle de versão |
| GitHub | Armazenamento do projeto |

---

## 4. Arquitetura do projeto

O RimaRank utiliza uma arquitetura baseada na integração entre uma fonte de dados, um modelo semântico, ferramentas de inteligência artificial e uma camada de visualização.

### Camada de dados

Responsável pelo armazenamento dos registros utilizados nas análises.

A base de dados está disponível em formato Excel e possui informações numéricas, categóricas e temporais.

### Camada de modelagem

Responsável pela importação, organização e análise dos dados no Power BI.

As medidas DAX são utilizadas para transformar os registros em indicadores de desempenho.

### Camada de inteligência artificial

Responsável por auxiliar a análise dos dados, a criação de medidas e a construção dos elementos visuais.

O Antigravity utiliza os servidores MCP e as instruções presentes no arquivo GEMINI.md e nas skills.

### Camada de visualização

Responsável pela apresentação dos resultados por meio de cartões, gráficos, tabelas e filtros interativos.

### Fluxo de funcionamento

```text
                  BASE DE DADOS
                      Excel
                        |
                        v
                   POWER QUERY
                        |
                        v
                 MODELO SEMÂNTICO
                        |
                        |
       +----------------+----------------+
       |                                 |
       v                                 v
  MODELING MCP                     UNIFIED MCP
  Análise e DAX                   Autoria PBIR
       |                                 |
       +----------------+----------------+
                        |
                        v
                   ANTIGRAVITY
                 GEMINI.md / Skills
                        |
                        v
                 PROJETO POWER BI
                   PBIP / PBIR
                        |
                        v
                    DASHBOARD
                     RimaRank
```

O Modeling MCP atua sobre o modelo semântico, enquanto o Unified MCP é utilizado para construir e modificar a estrutura visual do relatório.

---

## 5. Base de dados

A base foi desenvolvida com auxílio de inteligência artificial, utilizando dados fictícios relacionados ao desempenho de MCs em batalhas de rima.

### Características

| Característica | Informação |
|---|---|
| Arquivo | Batalhas_de_Rima.xlsx |
| Quantidade de registros | 200 |
| Quantidade de colunas | 16 |
| MCs distintos | 40 |
| Período analisado | 2021 a 2025 |
| Quantidade de tabelas | 1 |
| Relacionamentos | 0 |
| Natureza dos dados | Fictícia |

### Granularidade

Cada registro representa o desempenho anual de um MC.

A combinação entre o nome do participante e o ano permite identificar os registros utilizados nas análises temporais.

### Estrutura dos registros

| Coluna | Descrição |
|---|---|
| ID | Identificador do registro |
| Nome | Nome artístico do MC |
| Data de referência | Data associada ao registro |
| Ano | Ano de referência |
| Qtd de Batalhas ganhas | Quantidade de vitórias |
| Qtd de Batalhas disputadas | Quantidade de disputas |
| Qtd de Batalhas perdidas | Quantidade de derrotas |
| Ano que mais ganhou | Ano de maior desempenho simulado |
| Batalha que mais ganhou | Competição de maior destaque |
| Título mais importante (simulado) | Principal conquista simulada |
| Região (simulada) | Região de origem simulada |
| Local de origem (simulado) | Cidade de origem simulada |
| UF (simulada) | Unidade federativa simulada |
| Qtd de títulos no ano | Quantidade anual de títulos |
| Premiação anual (R$) | Valor acumulado das premiações |
| Natureza dos dados | Identificação dos dados fictícios |

### Regras de interpretação

- Cada MC possui registros referentes a diferentes anos.
- A quantidade de vitórias não pode superar a quantidade de disputas.
- A soma das vitórias e derrotas deve corresponder à quantidade de batalhas disputadas.
- A quantidade de MCs deve ser calculada por contagem distinta.
- Os valores de premiação são representados em reais.
- Os atributos geográficos e históricos não representam informações oficiais dos artistas.

---

## 6. Tratamento e modelagem dos dados

A base Excel foi importada para o Power BI utilizando o Power Query.

Durante a preparação do modelo, foram consideradas as seguintes etapas:

1. Importação da base de dados.
2. Identificação das colunas.
3. Conferência dos tipos de dados.
4. Organização da tabela Batalhas.
5. Análise da consistência dos registros.
6. Identificação de possíveis duplicidades.
7. Criação das medidas DAX.
8. Salvamento do modelo semântico.

O projeto utiliza uma única tabela, denominada `Batalhas`.

### Representação do modelo

```text
+--------------------------------+
|            BATALHAS            |
+--------------------------------+
| ID                             |
| Nome                           |
| Ano                            |
| Data de referência             |
| Batalhas disputadas            |
| Batalhas ganhas                |
| Batalhas perdidas              |
| Região                         |
| Títulos                        |
| Premiação                      |
| Demais atributos               |
+--------------------------------+
                |
                v
+--------------------------------+
|          MEDIDAS DAX           |
+--------------------------------+
| Total de MCs                   |
| Total de Batalhas Disputadas   |
| Total de Batalhas Ganhas       |
| Total de Batalhas Perdidas     |
| Taxa de Vitórias               |
| Total de Títulos               |
| Total de Premiações            |
+--------------------------------+
```

Não foram criados relacionamentos entre tabelas, conforme as orientações da atividade.

---

## 7. Desenvolvimento das medidas DAX

O projeto utiliza sete medidas DAX para calcular os indicadores apresentados no dashboard.

### 7.1. Total de MCs

```dax
Total de MCs =
DISTINCTCOUNT(Batalhas[Nome])
```

Calcula a quantidade de participantes distintos presentes na base de dados.

A função DISTINCTCOUNT evita que um mesmo participante seja contabilizado várias vezes devido aos registros anuais.

### 7.2. Total de Batalhas Disputadas

```dax
Total de Batalhas Disputadas =
SUM(Batalhas[Qtd de Batalhas disputadas])
```

Calcula a quantidade total de participações em batalhas registradas na base.

### 7.3. Total de Batalhas Ganhas

```dax
Total de Batalhas Ganhas =
SUM(Batalhas[Qtd de Batalhas ganhas])
```

Calcula a quantidade total de vitórias dos participantes.

### 7.4. Total de Batalhas Perdidas

```dax
Total de Batalhas Perdidas =
SUM(Batalhas[Qtd de Batalhas perdidas])
```

Calcula a quantidade total de derrotas registradas.

### 7.5. Taxa de Vitórias

```dax
Taxa de Vitórias =
DIVIDE(
    [Total de Batalhas Ganhas],
    [Total de Batalhas Disputadas]
)
```

Calcula o aproveitamento dos participantes considerando a relação entre vitórias e batalhas disputadas.

A função DIVIDE evita erros quando o denominador é igual a zero.

A medida é formatada como porcentagem com duas casas decimais.

### 7.6. Total de Títulos

```dax
Total de Títulos =
SUM(Batalhas[Qtd de títulos no ano])
```

Calcula a quantidade acumulada de títulos conquistados pelos participantes.

### 7.7. Total de Premiações

```dax
Total de Premiações =
SUM(Batalhas[Premiação anual (R$)])
```

Calcula o valor total das premiações simuladas, utilizando a formatação monetária brasileira.

---

## 8. Indicadores de desempenho

Os indicadores foram desenvolvidos para apresentar uma visão geral dos resultados da base de dados.

### Resultados gerais

| Indicador | Resultado |
|---|---:|
| Total de MCs | 40 |
| Total de batalhas disputadas | 6.694 |
| Total de batalhas ganhas | 3.446 |
| Total de batalhas perdidas | 3.248 |
| Taxa de vitórias | 51,48% |
| Total de títulos | 742 |
| Total de premiações | R$ 527.587,00 |

Os valores apresentados correspondem à base completa, sem aplicação de filtros.

### Cálculo do aproveitamento

```text
Taxa de vitórias = Vitórias / Disputas

Taxa de vitórias = 3446 / 6694

Taxa de vitórias = 51,48%
```

A utilização de medidas DAX permite recalcular os indicadores de acordo com o contexto de filtros aplicado pelo usuário.

---

## 9. Análise dos resultados

### 9.1. Evolução anual das vitórias

| Ano | Vitórias |
|---|---:|
| 2021 | 585 |
| 2022 | 651 |
| 2023 | 720 |
| 2024 | 736 |
| 2025 | 754 |
| Total | 3.446 |

A base apresenta crescimento na quantidade anual de vitórias entre 2021 e 2025.

Nesse período, a quantidade de vitórias passou de 585 para 754, representando um crescimento de aproximadamente 28,89%.

Essa evolução corresponde exclusivamente ao comportamento da base simulada.

### 9.2. Desempenho por região

| Região | Vitórias |
|---|---:|
| Sudeste | 1.497 |
| Nordeste | 1.003 |
| Norte | 540 |
| Sul | 223 |
| Centro-Oeste | 183 |
| Total | 3.446 |

A região Sudeste concentra a maior quantidade de vitórias na base, seguida pela região Nordeste.

Juntas, essas duas regiões representam aproximadamente 72,55% das vitórias registradas.

A distribuição não deve ser interpretada como uma representação real do cenário brasileiro de batalhas de rima.

### 9.3. Ranking dos MCs

| MC | Vitórias |
|---|---:|
| Coruja BC1 | 119 |
| Ravena | 117 |
| Marechal | 116 |
| Apollo | 114 |
| L7NNON | 112 |
| Krawk | 110 |
| Barreto | 109 |
| Prado | 105 |
| Black Alien | 104 |
| Froid | 104 |

O ranking apresenta os participantes com maior quantidade de vitórias acumuladas durante o período analisado.

Os resultados são fictícios e não representam o desempenho oficial dos artistas.

---

## 10. Visualização dos dados

O dashboard foi estruturado em uma página principal contendo cartões, gráficos, tabela comparativa e segmentações de dados.

### 10.1. Cartões de indicadores

Foram desenvolvidos quatro cartões principais.

| Cartão | Indicador |
|---|---|
| Total de MCs | Quantidade de participantes distintos |
| Total de Batalhas Ganhas | Quantidade de vitórias |
| Taxa de Vitórias | Aproveitamento geral |
| Total de Títulos | Quantidade de conquistas |

### 10.2. Gráfico de linha

**Evolução anual das vitórias**

Apresenta a quantidade de vitórias por ano, permitindo identificar tendências e variações ao longo do período analisado.

### 10.3. Gráfico de barras horizontais

**Ranking de MCs por vitórias**

Apresenta os participantes em ordem decrescente de vitórias, permitindo comparar seus resultados.

### 10.4. Gráfico de colunas

**Vitórias por região**

Apresenta a distribuição das vitórias entre as regiões brasileiras simuladas.

### 10.5. Tabela comparativa

A tabela permite comparar os participantes utilizando os seguintes indicadores:

- Nome do MC.
- Batalhas disputadas.
- Vitórias.
- Derrotas.
- Aproveitamento.
- Títulos.
- Premiações.

### 10.6. Filtros interativos

| Filtro | Funcionalidade |
|---|---|
| Ano | Selecionar o período analisado |
| Região | Selecionar uma região |
| Nome do MC | Analisar participantes específicos |

As segmentações permitem explorar diferentes contextos de análise dentro do relatório.

---

## 11. Inteligência artificial e Model Context Protocol

O projeto utiliza o Antigravity integrado a dois servidores MCP.

O Model Context Protocol permite que agentes de inteligência artificial interajam com ferramentas externas, executando operações de acordo com os recursos disponibilizados pelos servidores.

### 11.1. Power BI Modeling MCP

Responsável pela interação com o modelo semântico do Power BI.

Principais operações utilizadas:

- Identificação da instância do Power BI Desktop.
- Conexão ao modelo semântico.
- Identificação das tabelas e colunas.
- Análise dos registros.
- Criação de medidas DAX.
- Execução de consultas.
- Verificação das medidas existentes.

### 11.2. Power BI Unified MCP

Responsável pela construção e edição da estrutura visual do relatório.

Principais operações utilizadas:

| Ferramenta | Responsabilidade |
|---|---|
| get_diagnostics | Verificação do ambiente |
| get_report_project | Identificação do projeto |
| get_report_structure | Inspeção da estrutura |
| open_report_project | Abertura do projeto |
| create_report_checkpoint | Criação de pontos de recuperação |
| create_page | Criação de páginas |
| create_textbox | Criação de elementos textuais |
| create_visual | Criação de elementos visuais |
| bind_visual_fields | Vinculação de campos |
| apply_theme | Aplicação do tema visual |
| set_visual_formatting | Formatação dos componentes |
| set_page_formatting | Formatação da página |
| validate_report | Validação do relatório |

O servidor foi utilizado no modo safe-write, com delimitação dos diretórios autorizados para edição.

---

## 12. Engenharia de prompts e skills

O desenvolvimento utilizou instruções estruturadas para orientar o comportamento do agente de inteligência artificial.

### GEMINI.md

O arquivo GEMINI.md define o contexto geral do projeto, incluindo:

- Objetivos.
- Estrutura da base de dados.
- Regras de desenvolvimento.
- Medidas DAX.
- Identidade visual.
- Responsabilidades dos servidores MCP.
- Procedimentos de segurança e validação.

### Skills desenvolvidas

| Skill | Responsabilidade |
|---|---|
| rimarank-analise-dados | Exploração e interpretação dos registros |
| rimarank-dax-powerbi | Criação e validação das medidas |
| rimarank-visualizacao | Definição do layout e dos componentes |
| rimarank-pbir-unified | Construção e validação da estrutura PBIR |

### Sequência de desenvolvimento

| Prompt | Responsabilidade |
|---|---|
| 00 | Verificação do ambiente |
| 01 | Conexão ao modelo semântico |
| 02 | Análise dos dados |
| 03 | Criação das medidas DAX |
| 04 | Validação das medidas |
| 05 | Verificação do PBIP e PBIR |
| 06 | Construção do dashboard |
| 06.1 | Correção das vinculações dos campos |
| 06.2 | Correção da estrutura de filtros |
| 07 | Refinamento visual |

A divisão das instruções permitiu organizar o desenvolvimento em etapas e identificar problemas durante a implementação.

---

## 13. Estrutura PBIP, PBIR e TMDL

Durante o desenvolvimento, o relatório foi salvo utilizando o formato de projeto do Power BI.

| Formato | Responsabilidade |
|---|---|
| PBIP | Referência principal do projeto |
| PBIR | Definição das páginas e elementos visuais |
| TMDL | Representação textual do modelo semântico |
| PBIX | Arquivo consolidado do Power BI |

A utilização do formato PBIP permite trabalhar com arquivos separados para o relatório e o modelo semântico.

### Representação

```text
RimaRank.pbip
|
|-- RimaRank.Report/
|   |
|   |-- definition/
|       |
|       |-- pages/
|           |
|           |-- visuals/
|               |-- visual.json
|
|-- RimaRank.SemanticModel/
    |
    |-- definition/
        |
        |-- tables/
            |-- Batalhas.tmdl
```

As medidas DAX são armazenadas na definição do modelo semântico.

Os elementos visuais são representados por arquivos JSON na estrutura PBIR.

Essa organização permite a edição externa do relatório, respeitando os esquemas definidos pelo Power BI.

---

## 14. Problemas encontrados e soluções

Durante o desenvolvimento, foram identificadas limitações relacionadas à integração entre os servidores MCP e os arquivos do Power BI.

### 14.1. Persistência das medidas DAX

As medidas criadas pelo Modeling MCP estavam inicialmente disponíveis na sessão aberta do Power BI Desktop, mas ainda não estavam persistidas nos arquivos do projeto.

**Solução:** salvar o projeto no Power BI Desktop e verificar a existência das medidas no arquivo Batalhas.tmdl.

### 14.2. Vinculação das medidas aos gráficos

O Unified MCP apresentou limitações na interpretação dos identificadores das medidas armazenadas no formato TMDL.

O problema retornava mensagens FIELD_NOT_FOUND durante a vinculação dos campos.

**Solução:** realizar correções nas referências dos campos presentes na estrutura PBIR, preservando o modelo semântico.

### 14.3. Estrutura do filtro Top N

A geração automática do filtro de ranking produziu uma propriedade incompatível com o esquema JSON utilizado pelo Power BI.

**Solução:** remover a configuração inválida do filtro, preservando o gráfico de ranking e sua ordenação decrescente.

### 14.4. Formatação visual

Durante a primeira renderização, foram identificados problemas de contraste, espaçamento e posicionamento dos elementos.

**Solução:** realizar ajustes na paleta de cores, dimensões dos componentes, formatação dos indicadores e segmentações de dados.

Essas etapas demonstram a importância da validação humana durante o desenvolvimento de soluções assistidas por inteligência artificial.

---

## 15. Identidade visual

A identidade visual do RimaRank foi inspirada na cultura hip-hop e nas batalhas de rima.

O dashboard utiliza uma composição escura com elementos em amarelo, buscando destacar as informações principais e manter a legibilidade dos dados.

### Paleta de cores

| Cor | Hexadecimal | Aplicação |
|---|---|---|
| Preto | #121212 | Fundo da página |
| Cinza escuro | #1E1E1E | Painéis |
| Cinza | #242424 | Cartões |
| Amarelo | #FFCC00 | Indicadores e gráficos |
| Branco | #FFFFFF | Textos principais |
| Cinza claro | #B3B3B3 | Textos secundários |
| Cinza | #383838 | Bordas |

### Princípios utilizados

- Padronização dos elementos visuais.
- Hierarquia das informações.
- Contraste entre textos e fundos.
- Alinhamento dos componentes.
- Organização dos indicadores.
- Utilização consistente da paleta de cores.
- Priorização da leitura dos dados.

---

## 16. Validação do projeto

A validação envolve a conferência dos indicadores, das medidas DAX e da estrutura do relatório.

### Verificação dos resultados

| Verificação | Resultado observado |
|---|---|
| Quantidade de MCs distintos | 40 |
| Soma de vitórias e derrotas | 6.694 |
| Total de batalhas disputadas | 6.694 |
| Taxa de vitórias | 51,48% |
| Quantidade de medidas DAX | 7 |
| Quantidade de cartões | 4 |
| Quantidade de gráficos | 3 |
| Quantidade de tabelas comparativas | 1 |
| Quantidade de segmentações | 3 |

Os resultados apresentados no dashboard são consistentes com os totais observados na base simulada.

A validação estrutural foi realizada por meio do Unified MCP, incluindo a verificação dos arquivos do relatório.

O funcionamento das segmentações e das interações deve ser conferido diretamente no Power BI Desktop.

---

## 17. Como executar o projeto

### Pré-requisitos

- Microsoft Power BI Desktop.
- Git, caso o repositório seja clonado.
- Microsoft Excel ou ferramenta compatível, caso seja necessário editar a base.

Para modificar o projeto utilizando inteligência artificial:

- Antigravity.
- Power BI Modeling MCP.
- Power BI Unified MCP.
- Node.js.
- npm.

### 17.1. Clonar o repositório

```bash
git clone https://github.com/natan-costa01/RimaRank.git
cd RimaRank
```

### 17.2. Abrir o dashboard

Acesse a pasta `dashboard` e abra:

```text
RimaRank.pbix
```

O arquivo pode ser visualizado diretamente no Power BI Desktop, sem necessidade de configurar os servidores MCP.

### 17.3. Editar o projeto

Para trabalhar com os arquivos editáveis do relatório, abra:

```text
RimaRank.pbip
```

Mantenha as pastas RimaRank.Report e RimaRank.SemanticModel junto ao arquivo PBIP.

### 17.4. Atualizar a base de dados

A base está localizada em:

```text
data/Batalhas_de_Rima.xlsx
```

Caso o Power BI solicite a atualização da origem dos dados, configure o caminho do arquivo Excel no Power Query.

### 17.5. Configurar os servidores MCP

Para utilizar a automação do projeto, configure os servidores Modeling MCP e Unified MCP no Antigravity.

Os caminhos dos executáveis e dos diretórios autorizados devem ser adaptados ao ambiente local.

Consulte o GEMINI.md e as skills antes de executar operações sobre o modelo ou relatório.

---

## 18. Estrutura do projeto

```text
RimaRank/
|
|-- .agents/
|   |
|   |-- skills/
|       |
|       |-- rimarank-analise-dados/
|       |   |-- SKILL.md
|       |
|       |-- rimarank-dax-powerbi/
|       |   |-- SKILL.md
|       |
|       |-- rimarank-visualizacao/
|       |   |-- SKILL.md
|       |
|       |-- rimarank-pbir-unified/
|           |-- SKILL.md
|
|-- data/
|   |-- Batalhas_de_Rima.xlsx
|
|-- dashboard/
|   |-- RimaRank.pbip
|   |-- RimaRank.pbix
|   |-- RimaRank.Report/
|   |-- RimaRank.SemanticModel/
|
|-- img/
|   |-- dashboard.png
|
|-- .gitignore
|-- GEMINI.md
|-- README.md
```

### Organização dos arquivos

| Arquivo ou diretório | Responsabilidade |
|---|---|
| .agents/skills | Instruções específicas para o agente |
| GEMINI.md | Contexto e regras gerais do projeto |
| data | Armazenamento da base de dados |
| dashboard | Arquivos do Power BI |
| RimaRank.Report | Estrutura do relatório |
| RimaRank.SemanticModel | Definição do modelo semântico |
| img | Evidências visuais |
| .gitignore | Exclusão de arquivos locais do versionamento |
| README.md | Documentação do projeto |

---

## 19. Limitações do projeto

O RimaRank é um projeto acadêmico desenvolvido para demonstrar conceitos de Business Intelligence e integração com inteligência artificial.

Suas principais limitações são:

- Utilização de dados fictícios.
- Ausência de integração com fontes oficiais.
- Ausência de atualização automática dos resultados.
- Período de análise limitado entre 2021 e 2025.
- Utilização de uma única tabela.
- Dependência do Power BI Desktop.
- Limitações de compatibilidade entre servidores MCP e versões do Power BI.
- Necessidade de validação humana das operações realizadas pela inteligência artificial.

Os resultados apresentados não devem ser utilizados para avaliar oficialmente a carreira ou o desempenho dos artistas mencionados.

---

## 20. Considerações finais

O RimaRank demonstra a aplicação prática de conceitos de Business Intelligence, análise de dados e inteligência artificial na construção de um dashboard interativo.

A utilização de medidas DAX permite transformar registros estruturados em indicadores de desempenho, possibilitando diferentes perspectivas de análise.

A integração entre o Antigravity e os servidores MCP permitiu automatizar etapas de exploração dos dados, modelagem e construção dos elementos visuais.

Durante o desenvolvimento, foram identificadas limitações que exigiram correções na estrutura do projeto, demonstrando que a utilização de inteligência artificial não elimina a necessidade de compreender, testar e validar as soluções desenvolvidas.

O projeto reúne conhecimentos de análise de dados, desenvolvimento de software, engenharia de prompts, modelagem semântica e visualização de informações.

---

<div align="center">

### Evidências visuais

#### Dashboard RimaRank

Visão geral dos indicadores, evolução temporal, ranking dos participantes, distribuição regional e tabela comparativa.

![Dashboard RimaRank](img/dashboard.png)

---

**RIMARANK**

Projeto de Business Intelligence

Power BI • Antigravity • Model Context Protocol

Técnico em Desenvolvimento de Sistemas

**SENAI — 2026**

Desenvolvido por Natan Silva da Costa

https://github.com/natan-costa01

</div>
