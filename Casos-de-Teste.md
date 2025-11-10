# 🧪 Casos de Teste e Condições de Teste — Meu Freela

Este documento lista os casos de teste para o sistema "Meu Freela", com rastreabilidade direta para as Regras de Negócio (RN) definidas no documento principal.

---

## 1. 🔑 Testes de Usuários e Autenticação

| ID do Teste | RN Rastreável | Condição de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CT-001** | RN001 | Verificar autenticação obrigatória para acesso a funcionalidades protegidas. | O token JWT permanece válido até o tempo de expiração configurado. O usuário autenticado mantém acesso às rotas protegidas enquanto o token for válido. |
| **CT-002** | RN001 | Verificar unicidade e obrigatoriedade do login do usuário. | add |
| **CT-003** | RN001 | Autenticação bem-sucedida com credenciais válidas. | Token JWT válido é gerado e pode ser utilizado para acessar rotas protegidas.|
| **CT-004** | RN001 | Falha de autenticação com senha incorreta. | Nenhum token JWT é gerado. |
| **CT-005** | RN001 | Falha de autenticação com login inexistente. | adicionar |
| **CT-006** | RN001 | Validação de campos obrigatórios na autenticação | Nenhum token JWT é gerado. |

---

## 2. 👥 Testes de Clientes

| ID do Teste | RN Rastreável | Condição de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CT-007** | RN005 | Cadastrar cliente com sucesso. | Cliente “Empresa Alpha Ltda” cadastrado na base de dados. |
| **CT-008** | RN005 | Cadastro de cliente com um nome que já existe. | Falha ao cadastrar cliente sem nome. |
| **CT-009** | RN006 | Impedir cadastro de cliente com nome duplicado. | Nenhum novo cliente é criado. |
| **CT-010** | RN007 | Atualizar dados de cliente (exceto ID). | Cliente atualizado com sucesso e o id permanece inalterado. |
| **CT-011** | RN005 | Cadastro de cliente com um nome que já existe. | Falha ao cadastrar cliente sem nome. |
| **CT-012** | RN006 | Impedir cadastro de cliente com nome duplicado. | Nenhum novo cliente é criado. |
| **CT-013** | RN007 | Impedir alteração do identificador único (ID) do cliente. | Nenhuma alteração aplicada ao ID. |
| **CT-014** | RN005 | Impedir exclusão de cliente com jobs vinculados| Cliente permanece cadastrado na base. |
| **CT-015** | RN006 | Impedir exclusão de cliente com pagamentos vinculados | Cliente permanece cadastrado na base. |
| **CT-016** | RN007 | Remover cliente sem vínculos | Cliente removido com sucesso da base. |
| **CT-017** | RN008 |Impedir exclusão de cliente com pagamentos vinculados | Cliente permanece cadastrado na base.|

---

## 3. 💼 Testes de Jobs (Projetos/Serviços)

| ID do Teste | RN Rastreável | Condição de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CT-JB-001** | RN008 / RN009 | Cadastro de Job sem vínculo com um cliente existente (`cliente_id` nulo ou inválido). | O sistema deve rejeitar o cadastro com erro de validação de Foreign Key. |
| **CT-JB-002** | RN009 | Cadastro de Job com o campo "Valor" nulo. | O sistema deve rejeitar o cadastro com mensagem "Valor é obrigatório". |
| **CT-JB-003** | RN010 | Tentativa de remover um Job que possui pelo menos 1 Pagamento vinculado. | O sistema deve bloquear a remoção e exibir uma mensagem informativa. |
| **CT-JB-004** | RN011 | Alteração do status do Job de "Pendente" para "Concluído". | O status deve ser atualizado na listagem de Jobs. |

---

## 4. 💵 Testes de Pagamentos

| ID do Teste | RN Rastreável | Condição de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CT-PG-001** | RN012 / RN013 | Cadastro de Pagamento sem vínculo com um Job existente (`job_id` nulo ou inválido). | O sistema deve rejeitar o cadastro. |
| **CT-PG-002** | RN014 | Atualização do Status de "Pendente" para "Recebido" e vice-versa. | A atualização deve ser bem-sucedida e refletida no Resumo Financeiro. |
| **CT-PG-003** | RN015 | Tentativa de remover um Pagamento cujo status é "Recebido". | O sistema deve bloquear a remoção e exibir uma mensagem. |
| **CT-PG-004** | RN016 | Visualização do detalhe de um Pagamento. | O nome do cliente do Job vinculado deve ser exibido. |

---

## 5. 💰 Testes de Resumo Financeiro

| ID do Teste | RN Rastreável | Condição de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CT-RF-001** | RN017 | Simulação de 3 pagamentos: P1 (R$ 100, Recebido), P2 (R$ 50, Pendente), P3 (R$ 200, Recebido). | O Total Recebido deve ser R$ 300,00. O Total Pendente deve ser R$ 50,00. |
| **CT-RF-002** | RN018 | Cálculo do Resumo Financeiro com um Pagamento (P4) que possui um Job inválido/excluído. | O valor do P4 **não deve ser incluído** no cálculo do Total Recebido nem do Total Pendente. |