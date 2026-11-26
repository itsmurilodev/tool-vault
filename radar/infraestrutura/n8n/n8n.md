---
titulo: "n8n — automação de workflows fair-code (Sustainable Use License, não é open source OSI)"
resumo: "Plataforma visual de automação com 400+ integrações, self-host grátis na Community Edition. A licença permite usar internamente e cobrar de cliente por montar e manter workflows, mas proíbe hospedar n8n para o cliente montar os próprios fluxos, embutir o editor num produto (ex.: automações configuráveis do AsyncHub) e white-label. Avaliar, com gatilho de integração real."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/infraestrutura, automacao, integracao, licenca, fair-code]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: infraestrutura
natureza: plataforma
quando_usar: "Gatilho: uma integração recorrente entre dois ou mais serviços que já existem (ex.: formulário do site → CRM → aviso), que hoje é feita à mão e que não pertence ao código de um produto; ou um cliente que pede automação e roda o n8n no servidor DELE, com a Async cobrando implantação e manutenção. Também serve como motor interno escondido de um produto, desde que o usuário final só dispare fluxos prontos."
quando_nao_usar: "Como motor das automações configuráveis pelo cliente no AsyncHub (o SUL proíbe usuário externo montar ou configurar a lógica do fluxo, por UI, API, MCP ou agente); hospedar n8n para cliente e também dar acesso ou vender a hospedagem; white-label; fork para produto próprio; fluxo trivial que um cron, um script ou uma Edge Function do Supabase resolvem; render ou processamento pesado."
pre_requisito: "Integração concreta especificada (entrada, saída, quem aprova); servidor com Docker e Postgres para self-host, ou conta Cloud; para uso com cliente, o modelo de entrega escolhido e conferido na License FAQ (em dúvida, license@n8n.io e o Jurídico Async)."
---

# n8n

> **Radar: ⏳ avaliar.** Ferramenta madura e útil, mas hoje não há integração que doa. E a "oportunidade comercial" dos relatórios precisa ser lida com a licença na mão: **cobrar por montar e manter fluxos é permitido; vender n8n hospedado, ou um produto em que o cliente monta os próprios fluxos, não é.**

## O que é

`n8n-io/n8n` (n8n.io), de n8n GmbH. Automação de workflows com editor visual, código customizado, nós de IA e 400+ integrações; self-host ou cloud. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2019-06-22; **212.251 estrelas, 61.674 forks, ≈ 886 contribuidores**, push no mesmo dia; última release **n8n@2.49.7 em 2026-11-26**. O próprio repositório se descreve como **"Fair-code"**.
- **Licença (lida em `LICENSE.md`):** o GitHub mostra `NOASSERTION`. São três regimes:
  - **Sustainable Use License 1.0 (SUL)** para o código geral: usar e modificar "only for your own internal business purposes or for non-commercial or personal use"; distribuir só de graça e para fins não comerciais.
  - Arquivos com `.ee.` no nome ou pasta `.ee` exigem **n8n Enterprise License** (`LICENSE_EE.md`).
  - Branches que não são a principal **não são licenciados**.
- **Não é open source no sentido da OSI**: a SUL restringe o uso comercial e a redistribuição, o que a definição OSI não permite.

## O que a licença permite e proíbe (License FAQ oficial)

Fonte: docs.n8n.io, *License FAQ* (Community License), lida em 2026-11-26. Resumo, não parecer jurídico.

| Pode (Community Edition, grátis) | Não pode |
| --- | --- |
| Usar o n8n para tocar a própria empresa | Hospedar n8n como serviço e deixar o cliente montar workflows |
| Montar automações para clientes **na sua instância**, desde que o cliente não crie nem edite fluxos | Deixar usuário externo montar ou configurar o próprio fluxo pelo seu produto, seja por UI própria, API, MCP ou agente de IA |
| Cobrar do cliente pela criação, configuração e manutenção dos fluxos, e por treinamento e consultoria | Fazer fork do n8n para lançar produto de automação |
| Usar n8n escondido no próprio produto, com o usuário só disparando fluxos prontos (pode até conectar as contas dele) | White-label (tirar a marca e oferecer o n8n como está) |
| Instalar e manter n8n **no servidor do cliente**, cobrando por isso, **desde que você não seja também o host** | Usar recursos Enterprise (que pedem chave) sem licença |
| Rodar várias instâncias | "Automation-as-a-service": vender a capacidade de criar/rodar fluxos, mesmo sem mostrar a UI do n8n |

O teste da FAQ é **quem controla a lógica do fluxo**, não de quem são as credenciais nem se a UI aparece. Para gerir n8n em vários ambientes de clientes, a FAQ manda falar com license@n8n.io (programa de parceiros "em desenvolvimento"). Para embutir o editor num produto existe o caminho OEM/Enterprise (docs "Deploy as an OEM integration"), sob contrato.

### O que isso significa para as ofertas dos relatórios

