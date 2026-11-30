# Raízes do Nordeste — API Back-end

API REST desenvolvida em Python com FastAPI para gerenciamento de unidades, produtos, estoque, pedidos e pagamentos simulados da rede Raízes do Nordeste.

## 1. API publicada

A API está hospedada publicamente no Render e pode ser acessada pelos seguintes endereços:

- **API:** https://raizes-nordeste-api-tp8x.onrender.com/
- **Swagger:** https://raizes-nordeste-api-tp8x.onrender.com/docs
- **ReDoc:** https://raizes-nordeste-api-tp8x.onrender.com/redoc

**Observação:** a aplicação utiliza o plano gratuito do Render, que pode suspender temporariamente o serviço após períodos de inatividade. O primeiro acesso após a suspensão pode apresentar um tempo maior de resposta.

## 2. Tecnologias utilizadas

- Python
- FastAPI
- SQLAlchemy
- SQLite
- Alembic
- Pydantic
- JWT (PyJWT)
- bcrypt
- pytest
- Uvicorn

As dependências e versões estão especificadas em `requirements.txt`.

## 3. Requisitos

- Python instalado.
- Git instalado.
- Terminal PowerShell ou equivalente.

## 4. Clonar o repositório

```bash
git clone https://github.com/BrunaFreitas-Dev/raizes-nordeste-api.git
cd raizes-nordeste-api
```

## 5. Criar e ativar o ambiente virtual

No Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## 6. Instalar as dependências

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 7. Configurar as variáveis de ambiente

Crie uma cópia do arquivo `.env.example` com o nome `.env`.

No PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure as variáveis:

```env
DATABASE_URL=sqlite:///./raizes.db
SECRET_KEY=SUBSTITUA_POR_UMA_CHAVE_SEGURA
ACCESS_TOKEN_EXPIRE_MINUTES=60
MODO_PAGAMENTO=MOCK
```

Descrição:

| Variável | Finalidade |
|---|---|
| DATABASE_URL | Endereço de conexão com o banco de dados |
| SECRET_KEY | Chave secreta utilizada na autenticação |
| ACCESS_TOKEN_EXPIRE_MINUTES | Tempo de validade do token em minutos |
| MODO_PAGAMENTO | Modo de processamento do pagamento |

A chave secreta deve ser substituída por um valor seguro. Não compartilhe o arquivo `.env`.

## 8. Criar e atualizar o banco de dados

Execute as migrações:

```powershell
python -m alembic upgrade head
```

## 9. Popular o banco com dados iniciais

Execute:

```powershell
python -m app.infrastructure.seed
```

O seed cadastra os dados iniciais, incluindo unidades, produtos, vínculos entre produtos e unidades, estoques e usuários de teste.

O seed verifica registros existentes antes de inserir novos dados.

### Usuários de teste

A senha inicial dos usuários criados pelo seed é:

`Senha@123`

| Perfil | E-mail |
|---|---|
| Administrador | admin@raizes.com |
| Gerente | gerente@raizes.com |
| Atendente | atendente@raizes.com |
| Cliente | cliente@raizes.com |
| Técnico | totem@raizes.com |

Os usuários são destinados aos testes dos diferentes perfis e permissões da API.

## 10. Executar a aplicação localmente

Inicie o servidor:

```powershell
uvicorn main:app --reload
```

A API ficará disponível localmente em:

- API: http://127.0.0.1:8000
- Swagger: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

O endpoint raiz pode ser acessado em `GET /`.

Para acessar a versão publicada, utilize os endereços apresentados na seção 1.

## 11. Principais grupos de endpoints

| Grupo | Prefixo | Funcionalidade |
|---|---|---|
| Autenticação | `/auth` | Cadastro, login e consulta do usuário autenticado |
| Unidades | `/unidades` | Consulta de unidades |
| Estoque | `/estoque` | Consulta e entrada de estoque |
| Pedidos | `/pedidos` | Criação, consulta, pagamento, cancelamento e atualização de status |

A documentação interativa do Swagger apresenta os métodos, parâmetros, schemas e respostas disponíveis.

## 12. Autenticação

A autenticação utiliza JWT (JSON Web Token).

Para realizar login, utilize `POST /auth/login` com os campos de formulário:

- `username`: e-mail do usuário.
- `password`: senha.

A resposta fornece o token de acesso.

No Swagger, clique em **Authorize** e informe as credenciais conforme o mecanismo OAuth2 configurado.

