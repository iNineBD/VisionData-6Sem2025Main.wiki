# Diretrizes da API

Bem-vindo às **Diretrizes da API** da nossa equipe.  
Este documento serve como guia oficial para padronização, comunicação e colaboração em nosso ambiente de desenvolvimento.  
Siga estas orientações para garantir um fluxo de trabalho consistente e eficiente entre todos os membros.

---

## 🧩 Regras de Desenvolvimento

As regras de desenvolvimento são implementadas para garantir a qualidade, manutenção e escalabilidade do nosso código.  
Todos os membros da equipe devem seguir estas diretrizes para manter a consistência em todo o projeto.  
Nosso foco é criar código limpo, testável e de fácil compreensão.

---

## 📂 Repositórios

Nossos repositórios são organizados para facilitar o acesso e o desenvolvimento colaborativo.  
Mantemos repositórios separados para o **frontend**, **backend**, **x**, **y** e **z**, com permissões adequadas para cada membro.  
Cada repositório contém sua própria documentação e instruções específicas.

- **Main:** [https://github.com/iNineBD/6Sem2025Main](https://github.com/iNineBD/6Sem2025Main)
- **Front:** [GitHub - iNineBD/6Sem2025Front](https://github.com/iNineBD/6Sem2025Front)
- **Server:** [GitHub - iNineBD/Server6Sem2025](https://github.com/iNineBD/Server6Sem2025)
- **IA:** [GitHub - iNineBD/6Sem2025IA](https://github.com/iNineBD/6Sem2025IA)

---

## 🧱 Padrões de Commit

Seguir padrões de commit consistentes é essencial para manter a legibilidade e rastreabilidade do histórico do projeto.  
Use mensagens claras e descritivas que expliquem o **"o quê"** e o **"por quê"** da alteração.

### Estrutura

```
[TASK]: [TIPO] (Descrição)
```

### 🔹 Formato `[TASK]`
Deve seguir o padrão usado no Jira:  
**API-[NUMERO DA TASK]**  
> *Exceto em tasks do tipo `PREP` e `DOC`, que não possuem chave no Jira.*

### 🔹 Formato `[TIPO]`

| Tipo | Descrição |
|------|------------|
| PREP | Preparação de projeto |
| FEAT | Nova funcionalidade |
| FIX | Correção de bug |
| DOC | Documentação |
| STYLE | Formatação |
| REFACTOR | Refatoração |
| TEST | Testes |
| CHORE | Manutenção |

### 🔹 Formato `[Descrição]`
Descrição concisa (máx. 50 caracteres).  
**Exemplo:**  
`API-06-feat: implementa autenticação via JWT`

---

## 🌿 Regras de Branch

Para manter o código organizado e colaborativo, seguimos uma estrutura simples de rastreamento.

### Estrutura de branch

```
[TASK]-Descrição da task
```

- **TASK:** número do card no Jira.  
- **Descrição da task:** título herdado da task.  
Exemplo: `API-06-Autenticação JWT`

> Diferente do commit, aqui não é necessário especificar o tipo de implementação.

---

## 🏗️ Hierarquia de Branches

| Branch | Descrição |
|--------|------------|
| **Prod** | Branch validada com CI para deploy |
| **Main** | Produção estável, protegida contra commits diretos |
| **Develop** | Integração temporária para homologações |
| **TASK** | Branch individual de tarefa, criada a partir da Sprint |

Fluxo:
1. Criar a branch da Sprint correspondente.  
2. Cada dev trabalha em sua própria branch de task.  
3. Ao concluir, realizar *Pull Request* para a branch Sprint.

Demonstração Visual:
<img width="1303" height="193" alt="image" src="https://github.com/user-attachments/assets/347e2393-b4c7-4d9c-a338-7c72b2c0e837" />

---

## 🚀 Origens e Deploy

- **main:** deploy de produção.  
- **develop:** deploy de homologação.

---

## ⚙️ Fluxo de Trabalho e Regras Gerais

- Crie branches a partir da Sprint.  
- Não realize merges quebrados.  
- Antes de merge para `main`, revise e valide a versão.  
- Merge via **Pull Request** com pelo menos **1 aprovação**.  
- Faça **rebase** antes de merge para manter histórico limpo.

---

## 📅 Reuniões

### 🔹 Planejamento
- **Quando:** início de cada sprint  
- **Duração:** até 2 horas  
- **Objetivo:** definir escopo e estimativas (planning poker)

### 🔹 Retrospectiva
- **Quando:** quartas-feiras, após reunião dos masters  
- **Duração:** até 1 hora  
- **Objetivo:** revisar acertos, melhorias e próximos passos  

> Horários são flexíveis conforme necessidade da equipe.

---

## 🤝 Regras de Convivência

Para um ambiente colaborativo e saudável, seguimos diretrizes de respeito, clareza e produtividade.

---

### 🟢 Soft Rules

- **Comunicação:** clara e objetiva; use canais oficiais (WhatsApp).  
- **Pontualidade:** respeite horários e prazos.  
- **Colaboração:** ajude colegas e compartilhe conhecimento.  
- **Proatividade:** identifique e atue em demandas abertas.

---

### 🔴 Hard Rules

Regras inflexíveis, passíveis de desligamento por justa causa:

1. **Entregas:** cumprir tarefas da sprint é obrigatório.  
2. **Código:** proibido commits diretos em `main` ou `develop`.  
3. **Confidencialidade:** dados do projeto são sigilosos.  
4. **Ausências:** faltas consecutivas em reuniões ou apresentações, sem justificativa, podem levar à demissão automática.

> Julgamentos serão realizados conforme gravidade e diretrizes internas.

---
