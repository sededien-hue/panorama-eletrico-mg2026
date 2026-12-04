# Panorama do Setor Elétrico de Minas Gerais

Entrega para a Diretoria de Energia / SEDE-MG, preparada em 03/12/2026.
Ano-base 2025; séries elétricas de 2015 a 2025 e PIB até 2023.

## Usar o dashboard

Extraia o ZIP inteiro e abra `site/ABRIR_DASHBOARD.html` no navegador.
O arquivo contém o programa e os dados para uso sem internet. Mantenha
`site/dados` para acessar também a planilha Excel disponível para download.

Para hospedagem institucional, publique somente o conteúdo de `site`;
a página inicial é `index.html`. Não publique `manutencao`.
O site pronto é estático, sem backend, banco de dados ou CDN executável.

## Conteúdo da entrega

- `site`: aplicação pronta para hospedagem, versão portátil e Excel.
- `manutencao/projeto`: código, estilos e ferramentas de atualização.
- `manutencao/dados`: base consolidada, base original e arquivos de origem
  e conferência fornecidos, sem modificações nas planilhas.
- `manutencao/documentacao`: metodologia, testes, catálogo e integridade.
- `manutencao/referencias visuais`: referências usadas na revisão.
- `manutencao/ferramentas/verificar_pacote.py`: conferência dos arquivos.

O catálogo `manutencao/documentacao/CATALOGO_FONTES.json` identifica o papel,
o hash, as abas e as tabelas de cada arquivo incluído. A procedência dos
registros também permanece na consolidada e nas consultas do dashboard.

O lembrete `manutencao/documentacao/MEMORIA_DO_DASHBOARD.txt` resume o que
foi desenvolvido, os cuidados com o código, as verificações e um texto
pronto para solicitar revisão a outra IA.

## Dados e limites

O Excel consolidado foi preservado. A consulta adicional de consumo anual
por classe e UF, com 2.376 observações agregadas da fonte mensal fornecida,
está nos dados do painel e nos CSVs; ela não foi acrescentada ao Excel.
Consumo industrial por mercado livre/cativo não representa o consumo total
estadual por mercado. Não preencher ausências com zero ou estimativas.

Amazonas em 2016 tem cobertura parcial no detalhamento industrial por
atividade; esse recorte não deve ser apresentado como um total anual
completo. Isso não implica ausência geral de dados da Região Amazônica.
As notas de origem e demais limites estão em `METODOLOGIA.txt` e nos
relatórios de validação, dentro de `manutencao/documentacao`.

## Manutenção e GitHub

Consulte `manutencao/documentacao/GUIA_TI.md` antes de atualizar dados ou
recompilar. Servir o site pronto não exige o ambiente que o compilou.
A compilação homologada usa Node e o plugin Data 1.2.3-winfix.1; não foi
homologada uma compilação independente somente com npm em outra máquina.

Nenhum repositório remoto foi criado nem recebeu arquivos. A conta e o
repositório da Diretoria serão confirmados pela responsável. O fluxo está
em `manutencao/documentacao/GITHUB.md`. O envio à TI também não foi realizado.
