---
titulo: "Upscayl — ampliação de imagem com IA no desktop (Real-ESRGAN)"
resumo: "App desktop AGPL que amplia imagens localmente com modelos Real-ESRGAN via NCNN/Vulkan, inclusive em lote; CLI separada (upscayl-ncnn). Última release no GitHub em dez/2024 e o time foca o Upscayl Cloud. Utilitário para um caso pontual, sem dor hoje: avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, open-source, imagem, ia]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho: um cliente ou peça de conteúdo precisar de imagem em resolução maior e não existir original melhor (logo antigo, foto de produto pequena, thumbnail). Uso avulso no desktop; em entrega comercial, usar só modelos de licença comercial (o Real-ESRGAN padrão), não UltraSharp nem Remacri."
quando_nao_usar: "Ampliar por padrão para a web (aumenta o peso sem ganho); imagem que precisa ser fiel (evidência, documento, rosto identificável), porque a IA inventa detalhe; serviço de upscale para terceiros sem demanda; modelos CC BY-NC-SA em trabalho pago."
pre_requisito: "Imagem real que precise ser ampliada; GPU compatível com Vulkan (Mac Apple Silicon ou a RTX 5060)."
---

# Upscayl

> **Radar: ⏳ avaliar.** Bom utilitário de bolso para o dia em que um cliente mandar um logo de 200 px. Não há dor hoje, e dois sinais pedem cuidado: o desktop no GitHub não tem release desde dezembro de 2024, e alguns modelos inclusos não podem ser usados comercialmente.

## O que é

`upscayl/upscayl` (site upscayl.org). App desktop (Linux, macOS, Windows) que amplia imagens com IA, localmente, em lote ou uma a uma, com modelos próprios ou customizados. O motor é o `upscayl/upscayl-ncnn` (Real-ESRGAN sobre NCNN e **Vulkan**), que também serve de CLI. Dados da API do GitHub em 2026-11-26:

- Licença **AGPL-3.0** (app e backend `upscayl-ncnn`); criado em 2022-07-30; ~53,3 mil estrelas, ~2,8 mil forks; ~49 contribuidores (contagem da API, com anônimos).
- **Ritmo:** última release `v2.15.0` em **2024-12-25**; último commit no `main` em 2026-03-27 (ajuste de README). Há versão na Mac App Store; se ela está mais nova que o GitHub, não conferi [INCERTO].
- **Upscayl Cloud:** serviço online mais novo (armazenamento, geração de imagem). A página inicial não mostra preço [INCERTO].
- **Exige GPU Vulkan;** "a maioria das iGPUs e CPUs" não funciona (README).
- **Licença dos modelos:** UltraSharp e Remacri, citados nos créditos, estão como **CC BY-NC-SA 4.0** no OpenModelDB (não comercial). O código do Real-ESRGAN (`xinntao/Real-ESRGAN`) é BSD-3-Clause (API do GitHub); a licença dos pesos que vêm no Upscayl não foi conferida modelo a modelo [INCERTO].

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Verificado |
| --- | --- |
| Processamento local, lote, modelos customizados | Confere (README) |
| Desktop Windows/macOS/Linux; GPU Vulkan | Confere |
| "Integração programática via backend deve ser verificada" | Existe: CLI `upscayl-ncnn` (AGPL) |
| Desktop grátis e open source; "iniciativas comerciais separadas" | Confere (AGPL; Upscayl Cloud) |
| "Verificar licenças dos modelos" | Verificado em parte: UltraSharp e Remacri são CC BY-NC-SA 4.0 |
| Maturidade "utilitário com comunidade" | Omite que o desktop não tem release no GitHub há ~23 meses |

## Quando usar

- Peça avulsa de cliente ou do site institucional com imagem pequena e sem original melhor.

## Quando não usar

- Em fluxo automático do [[app-encaixe]], AsyncHub ou do 05-Editor: não há essa dor.
- Em imagem que precisa ser fiel. Para foto de pessoa, combine com o cuidado de biometria da [[uniface]].

## Como usar (se o gatilho aparecer)

1. Baixar a release oficial (GitHub ou App Store) e testar no Mac; se a GPU não for aceita, usar a RTX 5060.
2. Em trabalho pago, escolher o modelo Real-ESRGAN padrão; anotar o modelo usado na entrega.
3. Exportar no tamanho necessário e otimizar (WebP/AVIF) antes de subir na web.

## Riscos e custos

- **Estagnação:** sem release no GitHub desde 2024-12; pode quebrar com macOS ou driver novo.
- **Licença de modelo** não comercial em parte dos modelos.
- **Fidelidade:** a IA inventa detalhe; não serve para prova ou documento.

## Ver também

- [[uniface]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [github.com/upscayl/upscayl](https://github.com/upscayl/upscayl): README, LICENSE, releases, commits e branches pela API do GitHub, lidos em 2026-11-26
- [github.com/upscayl/upscayl-ncnn](https://github.com/upscayl/upscayl-ncnn): API do GitHub, lida em 2026-11-26
- [upscayl.org](https://upscayl.org), lido em 2026-11-26
- [OpenModelDB 4x-UltraSharp](https://openmodeldb.info/models/4x-UltraSharp) e [4x-Remacri](https://openmodeldb.info/models/4x-Remacri), lidos em 2026-11-26
- Relatório "20 ferramentas para software, IA e automação" (2026-11-26), seção Upscayl
