# ⚖️ Regras de Negócio — Meu Freela

Este documento detalha as regras de negócio que governam a lógica e o comportamento do sistema "Meu Freela", garantindo a integridade dos dados e o fluxo de trabalho dos usuários.

---

## 1. Usuários e Autenticação

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN001 | Todo usuário deve se autenticar para acessar funcionalidades protegidas. |
| RN002 | O login é único e obrigatório para cada usuário. |
| RN003 | Senha deve ser armazenada de forma segura (hash). |
| RN004 | Apenas usuários autenticados podem cadastrar, editar ou remover clientes, jobs e pagamentos. |

---

## 2. Clientes

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN005 | O nome do cliente é obrigatório e deve ser único. |
| RN006 | Não é permitido remover clientes que possuam jobs ou pagamentos vinculados. |
| RN007 | Dados do cliente podem ser atualizados, exceto o identificador único (id). |

---

## 3. Jobs (Projetos/Serviços)

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN008 | Todo job deve estar vinculado a um cliente existente. |
| RN009 | Campos obrigatórios: cliente, descrição, valor, data. |
| RN010 | Não é permitido remover jobs que possuam pagamentos vinculados. |
| RN011 | O status do job pode ser alterado (ex: pendente, concluído). |

---

## 4. Pagamentos

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN012 | Todo pagamento deve estar vinculado a um job existente. |
| RN013 | Campos obrigatórios: job, valor, status (recebido/pendente), data. |
| RN014 | O status do pagamento pode ser atualizado de pendente para recebido e vice-versa. |
| RN015 | Não é permitido remover pagamentos já marcados como recebido. |
| RN016 | O nome do cliente deve ser exibido junto ao pagamento. |

---

## 5. Resumo Financeiro

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN017 | O sistema deve calcular o total recebido e o total pendente com base nos pagamentos cadastrados. |
| RN018 | Apenas pagamentos válidos (vinculados a jobs e clientes existentes) entram no cálculo. |

---

## 6. Segurança

| ID da Regra | Regra de Negócio |
| :--- | :--- |
| RN019 | Todas as rotas de clientes, jobs e pagamentos exigem autenticação via JWT. |
| RN020 | Dados sensíveis não devem ser expostos em respostas da API. |