---
titulo: "Calculadora RTC da Receita Federal — código aberto de CBS, IBS e IS, Simples Nacional e gerador de DANFSe"
resumo: "Três repositórios oficiais (Portaria Cotec 342/2026, MIT): duas APIs Java que calculam CBS/IBS (e IS no regime regular) da Reforma Tributária do Consumo e um serviço Go que gera o PDF da NFS-e a partir do XML já emitido. Os repositórios têm 1 mês, mas o código é distribuído desde 2025; sem suporte prometido e sem dor imediata no BizManager. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, fiscal, reforma-tributaria, nfse, bizmanager]
status: ativo
atualizado: 2026-11-20
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Gatilho: o BizManager (ou um cliente da Async) decidir emitir NFS-e e precisar do grupo IBS/CBS do leiaute (para o Simples: 01/01/2027 no art. 1º, III, alíneas d–h, e 01/03/2027 nas demais hipóteses do caput, conforme o Ato Conjunto 7/2026), ou precisar gerar o DANFSe em PDF sem depender de repositório de terceiro; aí testar o DANFSe Service e a calculadora, confirmando com o contador."
quando_nao_usar: "Mostrar 'imposto estimado' ao MEI ou a pequeno negócio no BizManager hoje (o app não tem NCM, NBS, CST nem cClassTrib, e o MEI do SIMEI paga valor mensal fixo); rodar serviço Java ou Go ao lado do monólito Node sem dor medida; tratar a saída como cálculo fiscal definitivo sem o contador (o IS ainda tem alíquotas simuladas e o Simples depende das alíquotas efetivas do contribuinte); usar a API online oficial como dependência de produção sem termos de uso claros."
pre_requisito: "Decisão de emitir nota (provedor ou API nacional, ver [[nfse-emissor-nacional]]); para calcular: cClassTrib obrigatório por item, NCM ou NBS conforme a classificação (nunca os dois), e, no Simples, as alíquotas efetivas do contribuinte; para o DANFSe: só o XML já emitido; Java 25 (calculadoras) ou Go 1.27 (DANFSe), ou o consumo da API online; contador validando o resultado."
---

# Calculadora RTC da Receita Federal

> **Radar: ⏳ avaliar.** É oficial e vale conhecer: o grupo IBS/CBS da NFS-e chega em 2027 e esta é a lógica de cálculo do fisco. Mas é um componente para quem **emite documento fiscal**; os repositórios têm 1 mês (o código é distribuído desde 2025) e o BizManager não tem hoje a dor nem os dados (NCM/NBS/cClassTrib) que o cálculo exige.

## 1. Autenticidade (verificada)

**É a Receita mesmo.** O perfil `github.com/ReceitaFederal` não é verificado no GitHub (`is_verified: false`, criado em 2020-10-21, sem site no perfil), mas o vínculo oficial está provado fora do GitHub:

- **Portaria Cotec nº 342, de 12/11/2026** (DOU de 13/11/2026, Seção 1 Extra B, p. 10, Coordenação-Geral de Tecnologia e Segurança da Informação da Receita), que autoriza a publicação, na organização `ReceitaFederal`, dos três repositórios pelos nomes e URLs exatos, define a licença MIT (art. 4º), registra hashes das versões iniciais (art. 2º) e diz que a publicação **não implica** suporte, manutenção, validação de usos externos nem efeito vinculante ou normativo (art. 6º).
- **Notícia oficial** em gov.br/fazenda (16/11/2026, replicada pela Agência Gov) com os links para os três repositórios: "Receita abre código-fonte para empresas usarem no cálculo de tributos de consumo". Diz que é trabalho conjunto da Receita com o **Serpro** e que o **código já estava disponível para download na Plataforma CBS desde 2025**: o que tem um mês é a publicação no GitHub, não o código.
- **Integridade:** os SHA-1 de commit da Portaria batem com as tags públicas (`calculadora-rtc-regime-regular` 1.6.1 = `150cccbe`, `-simples-nacional` 0.0.6 = `c5b0f01c`, `-gerador-danfse` 1.0.0 = `8d79e6b2`). Os **SHA-512 dos ZIPs não reproduziram**: os ZIPs automáticos atuais do GitHub para as três tags (conferi com `gh api .../zipball/<tag>`; o Revisor chegou ao mesmo resultado) não batem com nenhum dos três valores da Portaria. **Causa não demonstrada** (os ZIPs da Portaria podem ter sido gerados de outro modo; ZIP automático do GitHub não é byte a byte estável). Não afirmo adulteração nem integridade dos ZIPs.
- A notícia confirma a publicação; **não autentiquei o print** do perfil. As estrelas (802, 604 e 482 em 2026-11-20) não são evidência de uso nem atribuo a alta ao anúncio.

