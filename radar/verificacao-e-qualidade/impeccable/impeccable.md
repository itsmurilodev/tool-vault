---
titulo: "Impeccable — Linter Determinístico e Design System para UI por IA"
resumo: "Ferramenta de 59 regras determinísticas e comandos de design para eliminar padrões genéricos ('AI slop') e polir interfaces no front-end."
tipo: referencia
dominio: radar
tags: [murilo/engenharia, ferramentas, frontend, design-system, ui, ia]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: verificacao-e-qualidade
natureza: ferramenta
quando_usar: "Ao gerar, editar ou auditar UI no front-end para eliminar padrões genéricos de IA (via skill impeccable-ui)."
quando_nao_usar: "Projeto com design system proprietário que conflita com as regras; back-end puro."
pre_requisito: "Skill impeccable-ui (já no vault)."
---

# Impeccable — Linter Determinístico e Design System para UI por IA

## 📌 Resumo

O **Impeccable** ([impeccable.style](https://impeccable.style)), criado por Paul Bakaus, é uma linguagem de design e conjunto de ferramentas determinísticas que guiam agentes de IA a gerarem código front-end de padrão profissional, eliminando o visual genérico de IA ("AI slop").

No [[adocao-de-ferramenta]], o Impeccable é classificado como **Adoção de Front-end (P1)**: execução local com custo financeiro zero, sem dependência de chaves de API para detecção, e forte sinergia com o design system da Async.

---

## 🧠 1. As 59 Regras Determinísticas

Diferente de geradores que alucinam estilos a cada prompt, o Impeccable opera com um catálogo determinístico de 59 regras divididas em dois grupos:

1. **32 Regras Anti-Slop**: Identificam vícios visuais característicos de modelos generativos:
   * Gradientes roxo-para-azul saturados e clichês.
   * Aninhamento excessivo e desnecessário de containers e cards.
   * Botões com sombras difusas e cantos arredondados descalibrados.
   * Micro-animações exageradas e sem propósito funcional.
2. **27 Regras de Qualidade**: Forçam boas práticas clássicas de design de interface:
   * Contraste acessível (WCAG AA/AAA).
   * Hierarquia tipográfica e ritmo vertical consistente.
   * Estados interativos completos (hover, active, focus-visible, disabled, loading).
   * Semântica HTML correta e espaçamentos padronizados.

---

## ⚡ 2. Arquitetura Zero-Model (Sem Custo de Tokens)

* **Motor Local**: A detecção de anti-padrões roda via CLI local em TypeScript/Node.js sem necessidade de chamar modelos de linguagem ou gastar créditos de API.
* **Comandos para Agentes**: Fornece 23 comandos especializados (como `/impeccable init`, `/impeccable audit`, `/impeccable polish`) que orientam o agente a refatorar o código existente com precisão cirúrgica.

---

## 🛠️ 3. Como Usar

### 1. Instalação no Projeto
```bash
npx impeccable install
```

### 2. Auditoria e Detecção Local
```bash
# Faz a varredura dos componentes buscando violações de regras
npx impeccable detect src/components/
```

### 3. Comandos do Agente & Arquivos de Configuração
* `/impeccable init`: Lê a configuração do projeto e gera os arquivos `PRODUCT.md` e `DESIGN.md` (armazenando preferências de cores, tipografia e componentes para guiar comandos futuros).
* `/impeccable audit`: Gera relatório com diagnósticos das violações encontradas.
* `/impeccable critique`: Faz uma análise crítica profunda da interface contra as 59 regras determinísticas.
* `/impeccable polish`: Solicita ao agente a refatoração focada nas seções com problemas de contraste, alinhamento e hierarquia.
* `/impeccable distill`: Sintetiza estilos repetidos em classes e tokens reutilizáveis.


---

## 🎯 4. Impacto nos Produtos da Async Studio

* **[[site-institucional]]**: Mantém a elegância e sofisticação visual alinhada com os [[tokens-css]] da marca, eliminando retrabalho manual de CSS.
* **[[app-encaixe]]**: Assegura legibilidade e usabilidade na interface de agendamento mobile, onde contraste de datas e clareza de botões impactam diretamente a conversão.
* **[[app-asynchub]]**: Padroniza tabelas, painéis e formulários do CRM com densidade visual adequada.

---

## ⚠️ Riscos & Quando NÃO Usar

* **Não Carregar em Projetos Backend/Infra**: Não injete as regras do Impeccable em contextos de APIs puras, scripts de banco ou pipelines para não desperdiçar janela de contexto do agente.
* **Não Substitui Heurísticas de Negócio**: O Impeccable cuida da estética e das regras de layout; o fluxo de navegação e a experiência do usuário ainda devem respeitar as [heuristicas-nielsen](../../../agentes/skills/heuristicas-nielsen/SKILL.md).

---

---

## Cruzamento com a pesquisa de 2026-11-26

O relatório "Ferramentas e arquitetura de agentes de IA" (seção 01) analisa o Impeccable junto com as skills do Emil Kowalski e a Taste Skill. Conferido em 2026-11-26 via `gh api` e README de `pbakaus/impeccable`:

| Afirmação do relatório | Confere? |
| --- | --- |
| Projeto open source de Paul Bakaus | Confere. ~117 mil estrelas, 7.024 forks, ~68 contribuidores, criado em 2025-11-16, release `skill-v4.11.1` em 2026-11-26. |
| Licença Apache 2.0 | Confere. |
| "Não é um design system nem uma ferramenta completa de auditoria de acessibilidade" | Confere, e corrige o título desta ficha: o README se apresenta como "design vocabulary for your coding agent", não como design system. Contraste e texto pequeno só são checados ao escanear a página renderizada (URL), não no JSX. |
| init, critique/audit, polish/bolder/typeset, detect/hooks | Confere. **Números desta ficha desatualizados:** hoje são **62 regras determinísticas** (eram 59) e **24 comandos** (eram 23). O detector tem saída `--json`, `--github` e `--sarif` para CI, e um *design hook* que escaneia cada arquivo de UI que o agente edita (Claude Code, Cursor, Codex e outros). |
| "Sem LLM, sem chave de API" no detector | Confere. Detalhe novo: o detector roda um binário próprio que vem junto ou é baixado uma vez para `~/.impeccable/bin/`. |
| Fluxo briefing → implementação → detecção → refinamento → Playwright, Lighthouse, axe-core | Concordo: o Impeccable não substitui teste de acessibilidade nem de desempenho. |
| Veredito "testar e adotar seletivamente como skill principal de frontend" | Coerente com o `adotar` daqui. O anel não muda. |
| Alternativas: Anthropic Frontend Design, Taste Skill, UI UX Pro Max | A Taste Skill concorre no mesmo pedido: ver [[taste-skill]] (evitar). As skills do Emil complementam no refinamento de movimento: [[emil-kowalski-skills]] (avaliar). |

**Duas cópias do Impeccable ativas ao mesmo tempo.** O `~/.agents/.skill-lock.json` registra a skill oficial `impeccable` (origem `pbakaus/impeccable`, instalada em 2026-09-22, pasta real em `~/.claude/skills/impeccable` com `agents/`, `reference/` e `scripts/`), e o vault tem a `impeccable-ui` (resumo próprio, que ainda fala em 59 regras). As duas têm descrição de disparo ampla para UI. O `pre_requisito` desta ficha cita só a `impeccable-ui`. Decisão pendente para o Murilo (não alterei nada): manter uma das duas como a que dispara sozinha. A oficial é a que recebe as 62 regras e o hook; a do vault fica congelada no que foi resumido.

Fontes: [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable) (metadados, README e releases, lidos em 2026-11-26) · `~/.agents/.skill-lock.json` (lido em 2026-11-26).

## 🔗 Ver também

* [[tokens-css]] — tokens visuais oficiais da Async Studio.
* [heuristicas-nielsen](../../../agentes/skills/heuristicas-nielsen/SKILL.md) — heurísticas de usabilidade para front-end.
* [[bibliotecas-de-ui]] — diretrizes sobre bibliotecas de componentes e Tailwind.
* [[adocao-de-ferramenta]] — portão de adoção técnica.
* [[taste-skill]] · [[emil-kowalski-skills]] · [[categoria-verificacao-e-qualidade]] · [[catalogo-do-radar]]

