# 🗺️ Mapeamento de Épicos, User Stories e Critérios de Aceite — Meu Freela

Este documento detalha o escopo do sistema "Meu Freela", dividindo-o em grandes áreas de funcionalidade (Épicos), definindo as necessidades do usuário (User Stories) e especificando as condições para o sucesso (Critérios de Aceite).

---

## ✳️ Épicos (Grandes Áreas de Funcionalidade)

| ID do Épico | Título | Descrição |
| :--- | :--- | :--- |
| **E-01** | Gestão de Usuários | Envolve todas as funcionalidades de cadastro, autenticação (login/logout) e definição de permissões para os prestadores de serviço (freelancers). |
| **E-02** | Gestão de Clientes | Cobre a criação, consulta, edição e remoção dos contatos dos clientes que contratam os serviços. |
| **E-03** | Gestão de Jobs | Abrange o ciclo de vida dos projetos ou serviços contratados, desde o cadastro (com vínculo ao cliente) até a conclusão e remoção. |
| **E-04** | Gestão de Pagamentos | Inclui o registro de transações financeiras (pagamentos), atualização de status e a geração de visões agregadas (resumo financeiro). |

---

## 📝 User Stories & Critérios de Aceite

### 1. 👥 Gestão de Clientes (Épico E-02)

| ID | User Story | Critérios de Aceite |
| :--- | :--- | :--- |
| **US01** | Como freelancer, quero cadastrar clientes para organizar meus contatos. | <ul><li>**CA1.1:** Deve ser possível informar nome e contato (telefone/email).</li><li>**CA1.2:** O sistema deve validar que o **nome é obrigatório**.</li><li>**CA1.3:** O cliente deve aparecer na listagem após o cadastro bem-sucedido.</li></ul> |
| **US02** | Como freelancer, quero visualizar todos os clientes cadastrados. | <ul><li>**CA2.1:** A listagem deve mostrar nome e contato.</li><li>**CA2.2:** Deve ser possível **buscar clientes pelo nome**.</li></ul> |
| **US03** | Como freelancer, quero editar dados de um cliente. | <ul><li>**CA3.1:** Deve ser possível alterar nome e contato.</li><li>**CA3.2:** O sistema deve validar que o **nome não pode ser removido** (tornar nulo) na edição.</li></ul> |
| **US04** | Como freelancer, quero remover clientes que não trabalho mais. | <ul><li>**CA4.1:** O cliente removido não deve aparecer na listagem.</li><li>**CA4.2:** **Não deve ser possível remover** clientes vinculados a jobs ou pagamentos existentes.</li></ul> |

### 2. 💼 Gestão de Jobs (Épico E-03)

| ID | User Story | Critérios de Aceite |
| :--- | :--- | :--- |
| **US05** | Como freelancer, quero cadastrar jobs vinculados a clientes. | <ul><li>**CA5.1:** Deve ser possível informar cliente, descrição, valor, data e status inicial.</li><li>**CA5.2:** O sistema deve validar que **todos os campos obrigatórios** foram preenchidos (Cliente, Descrição, Valor, Data).</li></ul> |
| **US06** | Como freelancer, quero visualizar todos os jobs cadastrados. | <ul><li>**CA6.1:** A listagem deve mostrar cliente, descrição, valor, data e status.</li><li>**CA6.2:** Deve ser possível filtrar jobs por **status** (ex: pendente, concluído).</li></ul> |
| **US07** | Como freelancer, quero editar dados de um job. | <ul><li>**CA7.1:** Deve ser possível alterar qualquer campo do job.</li><li>**CA7.2:** O sistema deve validar que o **cliente vinculado existe** (Foreign Key válida).</li></ul> |
| **US08** | Como freelancer, quero remover jobs que não são mais relevantes. | <ul><li>**CA8.1:** O job removido não deve aparecer na listagem.</li><li>**CA8.2:** **Não deve ser possível remover** jobs vinculados a qualquer pagamento.</li></ul> |

### 3. 💵 Gestão de Pagamentos (Épico E-04)

| ID | User Story | Critérios de Aceite |
| :--- | :--- | :--- |
| **US09** | Como freelancer, quero registrar pagamentos recebidos de jobs. | <ul><li>**CA9.1:** Deve ser possível informar job, valor, status (recebido/pendente) e data da transação.</li><li>**CA9.2:** O sistema deve validar que o **job existe** e que o valor não é negativo.</li></ul> |
| **US10** | Como freelancer, quero visualizar todos os pagamentos realizados. | <ul><li>**CA10.1:** A listagem deve mostrar valor, status, data, job e o **nome do cliente vinculado**.</li><li>**CA10.2:** Deve ser possível filtrar pagamentos por status (recebido/pendente).</li></ul> |
| **US11** | Como freelancer, quero atualizar o status de um pagamento. | <ul><li>**CA11.1:** Deve ser possível alterar o status entre **pendente** e **recebido**.</li><li>**CA11.2:** O novo status deve ser **refletido instantaneamente** na listagem e no resumo financeiro.</li></ul> |
| **US12** | Como freelancer, quero visualizar um resumo financeiro dos pagamentos. | <ul><li>**CA12.1:** O resumo deve mostrar o **total recebido** e o **total pendente**.</li><li>**CA12.2:** O cálculo deve considerar **apenas pagamentos válidos** (vinculados a Jobs existentes).</li></ul> |

### 4. 🔒 Autenticação e Segurança (Épico E-01)

| ID | User Story | Critérios de Aceite |
| :--- | :--- | :--- |
| **US13** | Como usuário, quero me registrar e fazer login para acessar o sistema. | <ul><li>**CA13.1:** O sistema deve validar login e senha e fornecer um token de acesso.</li><li>**CA13.2:** O acesso a **todas as rotas protegidas** (CRUD de Clientes, Jobs, Pagamentos) deve exigir autenticação via **JWT (JSON Web Token)**.</li><li>**CA13.3:** Senhas devem ser armazenadas com hash.</li></ul> |