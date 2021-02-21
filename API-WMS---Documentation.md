# Sumário
1. [Introdução](#introdução)
2. [Protocolo de comunicação](#protocolo-de-comunicação)
3. [Código Cliente](#código-cliente)
4. [Código Propriedade](#código-propriedade)
5. [API Serviços](#api-serviços)
   1. [Cadastro Pedido Recebimento](#cadastro-pedido-recebimento)
   2. [Consulta Recebimento por Id(API)](#consulta-recebimento-por-id-api)
   3. [Consulta Recebimento por código do pedido](#consulta-recebimento-por-código-do-pedido)
   4. [Cadastro Pedido Expedição](#cadastro-pedido-expedição)
   5. [Consulta Expedição por Id (API)](#consulta-recebimento-por-id-api)
   6. [Consulta Expedição por código do pedido](#consulta-expedição-por-código-do-pedido)
   7. [Atribuição de XML NF-e a Expedição](#atribuição-de-xml-nf-e-a-expedição)
   8. [Consulta Estoque](#consulta-estoque)
   9. [Consulta Estoque por Item/Lote](#consulta-estoque)

## Introdução
Este é o site de documentação da API de integração do sistema WMS SKAC. A API está na versão 1.0 e contém funções que permitem iteração com os principais processos operacionais do sistema. 
* As requisições devem conter mensagens ou parâmetros, e devem ser enviadas obedecendo as estruturas de cada funcionalidade descrita nesta documentação.
* Após processadas, as respostas irão conter:
  * Código de resposta http 200 para requisições que foram processadas _sem_ _erros_.
  * Código de resposta http 400 para requisições que foram processadas _com_ _erros_, e os erros serão apresentados no corpo da resposta.

Caso alguma dúvida permaneça você pode entrar em contato com nosso suporte através do e-mail suporte@skac.com.br.

## Protocolo de comunicação
A API da SKAC funciona em http ([https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html](https://www.w3.org/Protocols/rfc2616/rfc2616-sec6.html)). Cumprimos as regras e recomendações do RFC2616, vale a pena citar o código de resposta HTTP:
* 1xx: Informativo - Solicitação recebida, processo contínuo
* 2xx: Sucesso - A ação foi recebida, entendida e aceita com sucesso
* 3xx: Redirecionamento - Outras ações devem ser tomadas para completar o pedido
* 4xx: Client Error - O pedido contém sintaxe incorreta ou não pode ser cumprido ou contém erros comerciais
* 5xx: Erro do servidor - O servidor falhou ao preencher um pedido aparentemente válido

## Código Cliente
O código do cliente (Tenant) é um código fornecido pelo administrador do ambiente operacional no WMS SKAC (Cliente SKAC). O código deve ser informado como parâmetros adicional no cabeçalho as requisições (header), da seguinte forma:

"Tenant": <código cliente>

## Código Propriedade
O código de propriedade (Owner) é um código gerado no cadastro do proprietário dos produtos, ou seja, cadastrado no pelo operador do ambiente operacional no WMS SKAC. O código deve ser informado como parâmetros adicional no cabeçalho as requisições (header), da seguinte forma:

"Owner": <código propriedade>

## API Serviços

### Cadastro Pedido Recebimento
* url: */rest/1/event/recebimento*
* http method: *POST*

#### Corpo da mensagem:
* Documento - obrigatório - alfanumérico até 9 dígitos - Código do pedido do cliente
* Emissao - obrigatório - data hora (YYYY-MM-DD HH:MM:SS) - Data de emissão
* CNPJProprietario - obrigatório - numerico 14 dígitos - CNPJ de identificação do Proprietário dos produtos
* Itens - obrigatório - Array de objetos - Lista dos produtos do pedido
  * Codigo - obrigatório - alfanumérico até 60 dígitos - Código do produto
  * Valor - obrigatório - numerico até 13 dígitos com 4 decimais - Valor unitário
  * Quantidade - obrigatório - numerico até 13 dígitos com 4 decimais - Qauntidade
  * ObsItem - obrigatório - alfanumérico até 128 dígitos - Observação da linha
* Observacao - obrigatório - alfanumérico até 512 dígitos - Observação do pedido

#### Exemplo de corpo da mensagem:
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-10 12:20:55",
  "CNPJProprietario": "48482846000131",
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000,
      "ObsItem": ""
    }
  ],
  "Observacao": "Recebimento previsto para dia 12-06-2017"
}
```
### Consulta Recebimento por Id (API)
* url: */rest/1/event/recebimento?id={id registro API}*
* http method: *GET*

#### Resposta da mensagem no sucesso
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-10 12:20:55",
  "CNPJProprietario": "48482846000131",
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000,
      "Observacao": ""
    }
  ],
  "Observacao": "Recebimento previsto para dia 12-06-2017",
  "Eventos": [
    {
      "Evento": "Cadastro",
      "DataHora": "2017-06-12 14:20:17"
    },
    {
      "Evento": "Conferencia",
      "DataHora": "2017-06-12 14:50:30"
    },
    {
      "Evento": "Alocacao",
      "DataHora": "2017-06-12 16:43:22"
    },
    {
      "Evento": "Armazenagem",
      "DataHora": "2017-06-12 17:52:10"
    }
  ]
}
```
### Consulta Recebimento por código do pedido
* url: */rest/1/event/recebimento?documento={Código Pedido}*
* http method: *GET*

#### Resposta da mensagem no sucesso
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-10 12:20:55",
  "CNPJProprietario": "48482846000131",
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000,
      "Observacao": ""
    }
  ],
  "Observacao": "Recebimento previsto para dia 12-06-2017",
  "Eventos": [
    {
      "Evento": "Cadastro",
      "DataHora": "2017-06-12 14:20:17"
    },
    {
      "Evento": "Conferencia",
      "DataHora": "2017-06-12 14:50:30"
    },
    {
      "Evento": "Alocacao",
      "DataHora": "2017-06-12 16:43:22"
    },
    {
      "Evento": "Armazenagem",
      "DataHora": "2017-06-12 17:52:10"
    }
  ]
}
```

### Cadastro Pedido Expedição
* url: */rest/1/event/expedicao*
* http method: *POST*

#### Corpo da mensagem:
* Documento - Código do pedido do cliente
* Emissao - Data de emissão (YYYY-MM-DD)

#### Exemplo de corpo da mensagem:
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-19",
  "Destinatario": {
    "CNPJCPF": "01234567890123",
    "Nome": "Destino dos produtos LTDA",
    "Logradouro": "Rua do Local de Entrega",
    "Numero": "123",
    "Bairro": "Vila São José",
    "Cidade": "São Paulo",
    "UF": "SP",
    "CEP": "01234001"
  },
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000
    }
  ],
  "Observacao": "Produto perecível, embalar em caixa de isopor."
}
```
### Consulta Expedição por Id (API)]
* url: */rest/1/event/expedicao/{Id}*
* http method: *GET*

#### Resposta da mensagem no sucesso
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-19",
  "Destinatario": {
    "CNPJCPF": "01234567890123",
    "Nome": "Destino dos produtos LTDA",
    "Logradouro": "Rua do Local de Entrega",
    "Numero": "123",
    "Bairro": "Vila São José",
    "Cidade": "São Paulo",
    "UF": "SP",
    "CEP": "01234001"
  },
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000
    },
    {
      "Codigo": "C12883-002",
      "Valor": 2.9000,
      "Quantidade": 90.0000
    },
    {
      "Codigo": "C12885-XXX",
      "Valor": 10.0000,
      "Quantidade": 190.0000
    }
  ],
  "Observacao": "Produto perecível, embalar em caixa de isopor.",
  "Eventos": [
    {
      "Evento": "Cadastro",
      "DataHora": "2017-06-21 12:35:12"
    },
    {
      "Evento": "Separacao",
      "DataHora": "2017-06-21 15:07:34"
    }
  ]
}
```
### Consulta Expedição por código do pedido
* url: */rest/1/event/expedicao/{Código Pedido}*
* http method: *GET*

#### Resposta da mensagem no sucesso
```json
{
  "Documento": "P089120",
  "Emissao": "2017-06-19",
  "Destinatario": {
    "CNPJCPF": "01234567890123",
    "Nome": "Destino dos produtos LTDA",
    "Logradouro": "Rua do Local de Entrega",
    "Numero": "123",
    "Bairro": "Vila São José",
    "Cidade": "São Paulo",
    "UF": "SP",
    "CEP": "01234001"
  },
  "Itens": [
    {
      "Codigo": "C12882-991",
      "Valor": 1.4500,
      "Quantidade": 100.0000
    },
    {
      "Codigo": "C12883-002",
      "Valor": 2.9000,
      "Quantidade": 90.0000
    },
    {
      "Codigo": "C12885-XXX",
      "Valor": 10.0000,
      "Quantidade": 190.0000
    }
  ],
  "Observacao": "Produto perecível, embalar em caixa de isopor.",
  "Eventos": [
    {
      "Evento": "Cadastro",
      "DataHora": "2017-06-21 12:35:12"
    },
    {
      "Evento": "Separacao",
      "DataHora": "2017-06-21 15:07:34"
    }
  ]
}
```
### Atribuição de XML NF-e a Expedição
* url: */rest/1/event/expedicao*
* http method: *PUT*

#### Corpo da mensagem:
* Id - obrigatório - numérico - Identificador da expedição
* Chave  - obrigatório - numérico com 44 dígitos - Identificador chave da NF-e
* NFe  - obrigatório - texto XML - Conteúdo XML da NF-e autorizado pelo SEFAZ

#### Exemplo de corpo da mensagem:
```json
{
  "Id": 8722,
  "Chave": "35201086370167000160550010000002891772283011",
  "NFe": "<nfeProc versao=\"4.00\" xmlns=\"http://www.portalfiscal.inf.br/nfe\"><NFe xmlns=\"http://www.portalfiscal.inf.br/nfe\">...</NFe></nfeProc>"
}
```

### Consulta Estoque
* url: */rest/1/event/estoque*
* http method: *GET*

#### Resposta da mensagem no sucesso
```json
[
  {
    "Codigo": "C12882-991",
    "Descricao": "Produto X",
    "Lote": "22930-002A",
    "Fabricacao": "17-08-2019",
    "Vencimento": "17-08-2021",
    "Unidade": "UN",
    "Armazenado": 100.0000,
    "Separacao": 20.0000,
    "Bloqueado": 0.0000,
    "Recebimento": 0.0000,
    "Cobertura": 0.0000
  },
  {
    "Codigo": "C12883-002",
    "Descricao": "Produto Y",
    "Lote": "2020004-A7",
    "Fabricacao": "30-03-2020",
    "Vencimento": "30-03-2022",
    "Unidade": "CX",
    "Armazenado": 165.0000,
    "Separacao": 0.0000,
    "Bloqueado": 0.0000,
    "Recebimento": 0.0000,
    "Cobertura": 0.0000
  },
  {
    "Codigo": "C12885-XXX",
    "Descricao": "Produto Z",
    "Lote": "",
    "Fabricacao": null,
    "Vencimento": null,
    "Unidade": "UN",
    "Armazenado": 12.0000,
    "Separacao": 0.0000,
    "Bloqueado": 0.0000,
    "Recebimento": 0.0000,
    "Cobertura": 0.0000
  }
]
```
### Consulta Estoque
* url: */rest/1/event/estoque*
* http method: *POST*

#### Corpo da mensagem:
* CodigoItem - obrigatório - alfanumérico até 60 dígitos - Código do produto
* CodigoLote  - opcional - alfanumérico até 60 dígitos - Código do lote relacionado ao produto

#### Exemplo de corpo da mensagem:
```json
{
  "CodigoItem": "C12882-991",
  "CodigoLote": "2020029-A"
}
```

#### Resposta da mensagem no sucesso
```json
[
  {
    "Codigo": "C12883-002",
    "Descricao": "Produto Y",
    "Lote": "2020029-A",
    "Fabricacao": "30-06-2020",
    "Vencimento": "30-06-2022",
    "Unidade": "UN",
    "Armazenado": 1278.0000,
    "Separacao": 0.0000,
    "Bloqueado": 0.0000,
    "Recebimento": 0.0000,
    "Cobertura": 0.0000
  },
  {
    "Codigo": "C12883-002",
    "Descricao": "Produto Y",
    "Lote": "2020029-A",
    "Fabricacao": "30-06-2020",
    "Vencimento": "30-06-2022",
    "Unidade": "UN",
    "Armazenado": 14.0000,
    "Separacao": 2.0000,
    "Bloqueado": 0.0000,
    "Recebimento": 0.0000,
    "Cobertura": 0.0000
  }
]
```