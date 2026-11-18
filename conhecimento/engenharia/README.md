# 🏗️ Engenharia

Como o software é escrito e estruturado: código, arquitetura, padrões, testes, qualidade e front-end.

## Notas

<!-- INICIO:INDICE (gerado por scripts/gerar-indices.py — não editar à mão) -->

- [Clean Code — estudo](clean-code.md) — Legibilidade, nomes, responsabilidade única, duplicação, tratamento de erro e overengineering.
- [Documentos obrigatórios antes de codar — PRD, TRD, fluxo, UI/UX, schema e plano](documentos-pre-codigo.md) — Os 6 documentos que todo projeto ou módulo novo precisa ter antes da primeira linha de código, em que ordem, o que cada um decide e o que fica de fora.
- [Ecossistema de UI copy-paste — componentes, ícones e movimento](bibliotecas-de-ui.md) — shadcn como núcleo, catálogos (Cult UI, Skiper UI, 21st.dev, coss ui), ícones Phosphor, Animista e princípios de movimento.
- [Portão de adoção de ferramenta](adocao-de-ferramenta.md) — Como avaliar ferramenta nova, principalmente a que veio de conteúdo viral, antes de colocar no stack.
- [Qualidade automatizada — lint, código morto, testes e contrato de arquitetura](qualidade-automatizada.md) — Biome, Knip, Playwright, Codecov, Stryker e contrato de arquitetura, em ordem de adoção por custo.

### Ferramentas › GitHub

- [Fluxo Issue → PR → commit padronizado](ferramentas/github/fluxo-issue-pr.md) — Disciplina de fluxo, Conventional Commits e commitlint — custo zero, alto retorno.
- [Padrão de nomes de repositórios GitHub](ferramentas/github/padrao-de-repositorios.md) — Prefixos oficiais e formato `<contexto>-<projeto>-<tipo>` em kebab-case.

<!-- FIM:INDICE -->

## Artefatos relacionados

- Skill [clean-code](../../agentes/skills/clean-code/SKILL.md) — versão operacional do estudo, aplicada ao escrever código.
- Skill [decisao-arquitetural](../../agentes/skills/decisao-arquitetural/SKILL.md) — método de ADR para decisão estrutural.
- Skill [levantamento-requisitos](../../agentes/skills/levantamento-requisitos/SKILL.md) — o que fazer antes de começar a implementar.
- Skill [heuristicas-nielsen](../../agentes/skills/heuristicas-nielsen/SKILL.md) — usabilidade aplicada a interface.

---

## Backlog deste domínio

- [ ] Testes: pirâmide, o que vale testar, nomeação de teste
- [ ] Arquitetura em camadas / separação de responsabilidade em projeto real
- [ ] Padrões de tratamento de erro por stack
