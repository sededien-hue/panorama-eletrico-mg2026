# Notas metodológicas do dashboard

## O que cada indicador mede

- **Geração e consumo:** fluxos anuais de energia, em GWh.
- **Capacidade instalada:** potência, em MW.
- **Unidades consumidoras:** estoque observado em dezembro.

Totais e componentes de classificações diferentes não devem ser somados entre si.

## Agrupamentos de fontes

- **Biomassa:** bagaço de cana, lenha, licor preto e outras fontes renováveis.
- **Derivados do petróleo:** óleo diesel, óleo combustível, gás de coqueria e outras fontes não renováveis. O rótulo mantém o agrupamento histórico do estudo; portanto, inclui componentes que não são exclusivamente derivados de petróleo.

## Como ler os rankings

Cada posição compara as 27 UFs para o mesmo ano e indicador, desde que os dados estejam disponíveis na mesma unidade. A posição é calculada como **1 + o número de UFs com valor maior**; por isso, UFs empatadas compartilham a posição.

Os gráficos exibem no máximo seis UFs com valores positivos. Esse limite afeta apenas quais UFs aparecem no gráfico: a posição considera as 27 UFs. Quando há empate no corte das seis, a ordem alfabética define somente a ordem de exibição. Minas Gerais continua com sua posição indicada no texto mesmo quando não aparece entre as seis UFs do gráfico.

A consulta e a base completa mantêm as 27 UFs. Valores zero observados são preservados, mas ficam sem posição; ausências também não recebem posição. Geração total e geração de cada fonte têm rankings próprios.

## Fontes e rastreabilidade

- **Geração por fonte:** série revisada da **Empresa de Pesquisa Energética (EPE)**, consultada no Capítulo 8, Tabela 8.8, e conciliada com a Tabela 8.1.4.a. Os totais publicados pela EPE são preservados.
- **Consumo total:** arquivo `Consumo estadual ranking.xlsx`.
- **Consumo por classe e dados industriais:** consolidação do estudo. A consulta identifica, para cada observação, o arquivo, a aba e a tabela de origem.
- **Consumo per capita:** série revisada do arquivo `01_ Dados Oficiais Resumo Exec Eletrico MG 2026 [ Atualizar ].xlsx`.
- **Consumidores industriais por mercado:** a consulta identifica a respectiva base mensal.

## Precisão, agregações e gráficos

Os valores exibidos são arredondados; os CSVs da consulta mantêm a precisão numérica da base. Ausências não são convertidas em zero.

O Brasil na geração por fonte corresponde à soma das UFs. As participações usam como denominador o total publicado. O ranking de consumo por classe usa a base mensal por classe fornecida, agregada e conciliada com os 297 totais estaduais e com os totais por classe de Minas Gerais e do Brasil.

Geração e capacidade são apresentadas em áreas empilhadas. Consumo e unidades consumidoras são apresentadas em linhas com escala comum. Os quatro históricos completos usam escalas não negativas; no detalhe individual, a escala pode se ajustar à fonte ou classe selecionada. Barras de composição e rankings usam a mesma origem quantitativa para permitir comparação de volumes. Pequenos resíduos numéricos de conciliação permanecem documentados.

## Consumo por classe e UF

A consulta adicional usa o arquivo mensal fornecido, agregado por ano e UF em GWh. Todos os agregados têm valores nos doze meses. Células vazias em recortes detalhados não são convertidas em zero; esses recortes não são tratados como séries completas.

Os dados adicionais estão disponíveis no painel e nos CSVs. O Excel para download permanece como a versão consolidada preservada.

## Escopo e limites desta versão

- Os mercados livre e cativo referem-se exclusivamente à indústria; não representam o consumo total estadual por mercado.
- A base consolidada contém consumidores industriais por mercado. O dado não é estimado e, quando disponível, aparece em coluna própria no quadro industrial.
- A aba **Consumo** inclui os oito grupos industriais e o quadro de mercados. A conciliação permanece separada dos grupos.
- A aba **Rankings e comparações** usa a classe Industrial anual e não mistura esse dado com o total calculado por mercado.
- O consumo per capita usa somente a série revisada em kWh por habitante, combinando consumo e população do mesmo ano. A edição da fonte populacional citada no texto ainda precisa ser conciliada.
- Registros históricos e pendentes aparecem identificados na consulta do acervo e não alimentam as figuras.
- O PIB de Minas Gerais aparece na aba socioeconômica, a preços de 2010, conforme a Tabela 23, com cobertura até 2023 e a referência corrigida. As colunas divergentes do PIB do Brasil não são usadas para comparação.
- A referência da capacidade instalada está em conferência.
- O dashboard não apresenta diagrama de Sankey nem calcula intercâmbio como diferença entre geração e consumo.
