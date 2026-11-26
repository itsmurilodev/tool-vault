---
titulo: "Penpot — design de interface open source (alternativa ao Figma) com tokens e MCP"
resumo: "Design e protótipo no navegador, com design tokens nativos, componentes, plugins, API, webhooks e MCP oficial (agora dentro do repositório principal). MPL-2.0, nuvem Professional grátis. Sem dor hoje: o design system da Async mora em tokens CSS no vault. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, design, design-system, mcp]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produtividade
natureza: ferramenta
quando_usar: "Gatilho: um projeto (site institucional, Encaixe, AsyncHub ou cliente) precisar de tela desenhada antes do código, revisada por alguém que não lê código, e a licença ou o custo do Figma pesar; ou surgir a necessidade de manter os tokens da Async numa ferramenta visual sincronizada com o código. Teste na nuvem Professional (grátis) com uma tela real e o MCP."
quando_nao_usar: "Migrar arquivos do Figma em massa sem testar um por um; esperar que o MCP gere código de produção; somar ao Figma para o mesmo projeto (escolha um); quando a interface nasce direto em código com as skills de UI."
pre_requisito: "Um projeto com etapa de design de tela de verdade; os tokens de empresa/design-system como fonte a importar; conta na nuvem Professional para o teste."
---

# Penpot

> **Radar: ⏳ avaliar.** Melhor opção aberta se você precisar desenhar antes de codar, e os tokens e o MCP são o ponto forte para agentes. Mas hoje as telas da Async nascem em código, com os tokens CSS do vault; sem etapa de design, o Penpot seria mais um lugar.

## O que é

`penpot/penpot` (site penpot.app). Design e protótipo colaborativo no navegador, baseado em padrões web (SVG, CSS, Flexbox/Grid). Dados da API do GitHub em 2026-11-26:

- Licença **MPL-2.0** (não AGPL); repositório criado em 2015-12-29; ~62,8 mil estrelas, ~4,5 mil forks; ~384 contribuidores (contagem da API, com anônimos); release `2.19.5` em 2026-11-24.
- **Design tokens nativos**, componentes e variantes, sistema de plugins, API por token de acesso e webhooks (README).
- **MCP oficial:** nasceu em `penpot/penpot-mcp`, arquivado (o aviso do próprio README diz 2026-02-03) e integrado ao repositório principal em `mcp/`. Funciona pela Plugin API, lendo e alterando o arquivo de design.
- Self-host com Docker, Kubernetes ou Elestio (README).
- Preços (penpot.app/pricing, lido em 2026-11-26): **Professional** US$ 0 ("Free and fully featured"); **Unlimited** US$ 7/editor/mês, com teto de US$ 175/mês; **Enterprise** US$ 25/membro/mês; **Private Server** US$ 50 mil/ano. A tabela de limites (membros, armazenamento, histórico) não deixou claro qual limite é de qual plano [INCERTO].

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Professional grátis; Unlimited US$ 7/editor; Enterprise US$ 25/membro | Confere (penpot.app/pricing) |
| Plugins, MCP oficial, self-hosting | Confere; o MCP mudou de repositório (agora `penpot/penpot/mcp`) |
| Tokens, Flexbox/Grid, inspeção | Confere (README) |
| Licença | O relatório não diz; é **MPL-2.0** |
| "MCP não garante código de produção" | Correto como cautela; não testei o MCP [INCERTO] sobre a qualidade |

## Quando usar

- Projeto de cliente em que alguém precisa aprovar a tela antes do código e não quer (ou não pode) pagar Figma.
- Manter os tokens de [[tokens-css]] numa ferramenta visual que exporta para o código, se esse ida-e-volta virar dor.

## Quando não usar

- Hoje, nos produtos da Async: a UI nasce em código, guiada pelas skills `impeccable`, `heuristicas-nielsen` e pelos tokens do vault. Uma ferramenta de design sem designer na equipe é um passo a mais.
- Ao lado do Figma no mesmo projeto. Nesta máquina há um MCP `figma-desktop` configurado no Claude Code, então o Figma parece estar em uso [PROVÁVEL]; se ele resolve, não some o Penpot.

## Como usar (se o gatilho aparecer)

1. Conta Professional na nuvem; importar os tokens da Async e desenhar uma tela real.
2. Ligar o MCP oficial e pedir a um agente a implementação em React/Tailwind; comparar com a tela (fidelidade, acessibilidade, responsividade) antes de confiar.
3. Self-host só se houver exigência de dado on-premise.

## Riscos e custos

- **Migração do Figma:** plugins e arquivos não migram 1:1; teste arquivo por arquivo.
- **Self-host:** mais um serviço com backup e atualização. MPL-2.0 é permissiva no uso; alterações em arquivos do Penpot distribuídas precisam manter o código desses arquivos aberto.

## Ver também

- [[tokens-css]] · [[bibliotecas-de-ui]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [github.com/penpot/penpot](https://github.com/penpot/penpot): README, LICENSE, pasta `mcp/`, API do GitHub, lidos em 2026-11-26
- [github.com/penpot/penpot-mcp](https://github.com/penpot/penpot-mcp): aviso de arquivamento, lido em 2026-11-26
- [penpot.app/pricing](https://penpot.app/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Penpot
