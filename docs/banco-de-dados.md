System Charts — Planejamento do Banco de Dados

1. Objetivo

Planejar a estrutura do banco de dados do System Charts, organizando as informações em tabelas relacionadas, garantindo integridade, segurança e escalabilidade.

2. Banco de Dados

Banco de dados previsto: PostgreSQL.

Modelo: Banco de dados relacional.

3. Tabelas Principais

3.1 Usuários (users)

Armazena os dados dos usuários.

Campos:

* id
* nome
* email
* senha_hash
* status
* created_at
* updated_at

3.2 Empresas (companies)

Armazena os dados das empresas cadastradas.

Campos:

* id
* nome
* cnpj
* email
* telefone
* status
* created_at
* updated_at

3.3 Usuários e Empresas (company_users)

Relaciona usuários às empresas.

Campos:

* id
* user_id
* company_id
* role
* created_at

3.4 Projetos (projects)

Armazena os projetos das empresas.

Campos:

* id
* company_id
* nome
* descricao
* status
* data_inicio
* data_fim
* created_at

3.5 Tarefas (tasks)

Armazena as tarefas dos projetos.

Campos:

* id
* project_id
* user_id
* titulo
* descricao
* prioridade
* status
* prazo
* created_at
* updated_at

3.6 Movimentações Financeiras (transactions)

Armazena receitas e despesas.

Campos:

* id
* company_id
* descricao
* tipo
* valor
* data
* categoria
* created_at

3.7 Notificações (notifications)

Armazena notificações dos usuários.

Campos:

* id
* user_id
* titulo
* mensagem
* lida
* created_at

4. Relacionamentos

* Um usuário pode estar vinculado a várias empresas.
* Uma empresa pode possuir vários usuários.
* Uma empresa pode possuir vários projetos.
* Um projeto pode possuir várias tarefas.
* Um usuário pode ser responsável por várias tarefas.
* Uma empresa pode possuir várias movimentações financeiras.
* Um usuário pode receber várias notificações.

5. Regras de Integridade

* Cada registro terá um identificador único.
* E-mails dos usuários deverão ser únicos.
* Relacionamentos utilizarão chaves estrangeiras.
* Valores financeiros deverão utilizar tipos numéricos adequados.
* Senhas deverão ser armazenadas com hash seguro.
* Os dados de cada empresa deverão ser isolados por empresa.
* Exclusões deverão respeitar os relacionamentos existentes.

6. Segurança e Organização

* Controle de acesso por usuário e perfil.
* Proteção de informações financeiras.
* Validação dos dados cadastrados.
* Integridade referencial.
* Registro de datas de criação e atualização.

7. Objetivo Final

Criar uma estrutura relacional organizada, segura e escalável, preparada para suportar os módulos do System Charts e futuras funcionalidades.