- **"Atendimento inteligente: Chatwoot + Twenty + n8n, implantação + suporte mensal"** (relatório "20 ferramentas"): **cabe**, se (a) o n8n roda no servidor do cliente e a Async não o hospeda, ou (b) roda na instância da Async e o cliente só recebe o resultado (mensagens, dados sincronizados), sem acesso ao n8n. **Não cabe** se a Async hospedar uma instância para o cliente mexer, ou vender "hospedagem gerenciada de n8n".
- **"Consultoria de automação comercial: Sellbird + Twenty + n8n"** (relatório Sellbird): mesma regra. Note que o Sellbird é AGPL e o Twenty tem partes comerciais: cada peça tem a sua licença.
- **AsyncHub com "automação de processos":** se o cliente do AsyncHub for montar as próprias automações, o n8n **não pode** ser o motor sob a SUL (é o exemplo "SaaS com construtor de workflow embutido" da FAQ). Automação fixa, construída pela Async e só disparada pelo usuário, pode.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação dos relatórios | Confere? |
| --- | --- |
| "Conferir licença para incorporação e revenda" (relatório HyperFrames) | ✅ Cautela correta; a FAQ confirma que embutir o construtor e revender hospedagem são proibidos. |
| "Adotar como camada de integração externa" / prioridade "Alta" (HyperFrames, Sellbird) | ❌ Sem dor concreta no vault hoje; vira **avaliar** com gatilho. |
| Matriz do Sellbird: n8n "Local/cloud", custo não dito | ⚠️ Community Edition self-host é grátis; Cloud **Starter € 20/mês** (2,5 mil execuções) e **Pro € 50/mês** (10 mil), ambos no anual; **Business € 667/mês só self-host**, com chave que consulta o servidor de licença diariamente (50% de desconto para startup com menos de 20 pessoas); Enterprise sob consulta (n8n.io/pricing, 2026-11-26). Os preços estão em **euro**. |
| "Oferecer atendimento inteligente ... cobrar implantação, integração, treinamento e suporte" | ✅ Permitido pela FAQ nas condições acima; o relatório não diz quais são. |
| "n8n pode bastar para resumo diário" / "cron/n8n por agendamentos simples" | ⚠️ Pode, mas um cron ou script é menos coisa para manter quando o fluxo é um só. |
| Sobreposição "/loop e n8n" (relatório de agentes) | ✅ Observação correta: não ter dois mecanismos de agendamento para a mesma tarefa. |

## Quando usar

- Integração entre serviços externos sem lugar natural no código de um produto (ex.: lead de formulário do site → CRM → aviso), com volume que justifique uma ferramenta.
- Projeto de cliente em que o n8n roda na infraestrutura do cliente e a Async é paga pela implantação e manutenção.
- Como motor interno escondido de um produto, com fluxos fixos feitos pela Async.

## Quando não usar

- Fluxo de uma etapa: cron, script ou Edge Function.
- Automações que o cliente final configura (AsyncHub): construir o próprio motor, ou negociar licença OEM/Enterprise, ou avaliar alternativa com licença permissiva (não verifiquei nenhuma: [INCERTO]).
- Como fila de jobs pesados (render de vídeo, por exemplo): o próprio relatório HyperFrames concorda.

## Como usar

1. Escrever a integração antes da ferramenta: gatilho, dados, saída, quem aprova, o que acontece se falhar.
2. Decidir o modelo de entrega pela tabela da FAQ (interno, instância da Async com cliente só recebendo resultado, ou servidor do cliente). Em dúvida, license@n8n.io.
3. Self-host com versão fixa e Postgres (não o SQLite padrão) quando for produção; credenciais com escopo mínimo.

## Riscos e custos

- **Licença:** SUL não é OSI; violação encerra a licença automaticamente (com 30 dias para corrigir após aviso). Recursos como SSO, Git, ambientes, projetos, compartilhamento de workflow e credencial, log streaming e segredos externos são pagos.
- **Manutenção:** mais um servidor com credenciais de vários serviços: alvo valioso. Atualizações frequentes.
- **Dado pessoal:** fluxos que movem lead ou cliente são tratamento sob LGPD; registrar finalidade e onde o dado passa.

## Ver também

- [[twenty-crm]] · [[sellbird]] · [[chatwoot]] · [[app-asynchub]] · [[ecossistema-de-prospeccao]]
- [[categoria-infraestrutura]] · [[catalogo-do-radar]]

## Fontes

- [github.com/n8n-io/n8n](https://github.com/n8n-io/n8n): `LICENSE.md` (SUL 1.0 + `.ee` + branches), release n8n@2.49.7, contribuidores via `gh api` (lidos em 2026-11-26)
- [docs.n8n.io — License FAQ](https://docs.n8n.io/n8n-community-license/community-license/license-faq.md) (2026-11-26)
- [docs.n8n.io — Choose how to use n8n](https://docs.n8n.io/choose-how-to-use-n8n.md) e [Deploy as an OEM integration](https://docs.n8n.io/deploy/host-n8n/deploy-as-an-oem-integration.md) (2026-11-26)
- [n8n.io/pricing](https://n8n.io/pricing/) (2026-11-26)
- Relatórios de 2026-11-26 (Sellbird, "20 ferramentas", HyperFrames, agentes e verificação, engenharia de prompts): dado, não fonte primária
