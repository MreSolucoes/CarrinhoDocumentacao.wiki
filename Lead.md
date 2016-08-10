* **Lead - API Pública**

   * ### Funções GET

        * ### [GET] Leads:
            Retorna todos os leads cadastrados no sistema.
            * **URL**: [url]/api/lead/leads: URL para acessar o método GET
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.

            * **Retorno**: Será retornado um objeto JSON com os seguinte campos: 
               * id - Long: primary key da pessoa no banco de dados
	       * idLead - Long: primary key da lead no banco de dados
	       * idCliente - Long: primary key do cliente no banco de dados
	       * codigoPessoa - String: Código correspondente a pessoa
	       * cupom - String: Cupom que será gerado pelo erp
	       * nome - String: Nome da Pessoa Física
	       * cpf - String: CPF da Pessoa Física
	       * rg - String: RG da Pessoa Física
	       * rgOrgaoEmissor - String: Orgão Emissor do RG da Pessoa Física
	       * rgEmissao - String(dd/mm/aaaa): Data de Emissão do RG da Pessoa Física
	       * estadoRGOrgaoEmissor - String: Sigla do estado orgão emissor do RG da Pessoa Física
	       * nascimento - String(dd/mm/aaaa): Data do nascimento da Pessoa Física
	       * apelido - String: Apelido da Pessoa Física
	       * nacionalidade - String: Nacionalidade da Pessoa Física
	       * sexo - Integer: Sexo (MASCULINO=1010, FEMININO=1020)
	       * profissao - String: Profissão da Pessoa Física
	       * formacaoEscolar - Integer: Formação Escolar (GRAU_COMPLETO=3030,GRAU_INCOMPLETO=3031,GRAU_COMPLETO=3033,GRAU_INCOMPLETO=3034,SUPERIOR_COMPLETO=3035,SUPERIOR_INCOMPLETO=3036,NENHUMA=3037)
	       * estadoCivil - Integer: Estado Civil (SOLTEIRO=3530,CASADO=3531,SEPARADO=3532,DIVORCIADO=3533,CIVIL_VIUVO=3534,CIVIL_OUTRO=3535,CIVIL_CONVIVENTE=3536)
	       * dataRegime - String(dd/mm/aaaa): Data do regime do estado civil
	       * regime - Integer: Regime do estado civil  (COMUNHAO_UNIVERSAL_BENS,COMUNHAO_PARCIAL_BENS,SEPARACAO_TOTAL_BENS,PARTICIPACAO_FINAL_AQUESTOS=3633)
	       * cargo - String: Cargo
	       * filiacaoPai - String: Filiação Pai da Pessoa Física
	       * filiacaoMae - String: Filiação Mãe da Pessoa Física
	       * idCidadeNaturalidade; primary key do cidade naturalidade no banco de dados
	       * cidadeNaturalidade - String: Nome da Cidade Naturalidade da Pessoa Física
	       * nomeFantasia - String: Nome fantasia da Pessoa Jurídica
	       * cnpj - String: CNPJ da Pessoa Jurídica
	       * razaoSocial - String: Razão Social da Pessoa Jurídica
	       * inscricaoEstadual - String: Inscrição Estadual da Pessoa Jurídica
	       * inscricaoMunicipal - String: Inscrição Municipal da Pessoa Jurídica
	       * tipoEmpresa - Integer: Tipo empresa (EPP=5330,LTDA=5331,SA=5332,EIRELI=5669,ASSOCIACAO_PRIVADA=5670,MICRO=5333,INDIVIDUAL=5334)
	       * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.
               * chaveAPI (Obrigatório) - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
	       * contatos - List: Lista de contato com os seguintes atributos:
	            * id - Long: primary key do contato no banco de dados
	            * contato - String: Contato
	            * padrao - Boolean: Se é o contato padrão ou não
	            * responsavel - String: Nome do responsável do contato
	            * tipoContato - Integer: Tipo do contato (EMAIL=7070, TELEFONE_RESIDENCIAL=7071, TELEFONE_COMERCIAL=7075, TELEFONE_CELULAR=7076, RADIO=7072, FAX=7073, OUTROS=7074, SITE=7077, PESSOALMENTE=7079, PESQUISA=7078, EMAIL_COBRANCA=7080, EMAIL_COMPRAS=7081, CALL_CENTER=7082)
	            * tipoContatoNome - String: Nome do tipo do contato
	       * enderecos - List: Lista de endereço com os seguintes atributos:
	            * id - Long: primary key do endereco no banco de dados 
	            * apelido - String: Apelido/Nome do endereço
	            * logradouro - String: Nome do endereço
	            * numero - String: Número do endereço
	            * CEP - String: CEP do endereço
	            * complemento - String: Complemento do endereço
	            * bairro - String: Bairro do endereço
	            * padrao - Boolean: Se é o endereço padrão ou não
	            * tipoLogradouro - Long: Tipo do logradouro
	            * pontoReferencia - String: Ponto de referencia do endereço
	            * cidade - String: Cidade do endereço
	            * estado - String: Estado do endereço
	            * pais - String: País do endereço
	            * tipoEndereco - Integer: Tipo do endereço (ENTREGA=8080,COBRANCA=8081,RESIDENCIAL=8082,COMERCIAL=8083,FISCAL=8084,PROJETO=8085)
	            * tipoEnderecoNome - String: Nome do tipo endereço

            * JSON
            > Modelo do JSON de Retorno:
            
                      [{"apelido":"PMG",
                        "cargo":"",
                        "chaveAPI":"1466534272260KCKPKEAD",
                        "cidadeNaturalidade":null,
                        "cnpj":null,
                        "codigoPessoa":"2",
                        "cupom":"1",
                        "contatos":[{"contato":"suporte@mresolucoes.com.br",
                           "id":null,
                           "padrao":true,
                           "responsavel":"ddd",
                           "tipoContato":7070,
                           "tipoContatoNome":"E-Mail"}],
                        "cpf":"04488800555",
                        "dataRegime":null,
                        "enderecos":[{"apelido":null,
                           "bairro":"PARQUE DAS UNIVERSIDADES",
                           "CEP":"13086055",
                           "cEP":"13086055",
                           "cidade":"Campinas",
                           "complemento":"",
                           "estado":"São Paulo",
                           "id":null,
                           "logradouro":"FLÁVIO LUÍS RAMOS FONTES CABRAL",
                           "numero":"",
                           "padrao":true,
                           "pais":"Brasil",
                           "pontoReferencia":null,
                           "tipoEndereco":8082,
                           "tipoEnderecoNome":"Residencial",
                           "tipoLogradouro":7822}],
                        "estadoCivil":3530,
                        "estadoRGOrgaoEmissor":null,
                        "filiacaoMae":"",
                        "filiacaoPai":"",
                        "formacaoEscolar":null,
                        "id":null,
                        "idCidadeNaturalidade":null,
                        "idCliente":null,
                        "idLead":null,
                        "inscricaoEstadual":null,
                        "inscricaoMunicipal":null,
                        "mensagemRetorno":"",
                        "nacionalidade":"BRASILEIRA",
                        "nascimento":null,
                        "nome":"JOSÉ PEREIRA",
                        "nomeFantasia":null,
                        "profissao":"",
                        "razaoSocial":null,
                        "regime":0,
                        "rg":"",
                        "rgEmissao":null,
                        "rgOrgaoEmissor":"",
                        "sexo":1010,
                        "tipoEmpresa":null}]
