<h1 align="center">🚨 Sprint 3 – 03/11/2025 a 23/11/2025</h1>

# 🎯 Objetivos da Sprint
A Sprint 3 teve como foco o fortalecimento da **segurança**, **gestão de dados sensíveis**, **controle de acesso**, além da criação de mecanismos que garantam conformidade com a **LGPD**.  
O objetivo central foi consolidar funcionalidades críticas de privacidade, permissão e integridade dos dados, preparando o sistema para as próximas etapas.

As **User Stories** priorizadas foram:

1. **Gestão de Dados Sensíveis (LGPD)** – Anonimização e exclusão de dados pessoais.  
2. **Controle de Permissões e Consentimento** – Garantir acesso seguro apenas a usuários autorizados.  
3. **Gestão de Perfis e Níveis de Acesso** – Divisão clara entre usuários, analistas e administradores.  
4. **Exportação de Insights Gerados por IA** – Suporte à extração de análises para uso externo.  
5. **Login Seguro** – Reforço da autenticação.  
6. **Manual do Usuário** – Documentação inicial do sistema.

As entregas priorizadas envolveram reforço da segurança e governança de dados.

---

# ⚙️ Entregas Realizadas

## 🛡️ Gestão de Dados Sensíveis (LGPD)
Foi desenvolvido o módulo responsável por anonimizar, mascarar e remover dados pessoais conforme exigências legais.

**Inclui:**
- Remoção lógica e física de dados pessoais.  
- Registro detalhado das operações em auditoria.
- Criação de logs utilizando ferramenta Kibanna para rastreamento de requisições no server.

> A entrega garante aderência às normas de proteção de dados e minimização de riscos.

---

## 🔐 Controle de Permissões e Consentimento
Implementado o controle de acesso baseado em regras e perfis.
Sendo estes os perfis: 

- Público
- Suporte  
- Gerente
- Administrador  

# **Permissões e Funcionalidades do Sistema**


## **Principais funcionalidades**

- **Público (Sem autenticação)**
  - Cadastrar usuário — `POST /auth/register`
  - Login com senha — `POST /auth/login`
  - Login com Microsoft OAuth — `GET /auth/microsoft/login`
  - Visualizar termo de uso ativo — `GET /auth/terms/active`

- **Todas as roles**
  - Trocar a própria senha — `POST /auth/change-password`
  - Excluir a própria conta — `DELETE /auth/delete-account`
  - Visualizar próprio status de consentimento — `GET /consents/me`

- **SUPPORT (Suporte)**
  - Todas as permissões de autenticado +
  - Visualizar métricas de tickets — `GET /metrics/tickets/*`
  - Visualizar e buscar tickets
    - `GET /tickets/:id`
    - `GET /tickets/query`

- **MANAGER (Gerente)**
  - Todas as permissões do SUPPORT +
  - **Gerenciamento de usuários**
    - Listar usuários — `GET /users`
    - Visualizar usuário específico — `GET /users/:id`
    - Editar usuário — `PUT /users/:id`

- **ADMIN (Administrador)**
  - Todas as permissões do MANAGER +
  - **Exclusão de usuários**
    - Excluir outros usuários — `DELETE /users/:id`
  - **Gerenciamento de termos de uso**
    - Listar todos os termos — `GET /terms`
    - Criar novo termo — `POST /terms`
  - Visualizar consentimento de qualquer usuário — `GET /consents/user/:userId`

---

## **Resumo das funcionalidades**

| **Funcionalidade**           | **SUPPORT** | **MANAGER** | **ADMIN** |
|------------------------------|:-----------:|:-----------:|:---------:|
| Métricas e Tickets           | ✔️          | ✔️          | ✔️        |
| Visualizar Usuários          | ❌          | ✔️          | ✔️        |
| Editar Usuários              | ❌          | ✔️          | ✔️        |
| Excluir Usuários             | ❌          | ✔️          | ✔️        |
| Gerenciar Termos de Uso      | ❌          | ❌          | ✔️        |
| Visualizar Consentimentos    | Próprio     | Próprio     | Todos     |
| Excluir Própria Conta        | ✔️          | ✔️          | ✔️        |
| Trocar Própria Senha         | ✔️          | ✔️          | ✔️        |

---

## 📤 Exportação de Insights (IA)
Desenvolvido o endpoint que exporta resultados e análises da inteligência artificial, permitindo integração com ferramentas externas.



https://github.com/user-attachments/assets/4eb3a23a-2c3c-439c-98e6-10afd77fc0e6




---

## 🔑 Aprimoramento do Sistema de Login
Melhorias implementadas:

- Revalidação periódica do token.  
- Política de bloqueio após tentativas incorretas.  
- Reforço de senha e fluxo de redefinição.
- Login via Microsoft.


https://github.com/user-attachments/assets/e2f8fa48-4e8c-4522-89bc-fc8b09cc7e53




---

## 👥Gerenciamento de usuários
Desenvolvido funcionalidade para gerenciamento de usuários, isto é:
   - Edição

https://github.com/user-attachments/assets/fa42cba7-e5b6-4933-9885-ef0a5ef433c9

   - Exclusão


https://github.com/user-attachments/assets/80777b11-bee5-4fff-98e2-21b0d2a71532

> o usuário cadastrado sempre irá acessar com o nível mais baixo de permissão, e ao ser deletado, suas alterações em log permanecem referenciadas, mas seus dados sensíveis serão todos adaptados e/ou excluídos para evitar qualquer tipo de vazamentos.

## 📘 Manual do Usuário
Criada a última versão contendo:

- Descrição do fluxo básico de uso  
- Acesso e login  
- Permissões  
- Primeiros passos no sistema  
- Exportação de insights

# 📈 Status Geral da Sprint

| User Story | Descrição | Prioridade | Status |
|-----------|-----------|------------|--------|
| 7 | Gestão de dados sensíveis (anonimização) | MEDIUM | ✅ Concluída |
| 8 | Controle de permissões e consentimento | MEDIUM | ✅ Concluída |
| 9 | Gestão de níveis de acesso | LOW | ✅ Concluída |
| 10 | Exportação de insights por IA | LOW | ✅ Concluída |
| 11 | Login seguro | LOW | ✅ Concluída |
| 12 | Manual do usuário | LOW | ✅ Concluída |

---

# 🧩 Conclusão
A equipe avançou significativamente nas áreas de segurança, privacidade e governança de dados, conseguindo com sucesso entregar tudo que foi prometido a sprint, também resolvendo pendências passadas e finalizando o projeto API com sucesso!

Desde já, agradecemos imensamente a participação efetiva de todos os envolvidos, sendo estes docentes, empresa e alunos.  

---

# 🔥 Burndown
*Inserir aqui a imagem do burndown da Sprint.*
<img width="1615" height="399" alt="image" src="https://github.com/user-attachments/assets/a1a7894d-9500-4c23-8ef8-01df230085d7" />

