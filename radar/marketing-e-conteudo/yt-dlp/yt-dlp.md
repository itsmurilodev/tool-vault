---
titulo: "yt-dlp — metadados e download de vídeo público pela linha de comando"
resumo: "CLI Unlicense com 211 mil estrelas, já usada no 05-Editor para ler metadados (-J) dos posts próprios, do radar de perfis do TikTok e baixar referências públicas para estudo. Adotar só nesses usos, sem login nem cookies; os Termos do TikTok e do YouTube proíbem coleta e download automatizados, então é risco aceito, não direito."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, redes-sociais]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: adotar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "No 05-Editor, nos usos que já existem: `yt-dlp -J` para conferir em que resolução cada rede entrega os posts do Murilo (verificar_qualidade.py publicado), radar de perfis públicos do TikTok (radar_perfis.py, sem login, sem baixar) e download de vídeo público de terceiro só para estudo, fora do git (formatos/analise-de-referencias.md)."
quando_nao_usar: "Com cookies, login ou `--cookies-from-browser` (sessão é credencial; não entregar a agente); para contornar paywall, DRM ou pedido de login; para repostar ou reaproveitar vídeo de terceiro; como dependência central de SaaS que baixa vídeo de rede social continuamente (quebra quando a plataforma muda e viola os Termos); com `--exec`, `--netrc-cmd` ou downloader externo (aria2c) sem necessidade."
pre_requisito: "Homebrew `yt-dlp` atualizado (≥ 2026.07.04 por causa dos avisos de segurança; o Mac tem 2026.10.26) e, para YouTube, `yt-dlp-ejs` + runtime JavaScript (deno, já instalado)."
---

# yt-dlp

> **Radar: ✅ adotar (com escopo fechado).** Está em uso real e é a ferramenta certa para metadados. O cuidado não é técnico: é que as plataformas proíbem o acesso automatizado nos Termos, então o uso fica restrito a leitura leve, sem login e para estudo.

## O que é

`yt-dlp/yt-dlp`: fork ativo do youtube-dl. CLI e biblioteca Python que lê metadados (`-J`/`--dump-json`, `--flat-playlist`) e baixa mídia de milhares de sites. Dados via `gh api` em 2026-11-26:

- Licença **Unlicense** (o README avisa que dependências e binários empacotados têm outras licenças). 210,9 mil estrelas, 18,7 mil forks, ~1.766 contribuidores, criado em 2020-10-26.
- Última release **2026.11.23** (PyPI e Homebrew iguais). **No Mac: 2026.10.26.** Python ≥ 3.11.
- **YouTube** exige o componente `yt-dlp-ejs` e um runtime JavaScript (deno recomendado; node, bun e QuickJS opcionais; só o deno vem habilitado por padrão). No Mac, a instalação do Homebrew já traz `yt_dlp_ejs` 0.8.0 e há deno instalado.

### Uso real no 05-Editor

- `scripts/verificar_qualidade.py publicado <id>`: lê o link do post no Buffer e roda `yt-dlp -J` para ver a maior resolução entregue por rede (registrado, por exemplo, na publicação do vid12 em 22/11/2026).
- `scripts/radar_perfis.py`: lê perfis públicos do TikTok listados em `social/radar/perfis.txt` com `yt-dlp --flat-playlist -J` (sem login, sem cookies, sem baixar) e marca vídeos com 3× a mediana da conta.
- `formatos/analise-de-referencias.md`: baixar referência **pública**, sem cookies e sem login, só para estudo, fora do git; se pedir login, não contornar. Seis referências do TikTok baixadas assim em 2026-11-14.

## Termos das plataformas (lidos em 2026-11-26)

- **TikTok** (Termos, atualizados em 1/12/2025): a seção 5 proíbe "use automated scripts to collect information from or otherwise interact with the Services", e a 7A diz que o conteúdo da plataforma não pode ser baixado, copiado ou reproduzido (lista completa no texto).
- **YouTube** (Termos em vigor desde 5/1/2022): proíbe acessar o Serviço por meio automatizado (robôs, scrapers), salvo buscadores que respeitem o robots.txt ou com permissão prévia, e proíbe baixar Conteúdo salvo se autorizado expressamente pelo Serviço ou com permissão por escrito do YouTube e dos titulares.
- **Instagram/Meta:** não li os Termos agora. [INCERTO]

