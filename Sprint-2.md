<h1 align="center">🚨Sprint 2 - 29/09/2025 a 19/10/2025</h1>

# 🎯 Objetivos da Sprint
Esta Sprint teve como meta principal a implementação de novas funcionalidades voltadas à inteligência preditiva e ao fortalecimento da segurança do sistema, com foco na conformidade e escalabilidade futura.

As principais **User Stories** planejadas foram:
1. **Dashboard de Métricas Quantitativas** – Visualização de indicadores de desempenho para acompanhamento de resultados.  
2. **Dashboard de Métricas Qualitativas** – Identificação de gargalos e padrões nos atendimentos.  
3. **Previsões de Produtos e Clientes** – Exibição de previsões estratégicas relacionadas a produtos e clientes atendidos.  
4. **Backup de Logs (LGPD)** – Execução automática de backups de logs para garantir integridade e conformidade legal.  
5. **Gestão de Dados Sensíveis (LGPD)** – Anonimização e exclusão de dados pessoais conforme normas da LGPD.

Devido a contratempos técnicos e priorizações emergenciais, apenas as seguintes entregas foram concluídas nesta Sprint:

- **Implementação dos Algoritmos de Predição:**  
  Desenvolvimento de modelos preditivos baseados em métricas históricas do DW para gerar insights automáticos sobre desempenho de produtos e clientes.



- **Sistema de Login:**  
  Criação de um fluxo de autenticação seguro, com integração à base de usuários e controle de acesso por nível de permissão.



# ⚙️ Entregas Realizadas

### 🔮 Algoritmos de Predição
Os algoritmos utilizam dados do Data Warehouse para gerar previsões sobre métricas de atendimento e comportamento de clientes.  
O modelo foi estruturado para suportar múltiplos tipos de previsão, com base em regressões lineares e médias ponderadas.
> Trazemos predição geral, trazendo quantos tickets serão abertos sem uma distinção.

https://github.com/user-attachments/assets/29441974-da67-4a34-9b76-0d0839affb54

> Trazemos predição por companhia, trazendo quantos tickets serão abertos de determinadas companhias.

https://github.com/user-attachments/assets/9912f4b8-caa8-46d8-b3ef-445248d3cc19


> Trazemos predição por companhia, trazendo quantos tickets serão abertos por determinados produtos.

https://github.com/user-attachments/assets/dc45602a-e5e8-413e-9bbe-6bf9b76bd268


### 🔐 Sistema de Login
- Implementação de autenticação segura via **JWT**.  

Utilizamos o método por JWT com tokens para criação do nosso login, segue abaixo uma breve demonstração de funcionamento:
<img width="850" height="420" alt="image" src="https://github.com/user-attachments/assets/1eacbbac-8e70-47cf-8a03-ff3535000763" />

- Criação de controle de sessões e níveis de acesso (usuário comum e administrador).  
<img width="850" height="420" alt="image" src="https://github.com/user-attachments/assets/6819877b-0214-4965-a679-0b723f881373" />

- Integração direta com o módulo de auditoria para registro de login/logout.  

# 📊 Banco de Dados
As bases de dados foram mantidas com pequenas otimizações de performance no esquema DW.  
A integração com o módulo preditivo exigiu a criação de uma **tabela de histórico agregada**, destinada à coleta de métricas temporais.
> Também realizamos preparações para utilização de backups, e rastreio de logs do sistema, que servirão de como estrutura para próxima sprint.

# 📈 Painel e Dashboards
Embora o desenvolvimento dos dashboards tenha sido parcialmente adiado, a estrutura de endpoints e consultas já foi preparada para integração na Sprint 3.  
> *O foco foi garantir que o pipeline de dados e os cálculos preditivos estivessem prontos para visualização posterior.*

# 🔢 Status Geral
| User Story | Descrição | Prioridade | Status |
|-------------|------------|-------------|----------|
| 3 | Dashboard de métricas quantitativas | MEDIUM | ⏸️ Planejada |
| 4 | Dashboard de métricas qualitativas | MEDIUM | ⏸️ Planejada |
| 5 | Previsões de produtos/clientes | HIGH | ✅ Concluída (algoritmos base) |
| 6 | Backup de logs (LGPD) | HIGH | ⏸️ Planejada |
| 7 | Gestão de dados sensíveis (LGPD) | HIGH | ⏸️ Planejada |

# 🧩 Conclusão
Apesar das dificuldades enfrentadas, a equipe concluiu com sucesso os módulos de **predição** e **autenticação**, estabelecendo bases sólidas para as próximas etapas.

A Sprint 3 terá como prioridade:
- Finalização e integração dos dashboards visuais.
- Implementação dos mecanismos de backup e anonimização de dados sensíveis.
- Integração dos modelos preditivos ao frontend.

# 🔥 Burndown
<img width="850" height="420" alt="burndown" src="https://github.com/user-attachments/assets/65790885-d1e5-42d3-8328-50ddfd583a43" />

