* **Carrinho - API Pública**

    * ### Funções GET
        
        * ### [GET] Produtos: 
            Retorna todos os produtos cadastrados no sistema.
            * **URL**: [url]/api/carrinho/produtos: URL para acessar o método GET
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.

            * **Retorno**: Será retornado um objeto JSON com os seguinte campos:
                 * codigo - String: Código correspondente ao produto
                 * codigoNcm - String: Código correspondente ao ncm do produto
                 * codigoTipoProduto - String: Código correspondente ao tipo de produto
                 * estoqueAtual - Long: Número referente ao estoque atual de produtos
                 * id - Long: primary key do produto no banco de dados
                 * idNcm - Long: primary key do ncm no banco de dados
                 * idTipoProduto - Long: primary key do tipo de produto no banco de dados
                 * idUnidade - Long: primary key da unidade do produto no banco de dados
                 * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.
                 * nome - String: Nome do Produto.
                 * nomeNcm - String: Nome do Ncm.
                 * tipoProduto: Nome do Tipo de Produto. 

            * JSON
            > Modelo do JSON de Retorno:
            
                      [{"codigo":2332,
                        "codigoNcm":12,
                        "codigoTipoProduto":33,
                        "estoqueAtual":3,
                        "id":745,
                        "idNcm":1292,
                        "idTipoProduto":98,
                        "idUnidade":99,
                        "mensagemRetorno":"Registros carregados com sucesso",
                        "nome":"Produto Teste",
                        "nomeNcm":"Ncm Teste",
                        "tipoProduto":"Tipo Produto Teste",
                        "unidade":"kg",
                        "valorUnitarioMedio":566,00}]
***
        * ### [GET] Pedidos: 
        Retorna todos os pedidos cadastrados no sistema.

            * **URL**: [url]/api/carrinho/pedidos: URL para acessar o método GET
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
                * pedido - String: parâmetro para filtrar um pedido específico pelo número.
                * destinatario- String: Cpf ou cpnj do destinatário.
                * emissaoInicio- String: [DD/MM/AAAA] Filtro por período, retornará todas os pedido a partir da data.
                * emissaoTermino- String: [DD/MM/AAAA] Filtro por período, retornará todas os pedido até a data.

            * **Retorno**: Será retornado um objeto JSON com os seguinte campos:
                 * id - Long: primary key do pedido no banco de dados.
                 * numero - String: Número correspondente ao pedido no erp.
                 * codigoVenda - String: Número correspondente ao contas a receber (Venda) no erp.
                 * totalPedido - Double: valor total do pedido.
                 * desconto - Double: valor total de desconto no pedido.
                 * frete - Double: valor total de frete no pedido pedido.
                 * status - Long: status atual do pedido.
                 * valorVenda - Double: Valor total da venda atrelada ao pedido.
                 * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.
                 * items:
                     * id - Long: primary key do item no banco de dados.
                     * nome - String: nome do item.
                     * unidade - String: tipo de unidade referente ao item.
                     * quantidade - Double: quantidade do item específico no pedido.
                     * valorUnitario - Double: valor unitário do item em questão.
                     * valorTotal - Double: valor total do item específico.

            * JSON
            > Modelo do JSON de Retorno:
            
                      [{"id":23,
                        "numero":"3344",
                        "totalPedido":150.00,
                        "status":0,
                        "valorVenda":150.00,
                        "mensagemRetorno":"Registros carregados com sucesso",
                        "items":
                            [{"id":121,
                              "nome":"Produto Teste",
                              "unidade":"kg",
                              "quantidade":10,
                              "valorUnitario":10,00,
                              "valorTotal":100,00},
                              {"id":334,
                              "nome":"Produto Teste 2",
                              "unidade":"peca",
                              "quantidade":1,
                              "valorUnitario":50,00,
                              "valorTotal":50,00}]
                      }]
