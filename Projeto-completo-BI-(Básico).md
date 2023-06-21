## INTRODUÇÃO

Este projeto foi desenvolvido com o objetivo de auxiliar a direção e demais interessados a tomar decisões mais precisas e rápidas em suas atividades diárias. O relatório resultante deste projeto aborda aspectos cruciais para o negócio, tais como duplicatas, faturamento, descontos, juros, pagamentos parciais e carteira de clientes, entre outros. Com a implementação desse processo de ETL e BI, será possível obter uma visão abrangente e atualizada das informações, proporcionando uma base sólida para a tomada de decisões estratégicas.

**Observações importantes:** _Primeiro projeto feito em ambiente de produção e em constante evolução._

## ARQUITETURA DO PROJETO

**Ferramentas:** Banco de dados relacional (Firebird), Pentaho PDI, Jupyter Notebook, Google BigQuery, Looker Studio. 
**Vias gerais o projeto tem o seguinte fluxo (Nesta ordem):** View, Pentaho, Jupyter Notebook, Looker Studio.

## PROCESSO
Foi criado dentro do banco de dados três views: faturado, duplicata, carteira.
**VIEW FATURADO**
`
SELECT
    'FATURADO' AS tipo,
    nfi.estab AS estab,
    nfc.numerocm AS cod_cliente,
    mov.nome AS nome_cliente,
    CASE
        WHEN strlen(mov.cnpjf) <=11 THEN 'Fisica'
        WHEN strlen(mov.cnpjf) >11 THEN 'Juridica' END AS tipo_cliente,
    cid.nome AS cidade,
    cid.uf AS uf,
    pais.nome AS pais,
    nfc.represent AS cod_repres,
    pre.descricao AS nome_repres,
    CASE
	WHEN nfi.dtemissao BETWEEN '01.05.2012' AND '30.04.2013' THEN 'SAFRA 2012-2013'
	WHEN nfi.dtemissao BETWEEN '01.05.2013' AND '30.04.2014' THEN 'SAFRA 2013-2014'
	WHEN nfi.dtemissao BETWEEN '01.05.2014' AND '30.04.2015' THEN 'SAFRA 2014-2015'
	WHEN nfi.dtemissao BETWEEN '01.05.2015' AND '30.04.2016' THEN 'SAFRA 2015-2016'
	WHEN nfi.dtemissao BETWEEN '01.05.2016' AND '30.04.2017' THEN 'SAFRA 2016-2017'
        WHEN nfi.dtemissao BETWEEN '01.05.2017' AND '30.04.2018' THEN 'SAFRA 2017-2018'
        WHEN nfi.dtemissao BETWEEN '01.05.2018' AND '30.04.2019' THEN 'SAFRA 2018-2019'
        WHEN nfi.dtemissao BETWEEN '01.05.2019' AND '30.04.2020' THEN 'SAFRA 2019-2020'
        WHEN nfi.dtemissao BETWEEN '01.05.2020' AND '30.04.2021' THEN 'SAFRA 2020-2021'
        WHEN nfi.dtemissao BETWEEN '01.05.2021' AND '30.04.2022' THEN 'SAFRA 2021-2022'
        WHEN nfi.dtemissao BETWEEN '01.05.2022' AND '30.04.2023' THEN 'SAFRA 2022-2023'
        WHEN nfi.dtemissao BETWEEN '01.05.2023' AND '30.04.2024' THEN 'SAFRA 2023-2024'
        END AS safra,
    CASE
        WHEN nfc.notaconf IN (1,13,20,50,106,107,308,352) THEN 'SAIDA' ELSE 'DEVOLUCAO' END AS e_s,
    nfc.nota AS nf_fatura_pedido,
    nfi.item AS cod_item,
    ima.descricao AS desc_item,
    ima.unidade AS medida,
    CASE
    	WHEN nfc.notaconf IN (1,13,20,50,106,107,308,352) THEN REPLACE(CAST(COALESCE(nfi.quantidade, 0) AS DECIMAL(10,2)),'.',',')
    	ELSE REPLACE(CAST(COALESCE(-1 * nfi.quantidade, 0) AS DECIMAL(10,2)),'.',',') END AS qtd_item,
    REPLACE(CAST(COALESCE(nfi.valororiginal,0) AS DECIMAL(10,2)),'.',',') AS vlr_uni_vendido,
    REPLACE(CAST(COALESCE(tpi.preco,0) AS DECIMAL (10,2)),'.',',') AS vlr_uni_tabela,
    img.descricao AS desc_grupo,
    itau.grupocomercial AS grupo_cat,
    uti.descricao AS marca,
    (EXTRACT(YEAR FROM nfi.dtemissao)||'-'||EXTRACT(MONTH FROM nfi.dtemissao)||'-'||EXTRACT(DAY FROM nfi.dtemissao)) AS dtemissao,
    EXTRACT(MONTH FROM nfi.dtemissao) AS mes,
    EXTRACT(YEAR FROM nfi.dtemissao) AS ano,
    CASE
        WHEN nfc.notaconf in (1,13,20,50,106,107,308,352)
        THEN (nfi.valortotal-(nfi.valortotal*(nfc.valorprodbruto-nfc.valorprod)/nfc.valorprodbruto))
        ELSE -1*(nfi.valortotal-(nfi.valortotal*(nfc.valorprodbruto-nfc.valorprod)/nfc.valorprodbruto))
        END AS valor,
    re.regional AS regional,
    pc.descricao AS perfil
FROM nfitem nfi
    LEFT JOIN nfcab nfc ON nfi.seqnota = nfc.seqnota AND nfi.estab = nfc.estab
    LEFT JOIN itemagro ima ON nfi.item = ima.item
    LEFT JOIN itemgrupo img ON ima.grupo = img.grupo
    LEFT JOIN nfcfg nfg ON nfc.notaconf = nfg.notaconf
    LEFT JOIN preprese pre ON nfc.represent = pre.represent
    LEFT JOIN contamov mov ON nfc.numerocm = mov.numerocm
	LEFT JOIN cidade cid ON mov.cidade = cid.cidade
    LEFT JOIN rtvregional re ON nfc.represent = re.cod_repres
    LEFT JOIN perfilcliente pc ON mov.perfillimitecred = pc.codigo
    LEFT JOIN safras saf ON nfi.safra = saf.safra
    LEFT JOIN tabprecoitem tpi ON nfi.tabelapreco = tpi.tabela
    	AND nfi.estab = tpi.estab
    	AND nfi.item = tpi.item
    LEFT JOIN pais ON cid.pais = pais.pais
    LEFT JOIN itemagro_u itau ON nfi.item = itau.item
    LEFT JOIN u_itemfamilia uti ON uti.u_itemfamilia_id = itau.u_itemfamilia_id 
WHERE
    nfc.notaconf in (1,2,3,13,20,50,63,89,105,106,107,308,352)
    AND ima.grupo in (8,9,11,21,22,24)
    AND nfi.dtemissao >= '01-01-2000'
    AND nfi.estab in (101, 102, 103)
`
