
    erDiagram
      GROUPED_METRIC {
          int id PK "id"
          string key "slug/identificador"
          string name
          string description
      }

    METRIC {
        int id PK
        string key "slug"
        string question "pergunta"
        int grouped_metric_id FK
    }

    INDICATOR {
        int id PK
        string key
        string name
        string description
        int metric_id FK "métrica original relacionada (opcional)"
    }

    ACTION_SOURCE {
        int id PK
        string code "Fritz | AI | RESTAURANT"
        string name
        string description
    }

    ACTION {
        int id PK
        string text "texto da ação (até 10 por grupo)"
        int grouped_metric_id FK "ação vinculada a grouped_metric"
        int ranked_order "ordem opcional"
    }

    RESTAURANT {
        int id PK
        string name
        string contact_info
    }

    RESTAURANT_ACTION {
        int id PK
        int restaurant_id FK
        int action_id FK
        string text "versão customizada pelo restaurante"
    }

    AI_ACTION {
        int id PK
        int action_id FK "referência à ação (opcional)"
        string generated_text
        json meta "dados da geração, prompt, filtro usado"
        date generated_at
    }

    GROUPED_METRIC ||--o{ METRIC : "contains"
    GROUPED_METRIC ||--o{ ACTION : "has up to 10 actions"
    METRIC ||--o{ INDICATOR : "may generate"
    ACTION_SOURCE ||--o{ AI_ACTION : "source for AI"
    RESTAURANT ||--o{ RESTAURANT_ACTION : "provides"
    ACTION ||--o{ RESTAURANT_ACTION : "can be overridden by restaurant"
