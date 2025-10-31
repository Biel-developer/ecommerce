Caso de Uso: Gerenciamento de Produtos (E-commerce)

Objetivo:
Permitir que o administrador da loja possa visualizar, cadastrar, editar e remover produtos através de uma API REST desenvolvida com Spring Boot e conectada a um banco de dados PostgreSQL. O front-end (HTML, CSS e JS) consome essa API para exibir os produtos aos clientes.

Atores Envolvidos:

| Ator                      | Função                                            |
| ------------------------- | ------------------------------------------------- |
| Administrador             | Gerencia o catálogo de produtos (CRUD completo).  |
| Cliente (usuário comum)   | Visualiza produtos e seus detalhes no site.       |
| API REST (Spring Boot)    | Processa requisições HTTP e interage com o banco. |
| Banco de Dados PostgreSQL | Armazena as informações dos produtos.             |

Fluxo Principal (CRUD Completo)

1. Cadastrar Produto
   Ação:
   O administrador envia uma requisição POST com os dados de um novo produto.

Exemplo de Requisição:
POST /api/produtos
Content-Type: application/json

Corpo (JSON):
{
"nome": "Camiseta Outcast",
"imagem": "./img/camiseta3.png",
"preco": "R$ 89,00"
}

Processo Interno:

1. O ProdutoController recebe o JSON.
2. O ProdutoService valida os dados (ex: nome não pode ser vazio).
3. O ProdutoRepository salva o produto no banco.

Resposta:
{
"id": 1,
"nome": "Camiseta Outcast",
"imagem": "./img/camiseta3.png",
"preco": "R$ 89,00"
}

2. Listar Produtos
   Ação:
   O administrador ou cliente envia uma requisição GET para visualizar todos os produtos.

Exemplo de Requisição:
GET /api/produtos

Processo Interno:

1. O Controller chama o Service.
2. O Service busca todos os produtos com o Repository.
3. O resultado é retornado em formato JSON.

Resposta:
[
{
"id": 1,
"nome": "Caneca de cerâmica rústica",
"imagem": "./img/caneca1.png",
"preco": "R$ 40,00"
},
{
"id": 2,
"nome": "Camiseta Outcast",
"imagem": "./img/camiseta3.png",
"preco": "R$ 89,00"
}
]

Exemplo prático no site:
O front-end consome a rota /api/produtos e exibe as imagens, nomes e preços em cards de produtos.

3. Atualizar Produto
   Ação:
   O administrador deseja corrigir ou alterar o preço de um produto.

Requisição:
PUT /api/produtos/1
Content-Type: application/json

Corpo (JSON):
{
"nome": "Camiseta Outcast Edição Limitada",
"imagem": "./img/camiseta3.png",
"preco": "R$ 99,00"
}

Processo Interno:

1. O Controller identifica o produto pelo ID.
2. O Service verifica se ele existe.
3. O Repository atualiza os dados.

Resposta:
{
"id": 1,
"nome": "Camiseta Outcast Edição Limitada",
"imagem": "./img/camiseta3.png",
"preco": "R$ 99,00"
}

4. Remover Produto
   Ação:
   O administrador remove um produto do catálogo.

Requisição:
DELETE /api/produtos/1

Processo Interno:

1. O Controller recebe o ID.
2. O Service verifica se existe.
3. O Repository executa deleteById(1).

Resposta:
Status: 204 No Content

Fluxos Alternativos:

| Situação          | Resposta da API                          | Status |
| ----------------- | ---------------------------------------- | ------ |
| ID não encontrado | { "erro": "Produto não encontrado" }     | 404    |
| Erro de validação | { "erro": "Campo 'nome' é obrigatório" } | 400    |

Banco de Dados (PostgreSQL):
CREATE TABLE produtos (
id SERIAL PRIMARY KEY,
nome VARCHAR(100),
imagem VARCHAR(255),
preco VARCHAR(20)
);

Resumo Técnico:

| Camada     | Função                  | Exemplo                |
| ---------- | ----------------------- | ---------------------- |
| Controller | Recebe requisições HTTP | ProdutoController.java |
| Service    | Lógica e validação      | ProdutoService.java    |
| Repository | Comunicação com o BD    | ProdutoRepository.java |
| Model      | Estrutura da tabela     | Produto.java           |

Exemplo de Interação Real:

* Administrador cadastra uma “Caneca Never Settle”.
* API REST armazena os dados no PostgreSQL.
* Usuário entra no site e vê o novo produto automaticamente.
