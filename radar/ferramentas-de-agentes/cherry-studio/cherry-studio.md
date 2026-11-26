---
titulo: "Cherry Studio — cliente desktop de IA multi-modelo, com agentes, RAG local e MCP"
resumo: "App desktop AGPL-3.0 (~54 mil estrelas, ~550 contribuidores, v2.2.3) que junta vários provedores de modelo, modelos locais, base de conhecimento, agentes e servidores MCP numa interface. Útil como bancada para comparar modelos e testar um MCP antes de ligar no Claude Code, mas não há dor ativa que peça isso. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, mcp, llm, desktop]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: escolher o modelo de uma feature de produto (ex.: copiloto do AsyncHub) comparando 2+ provedores com o mesmo prompt lado a lado; ou testar um servidor MCP de terceiro isolado, fora do Claude Code, antes de conectá-lo ao vault ou a um projeto."
quando_nao_usar: "Como backend ou orquestrador (não tem fila, autenticação multiusuário nem observabilidade); como chat do dia a dia no lugar do Claude Code; para guardar chaves de todos os provedores 'porque pode ser útil'; redistribuir versão alterada sem publicar o código (AGPL)."
pre_requisito: "Uma comparação ou um MCP concreto para testar, e chaves de API com limite de gasto."
---

# Cherry Studio

> **Radar: ⏳ avaliar.** Boa bancada de teste, gratuita e madura. Só que você trabalha no Claude Code, e nenhum projeto pede comparar modelos de vários provedores agora. Instale quando o gatilho aparecer.

## O que é

`CherryHQ/cherry-studio` (site cherryai.com). Cliente desktop para Windows, macOS e Linux, com app móvel em repositório separado. Junta numa interface só:

- vários provedores (OpenAI, Anthropic, Gemini e compatíveis) e modelos locais via Ollama e LM Studio;
- comparação de respostas de vários modelos na mesma conversa;
- agentes com instruções, pasta de trabalho, permissões de ferramenta, skills, MCP e tarefas agendadas;
- base de conhecimento local (arquivos, pastas, páginas, PDF e Office com OCR), notas em Markdown, imagem, tradução, ditado e TTS;
- um "API Gateway" para outras aplicações usarem os modelos configurados.

Dados via `gh api` em 2026-11-26: **AGPL-3.0**, 53.902 estrelas, 5.277 forks, ~551 contribuidores, criado em 2024-05, push no mesmo dia. Última release v2.2.3 em 2026-11-19. Comunidade majoritariamente chinesa (grupos QQ e Telegram no README).

**Licença (lida no README e no `LICENSE`):** o `LICENSE` é o texto padrão da AGPL-3.0. O README diz que a edição Community pode ser usada comercialmente cumprindo a AGPL, e que quem quiser se isentar da AGPL pede licença comercial (bd@cherry-ai.com). Há uma **Enterprise Edition** paga (gestão central de modelos, base compartilhada, controle de acesso), sem preço público. Para uso interno no seu desktop, a AGPL não cria obrigação.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Cliente desktop que centraliza provedores, assistentes, base de conhecimento, RAG, conversas e MCP; Ollama | ✅ (também LM Studio, agentes, tarefas agendadas) | README |
| Cliente MCP | ✅ "Skills and MCP servers" | README |
| Edição comunitária gratuita; AGPL e condições comerciais: revisar | ✅. Hoje a regra é AGPL padrão com uso comercial permitido; exceção à AGPL por contrato | README, `LICENSE` |
| "Comunidade estabelecida" | ✅ ~551 contribuidores, release semanal | `gh api` |
| Alternativas: Open WebUI, LibreChat, AnythingLLM, LM Studio | Não verificado nesta ficha (citação de passagem) | — |

## Quando usar

- Escolher o modelo de uma feature com IA num produto da Async: mesmo prompt, dois ou três provedores, lado a lado, anotando custo e latência.
- Testar um servidor MCP de terceiro num ambiente separado antes de conectá-lo ao Claude Code. Assim, a falha do MCP não se mistura com a sua integração, como o próprio relatório sugere.

## Quando não usar

- Como orquestrador ou backend: é app de uma pessoa.
- Como segundo ambiente de chat diário: soma mais um lugar com chaves e histórico.
- Para testar MCP, se o MCP Inspector oficial já resolver: é mais leve. [PROVÁVEL]: não comparei os dois.

## Como usar

1. Baixar a release desktop do GitHub ou de cherryai.com.
2. Cadastrar só as chaves da comparação, cada uma com limite de gasto no provedor.
3. Ao terminar, registrar o resultado (modelo escolhido e por quê) na nota do produto e apagar as chaves do app.

## Riscos e custos

- **Chaves de API concentradas** num app desktop. O backup WebDAV leva histórico e configuração; verificar o que vai junto antes de ligar. [INCERTO]: não li o formato do backup.
- **MCP de terceiro** roda com as permissões que você der ao agente do app: mesmo cuidado de qualquer MCP (prompt injection, acesso a arquivo).
- Custo: o app é grátis; modelos pagos cobram pelo provedor.

## Ver também

- [[vane]] · [[agentes-chat]] · [[context7]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio): README (Key Features, License, Enterprise Edition), `LICENSE`, releases (via `gh api` em 2026-11-26)
