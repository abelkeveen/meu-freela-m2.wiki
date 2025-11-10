# ⚖️ Regras de Negócio — Meu Freela

Este documento detalha as regras de negócio que governam a lógica e o comportamento do sistema "Meu Freela", garantindo a integridade dos dados e o fluxo de trabalho dos usuários.

---

### 1. 🔑 Usuários e Autenticação

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-AU-001** | Acesso Restrito | Todo usuário deve se autenticar (login) para acessar funcionalidades protegidas. | Acesso bloqueado (HTTP 401/403) sem um Token JWT válido. |
| **RN-AU-002** | Unicidade de Login | O login (geralmente e-mail) deve ser único no banco de dados. | Falha na criação/atualização se o login já existir. |
| **RN-AU-003** | Segurança de Senha | A senha deve ser armazenada usando um algoritmo de hash seguro (ex: bcrypt). | A senha nunca deve ser armazenada em texto simples. |
| **RN-AU-004** | Ações Protegidas | Apenas usuários autenticados podem interagir com Clientes, Jobs e Pagamentos. | Requer validação de permissão em todas as rotas CRUD. |

### 2. 👥 Clientes

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-CL-001** | Nome Obrigatório e Único | O campo **Nome do Cliente** é obrigatório e deve ser único no sistema. | Impedir o cadastro se o nome for nulo ou já estiver em uso. |
| **RN-CL-002** | Restrição de Remoção | Não é permitido remover um cliente. | Bloquear a operação de `DELETE` se existirem registros vinculados nas tabelas `Jobs` ou `Pagamentos`. |
| **RN-CL-003** | Imutabilidade do ID | O identificador único (`id`) do cliente não pode ser alterado após o cadastro. | O campo `id` deve ser somente leitura (read-only) em operações de `UPDATE`. |

### 3. 💼 Jobs (Projetos/Serviços)

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-JB-001** | Vínculo de Cliente | Todo Job deve estar vinculado a um cliente existente. | O campo `cliente_id` é obrigatório e deve ser uma *Foreign Key* válida. |
| **RN-JB-002** | Campos Essenciais | O Job deve conter: **Cliente**, **Descrição**, **Valor** e **Data de Criação/Prazo**. | Campos obrigatórios não podem ser nulos no cadastro. |
| **RN-JB-003** | Restrição de Remoção | Não é permitido remover um Job. | Bloquear a operação de `DELETE` se existirem registros vinculados na tabela `Pagamentos`. |
| **RN-JB-004** | Gestão de Status | O status do Job deve ser atualizável. | Deve permitir alteração para valores pré-definidos (ex: `PENDENTE`, `CONCLUÍDO`, `CANCELADO`). |

### 4. 💵 Pagamentos

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-PG-001** | Vínculo de Job | Todo Pagamento deve estar vinculado a um Job existente. | O campo `job_id` é obrigatório e deve ser uma *Foreign Key* válida. |
| **RN-PG-002** | Campos Essenciais | O Pagamento deve conter: **Job**, **Valor**, **Status** e **Data**. | Campos obrigatórios não podem ser nulos no cadastro. |
| **RN-PG-003** | Restrição de Remoção (Recebido) | Não é permitido remover um pagamento. | Bloquear a operação de `DELETE` se o campo `status` for igual a `RECEBIDO`. |
| **RN-PG-004** | Exibição de Cliente | O nome do cliente deve ser facilmente recuperável na visualização do pagamento. | A API deve fazer um *join* na tabela `Clientes` via `Jobs` para exibição. |

### 5. 💰 Resumo Financeiro

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-RF-001** | Cálculo de Totais | O sistema deve calcular o total recebido e o total pendente. | Agregação do campo `valor` da tabela `Pagamentos` filtrando por `status`. |
| **RN-RF-002** | Integridade dos Dados | Apenas pagamentos válidos e vinculados a jobs e clientes ativos devem ser incluídos no cálculo. | O cálculo deve excluir registros órfãos ou inválidos. |

### 6. 🛡️ Segurança (Técnica)

| ID | Título | Descrição da Regra | Restrição/Validação |
| :--- | :--- | :--- | :--- |
| **RN-SG-001** | Autenticação da API | Todas as rotas de dados (Clientes, Jobs, Pagamentos) exigem autenticação. | Implementação de *middleware* que valida o **Token JWT** em cada requisição protegida. |
| **RN-SG-002** | Ocultação de Dados | Dados sensíveis não devem ser expostos nas respostas da API. | Filtrar *payloads* para remover campos como senhas ou chaves secretas antes do retorno. |