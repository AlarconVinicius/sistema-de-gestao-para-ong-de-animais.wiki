## MÉTODOS
Requisições para a API devem seguir os padrões:
| Método | Descrição |
|---|---|
| `GET` | Retorna informações de um ou mais registros. |
| `POST` | Utilizado para criar um novo registro. |
| `PUT` | Atualiza dados de um registro ou altera sua situação. |
| `DELETE` | Remove um registro do sistema. |


## RESPOSTAS

| Código | Descrição |
|---|---|
| `200` | Requisição executada com sucesso.|
| `201` | Recurso criado com sucesso.|
| `204` | Requisição executada com sucesso, sem conteúdo de retorno.|
| `400` | Erro de validação ou campos inválidos fornecidos.|
| `401` | Credenciais de autenticação inválidas.|
| `403` | Acesso negado ou permissão insuficiente.|

## LISTAR
As ações de `listar` permitem o envio dos seguintes parâmetros:

| Parâmetro | Descrição |
|---|---|
| `ps` | Tamanho da página para paginação. (padrão: 25) |
| `page` | Número da página para paginação. (padrão: 1) |
| `q` | Consulta para filtragem de animais. |

## MÉTODOS PRIVADOS
Os endpoints /admin precisam conter os seguintes headers:

| Parâmetro | Descrição |
|---|---|
| `Authorization` | Bearer Token para autenticação do usuário. |
| `TenantId` | ID do locatário para identificar o ambiente. (Guid)|

##  ROTAS DA API:

## SolicitacoesCadastro

| Status | Descrição |
|---|---|
| `0` | Pendente |
| `1` | Aprovado|
| `2` | Cancelado|

### Métodos Públicos:
### Solicitar um novo cadastro.
* Endpoint: POST /api/v1/solicitacoes-cadastro
* Descrição: Este endpoint permite a criação de uma nova solicitação de cadastro.

### Parâmetros da Solicitação:

* **ong** (objeto): Informações da ONG.
  * **id** (Guid): ID da ONG.
  * **nome** (string): Nome da ONG.
  * **instagram** (string): Link do Instagram da ONG.
  * **documento** (string): Documento (CPF/CNPJ) da ONG.
  * **chavePix** (string): Chave Pix da ONG.
  * **contato** (objeto): Informações de contato da ONG.
    * **telefone** (string): Telefone de contato da ONG.
    * **email** (string): Endereço de e-mail da ONG.
  * **endereco** (objeto): Endereço da ONG.
    * **cidade** (string): Cidade onde a ONG está localizada.
    * **estado** (string): Estado onde a ONG está localizada.
    * **cep** (string): Código postal (CEP) da ONG.
    * **logradouro** (string): Nome da rua onde a ONG está localizada.
    * **bairro** (string): Bairro da ONG.
    * **numero** (int): Número do local da ONG.
    * **complemento** (string ou null): Complemento do endereço da ONG.
    * **referencia** (string ou null): Ponto de referência do endereço da ONG.
  
* **responsavel** (objeto): Informações do responsável pela ONG.
  * **id** (string): ID do responsável.
  * **nome** (string): Nome do responsável.
  * **documento** (string): Documento (CPF) do responsável.
  * **dataNascimento** (string): Data de nascimento do responsável (formato YYYY-MM-DD).
  * **contato** (objeto): Informações de contato do responsável.
    * **telefone** (string): Telefone de contato do responsável.
    * **email** (string): Endereço de e-mail do responsável.
  
* **status** (int): Status da da solicitação (0 representando o status Pendente).

