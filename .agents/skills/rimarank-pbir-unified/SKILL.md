
---
name: rimarank-pbir-unified
description: Automatizar a criação de páginas e visuais do RimaRank no formato PBIP/PBIR utilizando o Power BI Unified MCP, com validação, segurança e sincronização.
---

# Skill: Power BI Unified MCP + autoria PBIR

## Quando usar

Após as medidas DAX estarem criadas, validadas
e salvas no projeto PBIP.

## Responsabilidade

O powerbi-unified-mcp edita a estrutura PBIR
armazenada nos arquivos do projeto.

É responsável por:

- Criação de páginas.
- Criação de gráficos.
- Vinculação de campos e medidas.
- Formatação.
- Filtros.
- Organização do layout.

Não modifica diretamente o canvas de um PBIX aberto.
Não utiliza o diálogo do Windows para importar Excel.

## Diretório autorizado

D:\Natan - Antigravity\MCP_Server\RelatoriosPowerBI

## Pré-condições rigorosas

1. Existe o arquivo RimaRank.pbip dentro de uma pasta
   autorizada por POWERBI_REPORT_ROOTS.
2. Existe RimaRank.Report/definition/.
3. Existe uma referência válida ao modelo semântico.
4. O usuário salvou o PBIP após a criação das medidas.
5. Não existem alterações pendentes no Desktop que
   possam sobrescrever as edições externas.
6. O Unified MCP está conectado no modo safe-write.
7. Verificar get_capabilities e get_diagnostics,
   caso estejam disponíveis.
8. Criar checkpoint ou cópia de segurança antes
   de modificar os arquivos PBIR.

## Ferramentas úteis

Verificar o catálogo real antes de utilizar:

- get_capabilities
- get_diagnostics
- list_report_projects
- get_report_project
- open_report_project
- list_pages
- inspect_report
- create_page
- create_textbox
- create_visual
- bind_visual_fields
- set_visual_formatting
- update_visual_layout
- apply_theme
- validate_report

Não inventar ferramentas indisponíveis.

## Sequência operacional

1. Confirmar o caminho absoluto de RimaRank.pbip.
2. Verificar o diretório autorizado.
3. Inspecionar as páginas existentes.
4. Criar a página Dashboard RimaRank, caso não exista.
5. Consultar a skill rimarank-visualizacao.
6. Criar o cabeçalho e os quatro cartões.
7. Criar o gráfico de evolução anual.
8. Criar o gráfico Top 10 MCs por vitórias.
9. Criar o gráfico de vitórias por região.
10. Criar a tabela comparativa.
11. Criar os três filtros interativos.
12. Aplicar a identidade visual definida.
13. Organizar os elementos sem sobreposição.
14. Adicionar o aviso de dados fictícios.
15. Validar a estrutura PBIR.
16. Apresentar os elementos criados e os erros encontrados.

## Sincronização com Power BI Desktop

Antes de editar PBIR:

- Solicitar ao usuário salvar o Power BI Desktop.
- Confirmar que as medidas estão persistidas.

Depois de editar PBIR:

- Utilizar Aplicar alterações externas, caso a versão
  do Power BI ofereça essa funcionalidade.
- Caso contrário, fechar o relatório sem sobrescrever
  os arquivos modificados externamente e reabrir
  RimaRank.pbip.
- Verificar os visuais e testar os filtros.
- Não salvar uma sessão antiga por cima dos arquivos
  modificados externamente.

## Segurança e tratamento de erros

- Respeitar POWERBI_REPORT_ROOTS.
- Utilizar somente o modo safe-write.
- Não utilizar o modo full.
- Não excluir páginas existentes.
- Não recriar o modelo semântico.
- Não modificar a planilha original.
- Não criar relacionamentos.
- Não publicar o relatório.
- Não modificar arquivos fora do projeto.
- Não inventar resultados ou operações bem-sucedidas.
- Informar ferramentas ou visuais não suportados.
- Utilizar alternativas nativas quando necessário.
- Utilizar o Modeling MCP diretamente para DAX
  quando houver incompatibilidade entre versões.

## Fontes técnicas

https://github.com/amritauji/powerbi-unified-mcp

https://learn.microsoft.com/power-bi/developer/projects/projects-external-editing
