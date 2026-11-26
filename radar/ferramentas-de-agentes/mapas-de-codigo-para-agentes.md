---
titulo: "Mapas de código para agentes — Floorplan, Graphify, Understand Anything, Archify, C4, Deptrac, Gitleaks, Mermaid e Semgrep"
resumo: "Comparação das ferramentas que mostram a estrutura de um código (para humano ou para agente) e das verificações que o relatório do Floorplan empilha ao lado. Escolha um mapa por repositório: Graphify no Orquestra (já combinado no AGENTS.md), Floorplan se precisar de mapa legível de app de cliente. Understand Anything é redundante; Semgrep segue o padrão de segurança; Mermaid já é o diagrama do vault."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, agentes, mapa-de-codigo, arquitetura, comparacao]
status: ativo
atualizado: 2026-11-26
---

# Mapas de código para agentes

## 📌 Resumo

O relatório do Floorplan (2026-11-26) lista oito ferramentas como se fossem uma pilha. Elas fazem quatro coisas diferentes, e só a primeira concorre entre si:

1. **Mapa do código** (o que existe e como se liga): Floorplan, Graphify, Understand Anything.
2. **Diagrama para comunicar:** Archify, Mermaid, Structurizr/C4.
3. **Regra de arquitetura que quebra o build:** Deptrac (só PHP).
4. **Segurança:** Semgrep (código), Gitleaks (segredo no histórico do git).

> 💡 **Analogia:** o mapa é a planta da casa; o diagrama é o desenho que você mostra ao cliente; o Deptrac é a norma que proíbe furar a parede estrutural; Semgrep e Gitleaks são a vistoria. Ninguém precisa de três plantas da mesma casa.

## 🧭 Qual escolher

| Você quer… | Escolha | Por quê |
| --- | --- | --- |
| Que o agente pergunte "o que quebra se eu mudar X" num repo grande | **Graphify** | Já está combinado no `AGENTS.md` do Orquestra (`graphify affected`), gera `graph.json` consultável e a parte de código é AST local, sem token |
| Ver e explicar um app em linguagem simples (partes, telas, endpoints, serviços externos) e triar riscos óbvios | **Floorplan** | Feito para app que você construiu com IA; tem Health check de Supabase, Stripe e endpoint aberto; lê Laravel e Next.js |
| Desenhar um fluxo para documento interno | **Mermaid** | Já é o padrão das notas do vault; no terminal, ASCII (skill diagramas-ascii) |
| Segurança do código | **Semgrep** | Já adotado ([[semgrep-guardian]], skill semgrep-scan) |

**Regra:** um mapa por repositório. No Orquestra é o Graphify; Floorplan só entra em repo onde o Graphify não está (ERP Dias do Canto, cliente novo), e só com o gatilho da ficha.

**Achado de 2026-11-26:** o atalho `graphify-out` do Orquestra aponta para `~/.orquestrador-work/graphify/graphify-out`, que não existe mais. O `AGENTS.md` manda consultar um grafo que hoje não está lá; regerar com o comando que o próprio `AGENTS.md` traz (`graphify extract . --code-only --out ~/.orquestrador-work/graphify`) antes de pensar em outro mapa.

## 📋 Uma linha por ferramenta