```json
{
  "ong": {
    "id": "06a276c6-388d-454e-abb9-5924318c0a78",
    "nome": "Adota Nós",
    "instagram": "www.instagram.com.br/adota-nos/",
    "documento": "18397473076",
    "chavePix": "18397473076",
    "contato": {
      "telefone": "(88) 99858-4823",
      "email": "adotanos@email.com"
    },
    "endereco": {
    "cidade": "Rio de Janeiro",
    "estado": "RJ",
    "cep": "23063-560",
    "logradouro": "Rua Machado de Assis",
    "bairro": "Inhoaíba",
    "numero": 120,
    "complemento": null,
    "referencia": null
  }
  },
  "responsavel": {
    "id": "51b5245c-588f-4f52-98e4-456362d02b23",
    "nome": "Júlio",
    "documento": "18397473076",
    "dataNascimento": "2000-08-26",
    "contato": {
      "telefone": "(88) 99858-4823",
      "email": "adotanos@email.com"
    }
  },
  "status": 0
}
```

### Códigos de Resposta:

### Código de resposta 201: Solicitação criada com sucesso.

Corpo da resposta:

```json
{
  "statusCode": 201,
  "success": true,
  "data": null,
  "errors": null
}
```

### Código de resposta 400: Retorna erros relacionados à requisição.

Corpo da resposta:

```json
{
  "statusCode": 400,
  "success": false,
  "data": null,
  "errors": [
    "string",
    "string",
    "string",
  ]
}
```

### Métodos Privados:
### Atualiza o status de uma solicitação de cadastro (SuperAdmin).
* Endpoint: PUT /api/v1/solicitacoes-cadastro/admin/{id:Guid}
* Descrição: Este endpoint permite a atualização do status de uma solicitação de cadastro.

