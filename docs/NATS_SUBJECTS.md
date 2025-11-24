# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-financial-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-financial-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-financial-core.state.mcp.create` - Criação de novo MCP
- `mcp-financial-core.state.mcp.update` - Atualização de MCP existente
- `mcp-financial-core.state.mcp.delete` - Exclusão de MCP
- `mcp-financial-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-financial-core.state.events.>` - Todos os eventos de estado
- `mcp-financial-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-financial-core.state.events.template` - Eventos relacionados a templates
- `mcp-financial-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-financial-core.state.cache.invalidate` - Invalidação de cache
- `mcp-financial-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-financial-core.mcp.generate` - Geração de projeto MCP
- `mcp-financial-core.mcp.validate` - Validação de projeto MCP
- `mcp-financial-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-financial-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-financial-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-financial-core.mcp.handlers.tools` - Handlers de tools
- `mcp-financial-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-financial-core.ai.chat` - Requisições de chat
- `mcp-financial-core.ai.rag` - Operações de RAG
- `mcp-financial-core.ai.memory` - Operações de memória
- `mcp-financial-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-financial-core.ai.models.>` - Operações com modelos
- `mcp-financial-core.ai.models.load` - Carregamento de modelo
- `mcp-financial-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-financial-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-financial-core.infrastructure.storage.>` - Operações de storage
- `mcp-financial-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-financial-core.services.orchestration.>` - Operações de orquestração
- `mcp-financial-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-financial-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-financial-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-financial-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-financial-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-financial-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-financial-core.<componente>.<evento>` ou `mcp-financial-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-financial-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-financial-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-financial-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-financial-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-financial-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