| Ferramenta | Veredito | Por quê | Ficha |
| --- | --- | --- | --- |
| Floorplan | ⏳ avaliar | Mapa legível + Health check; 1 mês, pré-1.0; gatilho em app de cliente desconhecido (ERP Dias do Canto) | [[floorplan]] |
| Graphify | ⏳ avaliar na ficha, **configurado no Orquestra** | Grafo AST consultável pelo agente; é o mapa do Orquestra. A ficha (de 2026-08-28) não registra esse uso | [[graphify]] |
| Understand Anything | ⛔ evitar | Redundante: faz o que Graphify (grafo por função) e Floorplan (visão de negócio) já cobrem; o primeiro `/understand` "pode consumir muitos tokens" (README); instalação fora do Claude Code é `curl \| bash` que clona o repo e cria symlinks | sem ficha |
| Archify | ⏳ avaliar | Diagrama bonito (10 tipos, vídeo, walkthrough de PR) para proposta ou apresentação a cliente; para uso interno, Mermaid já basta. A instalação sugerida é mandar o agente ler um `llms.txt` remoto e se instalar, o mesmo risco do [[find-skills]] | sem ficha |
| Structurizr / C4 | ⛔ evitar | Documentação formal de arquitetura, com manutenção alta para quem trabalha sozinho; Lite e CLI foram **arquivados** em 2026 e consolidados em `structurizr/structurizr`. Se precisar de C4, Mermaid desenha | sem ficha |
| Deptrac | ⏳ avaliar | Regra de dependência entre camadas, só PHP. Gatilho: o ERP Dias do Canto (Laravel) ter camadas definidas que os agentes vêm violando, visto em revisão. É ferramenta de estágio "time/escala" ([[adocao-de-ferramenta]]) | sem ficha |
| Gitleaks | ⏳ avaliar | O Semgrep `p/secrets` já olha a árvore atual; o Gitleaks varre o **histórico** do git. Gatilho: repo que vai ficar público, entrada de colaborador externo, ou suspeita de chave commitada no passado (aí uma rodada local basta) | sem ficha |
| Mermaid | ✅ em uso | Diagrama como texto, renderizado pelo Obsidian em todo o vault; não interpreta código | sem ficha |
| Semgrep | ✅ adotar | SAST no laço do agente; padrão de segurança do vault | [[semgrep-guardian]] |

## 🔎 Dados conferidos (gh api, 2026-11-26)

| Repositório | Estrelas | Licença | Última release | Observação |
| --- | --- | --- | --- | --- |
| `haydenschmitty/floorplan` | 6.929 | MIT | v0.11.0 (2026-11-18) | criado em 2026-10-27 |
| `Graphify-Labs/graphify` | 153.735 | Apache-2.0 | v0.9.120 (2026-11-25) | |
| `Egonex-AI/Understand-Anything` | 94.576 | MIT | v2.9.8 (2026-11-15) | 79 contribuidores |
| `tt-a1i/archify` | 100.449 | Apache-2.0 | v3.3.2 (2026-11-25) | 108 contribuidores |
| `structurizr/structurizr` | 574 | Apache-2.0 | v2026.10.26 | `structurizr/lite` e `structurizr/cli` arquivados |
| `deptrac/deptrac` | 3.056 | MIT | 4.7.2 (2026-09-15) | PHP |
| `gitleaks/gitleaks` | 31.364 | MIT | v8.30.1 (2026-03-21) | push recente, release de março |
| `mermaid-js/mermaid` | 91.267 | MIT | (pacotes do monorepo) | |
| `semgrep/semgrep` | 17.980 | LGPL-2.1 | v1.187.0 (2026-11-24) | motor; regras com licença própria |

**O que o relatório errou ou omitiu:** chamou Archify de "open source + IA" sem licença (é Apache-2.0); tratou Structurizr como ativo sem dizer que Lite e CLI foram arquivados; deu prioridade "Alta" a Understand Anything, Gitleaks, Semgrep e Deptrac ao mesmo tempo, sem notar que o Semgrep já é adotado, que o Deptrac só serve para PHP e que Understand Anything duplica o Floorplan e o Graphify. O próprio README do Floorplan tem uma seção comparando Floorplan, Archify e Understand Anything, e recomenda escolher pelo tipo de pergunta, não somar.

## 🔗 Ver também

- [[floorplan]] · [[graphify]] · [[semgrep-guardian]] · [[kensaku]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes (lidas em 2026-11-26)

- Repositórios acima via `gh api` (metadados e última release); README do [Floorplan](https://github.com/haydenschmitty/floorplan) (seção "Floorplan, Archify or Understand Anything?"), do [Understand Anything](https://github.com/Egonex-AI/Understand-Anything), do [Archify](https://github.com/tt-a1i/archify) e do [Structurizr Lite](https://github.com/structurizr/lite).
- `/Users/murilo/Projetos/orquestra/AGENTS.md` e o atalho `graphify-out` do Orquestra.
- [deptrac/deptrac](https://github.com/deptrac/deptrac), [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks), [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid), [semgrep/semgrep](https://github.com/semgrep/semgrep), [structurizr.com](https://structurizr.com/).
- Relatório "Floorplan — Pesquisa técnica" (2026-11-26), tratado como dado.