### Parâmetros da Solicitação:
* **id** (Guid): Id da solicitação de cadastro.
* **solicitacao** (objeto): Informações da solicitação de cadastro.
  * **id** (Guid): Id da solicitação de cadastro.
  * **status** (int): Status da da solicitação.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "status": 0
}
```

### Códigos de Resposta:

### Código de resposta 200: Solicitação atualizada com sucesso.

Corpo da resposta:

```json
{
  "statusCode": 200,
  "success": true,
  "data": null,
  "errors": null
}
```
### Código de resposta 400: Erros de validação ou problemas na requisição.

Corpo da resposta:

```json
{
  "statusCode": 400,
  "success": false,
  "data": null,
  "errors": [
    "string",
    "string",
    "string",
  ]
}
```

### Código de resposta 401: Usuário não autorizado. Token de autenticação ausente ou inválido.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

### Código de resposta 403: Permissão negada. Usuário não possui privilégios para acessar este recurso.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

### Retorna as informações de uma solicitação de cadastro pelo ID (SuperAdmin).
* Endpoint: GET /api/v1/solicitacoes-cadastro/admin/{id:Guid}
* Descrição: Este endpoint permite recuperar as informações de uma solicitação de cadastro específica.

### Parâmetros da Solicitação:
* **id** (Guid): Id da solicitação de cadastro.

### Request (application/json)
+ Headers

        Authorization: Bearer {access_token}

### Códigos de Resposta:

### Código de resposta 200:  Detalhes da solicitação retornados com sucesso.

Corpo da resposta:

```json
{
    "statusCode": 200,
    "success": true,
    "data": {
        "id": "50e487b3-c7fe-4aa3-b4ab-5e98ca9235f0",
        "ong": {
            "id": "06a276c6-388d-454e-abb9-5924318c0a78",
            "nome": "vira lata vira amigo2",
            "instagram": "www.instagram.com.br/vira-lata-vira-amigo",
            "documento": "18397473076",
            "chavePix": "18397473076",
            "contato": {
                "telefone": "(88) 99858-4823",
                "email": "viralata2@email.com"
            },
            "endereco": {
                "cidade": "Rio de Janeiro",
                "estado": "RJ",
                "cep": "23063-560",
                "logradouro": "Rua Machado de Assis",
                "bairro": "Inhoaíba",
                "numero": 120,
                "complemento": null,
                "referencia": null
            }
        },
        "responsavel": {
            "id": "51b5245c-588f-4f52-98e4-456362d02b23",
            "tenantId": "06a276c6-388d-454e-abb9-5924318c0a78",
            "nome": "Júlio",
            "documento": "18397473076",
            "dataNascimento": "2000-08-26T21:39:31.421",
            "contato": {
                "telefone": "(88) 99858-4823",
                "email": "viralata2@email.com"
            }
        },
        "status": 0,
        "createdAt": "2024-09-06T13:16:07.3273521",
        "updatedAt": "2024-09-06T13:16:07.3341312"
    },
    "errors": null
}
```

### Código de resposta 400: Erros de validação ou problemas na requisição.

Corpo da resposta:

```json
{
  "statusCode": 400,
  "success": false,
  "data": null,
  "errors": [
    "string",
    "string",
    "string",
  ]
}
```

### Código de resposta 401: Usuário não autorizado. Token de autenticação ausente ou inválido.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

### Código de resposta 403: Permissão negada. Usuário não possui privilégios para acessar este recurso.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

### Retorna todas as solicitações de cadastro (SuperAdmin).
* Endpoint: GET /api/v1/solicitacoes-cadastro/admin
* Descrição: Este endpoint permite recuperar uma lista de todas as solicitações de cadastro de forma administrativa.

### Parâmetros da Solicitação:

* **ps** (int): Tamanho da página para paginação. (padrão: 25)
* **page** (int): Número da página para paginação. (padrão: 1)
* **q** (string): Consulta para filtragem de solicitações.

### Request (application/json)
+ Headers
        
        Authorization: Bearer {access_token}

### Códigos de Resposta:

### Código de resposta 200:  Sucesso ao obter a lista de solicitações de cadastro.

Corpo da resposta:

```json
{
    "statusCode": 200,
    "success": true,
    "data": {
        "list": [
            {
                "id": "0b3d1b7b-0f41-4d14-9e16-43f4eb5e3dc9",
                "ong": {
                    "id": "06a276c6-388d-454e-abb9-5924318c0a78",
                    "nome": "Adota Nós",
                    "instagram": "www.instagram.com.br/adota-nos/",
                    "documento": "18397473076",
                    "chavePix": "18397473076",
                    "contato": {
                        "telefone": "(88) 99858-4823",
                        "email": "adotanos@email.com"
                    },
                    "endereco": {
                        "cidade": "Rio de Janeiro",
                        "estado": "RJ",
                        "cep": "23063-560",
                        "logradouro": "Rua Machado de Assis",
                        "bairro": "Inhoaíba",
                        "numero": 120,
                        "complemento": null,
                        "referencia": null
                    }
                },
                "responsavel": {
                    "id": "51b5245c-588f-4f52-98e4-456362d02b23",
                    "tenantId": "06a276c6-388d-454e-abb9-5924318c0a78",
                    "nome": "Vinícius",
                    "documento": "18397473076",
                    "dataNascimento": "2000-08-26T00:00:00",
                    "contato": {
                        "telefone": "(88) 99858-4823",
                        "email": "adotanos@email.com"
                    }
                },
                "status": 0,
                "createdAt": "2024-09-08T17:48:34.0892464",
                "updatedAt": "2024-09-08T17:48:34.0925434"
            }
        ],
        "pageIndex": 1,
        "pageSize": 25,
        "totalResults": 1,
        "totalPages": 1,
        "query": null,
        "returnAll": false
    },
    "errors": null
}
```

### Código de resposta 400: Erros de validação ou problemas na requisição.

Corpo da resposta:

```json
{
  "statusCode": 400,
  "success": false,
  "data": null,
  "errors": [
    "string",
    "string",
    "string",
  ]
}
```

### Código de resposta 401: Usuário não autorizado. Token de autenticação ausente ou inválido.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

### Código de resposta 403: Permissão negada. Usuário não possui privilégios para acessar este recurso.

Corpo da resposta:

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```
[⬆️ Back to top](https://github.com/AlarconVinicius/sistema-de-gestao-para-ong-de-animais/wiki/Developer#métodos)