## 2. O que cada um faz

Todos MIT, de titularidade da Receita (art. 3º da Portaria), mantidos pelo "Time-Calculadora-RTC" (único contribuidor listado), criados em 2026-10-13 como privados e convertidos em públicos pela Portaria (12–13/11), sem site, sem release de pacote além das tags.

| Repositório | Linguagem · versão | O que faz | Como roda |
|---|---|---|---|
| **calculadora-rtc-regime-regular** (802★, 13 issues abertas, 0 PR) | Java 25, Spring Boot 4.1.2, SQLite embarcado (somente leitura), Flyway · 1.7.2 (19/11) | **API REST** que calcula **CBS, IBS e Imposto Seletivo** (LC 214/2025) no regime geral; base de cálculo unificada de NF-e/NFC-e e **NFS-e**; **gera** XML (grupos de tributação) de NF-e, NFC-e, CT-e, BP-e e NF3-e e **valida** contra o XSD; **para a NFS-e só calcula a base e valida o XML (v1.01.03/NT004), não gera XML de NFS-e** (`TipoDocumento.NFSE`: geração falsa, validação verdadeira, tag 1.7.2); expõe tabelas oficiais (CST e cClassTrib, fundamentações legais, NCM, NBS, alíquotas de referência da União, UF e município). O **IS ainda tem alíquotas simuladas**: itens saem como `CALCULO_SIMULADO` quando as alíquotas são informadas, e alguns NCM de IS ainda não têm alíquota definida em lei (issue #6) | Serviço HTTP local (`localhost:8080/api`, Swagger) rodando com Maven Wrapper ou JAR; **o banco SQLite é gerado por scripts Flyway do próprio repositório** |
| **calculadora-rtc-simples-nacional** (604★, 6 issues abertas, 0 PR) | Java 25, Spring Boot · 1.0.2 (20/11) | **API REST** que calcula **só CBS e IBS** (não o IS: o valor do IS já calculado entra como dado) nas operações do **Simples Nacional**. Por item: **`cClassTrib` obrigatório** (resolve o tipo de receita bruta do Simples), código de atividade `cAtivSN`, **NCM ou NBS conforme a classificação e mutuamente exclusivos**, base de cálculo e, no cálculo não assistido, **as alíquotas efetivas do contribuinte** (`pIBSSN`/`pCBSSN`) informadas por quem chama. O cálculo da alíquota efetiva é do **PGDAS-D**; a integração para recebê-las está no ROADMAP (Release 16); porta 8082 | Mesmo modelo; **depende da pasta `flyway/` do repositório do regime regular** para criar o banco |
| **calculadora-rtc-gerador-danfse** (482★, 13 issues abertas, 0 PR) | Go 1.27, Echo · 1.0.0 (27/10) | **Serviço HTTP que gera o DANFSe em PDF** (o documento auxiliar da NFS-e) a partir do **XML da NFS-e já emitido**: `POST /api/danfse` (`Content-Type: application/xml`, parâmetros `stc` 0 válida, 1 substituída, 2 cancelada, e `canhoto`); **não precisa de NCM, NBS nem cClassTrib** (só lê o XML); o repositório traz a NT 008 v1.02 (`docs/nt-008-se-cgnfse-danfse-20260714-v1-02.pdf`); a conformidade do código com ela não foi verificada, e as issues #3, #8 e #11 apontam desvios; limite de 5 MiB; health checks, logs JSON sem o conteúdo fiscal, OpenTelemetry opt-in; build **WebAssembly** (`cmd/danfse-wasm`). **Na 1.0.0 há 13 issues abertas, três delas relevantes aqui:** **#3** (`pTotTribSN` é ignorado: emitentes do Simples saem com tributos de R$ 0,00 no PDF; confirmada por terceiros em 18 de 29 notas reais, com correção proposta num fork), **#11** (o leiaute da **NT 009**, em produção a partir de 01/12/2026, não é suportado: finalidade, CST/cClassTrib e totais saem `-`) e **#8** (o bloco do prestador usa os dados do emitente: com `tpEmit` 2 ou 3 o prestador não aparece) | Go, Docker (`docker build`) ou WASM |

**Diferença regime regular × Simples:** o regular calcula CBS, IBS e IS por item com alíquota, redução, diferimento e crédito presumido, e gera/valida os grupos do XML (menos a geração do XML da NFS-e). O Simples tem regra própria: a entrada é a **atividade do Simples** e a **classificação tributária**, com as **alíquotas efetivas do contribuinte** como dado de entrada, e a saída é só CBS/IBS. Qual dos dois vale para um negócio é questão do contador.

**Existe versão online oficial.** A própria Receita opera uma instância da API: `consumo.tributos.gov.br/servico/calcular-tributos-consumo/api/calculadora/...` (a rota `dados-abertos/versao` respondeu sem autenticação em 2026-11-20: ambiente "pro", app 1.7.2, base V0073 de 2026-11-09; o commit `0d9b30c1` do `versaoApp` **não existe no repositório público**, onde a tag 1.7.2 é `32df7196`, então **não afirmo que o build de produção é igual à tag**). Há também um portal "calculadora offline". **Termos de uso, limites de chamada e SLA dessa API online: [INCERTO]** (não achei texto). O README do Simples fala em comparar a versão offline com a "instalação online".

**Quem atualiza as tabelas:** a **Receita**, pelos scripts SQL do repositório (`flyway/sql/manutencao/V00xx`). Em 2026-11-20 a pasta chega a `V0073__nova_tabela_cclasstrib_30_10_2026.sql`, igual à base de produção. As issues abertas #14 e #15 (19/11) apontavam o repositório atrasado em V0059 e os downloads do pacote offline com 404. Em 2026-11-20 a árvore já tem a V0073 e o 404 **não se reproduz mais**: `download/url?platform=` devolve ZIPs reais para `default` (`calculadora.zip`, 332 MB), `jar` (83 MB) e `jar-simples` (80 MB); conferi só o início de cada arquivo (HTTP 206, cabeçalho `PK`), sem baixar. As #14 e #15 seguem abertas.

## 3. Ligação com a ficha da NFS-e (aplicada em `nfse-emissor-nacional.md` em 2026-11-20, a pedido do Me. Cofre)

O que **mudaria** nela:

1. **Geração do PDF sem terceiros:** a coluna "PDF" da tabela de repositórios ganhou uma linha **oficial**: o `DANFSe Service` da Receita (Go, Docker ou WASM, MIT). Pode reduzir a dependência dos geradores de PDF de terceiros, **mas só numa release que corrija a #3 e a #11** (ver a ressalva abaixo). Ele **recebe o XML já emitido** e **dispensa NCM, NBS e cClassTrib**. A fonte oficial também lista uma **API de DANFSE no ADN** (`adn.nfse.gov.br/danfse/docs`), que para quem já fala com o ADN pode dar o PDF pronto, sem hospedar nada. O repositório inclui a NT 008 v1.02; a conformidade do código com ela não foi verificada, e as issues #3, #8 e #11 apontam desvios. **Ressalva:** o serviço 1.0.0 tem a **#3** (Simples com tributos de R$ 0,00 no PDF, por ignorar `pTotTribSN`) e a **#11** (leiaute da NT 009, em produção a partir de 01/12/2026, não suportado) abertas; é **alternativa oficial, a testar depois de uma release que as corrija**. A #8 (bloco do prestador com dados do emitente) também segue aberta.
2. **O grupo IBS/CBS tem cálculo oficial, com limites:** o regime regular **calcula a base da NFS-e e valida o XML** (v1.01.03/NT004) mas **não gera XML de NFS-e** (`TipoDocumento.NFSE` sem geração, tag 1.7.2); o Simples calcula **CBS/IBS** da NFS-e (V0071; o ROADMAP diz que cálculo e validação na NFS-e já estão implementados), mas exige `cClassTrib`, NCM ou NBS e as **alíquotas efetivas** do contribuinte. O IS ainda tem alíquotas simuladas. **Prazos no Simples (Ato Conjunto 7, §1º):** 01/01/2027 para o art. 1º, III, alíneas d–h, e 01/03/2027 para as demais hipóteses do caput. Resultado a validar com o contador; não substitui assinatura, mTLS, DPS nem emissão. **Provedor só cobre o cálculo conforme o contrato:** não presumir.
3. **Alinhado à ficha da NFS-e (já reescrita):** o FAQ 17.7 autoriza o certificado do integrador com procuração específica de NFS-e por cliente; **guardar o A1 de todos os clientes é uma escolha de arquitetura, não uma obrigação**. A calculadora não muda isso: **não emite nem assina nota**. Fica valendo a recomendação da ficha da NFS-e (medir demanda; interface interna; piloto em produção restrita com dados sintéticos; Jurídico antes de dado real).
4. A frase "nenhuma é produto pronto" continua verdadeira: estas três são **componentes**, não emissores.

## 4. Encaixe por projeto

| Projeto | Uso | Veredito | Motivo |
|---|---|---|---|
| **BizManager** (Node/Express/Prisma, JS) | Mostrar "imposto estimado da venda" | **Não serve** | Os clientes são MEI e pequenos negócios; o MEI do SIMEI paga um valor mensal fixo e não apura CBS/IBS por venda, e o Simples tem regra própria; `prisma/schema.prisma` (L166 e L408) **não tem NCM, NBS, CST nem cClassTrib**, que o cálculo exige (cClassTrib é obrigatório no Simples); resultado "estimado" exibido ao cliente vira promessa fiscal |
| | Preparar para IBS/CBS em 2027 | **Talvez, depois** | Só se o BizManager emitir nota. Por **provedor**, o cálculo só é do provedor **se o contrato disser** (não presumir); direto na API nacional, a calculadora seria referência ou componente, com os limites acima (sem XML de NFS-e no regime regular, alíquotas efetivas no Simples) |
| | Integrar com futura emissão de NFS-e / gerar DANFSe | **Talvez, condicionado a uma release que corrija a #3, a #11 e a #8** | O `DANFSe Service` (WASM ou serviço) tem a vantagem de gerar o PDF a partir só do XML, sem cadastros fiscais. **Mas a 1.0.0 tem 13 issues abertas, e a #3 afeta o público do BizManager:** `pTotTribSN` é ignorado e o PDF de emitentes do Simples sai com tributos de R$ 0,00 (a #11 e a #8 também); **não é a "opção mais interessante" enquanto isso não for corrigido**. Custo: um serviço Go ao lado do monólito Node (processo a mais), ou WASM no Node/navegador, a testar. As calculadoras Java 25 + SQLite exigem **JVM ao lado do Node**. Memória e latência: **[INCERTO]** |
| **ERP Dias do Canto** (Laravel, escritório jurídico) | Cálculo de tributo de consumo | **Não serve** | Escritório de advocacia presta serviço, emite NFS-e (obrigação do contador e do município); o ERP não é emissor fiscal que calcula IBS/CBS por item. Sem dor |
| **Operação da própria Async** | Emitir as próprias NFS-e | **Talvez** | A Async emite nota de serviço pelo Emissor Nacional (portal); a calculadora só entra se um dia houver emissão por API. **Regime da Async (MEI, ME/EPP do Simples): [INCERTO]**, não encontrei no vault |
| **Encaixe, AsyncHub, site** | — | **Não serve** | Sem emissão fiscal |

**Cálculo de verdade é coisa para o contador, não para software agora.** A própria Portaria diz que a publicação **não** tem efeito normativo nem garante uso externo. O resultado da calculadora precisa de classificação tributária correta do item, do regime da empresa e do município; errar a classificação muda o imposto. Para o BizManager hoje, o caminho é o contador do cliente.

## Quando usar

- Quando houver emissão de NFS-e e o leiaute exigir IBS/CBS: testar `calculadora-rtc-regime-regular` ou `-simples-nacional` em ambiente de teste, **comparando com o contador**.
- Para gerar o DANFSe em PDF a partir do XML (PDF oficial, sem biblioteca de terceiro): `DANFSe Service`, em container isolado.
- Como **referência de regra** (ADR de precisão numérica, arredondamento, rejeições): vale ler o `CHANGELOG`, que mostra como o cálculo precisou ser corrigido em 1.7.2 para fechar totais e itens.

## Quando não usar

- Exibir imposto ao usuário final do BizManager sem dados fiscais do item e sem o contador.
- Como dependência de produção da API online (`consumo.tributos.gov.br`) sem termos de uso: [INCERTO].
- Rodar JVM e Go ao lado do Node só "para ver".

## Como usar (se houver gatilho)

1. Ler o `README`, o Swagger e o `CHANGELOG`; subir **em container isolado**, com o banco gerado pelos scripts Flyway do repositório, e conferir `GET /versao` contra `.../dados-abertos/versao` da produção.
2. Fixar a versão (tag) e acompanhar as issues; a calculadora muda por release (1.6.1 → 1.7.2 em 4 semanas, com mudança de centavos).
3. Para o DANFSe: `docker build` e `POST /api/danfse` com o XML da NFS-e; testar o WASM no Node.
4. Passar os resultados ao contador antes de qualquer uso real.

## Riscos e custos

- **Maturidade:** os **repositórios** têm 1 mês (3 com 10, 10 e 3 commits públicos, único contribuidor, o time da Receita), mas o **código é distribuído desde 2025** na Plataforma CBS. A **1.7.2 corrige o caso relatado nas issues #3 e #10 do regime regular** (arredondamento que fazia a nota ser **rejeitada** na autorização: `vIBS` ≠ `vIBSUF + vIBSMun`, total de CBS com R$ 0,01 a mais; rejeição 1091 relatada na SEFA); **as duas issues seguem abertas**. Há 13 issues abertas no regime regular (classificações encerradas, vigência por atores, testes com falha). O **IS ainda tem alíquotas simuladas** e o Simples depende de alíquotas efetivas que a calculadora não calcula (PGDAS-D).
- **DANFSe Service 1.0.0:** 13 issues abertas. A **#3** (confirmada em 18 de 29 notas reais) faz o PDF de emitentes do **Simples** sair com tributos de R$ 0,00 por ignorar `pTotTribSN`; a **#11** diz que o leiaute da **NT 009** (produção em 01/12/2026) não é lido (finalidade, CST/cClassTrib, totais saem `-`); a **#8** mostra o bloco do prestador com os dados do emitente em `tpEmit` 2 ou 3. O DANFSe é o documento que o cliente recebe: erro aqui é erro visível. Só usar numa release que as corrija.
- **Responsabilidade legal:** a Portaria (art. 6º) diz que não há suporte, compromisso de manutenção, validação de usos externos nem efeito normativo. Quem usa responde pelo documento.
- **Mudança de regulamentação:** NT 009, Ato Conjunto 7/2026 (prazos de 2027) e novas tabelas de classificação (V0073 em 09/11) mudam o cálculo; atualizar é manual.
- **Licença:** MIT para código de governo; o código é de titularidade da Receita (art. 3º) e os componentes de terceiros mantêm licença própria (art. 5º). O `calculadora.zip` do portal e os três ZIPs-fonte internos **não trazem `LICENSE` nem `NOTICE`** (verificação do Revisor), e a issue #17 (20/11), que pergunta quais termos valem para o pacote offline pronto, **segue sem resposta**.
- **Operação:** Java 25 + Spring Boot + SQLite (as calculadoras) e Go 1.27 (DANFSe) ao lado de um monólito Node: processos, atualização, memória [INCERTO]. O banco precisa ser **regerado** a cada release de tabela.
- **Segurança:** o `SECURITY.md` pede relato privado, mas a issue #4 (aberta) pede justamente um canal privado para esses relatos; tem só **um comentário, de terceiro, apoiando o pedido**, e o time da Receita não respondeu.
- **Dados:** o DANFSe Service diz não logar o conteúdo do XML nem IDs fiscais; só li o README, não o código.

## Ver também

- [[nfse-emissor-nacional]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- [Portaria Cotec nº 342/2026 (DOU, 13/11/2026)](https://www.in.gov.br/web/dou/-/portaria-cotec-n-342-de-12-de-novembro-de-2026-744398356) e [notícia oficial gov.br/fazenda](https://www.gov.br/fazenda/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria) (replicada na [Agência Gov, 16/11/2026](https://agenciagov.ebc.com.br/noticias/202611/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria-1)) (lidas em 2026-11-20)
- [github.com/ReceitaFederal/calculadora-rtc-regime-regular](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular), [calculadora-rtc-simples-nacional](https://github.com/ReceitaFederal/calculadora-rtc-simples-nacional), [calculadora-rtc-gerador-danfse](https://github.com/ReceitaFederal/calculadora-rtc-gerador-danfse): READMEs, `CHANGELOG`, `docs/adr`, árvore de arquivos, tags, issues (#3, #4, #10, #14, #15, #17) (`gh api`, 2026-11-20)
- Instância oficial: `consumo.tributos.gov.br/.../api/calculadora/dados-abertos/versao` (uma consulta GET, 2026-11-20)
- [Documentação das APIs NFS-e (prod. restrita e produção)](https://www.gov.br/nfse/pt-br/biblioteca/documentacao-tecnica/apis-prod-restrita-e-producao): lista a API de DANFSE do ADN
- Código (`gh api`, 2026-11-20): `TipoDocumento.java` da tag 1.7.2 do regime regular, `ItemSimplesInput.java`, `ROADMAP.md` e `docs/exemplos.md` do Simples 1.0.2, `CHANGELOG.md`; `zipball` das três tags para comparar com os SHA-512 da Portaria; DANFSe: lista de arquivos (`docs/nt-008-...v1-02.pdf`)
- Issues do DANFSe Service (#3, #8, #11), contagens de issues e PRs por `gh api search/issues`, e o início dos três ZIPs do pacote offline (requisição de bytes 0-3), 2026-11-20
- BizManager (leitura): `prisma/schema.prisma`
