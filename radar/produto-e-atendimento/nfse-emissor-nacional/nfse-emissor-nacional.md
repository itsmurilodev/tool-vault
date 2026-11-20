---
titulo: "NFS-e pelo Emissor Nacional (API Sefin Nacional) — emissão de nota de serviço com agentes e no BizManager"
resumo: "A API oficial existe, é gratuita para o usuário (com credenciamento prévio) e é o caminho obrigatório para ME/EPP do Simples desde 01/11/2026. Pelo FAQ oficial v1.4, uma software house pode emitir com o próprio certificado e a procuração eletrônica de cada cliente, sem guardar o PFX deles. Para o BizManager: avaliar, com demanda medida e Jurídico antes de qualquer dado real; a NFS-e só atende quem presta serviço."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, nfse, fiscal, procuracao, bizmanager, lgpd]
status: ativo
atualizado: 2026-11-20
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: plataforma
quando_usar: "Gatilho: clientes de serviço do BizManager (estética, assistência, profissionais) pedirem emissão de NFS-e dentro do app e a demanda for medida; aí decidir entre integração direta com certificado da Async + procuração de cada cliente e provedor, atrás de uma interface interna, depois do Jurídico Async. Skills locais de terceiros: só para o próprio Murilo ou a Async emitirem as próprias notas, em produção restrita primeiro."
quando_nao_usar: "Tratar certificado, senha ou procuração reais de clientes sem o Jurídico Async; guardar o PFX e a senha de cada cliente no servidor do BizManager quando a procuração dispensa isso; instalar a skill do post por 'comenta NOTA'; vender o BizManager como emissor de nota para quem só vende produto (loja de colchões), que precisa de NF-e/NFC-e."
pre_requisito: "Decisão de produto com demanda medida entre clientes de serviço; Jurídico Async avaliando Termos, Privacidade, papel de procurador/operador e o uso de certificados e procurações; credenciamento prévio no Painel do Contribuinte para emitir por API; para testes, simulação com dados sintéticos em produção restrita (quais CNPJ e certificado a produção restrita aceita: [INCERTO])."
---

# NFS-e pelo Emissor Nacional

> **Radar: ⏳ avaliar.** O governo tem API oficial, gratuita e obrigatória para ME/EPP do Simples. Pela procuração eletrônica, o BizManager não precisa guardar o certificado de cada cliente: o risco muda de lugar (o certificado da Async passa a assinar por todos). Sem demanda medida e sem o Jurídico, nada de dado real.

## O que é

**NFS-e Nacional** é o padrão de nota fiscal de serviço do Comitê Gestor (CGNFS-e), com três peças que importam aqui: o **Emissor Nacional** (portal web para o contribuinte), a **Sefin Nacional** (API que recebe a DPS e devolve a NFS-e) e o **ADN** (Ambiente de Dados Nacional, onde as notas ficam e são consultadas).

### O que a fonte oficial confirma (gov.br/nfse, FAQ v1.4 de 18/11/2026, lidos em 2026-11-20)