Os endpoints protegidos exigem autenticação e respeitam as permissões de cada perfil.

## 13. Pagamentos

O projeto utiliza pagamento simulado (`MOCK`), sem integração com instituições financeiras ou processamento de transações reais.

O fluxo permite simular resultados de pagamento aprovado ou recusado, além de registrar tentativas e atualizar o status do pedido conforme as regras implementadas.

## 14. Executar os testes automatizados

Com o ambiente virtual ativado, execute:

```powershell
python -m pytest tests -v
```

Os testes automatizados verificam funcionalidades como:

- Inicialização da API.
- Cadastro e autenticação.
- Login e permissões.
- Consulta de unidades.
- Entrada e consulta de estoque.
- Criação e consulta de pedidos.
- Pagamento aprovado e recusado.
- Cancelamento de pedidos.
- Atualização de status.
- Regras de acesso e validações.

Na validação do projeto, foram executados **76 testes automatizados, todos aprovados**.

## 15. Testes de integração com Postman

O projeto disponibiliza uma coleção do Postman para testar os endpoints e os principais fluxos da API.

### Arquivo da coleção

O arquivo exportado está disponível no repositório:

```text
postman/
└── Raízes do Nordeste API — Testes do MVP.postman_collection.json
```

### Importar a coleção

1. Abra o Postman.
2. Clique em **Import**.
3. Selecione **Files**.
4. Escolha o arquivo JSON localizado na pasta `postman/` do projeto.
5. Confirme a importação.

Não é necessário importar um Environment separado: a coleção utiliza variáveis próprias.

### Configurar a URL da API

Na coleção importada, abra a aba **Variables** e confira a variável `base_url`.

Para execução local, utilize:

```text
http://127.0.0.1:8000
```

Para execução pela API publicada, utilize:

```text
https://raizes-nordeste-api-tp8x.onrender.com
```

Mantenha a aplicação em execução durante os testes locais. Na versão publicada, considere o tempo de inicialização do serviço gratuito do Render.

### Executar os cenários

Execute as requisições na ordem apresentada na coleção, respeitando as dependências entre elas.

A coleção contém cenários relacionados a:

- Login do cliente e consulta do usuário autenticado.
- Listagem de unidades e consulta do cardápio.
- Criação de pedido válido e validação de estoque insuficiente.
- Pagamento aprovado e recusado.
- Reprocessamento de pagamento.
- Cancelamento de pedido e tentativa de cancelamento repetido.
- Validação de permissões de cliente e atendente.
- Consulta de pedidos e tratamento de pedido inexistente.

Os scripts de teste utilizam variáveis da coleção para armazenar automaticamente tokens de autenticação e identificadores de pedidos, permitindo reutilizar esses valores nas requisições seguintes.

A execução dos cenários depende da disponibilidade do banco de dados, dos dados iniciais e da API em funcionamento.

## 16. Estrutura do projeto

```text
raizes-nordeste-api/
│
├── alembic/
│   └── versions/
│
├── app/
│   ├── api/
│   ├── application/
│   ├── domain/
│   └── infrastructure/
│
├── anexos/
│   └── imagens/
│
├── postman/
│
├── tests/
│
├── .env.example
├── .gitignore
├── alembic.ini
├── main.py
├── requirements.txt
└── README.md
```

A aplicação está organizada em camadas:

- **API:** rotas, dependências e schemas.
- **Application:** serviços e regras de aplicação.
- **Domain:** enums e conceitos do domínio.
- **Infrastructure:** banco de dados, modelos, autenticação e seed.

A pasta `anexos/imagens/` contém as imagens complementares utilizadas no relatório do projeto.

## 17. Repositório

GitHub:

https://github.com/BrunaFreitas-Dev/raizes-nordeste-api

## 18. Observações

- O banco SQLite local é criado conforme a configuração de conexão.
- Na hospedagem gratuita do Render, o armazenamento local não é persistente. O banco SQLite pode ser recriado após reinicializações ou novas implantações.
- A inicialização da aplicação hospedada executa as migrações e o seed para preparar o banco de dados.
- O arquivo `.env` não deve ser enviado ao repositório.
- Arquivos de banco de dados locais (`*.db`) são ignorados pelo Git.
- Os pagamentos são simulados e não representam transações financeiras reais.
- Para consultar os contratos atualizados dos endpoints, utilize o Swagger da aplicação.