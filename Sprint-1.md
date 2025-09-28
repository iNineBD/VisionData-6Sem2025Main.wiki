<h1 align="center">🚨Sprint 1 - 08/09/2025 a 28/09/2025</h1>

# 🎯 Objetivos da Sprint
Esta Sprint teve um foco duplo: a entrega de funcionalidades de alto impacto para o cliente e o fortalecimento da infraestrutura da aplicação.
As principais entregas de valor para o usuário foram:
- Busca Vetorizada de Tickets: Implementação de um mecanismo de busca avançada que permite aos usuários encontrar tickets usando consultas baseadas em similaridade semântica.
- Dashboards Quantitativos: Construção de painéis analíticos baseados em um modelo de Data Warehouse (DW), garantindo métricas mais precisas e acuradas para acompanhamento de desempenho.
- Log de Atividades (Auditoria): Criação de um sistema de log robusto para registrar todas as atividades e alterações realizadas dentro do sistema.

Paralelamente, investimos em bases sólidas de infraestrutura:

- CI/CD: Configuração de esteiras de Integração Contínua e Entrega Contínua para os repositórios, agilizando e automatizando o deploy.

- Qualidade de Código: Implementação de testes estáticos via SonarQube para monitoramento contínuo da qualidade e segurança do código.

- Infraestrutura em VM Centralizada: Configuração de uma Máquina Virtual (VM) unificada para centralizar todas as ferramentas de desenvolvimento e os projetos. Isso garante um acesso padronizado aos data stores (bancos de dados relacional e vetorizado), otimizando o desenvolvimento e a integração.

# Diagrama de Entidade de Relacionamento (DER) 
## Modelagem DW
O modelo DW foi estabelecido para suportar as análises quantitativas, utilizando um esquema que favorece a performance na consulta de métricas de negócios.

<img width="647" height="680" alt="banco-api - DW - dbo" src="https://github.com/user-attachments/assets/9f5f59c6-63c1-4ccd-872f-43c4a9aed37f" />

## Modelagem do Banco não relacional
O mapeamento abaixo detalha a estrutura do índice de tickets, otimizado para a busca vetorizada e a recuperação rápida de dados. A configuração inclui o analyzer "brazilian" para garantir a precisão da busca textual em português (stemming e stop words).

<details>
<summary>Clique para expandir o Mapeamento do Índice de Tickets</summary>

