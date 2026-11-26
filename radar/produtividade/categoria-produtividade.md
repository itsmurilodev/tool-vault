---
titulo: "Categoria — Produtividade"
resumo: "Página-guia das ferramentas de uso pessoal e de gestão: OpenWhispr (ditado) e Cap (gravação de tela) para usar já; AppFlowy, OpenProject e Mailflare (e-mail no domínio) só com gatilho, porque somariam ao que você já tem. Lote de 2026-11-26: Plane, Penpot, Anarlog, Inbox Zero e Buzz só com gatilho; Handy e SiYuan descartados por redundância."
tipo: conceito
dominio: radar
tags: [murilo/radar, radar/produtividade, categoria]
status: ativo
atualizado: 2026-11-26
---

# Produtividade

> **Em uma frase:** ferramentas que deixam o seu dia mais rápido. Só entra o que **substitui** algo ou resolve uma dor, nunca o que só **soma** mais um lugar para olhar.

## 🧠 A ideia em linguagem simples

As ferramentas de produtividade se dividem em dois grupos:

- **App desktop leve, que resolve um gesto do dia:** falar em vez de digitar (OpenWhispr), gravar a tela em vez de marcar reunião (Cap). Custo quase zero e fácil de largar.
- **Plataforma de organização:** um Notion alternativo (AppFlowy) ou gestão de projeto pesada (OpenProject). Isso só vale se **substituir** algo, porque você já tem Notion, Obsidian, Trello e GitHub.

> 💡 **Analogia:** comprar uma caneta melhor é fácil e você usa amanhã. Trocar de agenda inteira só vale se a atual deixou de servir.

## 🧭 Como decidir

```mermaid
flowchart TD
    Q1{"Resolve um gesto que<br/>você faz toda semana?"} -- "sim" --> Q2{"É app desktop,<br/>sem servidor?"}
    Q2 -- "sim" --> A["Adotar"]
    Q2 -- "não" --> V["Avaliar custo de manter"]
    Q1 -- "não" --> Q3{"Substitui uma ferramenta<br/>que você já usa?"}
    Q3 -- "sim" --> V
    Q3 -- "não" --> N["Não adotar: só soma"]
```

## 📋 Itens da categoria

| Item | Radar | Quando usar | Ficha |
| --- | --- | --- | --- |
| OpenWhispr | ✅ adotar | Ditar prompts longos e notas; transcrever reunião com o modelo local | [[openwhispr]] |
| Cap | ✅ adotar | Demo para cliente, bug gravado para a issue, entrega assíncrona | [[cap]] |
| AppFlowy | ⏳ avaliar | Só se decidir sair do Notion | [[appflowy]] |
| OpenProject | ⏳ avaliar | Só se um cliente exigir Gantt ou horas | [[openproject]] |
| Mailflare | ⏳ avaliar | Só se a Async precisar de várias caixas @dominio sem pagar Workspace; teste num domínio secundário | [[mailflare]] |
| Plane | ⏳ avaliar | Só se o orquestrador ou um cliente precisar de estado de tarefa fora do GitHub Issues; concorre com o OpenProject | [[plane]] |
| Penpot | ⏳ avaliar | Projeto com etapa de design de tela e revisão por não-dev, sem Figma | [[penpot]] |
| Anarlog | ⏳ avaliar | Reuniões de requisito recorrentes em que a transcrição do OpenWhispr não basta; com consentimento | [[anarlog]] |
| Inbox Zero | ⏳ avaliar | Triagem de e-mail com tempo medido que filtros não resolvem; nunca revender (licença) | [[inbox-zero]] |
| Buzz | ⏳ avaliar | Legenda SRT/VTT de arquivo avulso fora do 05-Editor que o OpenWhispr não cobre | [[buzz]] |
| Handy | ⛔ evitar | Redundante com o OpenWhispr; trocar só se ele falhar | [[handy]] |
| SiYuan | ⛔ evitar | Redundante com o vault em Markdown + Git; guarda em JSON | [[siyuan]] |

## 🔗 Relacionados

- [[open-source-self-hosted-triagem]] · [[prompt-com-cenarios-de-verificacao]]
- Voltar ao [[catalogo-do-radar]] · [[como-usar-o-radar]]
