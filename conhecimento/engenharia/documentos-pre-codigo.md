---
titulo: "Documentos obrigatórios antes de codar — PRD, TRD, fluxo, UI/UX, schema e plano"
resumo: "Os 6 documentos que todo projeto ou módulo novo precisa ter antes da primeira linha de código, em que ordem, o que cada um decide e o que fica de fora."
tipo: conceito
dominio: conhecimento
tags: [engenharia/processo, documentacao, prd, trd]
status: ativo
atualizado: 2026-11-18
---

# Documentos obrigatórios antes de codar

## 📌 Resumo

**Regra:** nenhum projeto ou módulo novo recebe código sem os 6 documentos abaixo aprovados pelo Murilo. Escrever errado no papel custa horas; corrigir depois de implementado custa semanas. Para agente de IA a regra pesa mais: sem documento, ele preenche a lacuna com suposição e entrega código plausível, mas errado.

> 💡 **Analogia:** planta, elétrica, hidráulica e cronograma de obra antes de levantar parede.

## 🧠 Conceitos principais

### Ordem e dependência

```text
1 PRD → 2 Fluxo do app → 3 UI/UX → 4 TRD → 5 Esquema back-end → 6 Plano de implementação
 (o quê)   (jornada)      (tela)    (como)      (dados + API)       (ordem de execução)
```

Cada documento consome o anterior. O PRD vem primeiro e o plano por último. A ordem da lista original foi ajustada: o fluxo vem antes de UI/UX, e o TRD antes do schema, porque o schema obedece às restrições técnicas do TRD.

### 1. PRD — Product Requirements Document

Responde **o quê, para quem e por quê**. Nunca dita tecnologia: escreva "o painel carrega em até 200 ms", não "usar Redis".

Conteúdo mínimo: problema real, usuários, objetivos e métrica de sucesso, **não-objetivos** (o que fica fora desta entrega), requisitos funcionais com **critério de aceite testável**, requisitos não funcionais, riscos e perguntas em aberto.

Gerado com a skill `levantamento-requisitos`.

### 2. Fluxo do app

Jornada passo a passo até o objetivo, em diagrama (Mermaid) ou lista numerada. Cobre **caminho feliz e caminhos infelizes**: erro de validação, falha de rede, estado vazio, permissão negada, sessão expirada, ação interrompida no meio.

Conteúdo mínimo: mapa de telas e estados, fluxo por papel de usuário, gatilhos e saídas de cada tela.

### 3. UI e UX design

Traduz o fluxo em telas e comportamento. Contém: wireframes ou protótipo, componentes reutilizados do design system da Async, estados (carregando, vazio, erro, sucesso), responsividade, acessibilidade e microcopy dos textos de erro.

Passa pela skill `heuristicas-nielsen` na revisão e usa `impeccable-ui` na execução.

### 4. TRD — Technical Requirements Document

Responde **como o sistema deve se comportar tecnicamente**, em nível de arquitetura. Escopo: sistema ou módulo inteiro. Detalhe fino de componente fica no plano.

Conteúdo mínimo: stack e justificativa, arquitetura (componentes, limites, integrações externas), requisitos não funcionais com número (latência, disponibilidade, volume), segurança (autenticação, isolamento entre tenants, dado sensível, LGPD), observabilidade (ver [[adr-001-observabilidade]]), ambientes e deploy, alternativas descartadas.

Decisão estrutural difícil de reverter vira ADR, via skill `decisao-arquitetural`, e o TRD aponta para ela.

### 5. Esquema back-end

Contrato de dados e de API, definido antes do código.

Conteúdo mínimo: entidades e ERD, tipos, chaves, índices, regras de integridade, política de exclusão (soft ou hard delete), retenção, estratégia de migração, políticas de acesso por linha (RLS) quando houver multi-tenant, e contratos de API (rota, payload de entrada e saída, erros, autenticação).

### 6. Plano de implementação

Transforma tudo em trabalho executável.

Conteúdo mínimo: fases com marcos (ex.: schema e migrações → API → UI → integração → release), tarefas pequenas e verificáveis com dependências, critério de pronto por fase, estratégia de teste, plano de rollout ou rollback, riscos e incógnitas com plano B.

Cada tarefa referencia o requisito do PRD que ela atende. É essa rastreabilidade que `spec-compliance` audita depois.

## ⚠️ Erros comuns

- **PRD com solução técnica dentro:** mistura "o quê" com "como" e trava o TRD.
- **Sem não-objetivos:** o escopo cresce sem ninguém decidir.
- **Só caminho feliz no fluxo:** o erro aparece em produção.
- **Schema depois do código:** a modelagem vira consequência da tela, e a migração dói.
- **Documento que nunca mais é aberto:** trate como documento vivo, atualizado por PR quando a realidade mudar.
- **Processo pesado para mudança trivial:** ver o portão de porte abaixo.

## ✅ Como aplicar na prática

1. Projeto ou módulo novo → rode a skill `documentos-pre-codigo`. Ela cria a pasta `docs/` do projeto com os 6 documentos, na ordem, e para em cada um para aprovação.
2. **Portão de porte:** módulo grande ou projeto novo exige os 6 completos. Módulo pequeno e de baixo risco pode ter versão enxuta de cada documento (um parágrafo ou tabela), mas **nenhum é omitido**. Bug e ajuste pontual em código existente não entram.
3. Só depois de os 6 aprovados o agente começa a codar, seguindo o plano de implementação.
4. Código que contradiz o documento exige atualizar o documento no mesmo PR.

Estrutura no projeto-alvo:

```text
docs/
├── 01-prd.md
├── 02-fluxo-do-app.md
├── 03-ui-ux.md
├── 04-trd.md
├── 05-esquema-backend.md
└── 06-plano-de-implementacao.md
```

Para módulo novo em projeto existente: `docs/modulos/<modulo>/` com os mesmos 6 arquivos.

## 🔗 Ver também

- Skill [documentos-pre-codigo](../../agentes/skills/documentos-pre-codigo/SKILL.md) — executa este fluxo.
- Skill [levantamento-requisitos](../../agentes/skills/levantamento-requisitos/SKILL.md) · [decisao-arquitetural](../../agentes/skills/decisao-arquitetural/SKILL.md) · [spec-compliance](../../agentes/skills/spec-compliance/SKILL.md)
- [[adr-001-observabilidade]]

## 📚 Fontes

- Pesquisa web de 2026-11-18 sobre PRD vs TRD vs Tech Spec: fronteira "o quê vs como", não-objetivos, caminho infeliz no fluxo, contratos antes do código, revisão estilo RFC, documento vivo. As fontes vieram como links de redirecionamento, sem URL primária verificada **[INCERTO]**.
- A ordem dos documentos e a regra de portão de porte são decisão do Murilo adaptada a este vault, não padrão de mercado.
