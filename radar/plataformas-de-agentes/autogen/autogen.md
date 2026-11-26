---
titulo: "AutoGen — framework multiagente da Microsoft, arquivado"
resumo: "O repositório microsoft/autogen está ARQUIVADO: sem correção de bug nem de segurança, e a própria Microsoft desaconselha uso em produção. O sucessor indicado é o Microsoft Agent Framework. Evitar; para estudar padrões de conversa entre agentes, ler a documentação basta."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/plataformas-de-agentes, agentes, orquestracao, framework, python]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: evitar
categoria: plataformas-de-agentes
natureza: plataforma
quando_usar: "Não usar. Só ler a documentação para estudar padrões (seleção do próximo agente, condição de encerramento, participação humana) ou reproduzir um artigo que usou AutoGen."
quando_nao_usar: "Qualquer projeto novo ou de cliente; produção; dado sensível (sem correção de segurança)."
pre_requisito: "Nenhum: não adotar."
---

# AutoGen

> **Radar: ⛔ evitar.** Projeto arquivado e sem manutenção. Alternativa: [[langgraph]] (avaliar) ou, em ambiente Microsoft, o Microsoft Agent Framework.

## O que é

`microsoft/autogen`: framework de agentes que cooperam por mensagens (equipes conversacionais, seleção do próximo agente, condições de encerramento). Dados verificados via `gh api` em 2026-11-26:

- **`archived: true`.** O README diz, com destaque: projeto arquivado e não mais mantido; a Microsoft não fornece correção de bug, **correção de segurança**, recurso novo nem suporte; "continuamos a desaconselhar uso em produção".
- ~62 mil estrelas, 9.426 forks, ~536 contribuidores; última release **python-v0.7.5** em 2025-09-30.
- Licença: o GitHub mostra **CC-BY-4.0** (vale para a documentação, arquivo `LICENSE`); o código tem `LICENSE-CODE` separado, **MIT** (Copyright Microsoft Corporation, lido).
- **Sucessor:** o README manda novos usuários para o Microsoft Agent Framework (MAF), com guia de migração em learn.microsoft.com. O MAF chegou a release candidate em fev/2026 e à 1.0 em abr/2026 (blogs da Microsoft). **Em 2026-11-26 o repositório `microsoft/agent-framework` respondeu 404** no GitHub (API e web), embora o README do AutoGen ainda aponte para ele; existe `microsoft/agent-framework-go` (MIT, preview). [INCERTO] se o repositório principal mudou de nome, ficou privado ou saiu do ar.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? |
| --- | --- |
| "O repositório indica modo de manutenção" | **Desatualizado:** passou de manutenção para **arquivado**, sem correção de segurança. |
| "Recomenda Microsoft Agent Framework como sucessor" | Confere (README). O repositório do MAF estava fora do ar hoje [INCERTO]. |
| "Usar AutoGen para manutenção, reprodução de pesquisas e estudo" | Só estudo e reprodução; manutenção de código em produção deveria ser migração. |
| "Conferir licenças específicas" | O GitHub mostra CC-BY-4.0 (docs); o código é MIT (`LICENSE-CODE`). |

## Quando usar

- Ler a documentação para entender padrões de conversa entre agentes.

## Quando não usar

- Nada em produção ou com dado de cliente.

## Como usar

Não instalar. Se um cliente tiver AutoGen em produção, o trabalho é planejar a migração (guia oficial para o MAF) ou para outro framework escolhido em ADR.

## Riscos e custos

- Vulnerabilidade sem correção no projeto e nas dependências (aviso do próprio README).
- O sucessor indicado estava com repositório inacessível na data da leitura.

## Ver também

- [[langgraph]] · [[crewai]] · [[orquestradores-de-agentes]] · [[categoria-plataformas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/microsoft/autogen](https://github.com/microsoft/autogen): metadados (`archived: true`), README, arquivos de licença e releases via `gh api` (lidos em 2026-11-26)
- `gh api repos/microsoft/agent-framework` e `curl -I https://github.com/microsoft/agent-framework`: 404 em 2026-11-26
- [learn.microsoft.com/agent-framework/overview](https://learn.microsoft.com/en-gb/agent-framework/overview/) e [devblogs.microsoft.com/agent-framework](https://devblogs.microsoft.com/agent-framework/) (via busca, 2026-11-26)
- Relatório "Ferramentas e arquitetura de agentes de IA" (pesquisa de 2026-11-26), seção 06