- **A API existe e é para sistema próprio.** A página "API de integração" diz que "as empresas que utilizarem software próprio poderão se conectar às APIs para emitir suas notas". Há também o **Emissor Web**, que se usa sem integração própria.
- **Gratuito, com credenciamento.** A página do serviço no gov.br ("Emitir Nota Fiscal de Serviço Eletrônica") diz que "este serviço é gratuito para o cidadão", lista a integração via API (webservice) entre os canais e avisa: "para emissão via API (sistemas próprios), é necessário **credenciamento prévio no Painel do Contribuinte**". Isso resolve a dúvida de gratuidade da versão anterior desta ficha. O custo real é o certificado digital, quando exigido.
- **Rotas confirmadas (Manual de Contribuintes do Emissor Público, v1.2):** `POST /nfse` (recebe a DPS e gera a NFS-e de forma síncrona; se a DPS traz a chave de uma nota existente, gera a **substituta** e o evento de cancelamento por substituição), `GET /nfse/{chaveAcesso}`, `GET`/`HEAD /dps/{id}` e `POST /nfse/{chaveAcesso}/eventos` (cancelamento, manifestação). **Parâmetros municipais** ficam na API de parametrização do ADN (`adn.producaorestrita.nfse.gov.br/parametrizacao/docs`, e a de produção em `adn.nfse.gov.br`). O manual diz que as mensagens usam **JSON** e que o documento é o **XML assinado** (XMLDSig, enveloped): o XML assinado vai **dentro** de um envelope JSON (o FAQ §17.1 cita o campo `eventoViaXmlGZipBase64` nos eventos; o nome do campo na emissão: [INCERTO]). Os Swaggers oficiais da Sefin retornam **403 sem certificado**, então detalhes de TLS não li.
- **Homologação existe e se chama produção restrita:** `adn.producaorestrita.nfse.gov.br` e `sefin.producaorestrita.nfse.gov.br/API/SefinNacional/docs/index` (lista "APIs - Prod. Restrita e Produção", atualizada em 20/08/2026). A procuração também funciona lá, e as mesmas regras de segurança valem nos testes (FAQ §17.2 e §17.7).
- **Certificado exigido (FAQ §17.1):** ICP-Brasil versão 3, **tipo A1 ou A3**, com CNPJ no OtherName (OID 2.16.76.1.3.3) e uso de chave de assinatura digital, não repúdio e autenticação de cliente. Sem certificado só se emite por usuário/senha ou gov.br **para pessoa física e MEI, manualmente, pela interface** (Web ou app); emissão automatizada por API exige certificado (§17.7).
- **Obrigatoriedade pela competência:** a partir de 01/11/2026, **ME/EPP optantes do Simples que prestam serviço sujeito à NFS-e devem emitir exclusivamente pelo Emissor Nacional (Web ou API)**, mesmo em município com emissor próprio, **pela competência** do serviço; competências anteriores seguem no sistema municipal (comunicado do portal e FAQ §20.1). A norma é a **Resolução CGSN nº 191, de 4/8/2026**, que tornou obrigatória a emissão pelo Emissor Nacional (Web ou API) para ME/EPP do Simples com efeitos a partir de 01/11/2026 e **revogou expressamente a nº 189/2026**, que previa 01/09/2026 ([notícia da Receita, 14/08/2026](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/agosto/simples-nacional-nfs-e-nacional-sera-obrigatoria-para-me-e-epp-a-partir-de-1o-de-novembro-de-2026)). A 189/2026 que aparece no FAQ v1.4 é de outro assunto (código 99.01.01, locação). **MEI:** o FAQ §5.7 diz que a emissão pelo Emissor Nacional é obrigatória "independentemente de o município ter aderido ao sistema próprio ou não"; a data de **01/09/2023** vem da **Resolução CGSN nº 169/2022**, com a obrigação adiada de 03/04/2023 para 01/09/2023 pela **Resolução CGSN nº 172/2023** ([notícia do Portal do Simples Nacional, 31/03/2023](https://www8.receita.fazenda.gov.br/simplesnacional/noticias/NoticiaCompleta.aspx?id=d1c7cb84-bb10-4d6d-8184-81265ec88f36)). A página do serviço diz que, para o MEI, a emissão é obrigatória nas operações com **pessoas jurídicas**; para pessoa física como tomadora, a nota é dispensada, **salvo se ela pedir** (regra do MEI, não conferi o texto da norma).
- **Reforma tributária (IBS/CBS):** Ato Conjunto RFB/CGIBS nº 7/2026 (DOU 13/11/2026), §1º: para o **Simples**, **01/01/2027** nas alíneas "d" a "h" do inciso III (serviços gerais residuais, bens imateriais, condomínio, locações) e **01/03/2027** nas demais hipóteses (plataformas digitais, TI/streaming, transporte coletivo). O prazo de 01/10/2026 **não antecipa o do Simples**. No leiaute atual (NT 004 + NT 007) o grupo IBS/CBS está "aberto" no ADN: **aceitar o XML sem o grupo não dispensa a obrigação fiscal** quando ela vigorar; se o grupo for informado, tem de vir completo, e os **dados do adquirente seguem o tipo da operação**. Como isso afeta cada cliente do BizManager: [INCERTO], é do contador.
- **Município:** a lista oficial `municipios-aderentes-20261110.xlsx` tem 5.571 entes: **5.545 com convênio ativo e 26 não ativos**; 3.495 marcados como "aderente ao Emissor Nacional". Pelo arquivo: **Novo Hamburgo/RS**: convênio ativo, aderente ao ambiente nacional e ao Emissor Nacional; **Sapucaia do Sul/RS**: convênio ativo e aderente ao ambiente nacional, **não** aderente ao Emissor Nacional (emissor próprio), mas ME/EPP do Simples entra na regra de 01/11/2026. Por API, a consulta de convênio é `GET /parametros_municipais/{codigoMunicipio}/convenio`.

### Procuração eletrônica: o ponto que muda a decisão (FAQ §§17.1, 17.7, 28.2)

- A **software house pode usar o próprio certificado** (A1 ou A3, e-CNPJ) tanto na **conexão mTLS** com a API quanto na **assinatura do XML**, desde que o cliente lhe tenha dado uma **procuração eletrônica específica da NFS-e, vigente**. O cliente continua sendo o **emitente** na nota (o grupo `<emit>` traz o CNPJ/CPF dele); o XML ainda não tem campo que indique emissão por procuração.
- A procuração é concedida pelo cliente no **Portal de Serviços da Receita Federal** ("Nova Autorização", serviço da NFS-e): informa o CPF/CNPJ do procurador, a **vigência** e assina eletronicamente. A gestão e o ajuste da vigência são feitos **na Receita, não no Emissor Nacional**.
- **Alcance:** cobre todos os eventos da nota (emissão, cancelamento, substituição, manifestação) e as consultas pelas APIs; com procuração de cada cliente, o **mesmo certificado emite por vários prestadores**, inclusive em **lote de até 50 notas** por envio.
- **Sem procuração**, o sistema rejeita com o erro **E0718** (o titular do certificado tem de ser o emitente). Vale também em produção restrita.
- **Revogação:** cancelar o acesso do app = o cliente **revoga ou deixa vencer a procuração** (na Receita). Isso **não é** revogar o certificado do cliente (na autoridade certificadora), que seria necessário se ele tivesse entregue o PFX. São coisas diferentes.
- **Não sei** (não está no que li): se o MEI pode outorgar sem certificado próprio (só com gov.br), qual nível de conta gov.br a outorga exige, e se o **credenciamento prévio no Painel do Contribuinte** é feito pelo emitente, pelo procurador ou pelos dois: [INCERTO]. Também [INCERTO] quais CNPJ e certificados a produção restrita aceita para testes; não presuma CNPJ fictício nem certificado de teste universal.

### O post do "comenta NOTA"

Sem link. A **autoria e a forma como o repositório guarda as credenciais são incertas.** O que o post descreve (API oficial, certificado A1, senha do certificado no cofre do computador, resumo antes de emitir, PDF com QR code e XML, Simples) bate melhor com `regisdias/nfse-cli` (A1, **senha do certificado** no Keychain, Claude Code, Codex e Antigravity, homologação, PDF com QR Code), mas esse repositório diz que **MEI não é atendido**, e o post diz "MEI ou ME/EPP". `pycodebr/nfseai` **não usa a API**: faz login no portal web com CNPJ e senha. Os repositórios são públicos e MIT; não precisa comentar nada para ver o código.

## Comparação dos repositórios (só README e árvore de arquivos; não rodei nem li o código a fundo)

Datas de criação: `saviski` em 04/2026, `useinvio` em 06/2026, `kursku` em 07/2026, `Giandonn` em 09/2026, `regisdias` em 10/2026, `gabrielbuzziv` e `pycodebr` em 11/2026.

| Repo | Licença / ★ / criado | Como fala com o governo | Homologação | Cancelar / substituir | PDF | Certificado e senha | Atende |
|---|---|---|---|---|---|---|---|
| **useinvio/nfse-sdk** (TS) | MIT · 3★ · 06/2026 | API Sefin: monta DPS, valida XSD, assina A1, mTLS | Sim (`ambiente: 'restrita'`) | Cancelar e cancelar por substituição | `baixarDanfse` | `.pfx` por caminho/variável; guia de cofres e vários emitentes | Biblioteca + CLI + MCP; ~28 arquivos de teste (nomes) |
| **gabrielbuzziv/emissor-nfse-nacional** (TS) | MIT · 268★ · 11/2026 | API Sefin com mTLS; um **container** assina e envia (o autor diz que os servidores do governo só pedem o certificado depois do handshake) | [INCERTO] | Cancela e substitui | PDF do governo, ou gerado do XML; links assinados | `.pfx` e senha como *secrets* do Worker (Cloudflare); notas no D1 | ME/EPP em produção (relato do autor); MEI "pelas regras, sem teste em produção" |
| **kursku/emissor-nfse** (TS) | MIT · 37★ · 07/2026 | API Sefin com A1 | Simulação por padrão; produção restrita parcial | [INCERTO] se automatiza | DANFSe local | `.p12/.pfx` em arquivo; `.env` | CLI, fila e painel; ~33 arquivos de teste; o README diz que o leiaute NT 009 vale em produção a partir de 01/12/2026 (não conferi no portal) |
| **regisdias/nfse-cli** (Python) | MIT · 2★ · 10/2026 | API Sefin com A1 | Sim (nota de teste em homologação como padrão) | **Não** cancela nem substitui (declarado) | Layout da NT 008 com QR Code | **Senha** do certificado no Keychain (Mac) ou variável; onde fica o arquivo `.pfx`: [INCERTO]; Lambda com Secrets Manager | ME/EPP; **MEI não** |
| **pycodebr/nfseai** (Python) | MIT · 13★ · 11/2026 | **Não é API**: sessão web do portal (CNPJ + senha do portal) | Não | Cancela | **Versão de impressão do portal**; não baixa a DANFSe oficial | `~/.nfseai/credentials.json` (CNPJ e senha), modo 600 | ME/EPP; MEI ❌ |
| **Giandonn/nfse-mei** (JS) | MIT · **0★** · 09/2026 | **Não é API**: Chrome + Playwright no portal, CNPJ + senha | Teste sem emitir | — | Não gera (baixa do portal) | Senha no Keychain/DPAPI | Só MEI |
| **saviski/nfse-nacional-mcp** (Python) | **Sem licença identificada** · 5★ · 04/2026 | API com A1, MCP | [INCERTO] | [INCERTO] | Baixa do ADN | `secrets.json` em disco | Sem licença: não usar |
| **DANFSe Service da Receita** ([[calculadora-rtc-receita]]) | MIT · 482★ · 10/2026 · oficial (Portaria Cotec 342/2026) | Não emite; gera o PDF | — | O PDF distingue nota válida, substituída e cancelada (`stc`) | **DANFSe em PDF a partir do XML da NFS-e** (Go, Docker ou WASM) | Não usa certificado | **Alternativa oficial, a testar depois de uma release que corrija as #3 e #11** (Simples com tributos de R$ 0,00 no PDF; leiaute da NT 009 de 01/12/2026 não suportado); layout/NT implementado: [INCERTO] |
| oibeta/emissor-nfse | — | 404 no `gh api` | — | — | — | — | — |

**PDF oficial.** Além do DANFSe Service, a Receita lista uma **API de DANFSE no ADN** (`adn.nfse.gov.br/danfse/docs`). Quem já fala com o ADN pode obter o PDF oficial sem hospedar gerador. O DANFSe Service é **alternativa oficial, a testar depois de uma release que corrija as #3 e #11** (Simples com tributos de R$ 0,00 no PDF; leiaute da NT 009 de 01/12/2026 não suportado); hoje não substitui os geradores de terceiros.

**Referências, não bases de produto.** `useinvio/nfse-sdk` serve como referência de **código** (protocolo completo: XSD, assinatura, mTLS, homologação, cancelamento, DANFSe, testes) e `gabrielbuzziv/emissor-nfse-nacional` como referência de **arquitetura**; ambos como referências declaradas por mim, não auditadas. Nenhuma é produto multiempresa pronto. As skills por **portal + senha** (`nfseai`, `nfse-mei`) são frágeis (dependem da tela) e não servem de base para SaaS.

## Encaixe no BizManager (lido só: `Terms.jsx` L169, a pesquisa de concorrentes, `CLAUDE.md`, ADR 0006, `Privacy`)

### Quem a NFS-e atende

- **Atende:** quem **presta serviço** (estética, assistência técnica, profissionais), ME/EPP do Simples ou MEI.
- **Não atende quem só vende produto.** A loja piloto de colchões precisaria de **NF-e/NFC-e** (ICMS, SEFAZ do estado), outro sistema. A pesquisa de concorrentes cita a falta de NFS-e como diferença, mas o BizManager também tem clientes de comércio: a NFS-e fecha só uma parte. Quanto da base é serviço puro: [INCERTO].
- **Serviço com material ou peça** não vira "duas notas" automaticamente. Depende de a venda ser separada e das exceções da LC 116 (art. 1º, §2º, e a lista de serviços); é questão do contador. Para MEI comércio, a obrigação de NF-e depende do destinatário: [INCERTO].

### Os dois caminhos: provedor × integração direta com procuração

| | **Provedor** (Asaas, Focus NFe, NFE.io, PlugNotas) | **Direta, com o certificado da Async + procuração do cliente** |
|---|---|---|
| Custódia do certificado | O provedor guarda o certificado ou as credenciais do portal do cliente (varia por provedor); a Async só chama a API. Como cada um protege: [INCERTO] | **A Async não guarda o PFX de cada cliente.** Guarda **um** certificado seu (A1 ou A3) |
| Concentração de risco | Em cada provedor | **Num único certificado da Async, que assina para todos os clientes com procuração**: se vazar, afeta todos. Pede segredo isolado (KMS/HSM), assinador separado do app, trilha de acesso |
| Revogar o acesso do app | Depende do provedor; se o cliente enviou o PFX, cortar o acesso real exige revogar o certificado dele na AC | O cliente **revoga ou deixa vencer a procuração** na Receita; **não precisa trocar o certificado dele** |
| Alcance do acesso delegado | O que o cliente entregou ao provedor (certificado = muito mais que NFS-e; credenciais do portal) | Procuração **específica da NFS-e**: emissão, cancelamento, substituição, manifestação e consultas |
| Custo | **Por nota ou mensalidade.** Asaas: R$ 0,49 por nota, sem mensalidade (valor padrão sujeito a contrato; confirma API e aceita certificado ou credenciais do portal). Focus: Solo R$ 94,90/mês (1 CNPJ/CPF, 100 documentos emitidos ou recebidos, R$ 0,11 por adicional) e Start R$ 119,90 (3 cadastros, 100 por cadastro). NFE.io: Base R$ 190/mês com 250 notas (o site descreve API e múltiplos CNPJs; não multiplicar por CNPJ). PlugNotas: preço não achei. Preços conferidos pelo Revisor em 2026-11-20; **subcontas e termos comerciais não validados** | **Serviço gratuito**, com credenciamento prévio; custo é o certificado da Async e a engenharia |
| Manutenção de leiaute (NT 009, IBS/CBS em 2027) | **Do provedor** | **Nossa**: acompanhar notas técnicas, rejeições e tabelas; a calculadora oficial (abaixo) ajuda |
| Esforço e prazo | Menor: uma API documentada | Maior: DPS, XSD, assinatura, mTLS, lote, rejeições E0xxx, DANFSe |
| Experiência do cliente | Cadastrar certificado/credenciais no provedor ou no BizManager | **Conceder a procuração** no portal da Receita (passos fora do app); MEI sem certificado: [INCERTO] |
| Responsabilidade e LGPD | Provedor como suboperador (nova linha na política) e contrato; transferência internacional se aplicável: [INCERTO] | A Async passa a **procuradora** do cliente, com papel e responsabilidade que o Jurídico precisa definir; dados do tomador e das notas passam por ela |
| Dependência | Preço, disponibilidade e prazos do provedor | Do governo (instabilidades da Sefin, mudanças de regra) |

### Recomendação final para o BizManager

1. **Agora: não integrar.** Medir demanda entre clientes de serviço (quantos pediriam, regime, município e se já têm certificado) e, até lá, oferecer só o que já existe: o Emissor Web serve sem integração e o BizManager já guarda o arquivo da nota.
2. **Se a demanda se confirmar:** construir atrás de **uma interface interna** (`emitirNfse(venda)`), para trocar de caminho sem reescrever.
   - **Piloto técnico direto em produção restrita, com dados sintéticos** (sem certificado nem procuração reais de cliente), para medir o esforço. Antes: confirmar com a Receita quais CNPJ e certificado a produção restrita aceita [INCERTO].
   - **Cotar provedor** (Asaas, Focus, NFE.io, PlugNotas) na mesma época, com contrato e termos de operador.
3. **Para o primeiro cliente real:** o **provedor** é o mais rápido e deixa o leiaute com ele; a **integração direta com procuração** tem a vantagem de não custodiar o PFX de ninguém, sem taxa por nota e com revogação limpa, mas concentra o risco no certificado da Async e exige trabalho de segurança e de manutenção. Minha leitura: a procuração torna a via direta **viável e preferível em risco de custódia**, mas o **provedor continua sendo o caminho de menor esforço** para um MVP; a decisão depende do volume e do Jurídico.
4. **Jurídico Async antes de tratar dados, certificados ou procurações reais**, e distinguir isso de **simulação com dados sintéticos**, que pode andar antes.

### Termos, Privacidade e LGPD (para o Jurídico Async; sem parecer)

- **Termos:** `Terms.jsx` L169 diz "Não emite nota fiscal e não envia informações ao fisco". Qualquer emissão obriga a reescrever essa seção (escopo só NFS-e, papel da Async como procuradora ou intermediária, responsabilidade pelos dados fiscais, cancelamento irreversível, indisponibilidade da Sefin, o BizManager não substitui contador). Bump das duas `LEGAL_VERSION`, como pede o `CLAUDE.md`.
- **Privacidade:** o BizManager é **operador** dos dados dos clientes do cliente; a NFS-e envia dados do tomador (CPF/CNPJ, endereço, e-mail) ao fisco e, se houver provedor, a mais um operador. Certificado, senha e **procuração** entram como categorias novas. Prazo de guarda do XML (obrigação fiscal) × retenção atual (`retention:purge`): [INCERTO].
- **LGPD:** controlador é o cliente; contrato de operador, medidas de segurança (art. 46) para o certificado, relato de incidente se vazar. **Passar pelo Jurídico Async antes de qualquer protótipo com dado real.**

## IBS/CBS e PDF com os componentes oficiais

A Receita publicou em 13/11/2026 o código de uma **calculadora de CBS/IBS/IS** e de um **gerador de DANFSe** (ver [[calculadora-rtc-receita]]; Portaria Cotec 342/2026). Para esta ficha:

- O **grupo IBS/CBS** do leiaute passa a ter **cálculo oficial** (regime regular e Simples), a **validar com o contador**; ele não assina, não abre mTLS e não emite nota. Era "[INCERTO], é do contador".
- O **PDF oficial**: **alternativa oficial, a testar depois de uma release que corrija as #3 e #11** do DANFSe Service (Go, Docker ou WASM): com a 1.0.0, o PDF de emitentes do Simples sai com tributos de R$ 0,00 e o leiaute da NT 009 (produção em 01/12/2026) não é suportado. A **API de DANFSE do ADN** é outra via oficial, que não depende desse serviço.
- **Limites do cálculo (seção 3 da ficha da calculadora):** o regime regular **não gera o XML da NFS-e** (calcula a base e valida o XML); o Simples exige `cClassTrib`, NCM ou NBS (exclusivos) e as **alíquotas efetivas** do contribuinte. O IS ainda tem alíquotas simuladas.
- O que **não** muda: a análise de custódia e procuração acima.

## Quando usar

- Emitir as **próprias** notas da Async ou do Murilo com skill local, em **produção restrita primeiro**.
- No BizManager, só depois de demanda medida e do Jurídico, pelo caminho decidido acima.

## Quando não usar

- Guardar PFX e senha de cada cliente quando a procuração resolve.
- Skills que fazem login no portal com CNPJ e senha (frágeis, guardam a senha do portal).
- Comentar no post para pegar o repositório: o código está público.
- Prometer "emissão de nota" no marketing antes de Termos e Jurídico.

## Como usar (se houver gatilho)

1. Medir a demanda (serviço × produto, regime, município, certificado).
2. Jurídico Async: papel de procurador/operador, Termos, Privacidade.
3. Piloto técnico em **produção restrita com dados sintéticos**, atrás de uma interface interna.
4. Decidir provedor × direta com o volume e o resultado do piloto; nunca certificado de cliente no banco do BizManager se houver procuração.
5. Integração direta: segredo isolado do certificado da Async, trilha de acesso, alerta de validade, revisão de segurança (Strix em staging).

## Riscos e custos

- **Certificado da Async** (via direta): ponto único de falha; vencimento anual; lote de até 50 notas; E0718 quando a procuração faltar ou vencer.
- **Procuração:** vigência definida pelo cliente, gestão na Receita; o XML não registra que foi por procuração; responsabilidade do procurador a definir pelo Jurídico.
- **Nota errada** é **irreversível** (só cancelamento ou substituição); códigos de serviço, alíquotas e município por cliente; o BizManager não substitui o contador.
- **Mudança de leiaute** (NT 009, IBS/CBS em 2027) exige manutenção contínua.
- **Maturidade dos repositórios:** de 2 semanas (`nfseai`, `gabrielbuzziv`) a 7 meses (`saviski`, abril); poucos testes públicos, sem auditoria.
- **Custo:** provedor por nota ou mensalidade; direta, o certificado e a engenharia.

## Ver também

- [[calculadora-rtc-receita]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- Portal NFS-e (gov.br/nfse): [home e comunicados](https://www.gov.br/nfse/pt-br), [obrigatoriedade para optantes do Simples](https://www.gov.br/nfse/pt-br/noticias/nfs-e-informa-diretrizes-sobre-a-obrigatoriedade-da-emissao-da-nfs-e-nacional-para-optantes-do-simples-nacional), [Ato Conjunto 7/2026](https://www.gov.br/nfse/pt-br/noticias/cgnfs-e-informa-ato-conjunto-rfb-cgibs-no-7-2026-atualiza-o-cronograma-de-obrigatoriedade-de-emissao-da-nfs-e-para-ibs-e-cbs), [orientações de leiaute IBS/CBS](https://www.gov.br/nfse/pt-br/noticias/nfs-e-nacional-confira-oas-rientacoes-sobre-leiaute-em-producao-regras-de-preenchimento-de-ibs-cbs-e-status-da-nota-tecnica-009), [APIs prod. restrita e produção](https://www.gov.br/nfse/pt-br/biblioteca/documentacao-tecnica/apis-prod-restrita-e-producao), [API de integração](https://www.gov.br/nfse/pt-br/municipios/produtos-disponiveis/api-de-integracao), [municípios aderentes de 10/11/2026](https://www.gov.br/nfse/pt-br/municipios/monitoramento-adesoes/municipios-aderentes-20261110.xlsx), [Manual de Contribuintes do Emissor Público (API) v1.2](https://www.gov.br/nfse/pt-br/biblioteca/documentacao-tecnica/documentacao-atual/manual-contribuintes-emissor-publico-api-sistema-nacional-nfs-e-v1-2-out2025.pdf) (lidos em 2026-11-20)
- [FAQ oficial NFS-e v1.4 de 18/11/2026](https://www.gov.br/nfse/pt-br/perguntas-frequentes/perguntas-frequentes-nfs-e-v1-4-20261118.pdf): §§5.7, 17.1, 17.2, 17.7, 20.1, 28.2 (lido em 2026-11-20) e [serviço no gov.br: Emitir Nota Fiscal de Serviço Eletrônica](https://www.gov.br/pt-br/servicos/emitir-nota-fiscal-de-servico-eletronica) (gratuidade e credenciamento)
- Repositórios (README e árvore de arquivos, `gh api`, 2026-11-20): [useinvio/nfse-sdk](https://github.com/useinvio/nfse-sdk), [gabrielbuzziv/emissor-nfse-nacional](https://github.com/gabrielbuzziv/emissor-nfse-nacional), [kursku/emissor-nfse](https://github.com/kursku/emissor-nfse), [regisdias/nfse-cli](https://github.com/regisdias/nfse-cli), [pycodebr/nfseai](https://github.com/pycodebr/nfseai), [Giandonn/nfse-mei](https://github.com/Giandonn/nfse-mei), [saviski/nfse-nacional-mcp](https://github.com/saviski/nfse-nacional-mcp); componentes oficiais em [[calculadora-rtc-receita]]
- Provedores: [Asaas, nota fiscal](https://www.asaas.com/nota-fiscal) e [docs](https://docs.asaas.com/docs/emitindo-notas-fiscais-de-servico), [Focus NFe, preços](https://focusnfe.com.br/preco), [NFE.io, preços](https://nfe.io/precos/emissao-nfse/); preços de Focus e NFE.io conferidos pelo Revisor em 2026-11-20
- BizManager (leitura): `src/pages/Legal/Terms.jsx`, `docs/negocio/pesquisa-planos-integrados-2026-10-22.md`, `CLAUDE.md`, `docs/adr/0006-cobranca-asaas.md`
