# Arquitetura Técnica — cortex_gestaoeduc

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["cortex_gestaoeduc (Python)"]
        app["app (101 arq.)"]
        media["media (2 arq.)"]
        migrations["migrations (1 arq.)"]
    end
    USER --> app
    app --> media
    media --> migrations
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
        SQLITE["SQLite Local Store"]
    end
    migrations -.-> PG
    migrations -.-> SQLITE
```

## 2. Responsabilidade dos Módulos

### `app/`
- **Arquivos mapeados:** 101
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `app`

### `media/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `media`

### `migrations/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `migrations`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
