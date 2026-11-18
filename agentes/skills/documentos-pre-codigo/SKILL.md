---
name: documentos-pre-codigo
description: >
  Garante que todo projeto novo ou módulo novo tenha, antes da primeira linha
  de código, os 6 documentos obrigatórios: PRD, fluxo do app, UI/UX, TRD,
  esquema back-end e plano de implementação. Usar SEMPRE que o usuário
  iniciar um projeto, app, sistema, módulo, feature grande ou integração nova,
  ou disser "vamos começar", "novo projeto", "novo módulo", "quero criar X",
  "pode implementar", antes de escrever qualquer código. Também usar quando um
  agente for começar a codar e faltar algum dos documentos em docs/. Não usar
  para bug, ajuste visual pontual ou refatoração de código existente.
---

# Documentos antes do código

Nenhum código de projeto ou módulo novo é escrito antes de os 6 documentos existirem e serem aprovados pelo Murilo. Esta skill cria os documentos na ordem certa e barra o início da implementação enquanto faltar algum.

**Idioma:** toda comunicação e todos os documentos em português do Brasil, diretos e simples.

Conceito, justificativa e erros comuns: [documentos-pre-codigo](../../../conhecimento/engenharia/documentos-pre-codigo.md). Modelos de cada documento: [`references/modelos.md`](references/modelos.md).

## Portão — o que se aplica

- **Projeto novo ou módulo grande:** os 6 documentos completos.
- **Módulo pequeno e de baixo risco:** os 6 em versão enxuta (um parágrafo ou tabela cada). Nenhum é omitido.
- **Fora do escopo:** bug, ajuste pontual, refatoração de código existente. Seguir direto.
- Em dúvida entre grande e pequeno, fazer uma pergunta objetiva ao Murilo. Não assumir o porte maior por padrão.

## Fluxo

1. **Verificar o que já existe** em `docs/` (ou `docs/modulos/<modulo>/` para módulo novo). Não sobrescrever documento existente: atualizar.
2. **Escrever na ordem**, parando após cada um para aprovação:

   | # | Arquivo | Skill de apoio |
   | --- | --- | --- |
   | 1 | `01-prd.md` | `levantamento-requisitos` |
   | 2 | `02-fluxo-do-app.md` | — |
   | 3 | `03-ui-ux.md` | `heuristicas-nielsen`, `impeccable-ui` |
   | 4 | `04-trd.md` | `decisao-arquitetural` (ADR para decisão difícil de reverter) |
   | 5 | `05-esquema-backend.md` | `semgrep-scan` na revisão de segurança e RLS |
   | 6 | `06-plano-de-implementacao.md` | `architect`, `tdd` |

3. **Cada documento consome o anterior.** Se o 4 contradiz o 1, parar e resolver antes de seguir.
4. **Liberar o código** só quando os 6 estiverem aprovados. Declarar explicitamente: "Documentos aprovados, iniciando a fase 1 do plano".
5. **Durante a implementação**, seguir o plano. Se o código precisar divergir do documento, atualizar o documento no mesmo PR e avisar o Murilo.
6. **Ao final**, sugerir `spec-compliance` para auditar o código contra o PRD.

## Regras de conteúdo

- **PRD não dita tecnologia.** O "como" pertence ao TRD.
- **Não-objetivos são obrigatórios** no PRD e no TRD.
- **Todo requisito funcional tem critério de aceite testável.**
- **O fluxo cobre caminho infeliz:** erro, estado vazio, permissão negada, falha de rede.
- **O schema e os contratos de API existem antes do código.**
- **Toda tarefa do plano cita o requisito do PRD que atende.**
- **Fato, hipótese e decisão ficam separados.** O que não foi confirmado é marcado `[INCERTO]` ou vira pergunta em aberto. Não inventar regra de negócio, stack ou integração.

## Guardrails

- Não escrever código de produção, nem esqueleto de projeto, antes da aprovação dos 6.
- Não instalar dependência nem criar infraestrutura nesta fase. A justificativa de cada dependência entra no TRD.
- Não aceitar "depois eu documento". Se o Murilo pedir para pular um documento, registrar o risco em uma linha e pedir confirmação explícita.
- Não encher o documento por obrigação. Seção sem conteúdo real recebe "Não se aplica: <motivo>".
- Não incluir segredo, token ou credencial nos documentos.

## Referências ampliadas

- [`references/modelos.md`](references/modelos.md) — estrutura mínima de cada um dos 6 documentos. Abrir ao começar cada documento.
