# Modelos dos 6 documentos

Estrutura mínima. Seção sem conteúdo real recebe "Não se aplica: <motivo>".

## 01-prd.md

```markdown
# PRD — {{nome}}
Status: rascunho | aprovado · Atualizado: AAAA-MM-DD

## Problema real
## Usuários e contexto
## Objetivos e métrica de sucesso
## Não-objetivos (fora desta entrega)
## Requisitos funcionais
| ID | Requisito | Prioridade (M/S/C/W) | Critério de aceite |
## Requisitos não funcionais
## Riscos e dependências
## Perguntas em aberto
```

## 02-fluxo-do-app.md

```markdown
# Fluxo do app — {{nome}}
## Papéis de usuário
## Mapa de telas e estados
## Fluxo principal (caminho feliz)   ← diagrama Mermaid
## Caminhos infelizes
| Situação | O que o usuário vê | Saída |
(validação, falha de rede, estado vazio, permissão negada, sessão expirada, ação interrompida)
## Requisito do PRD atendido por cada fluxo
```

## 03-ui-ux.md

```markdown
# UI/UX — {{nome}}
## Princípios e design system usado
## Wireframes ou protótipo (links)
## Estados por tela: carregando, vazio, erro, sucesso
## Responsividade
## Acessibilidade
## Microcopy (textos de erro e confirmação)
## Revisão de heurísticas (Nielsen): achados e decisão
```

## 04-trd.md

```markdown
# TRD — {{nome}}
## Stack e justificativa (cada dependência nova: problema, alternativa sem ela, custo de manter)
## Arquitetura: componentes, limites, integrações externas
## Requisitos não funcionais com número (latência, disponibilidade, volume)
## Segurança: autenticação, isolamento entre tenants, dado sensível, LGPD
## Observabilidade
## Ambientes, deploy e variáveis de ambiente (nomes, nunca valores)
## Alternativas descartadas e ADRs relacionados
## Não-objetivos técnicos
## Riscos e incógnitas
```

## 05-esquema-backend.md

```markdown
# Esquema back-end — {{nome}}
## Entidades e ERD   ← diagrama Mermaid erDiagram
## Tabelas: colunas, tipos, chaves, índices, constraints
## Regras de acesso (RLS ou equivalente) por papel
## Política de exclusão e retenção de dados
## Estratégia de migração
## Contratos de API
| Rota | Método | Autenticação | Entrada | Saída | Erros |
```

## 06-plano-de-implementacao.md

```markdown
# Plano de implementação — {{nome}}
## Fases e marcos
(ex.: 1 schema e migrações → 2 API → 3 UI → 4 integração → 5 release)
## Tarefas
| ID | Tarefa | Requisito do PRD | Depende de | Critério de pronto |
## Estratégia de teste por fase
## Rollout e rollback
## Riscos e plano B
## Definição de pronto do projeto
```