***
        * ### [GET] Cupom: 
        Retorna informações sobre o cupom (se atualmente é válido, data de expiração, etc).
            * **URL**: [url]/api/carrinho/cupom: URL para acessar o método GET
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
                * codigo - String: Deve ser enviada o código do cupom a ser consultado.

            * **Retorno**: Será retornado um objeto JSON com os seguinte campos:
                 * id - Long: primary key do CUpom no banco de dados
                 * nome - String: Nome do cupom
                 * cupomValido - Boolean: Referente ao status atual do cupom (true=cupom válido, false=cupom expirado)
                 * desconto - String: Referente ao valor percentual de desconto concedido pelo cupom.
                 * dataExpiracao - String: Data referente a data de expiração do cupom (null caso o cupom não expire)
                 * descricao - String: descrição do cupom determinado.
                 * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.

            * JSON
            > Modelo do JSON de Retorno:
            
                      [{"id":2332,
                        "nome":"Cupom de Teste",
                        "cupomValido":true,
                        "dataExpiracao":"30/07/2016",
                        "descricao":"Descrição de Teste",
                        "mensagemRetorno":"Registros carregados com sucesso"}]
***

        * ### [POST] Atualizar status do pedido: 
        Responsavel por atualizar o status do carrinho
            * **URL**: [url]/api/carrinho/atualizaStatus: URL para acessar o método POST
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
                * pedido- String: Numero do pedido oferecido pelo erp.
                * status- String: Novo status do pedido, podendo ser:
	               inicial : 1001
	               pago : 1002
	               faturado : 1003
	               cancelado : 1004
	               expedido : 1005
	               entregue : 1006


            * **Retorno**: Será retornado um objeto JSON com os seguinte campos:
                 * id - Long: primary key do CUpom no banco de dados
                 * nome - String: Nome do cupom
                 * cupomValido - Boolean: Referente ao status atual do cupom (true=cupom válido, false=cupom expirado)
                 * desconto - String: Referente ao valor percentual de desconto concedido pelo cupom.
                 * dataExpiracao - String: Data referente a data de expiração do cupom (null caso o cupom não expire)
                 * descricao - String: descrição do cupom determinado.
                 * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.

            * JSON
            > Modelo do JSON de Retorno:
            
                      [{"id":2332,
                        "nome":"Cupom de Teste",
                        "cupomValido":true,
                        "dataExpiracao":"30/07/2016",
                        "descricao":"Descrição de Teste",
                        "mensagemRetorno":"Registros carregados com sucesso"}]