```bash
{
  "mappings": {
    "properties": {
      "ticket_id": {
        "type": "keyword"
      },
      "title": {
        "type": "text",
        "analyzer": "brazilian",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "brazilian"
      },
      "channel": {
        "type": "keyword"
      },
      "device": {
        "type": "keyword"
      },
      "current_status": {
        "type": "keyword"
      },
      "sla_plan": {
        "type": "keyword"
      },
      "priority": {
        "type": "keyword"
      },
      "dates": {
        "properties": {
          "created_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          },
          "first_response_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          },
          "closed_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          }
        }
      },
      "company": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "cnpj": {
            "type": "keyword"
          },
          "segment": {
            "type": "keyword"
          }
        }
      },
      "created_by_user": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "full_name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "email": {
            "type": "keyword"
          },
          "phone": {
            "type": "keyword"
          },
          "cpf": {
            "type": "keyword"
          },
          "is_vip": {
            "type": "boolean"
          }
        }
      },
      "assigned_agent": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "full_name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "email": {
            "type": "keyword"
          },
          "department": {
            "type": "keyword"
          }
        }
      },
      "product": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "code": {
            "type": "keyword"
          },
          "description": {
            "type": "text",
            "analyzer": "brazilian"
          }
        }
      },
      "category": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          }
        }
      },
      "subcategory": {
        "properties": {
          "id": {
            "type": "keyword"
          },
          "name": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          }
        }
      },
      "interactions": {
        "type": "nested",
        "properties": {
          "id": {
            "type": "keyword"
          },
          "author_type": {
            "type": "keyword"
          },
          "author_id": {
            "type": "keyword"
          },
          "author_name": {
            "type": "text",
            "analyzer": "brazilian"
          },
          "message": {
            "type": "text",
            "analyzer": "brazilian"
          },
          "is_public": {
            "type": "boolean"
          },
          "created_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          }
        }
      },
      "attachments": {
        "type": "nested",
        "properties": {
          "id": {
            "type": "keyword"
          },
          "filename": {
            "type": "text",
            "analyzer": "brazilian",
            "fields": {
              "keyword": {
                "type": "keyword",
                "ignore_above": 256
              }
            }
          },
          "mime_type": {
            "type": "keyword"
          },
          "size_bytes": {
            "type": "long"
          },
          "storage_path": {
            "type": "keyword",
            "index": false
          },
          "uploaded_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          }
        }
      },
      "tags": {
        "type": "keyword"
      },
      "status_history": {
        "type": "nested",
        "properties": {
          "from_status": {
            "type": "keyword"
          },
          "to_status": {
            "type": "keyword"
          },
          "changed_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          },
          "changed_by_agent_id": {
            "type": "keyword"
          },
          "changed_by_agent_name": {
            "type": "text",
            "analyzer": "brazilian"
          }
        }
      },
      "audit_logs": {
        "type": "nested",
        "properties": {
          "entity_type": {
            "type": "keyword"
          },
          "entity_id": {
            "type": "keyword"
          },
          "operation": {
            "type": "keyword"
          },
          "performed_by": {
            "type": "keyword"
          },
          "performed_at": {
            "type": "date",
            "format": "yyyy-MM-dd HH:mm:ss||yyyy-MM-dd||epoch_millis"
          },
          "details": {
            "type": "object",
            "enabled": false
          }
        }
      },
      "sla_metrics": {
        "properties": {
          "first_response_time_minutes": {
            "type": "integer"
          },
          "resolution_time_minutes": {
            "type": "integer"
          },
          "first_response_sla_breached": {
            "type": "boolean"
          },
          "resolution_sla_breached": {
            "type": "boolean"
          }
        }
      },
      "search_text": {
        "type": "text",
        "analyzer": "brazilian"
      }
    }
  },
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "brazilian": {
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "brazilian_stop",
            "brazilian_stemmer",
            "asciifolding"
          ]
        }
      },
      "filter": {
        "brazilian_stop": {
          "type": "stop",
          "stopwords": "_brazilian_"
        },
        "brazilian_stemmer": {
          "type": "stemmer",
          "language": "brazilian"
        }
      }
    }
  }
}
```

</details>


# 📈 Painel com os Dashboards  
O painel de dashboards foi desenvolvido para fornecer uma visão clara das métricas de atendimento. Os dados vêm diretamente do modelo DW, garantindo a precisão dos KPIs, como:

- Quantidade de tickets por categoria.
- Quantidade de tickets por tag 
- Quantidade de tickets por departamento 
- Quantidade de tickets por canal
- Total de tickets

https://github.com/user-attachments/assets/2fe0d586-2ed8-46ab-819e-6bd512c24b1f



# 🔢 Painel com os tickets - Busca vetorizada 
O painel de tickets agora integra a busca vetorizada (semantic search). Isso permite que o usuário encontre tickets de forma mais intuitiva, utilizando a similaridade de significado entre a consulta e o conteúdo do ticket, mesmo que as palavras exatas não sejam usadas.

https://github.com/user-attachments/assets/30d9abb9-9cf5-449f-801c-5940ac5bfc88

# Conclusão 
Ao final desta Sprint 1, todas as atividades propostas foram concluídas com sucesso. 🥳

Estabelecemos os pilares de infraestrutura (CI/CD, SonarQube, VM) e entregamos funcionalidades cruciais para o cliente (Dashboards via DW, Busca Vetorizada e Log de Atividades). A base para a análise de dados e a experiência de busca do usuário foi significativamente aprimorada.

Com essa construção sólida, a equipe está pronta para avançar para as próximas etapas de desenvolvimento.

# 🔥 Burndown

<img width="1653" height="475" alt="image" src="https://github.com/user-attachments/assets/2c7b8b38-6c5a-4b97-9002-86910abd46ce" />