***


        * ### [GET] Leads:
            Retorna um lead cadastrado no sistema.
            * **URL**: [url]/api/lead/lead: URL para acessar o método GET
            * **Parâmetros**:
                * chaveAPI - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
                * cpfCnpj- String: Cpf/cnpj da pessoa a ser buscado
                * codigo - String: Código da pessoa a ser buscado
                * id - String: Id da pessoa, no erp, a ser buscada

            * **Retorno**: Será retornado um objeto JSON com o registro similar ao da função Leads

            * JSON
            > Modelo do JSON de Retorno:
            
                      {"apelido":"PMG",
                        "cargo":"",
                        "chaveAPI":"1466534272260KCKPKEAD",
                        "cidadeNaturalidade":null,
                        "cnpj":null,
                        "codigoPessoa":"1",
                        "cupom":"1",
                        "contatos":[{"contato":"suporte@mresolucoes.com.br",
                           "id":null,
                           "padrao":true,
                           "responsavel":"ddd",
                           "tipoContato":7070,
                           "tipoContatoNome":"E-Mail"}],
                        "cpf":"04488800555",
                        "dataRegime":null,
                        "enderecos":[{"apelido":null,
                           "bairro":"PARQUE DAS UNIVERSIDADES",
                           "CEP":"13086055",
                           "cEP":"13086055",
                           "cidade":"Campinas",
                           "complemento":"",
                           "estado":"São Paulo",
                           "id":null,
                           "logradouro":"FLÁVIO LUÍS RAMOS FONTES CABRAL",
                           "numero":"",
                           "padrao":true,
                           "pais":"Brasil",
                           "pontoReferencia":null,
                           "tipoEndereco":8082,
                           "tipoEnderecoNome":"Residencial",
                           "tipoLogradouro":7822}],
                        "estadoCivil":3530,
                        "estadoRGOrgaoEmissor":null,
                        "filiacaoMae":"",
                        "filiacaoPai":"",
                        "formacaoEscolar":null,
                        "id":null,
                        "idCidadeNaturalidade":null,
                        "idCliente":null,
                        "idLead":null,
                        "inscricaoEstadual":null,
                        "inscricaoMunicipal":null,
                        "mensagemRetorno":"",
                        "nacionalidade":"BRASILEIRA",
                        "nascimento":null,
                        "nome":"JOSÉ PEREIRA",
                        "nomeFantasia":null,
                        "profissao":"",
                        "razaoSocial":null,
                        "regime":0,
                        "rg":"",
                        "rgEmissao":null,
                        "rgOrgaoEmissor":"",
                        "sexo":1010,
                        "tipoEmpresa":null}