***
    * ### Funções POST
        
        * ### [POST] Salvar Pedidos: 
        Envia uma lista de pedidos a serem salvos no sistema.
            * **URL**: [url]/api/carrinho/salvaPedido: URL para acessar o método POST
            * **Parâmetros** (Array JSON, cada objeto na lista é um pedido):
                * efkPedido - String: referente a id externa do pedido.
                * **numero (Obrigatório)** - String: código para identificar o pedido no sistema.
                * **totalPedido (Obrigatório)** - String: valor total do pedido.
                * **desconto (Obrigatório)** - Double: valor total de desconto no pedido.
                * **frete (Obrigatório)** - Double: valor total de frete no pedido pedido.
                * cupomUtilizado - String: Preencher com o cupom utilizada no pedido, caso tenho.
                * **codigoPagSeguro (Obrigatório)** - String: código de controle da transação enviada pelo pagseguro.
                * **status (Obrigatório)** - Integer: status atual do pedido.
                    * 1001: Status de emitido
                    * 1002: Status de pedido pago.
                * **statusPagseguro (Obrigatório)** - Integer: status atual no pagseguro
                    * 1: Aguardando pagamento
                    * 2: Em análise
                    * 3: Paga
                    * 4: Disponível
                    * 5: Em disputa
                    * 6: Devolvida
                    * 7: Cancelada
                * dataEmissao - String(dd/mm/aaaa): data de Emissão do pedido, caso não seja preenchido, será automaticamente preenchido com a data atual.
                * **valorVenda (Obrigatório)** - Double: valor total da venda.
                * mensagemRetorno - String: mensagem que será retornada após a inserção informando se houve sucesso ou erro, e também a causa do erro.
                * **tipoPagamento (Obrigatório)** - Integer: 
                    * 3032: Cartão de crédito
                    * 3033: Boleto
                * **destinatário (Obrigatório)**: [Pessoa](https://github.com/MreSolucoes/CarrinhoDocumentacao/wiki/Lead) (Objeto identificado no documento referente a lead)
                * setorVenda - String: caso não seja preenchido, será pego o setor de Venda padrão do sistema.
                * **prazo (Obrigatório)** - String(dd/mm/aaaa): prazo do pedido.
                * **modalidadeFreteTipo (Obrigatório)** - Integer:
                    * 3536: Por conta do emissor.
                    * 3537: Por conta do destinatário.
                    * 3538: Por conta de terceiros.
                    * 3539: Sem frete.
                * **items (Obrigatório ao menos 1)**: Lista contendo items do pedido.
                    * **id (Obrigatório)** - String: Id do erp obtido no get dos produtos.
                    * **nome (Obrigatório)** - String: nome do item como é visualizado no pedido.
                    * **quantidade (Obrigatório)** - Double: quantidade do item especificado no pedido.
                    * **valorUnitario (Obrigatório)** - Double: valor unitário do produto.
                    * **valorTotal (Obrigatório)** - Double: valor total do item (deve ser a multiplicação do valor Unitário x quantidade)
                * parcelas: Lista de parcelas do pedido.
                    * **numero (Obrigatório)** - Integer: número da parcela, deve ser sequencial, referente a ordem das parcelas (1,2,3,4).
                    * **valor (Obrigatorio)** - Double: valor da parcela, a soma das parcelas deve obrigatoriamente o valor total do pedido.
                    * valorPagamento - Double: se for preenchido, o sistema irá entender que esta parcela foi paga, ou parcialmente paga, e será gerado um pagamento para tal.
                    * **dataVencimento (Obrigatorio)** - String(dd/mm/aaaa): data de vencimento da parcela.
                    * dataPagamento - String(dd/mm/aaaa): obrigatório no caso do valorPagamento estar preenchido.

            * **Retorno**: Será retornado uma lista de Objetos no formato JSON contendo campos idênticos aos passados, com excessão da mensagem de Retorno:
                * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.
                

            * JSON
            > Modelo do JSON de envio e retorno:
            
                      [{"id": null,
                        "efkPedido": null,
                        "numero": "TESTE21",
                        "totalPedido": 300,
	                "desconto":"66166",
	                "frete":"666266",
	                "status": "1001",
	                "statusPagseguro":"1",
	                "codigoPagSeguro":"1123131",
	                "cupomUtilizado":"66666",
                        "status":null,
                        "valorVenda":300,
                        "mensagemRetorno":"",
                        "statusVenda":null,
                        "tipoPagamento":3033,
                        "chaveAPI":"1466534272260KCKPKEAD",
                        "setorVenda":"BRM",
                        "prazo":"10/07/2016",
                        "modalidadeFreteTipo":3536,
                        "dataEmissao":null,
                        "items":
                        [{"id":null,
	                      "nome":"Item de Teste",
	                      "quantidade":1,
	                      "valorUnitario":150,
	                      "valorTotal":150},
                         {"id":null,
	                      "nome":"Item de Teste 2",
	                      "quantidade":3,
	                      "valorUnitario":150,
	                      "valorTotal":150}],
                        "parcelas":
                          ["numero":1,
	                        "valor":100,
	                        "valorPagamento":null,
	                        "dataVencimento":"01/10/2016",
	                        "dataPagamento":null},
                           {"numero":2,
	                       "valor":100,
	                       "valorPagamento":null,
	                       "dataVencimento":"01/11/2016",
	                       "dataPagamento":null},
                           {"numero":3,
	                       "valor":100,
	                       "valorPagamento":null,
	                       "dataVencimento":"01/12/2016",
	                       "dataPagamento":null}],
                         "destinatario":[Ver Wiki Atta-API-Lead]
                       }]
***