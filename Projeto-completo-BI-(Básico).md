## INTRODUÇÃO

Este projeto foi desenvolvido com o objetivo de auxiliar a direção e demais interessados a tomar decisões mais precisas e rápidas em suas atividades diárias. O relatório resultante deste projeto aborda aspectos cruciais para o negócio, tais como duplicatas, faturamento, descontos, juros, pagamentos parciais e carteira de clientes, entre outros. Com a implementação desse processo de ETL e BI, será possível obter uma visão abrangente e atualizada das informações, proporcionando uma base sólida para a tomada de decisões estratégicas.

**Observações importantes:** _Primeiro projeto feito em ambiente de produção e em constante evolução._

## ARQUITETURA DO PROJETO

**Ferramentas:** Banco de dados relacional (Firebird), Pentaho PDI, Jupyter Notebook, Google BigQuery, Looker Studio. 
**Vias gerais o projeto tem o seguinte fluxo (Nesta ordem):** View, Pentaho, Jupyter Notebook, Looker Studio.

## PROCESSO
Foi criado dentro do banco de dados três views: faturado, duplicata, carteira.

**VIEW FATURADO**

Link pastebin: https://pastebin.com/pkLaTtnF <b>
Joins: 14

**VIEW DUPLICATA**

Link pastebin: https://pastebin.com/NrkH7LCb
Joins: 9 com 1 subselect

**VIEW CARTEIRA**

Link pastebin: https://pastebin.com/SLuBy04y
Joins: 15


