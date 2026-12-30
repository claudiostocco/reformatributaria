# Ajustes para a reforma tributária

1. Tag **cMunFGIBS** ---> Informar o município de ocorrência do fato gerador do IBS / CBS.
    Campo preenchido somente quando “indPres = 5 (Operação presencial, fora do estabelecimento)”, e não estiver preenchido o endereço do destinatário (grupo: E05) nem o local de entrega

2. Tag **tpNFDebito** ou **tpNFCredito** ---> Tipo de Nota de Débito/Crédito.
    Necessário Criar no Easy infraestrutura, na Natureza da operação verificar se a finalidade (FINNFE) for 5 (=Nota de crédito) ou 6 (Nota de débito) alimentar o campo "TIPODEBCRED" da tabela "NFCDCNFE" com o respectivo valor, conforme a tabela abaixo:

    #### Nota de Débito

    | ID | Descrição |
    | --- | --- |
    | 01 | Transferência de créditos para Cooperativas |
    | 02 | Anulação de Crédito por Saídas Imunes/Isentas |
    | 03 | Débitos de notas fiscais não processadas na apuração |
    | 04 | Multa e juros |
    | 05 | Transferência de crédito na sucessão |
    | 06 | Pagamento antecipado |
    | 07 | Perda em estoque (Perecimento, Perda, Furto, Roubo) |
    | 08 | Desenquadramento do SN |
    | 09 | Retorno por recusa parcial na entrega (emitida pelo Destinatário) |

    #### Nota de Crédito

    | ID | Descrição |
    | --- | --- |
    | 01 | Multa e juros |
    | 02 | Apropriação de crédito presumido de IBS sobre o saldo devedor na ZFM (art. 450, § 1º, LC 214/25) |
    | 03 | Retorno por recusa total na entrega ou por não localização do destinatário na tentativa de entrega |
    | 04 | Redução de valores ou quantidades |
    | 05 | Transferência de crédito na sucessão |
    | 06 | Retorno por recusa parcial na entrega |

3. Tag **indIntermed** ---> Indicador de intermediador/marketplace: 0=Operação sem intermediador (em site ou plataforma própria) 1=Operação em site ou plataforma de terceiros. (Tabela NFCDCNFE)

4. Tag **gCompraGov** ---> **tpEnteGov**, **pRedutor**, **tpOperGov**. (Tabela NFCDCNFE)

5. Tag **tpRegimeIBSCBS** ---> Tipo de Regime de Apuração do IBS e da CBS. (Por empresa)

    | ID | Descrição |
    | --- | --- |
    | 1 | Contribuinte do Simples Nacional (CRT=1 ou 2) com opção pelo regime regular do IBS e da CBS |
    | 2 | Contribuinte do Regime Normal (CRT=3) com opção pendente pelo CRT=”1-Simples Nacional” sem regime regular do IBS e da CBS |
    | 3 | Contribuinte do Regime Normal (CRT=3) com opção pendente pelo CRT=”2-Simples Nacional, excesso sublimite de receita bruta” sem regime regular do IBS e da CBS |
    | 4 | Contribuinte do Regime Normal (CRT=3) com opção pendente pelo Simples Nacional (CRT=1 ou 2), com regime regular do IBS e da CBS |

6. Para o cálculo do IBS, vale o município e o estado de destino da operação (ou seja, onde ocorre a entrega, o consumo ou o domicílio do cliente/destinatário), e não o do emitente do Documento Fiscal Eletrônico (DF-e). A Reforma Tributária adota o princípio do destino.

    **Como o DF-e identifica o "Destino" na prática?**

    De acordo com o Art. 11 da LC 214/2025, o endereço que define as alíquotas estadual e municipal varia conforme o tipo de operação e os campos preenchidos no documento fiscal:

    |Tipo de Operação|Qual município/UF define a alíquota do IBS?|Reflexo no DF-e (NF-e / NFC-e / CT-e / NFS-e)|
    |---|---|---|
    |**Venda presencial (Balcão / Retirada)**|Local da retirada (onde o cliente pegou o produto).|Nesse caso específico, como a entrega ocorre na loja, o destino coincide com o município do emitente.|
    |**Venda com entrega (Frete CIF ou FOB)**|Local da entrega final do bem.|Vale o endereço do destinatário ou, se informado, o grupo específico de Local de Entrega no XML.|
    |**Serviços presenciais**|Local da execução do serviço (ex.: consulta, oficina, salão).|Informado no campo de município de incidência/consumo da NFS-e.|
    |**Serviços ligados a imóveis / Eventos**|Local do imóvel (obra, reforma) ou do evento.|Município onde o bem imóvel ou o evento está localizado.|
    |**Serviços à distância e intangíveis**|Domicílio principal do adquirente/tomador.|Endereço cadastral do tomador/cliente (ou da matriz, em compras centralizadas de contribuintes).|
    |**Transporte de cargas (CT-e)**|Local onde termina o transporte (entrega da carga).|Município de término da prestação indicado no CT-e.|


7. Tag **gPagAntecipado** ---> Referência a uma NF-e (modelo 55) emitida anteriormente, referente a pagamento antecipado.

8. A fórmula da **Alíquota Efetiva Global** do Simples Nacional (Art. 18 da LC nº 123/2006) é a mesma base para calcular **tanto o `pIBSSN` quanto o `pCBSSN`**.

    O cálculo acontece em **duas etapas**:

    1. **Alíquota Efetiva Global (igual para ambos, por Anexo/atividade do item):**
    $$\text{Alíquota Efetiva Global} = \frac{(\text{RBT12} \times \text{Alíquota Nominal}) - \text{Parcela a Deduzir}}{\text{RBT12}}$$

    2. **Desmembramento pela tabela de repartição (Anexos da LC nº 123/2006):**
    - **`pIBSSN`** = $\text{Alíquota Efetiva Global} \times \text{Percentual de Repartição do IBS}$
    - **`pCBSSN`** = $\text{Alíquota Efetiva Global} \times \text{Percentual de Repartição da CBS}$

    ---

    Esses três elementos vêm do **Art. 18 e dos Anexos I a V da LC nº 123/2006** (com o ajuste de janela do RBT12 trazido pela **LC nº 214/2025**):
    #### RBT12: 
        Receita Bruta Total dos últimos 12 meses
    #### Alíquota Nominal: 
        É o **percentual tabelado** na linha da **faixa de faturamento** (1ª a 6ª faixa) em que o seu `RBT12` se enquadra, dentro do **Anexo** correspondente à atividade do item (Anexos I a V da LC nº 123/2006: Comércio, Indústria ou Serviços).
    #### Parcela a Deduzir (PD): 
        É um **valor fixo em reais (R\$)** que também vem tabelado na mesma linha da faixa do Anexo (na 1ª faixa é **R\$ 0,00**).

    ### Pontos de atenção
    - **Atividades diferentes (`cAtivSN`):** Se a empresa opera em mais de um Anexo (ex.: comércio no Anexo I e serviço no Anexo III), cada Anexo tem sua própria Alíquota Nominal, Parcela a Deduzir e percentuais de repartição — logo, o cálculo é feito conforme o Anexo do item.
    - **Exceções da NT 2026.005 / transição:** Em situações específicas (como exportação, imunidade/isenção, tributação monofásica ou compras governamentais nos anos de transição 2027/2028), a regra de validação pode exigir zerar ou ajustar `pIBSSN` e/ou `pCBSSN`.




