---
titulo: "Cap — gravação de tela open source (alternativa ao Loom)"
resumo: "App nativo que grava a tela e gera link na hora (Instant) ou edita localmente (Studio). Guarda local, num bucket S3/R2 seu ou em self-host. Código AGPL, mas o app Free é só para uso pessoal: demo e entrega a cliente pedem a Desktop License (US$ 29/ano ou US$ 58 vitalícia)."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produtividade, open-source, video, comunicacao]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: produtividade
natureza: ferramenta
quando_usar: "Demo para cliente, gravação de bug para a issue, explicação assíncrona de entrega, evidência humana num PR quando o screenshot não basta."
quando_nao_usar: "Self-host da plataforma inteira: o app desktop com armazenamento local ou bucket seu já resolve."
pre_requisito: "App desktop (macOS, Windows ou Linux). Para uso comercial (demo ou entrega a cliente da Async), licença paga do app (Desktop License US$ 29/ano ou US$ 58 vitalícia, ou Cap Pro): o binário Free é só para uso pessoal (cap.so/pricing, 2026-11-26)."
---

# Cap

> **Radar: ✅ adotar, quando precisar gravar.** Substitui o Loom sem prender o vídeo num fornecedor.

## O que é

`CapSoftware/Cap` (25 mil estrelas). Dois modos de gravação:

- ***Instant***: sobe enquanto grava e entrega o link na hora.
- ***Studio***: grava localmente e abre o editor (fundo, zoom, corte, legenda).

O armazenamento pode ser o Cap Cloud, um bucket seu (S3, R2, B2, MinIO) ou self-host completo. A licença é AGPL-3.0, com algumas *crates* em MIT. Usar internamente não gera obrigação.

## Quando usar

- Mostrar uma entrega ou demo para cliente sem marcar reunião.
- Gravar um bug e colar o link na issue.
- Mostrar um fluxo funcionando quando o screenshot no PR não basta.

## Quando não usar

- Para montar uma plataforma de vídeo self-hosted: não há dor que justifique.

## Como usar

1. Instale o app desktop.
2. Armazenamento local, ou um bucket R2/S3 seu se quiser link compartilhável sem o Cap Cloud.

## Cruzamento com a pesquisa de 2026-11-26

O relatório "20 ferramentas para software, IA e automação" põe o Cap em prioridade alta e veredito "adotar no cotidiano; experimentar documentação de QA por agentes". Conferido na fonte em 2026-11-26:

| Afirmação do relatório | Verificado |
| --- | --- |
| Gravação de tela, câmera e microfone, edição local, legendas, IA, armazenamento próprio | Confere (README: S3 próprio, local ou self-host; Cap AI gera título, resumo, capítulos e legenda) |
| API, CLI, MCP e self-hosting | Confere. CLI em Rust (`apps/cli`), feita para agentes: toda saída em JSON, `cap doctor`, `cap targets`, `cap record start/stop`, `cap export`, `cap upload`; MCP local com `cap mcp serve` e instalador `cap agents install --target claude` (que grava skill global e mexe na config do agente: usar `--dry-run` antes); há também rota MCP no app web |
| `cap record start --mode studio --duration 30` | Confere: `--mode` existe (padrão Studio) e `--duration` também |
| `cap export ./recording.cap --quality 4k` | **Não confere:** `--quality` aceita `maximum`, `social`, `web` e `potato`; 4K se pede com `--resolution 3840x2160` (`apps/cli/src/export.rs`) |
| "Gravação/edição local gratuita" | **Incompleto:** o plano Free é **só para uso pessoal** ("The free version is for personal use only"); uso comercial exige Desktop License (US$ 29/ano ou US$ 58 vitalícia, 1 usuário) ou Cap Pro (US$ 12/usuário/mês, US$ 8,16 no anual). Free: Studio com editor, export 4K 60 fps, 25 links por mês de até 5 min. O código é AGPL-3.0 (crates `cap-camera*` e `scap-*` em MIT); a restrição vale para o binário distribuído por eles |
| Agente de QA grava bug e associa à tarefa no Plane | Ideia do relatório; o Plane está em avaliar ([[plane]]). O uso já previsto aqui (bug gravado para a issue) cobre o caso com GitHub |

Dados atuais (API do GitHub, 2026-11-26): ~25,6 mil estrelas, ~2,4 mil forks, ~177 contribuidores (contagem com anônimos), release `cap-v0.6.3` em 2026-11-11; o GitHub mostra a licença como `NOASSERTION` por ser mista.

**Efeito na ficha:** anel mantido em adotar; `pre_requisito` passou a exigir licença paga para uso comercial (demo e entrega a cliente são uso comercial). Se preferir não pagar, a alternativa conforme a AGPL é compilar do código-fonte, com o custo de manter o build. A CLI para agentes é um ganho real para "evidência humana no PR", mas instalar a skill e o MCP é outra decisão, só com pedido explícito.

## Ver também

- [[open-source-self-hosted-triagem]] · [[plane]] · [[categoria-produtividade]] · [[catalogo-do-radar]]

## Fontes

- [CapSoftware/Cap](https://github.com/CapSoftware/Cap) (README e LICENSE)
- [CapSoftware/Cap](https://github.com/CapSoftware/Cap): README, `apps/cli/README.md`, `apps/cli/src/record.rs` e `export.rs`, API do GitHub, lidos em 2026-11-26
- [cap.so/pricing](https://cap.so/pricing), lido em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Cap