Consequência prática: o `radar_perfis.py` e os downloads de referência **conflitam com o texto dos Termos do TikTok**, mesmo sem login. O risco concreto é bloqueio de IP/extrator e, em tese, ação da plataforma; não há conta envolvida porque não há login. Ler metadados dos **próprios** posts é o caso mais defensável, mas o Termo do YouTube também não abre exceção para isso. Isso é leitura dos Termos, não parecer jurídico; a decisão de manter o radar de perfis é do Murilo.

## Quando usar

- Os três usos acima, com o mínimo de requisições (o radar já limita vídeos por perfil).
- Metadados de vídeo próprio quando a API oficial ou a Metricool não trazem o dado.

## Quando não usar

- Baixar para repostar, remixar ou treinar modelo com vídeo de terceiro.
- Com sessão logada (`--cookies`, `--cookies-from-browser`): a sessão vira credencial exposta ao agente.
- Como base de produto (SaaS): a pesquisa acerta em preferir upload direto e API oficial.

## Como usar

1. `yt-dlp -J --no-warnings <link>` para metadados; nada de `--exec`, `--netrc-cmd` ou `--downloader aria2c` sem motivo (foram vetores dos avisos de 2026).
2. Manter atualizado: o extrator quebra quando a plataforma muda, e os avisos de segurança corrigem versões antigas.

## Riscos e custos

- **Segurança (avisos do próprio repositório):** CVE-2026-55404 (injeção de comando via `--write-link`, corrigido em 2026.07.04); CVE-2026-50574 (execução de código com manifestos e aria2c), CVE-2026-50019 (vazamento de cookie com curl), CVE-2026-50023 (extensão de arquivo perigosa) e injeção via `--exec`, todos corrigidos em 2026.06.09; CVE-2026-26331 (`--netrc-cmd`, corrigido em 2026.02.21). A versão do Mac (2026.10.26) está acima de todas as correções.
- **Termos de uso:** ver acima. **Direito autoral:** vídeo de terceiro fica para estudo e fora do git.
- **Fragilidade:** depende de cada plataforma; YouTube agora exige runtime JS.

## Pesquisa de 2026-11-26 × fonte primária

| Afirmação | Confere? | Fonte |
| --- | --- | --- |
| Versões 2026.10.26 (guia) e 2026.11.23 (pesquisa) | **Confere.** O Mac está na 2026.10.26. | releases, Cellar local |
| Licença principal Unlicense, dependências com outras licenças | Confere. | README, `gh api` |
| "YouTube passou a exigir runtime JavaScript externo" | Confere (`yt-dlp-ejs` + deno/node/bun/QuickJS). | README |
| "Aviso de vulnerabilidade envolvendo cookies e certas configurações de downloader" | Confere: GHSA-f7j3-774f-rfhj (cookie com curl) e GHSA-vx4q-3cr2-7cg2 (aria2c), ambos corrigidos em 2026.06.09. Houve outros quatro avisos em 2026. | security advisories |
| "Não usar como dependência central de SaaS"; "não contornar controles de acesso" | Confere e já é a regra do Editor. | `analise-de-referencias.md` |
| "Referências autorizadas" | **Mais forte que o uso real:** o Editor baixa referência **pública**, não autorizada pelo autor; os Termos do TikTok e do YouTube proíbem o download automatizado. | Termos lidos em 2026-11-26 |
| Ação "Auxiliar/opcional" | Na prática já é parte do fluxo (radar de perfis e conferência de publicação). Adotado com escopo fechado. | 05-Editor |

## Ver também

- [[metricool]] · [[ffmpeg]] · [[master-skills]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp): README (dependências, EJS, opções), release 2026.11.23 (lidos em 2026-11-26)
- [Security advisories do yt-dlp](https://github.com/yt-dlp/yt-dlp/security/advisories) via `gh api` (2026-11-26)
- [Termos de Serviço do TikTok](https://www.tiktok.com/legal/page/row/terms-of-service/en), seções 5 e 7A (2026-11-26)
- [Termos de Serviço do YouTube](https://www.youtube.com/static?template=terms), "Permissões e restrições" (2026-11-26)
- Local: `/opt/homebrew/Cellar/yt-dlp/2026.10.26`, `05-Editor/scripts/verificar_qualidade.py`, `scripts/radar_perfis.py`, `formatos/analise-de-referencias.md`, `formatos/texto-sobre-clipe/analises/README.md` (2026-11-26)