***


   * ### Funções POST

        * ### [POST] Salvar: 
            Salva um objeto lead no sistema.
            * **URL**: [url]/api/lead/salvar: URL para acessar o método SET
            * **Parâmetros** (Array JSON):
                * id - Long: primary key da pessoa no banco de dados
	        * idLead - Long: primary key da lead no banco de dados
	        * idCliente - Long: primary key do cliente no banco de dados
	        * codigoPessoa - String: Código correspondente a pessoa
	        * **nome (Obrigatório caso PF)** - String: Nome da Pessoa Física
	        * **cpf (Obrigatório caso PF)** - String: CPF da Pessoa Física
	        * rg - String: RG da Pessoa Física
	        * rgOrgaoEmissor - String: Orgão Emissor do RG da Pessoa Física
	        * rgEmissao - String(dd/mm/aaaa): Data de Emissão do RG da Pessoa Física
	        * estadoRGOrgaoEmissor - String: Sigla do estado orgão emissor do RG da Pessoa Física
	        * nascimento - String(dd/mm/aaaa): Data do nascimento da Pessoa Física
	        * apelido - String: Apelido da Pessoa Física
	        * nacionalidade - String: Nacionalidade da Pessoa Física
	        * **sexo (Obrigatório caso PF)** - Integer: Sexo (MASCULINO=1010, FEMININO=1020)
	        * profissao - String: Profissão da Pessoa Física
	        * formacaoEscolar - Integer: Formação Escolar (GRAU_COMPLETO=3030,GRAU_INCOMPLETO=3031,GRAU_COMPLETO=3033,GRAU_INCOMPLETO=3034,SUPERIOR_COMPLETO=3035,SUPERIOR_INCOMPLETO=3036,NENHUMA=3037)
	        * estadoCivil - Integer: Estado Civil (SOLTEIRO=3530,CASADO=3531,SEPARADO=3532,DIVORCIADO=3533,CIVIL_VIUVO=3534,CIVIL_OUTRO=3535,CIVIL_CONVIVENTE=3536)
	        * dataRegime - String(dd/mm/aaaa): Data do regime do estado civil
	        * regime - Integer: Regime do estado civil  (COMUNHAO_UNIVERSAL_BENS,COMUNHAO_PARCIAL_BENS,SEPARACAO_TOTAL_BENS,PARTICIPACAO_FINAL_AQUESTOS=3633)
	        * cargo - String: Cargo
	        * filiacaoPai - String: Filiação Pai da Pessoa Física
	        * filiacaoMae - String: Filiação Mãe da Pessoa Física
	        * idCidadeNaturalidade; primary key do cidade naturalidade no banco de dados
	        * cidadeNaturalidade - String: Nome da Cidade Naturalidade da Pessoa Física
	        * **nomeFantasia (Obrigatório caso PJ)** - String: Nome fantasia da Pessoa Jurídica
	        * **cnpj (Obrigatório caso PJ)** - String: CNPJ da Pessoa Jurídica
	        * **razaoSocial (Obrigatório caso PJ)** - String: Razão Social da Pessoa Jurídica
	        * inscricaoEstadual - String: Inscrição Estadual da Pessoa Jurídica
	        * inscricaoMunicipal - String: Inscrição Municipal da Pessoa Jurídica
	        * tipoEmpresa - Integer: Tipo empresa (EPP=5330,LTDA=5331,SA=5332,EIRELI=5669,ASSOCIACAO_PRIVADA=5670,MICRO=5333,INDIVIDUAL=5334)
	        * mensagemRetorno - String: Mensagem que irá retornar indicando o status do JSON importado. Esta mensagem poderá conter sucesso ou erro, também indicando o erro caso ocorra.
                * **chaveAPI (Obrigatório) - String: Deve ser enviada uma chave de API válida para que seja feita a requisição. Caso a chave esteja expirada ou não seja uma chave válida, irá retornar um objeto JSON contendo um element, com uma mensagem de erro correspondente ao erro.
	        * contatos - List: Lista de contato com os seguintes atributos:
	            * id - Long: primary key do contato no banco de dados
	            * **contato (Obrigatório)** - String: Contato
	            * **padrao (Obrigatório)** - Boolean: Se é o contato padrão ou não
	            * responsavel - String: Nome do responsável do contato
	            * **tipoContato (Obrigatório)** - Integer: Tipo do contato (EMAIL=7070, TELEFONE_RESIDENCIAL=7071, TELEFONE_COMERCIAL=7075, TELEFONE_CELULAR=7076, RADIO=7072, FAX=7073, OUTROS=7074, SITE=7077, PESSOALMENTE=7079, PESQUISA=7078, EMAIL_COBRANCA=7080, EMAIL_COMPRAS=7081, CALL_CENTER=7082)
	            * tipoContatoNome - String: Nome do tipo do contato
	        * enderecos - List: Lista de endereço com os seguintes atributos:
	            * id - Long: primary key do endereco no banco de dados 
	            * apelido - String: Apelido/Nome do endereço
	            * **logradouro (Obrigatório)** - String: Nome do endereço
	            * numero - String: Número do endereço
	            * CEP - String: CEP do endereço
	            * complemento - String: Complemento do endereço
	            * bairro - String: Bairro do endereço
	            * **padrao (Obrigatório)** - Boolean: Se é o endereço padrão ou não
	            * tipoLogradouro - Long: Tipo do logradouro
	            * pontoReferencia - String: Ponto de referencia do endereço
	            * **cidade (Obrigatório)** - String: Cidade do endereço
	            * **estado (Obrigatório)** - String: Estado do endereço
	            * **pais (Obrigatório)** - String: País do endereço
	            * **tipoEndereco (Obrigatório)** - Integer: Tipo do endereço (ENTREGA=8080,COBRANCA=8081,RESIDENCIAL=8082,COMERCIAL=8083,FISCAL=8084,PROJETO=8085)
	            * tipoEnderecoNome - String: Nome do tipo endereço

            * **Retorno**: Será retornado o objeto JSON recebido nos parametros


        * ### [POST] Salvar Todos: 
            Salva uma lista objeto lead no sistema.
            * **URL**: [url]/api/lead/salvarTodos: URL para acessar o método SET
            * **Parâmetros**:
                * leads - JSON: JSON com uma lista do objeto Lead mencionado na função anterior

            * **Retorno**: Será retornado o objeto JSON recebido nos parametros