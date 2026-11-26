---
titulo: "Global Law (Lexifina) — legislação versionada em git, com o texto vigente em qualquer data, REST e MCP grátis"
resumo: "Repositório CC0 da Lexifina que junta, como submódulos, a legislação de cada país num histórico git (um commit por lei entrando em vigor). O corpus do Brasil cobre a Constituição, 323 códigos e leis federais com histórico e 15,4 mil leis com o texto atual, mas com lacunas declaradas e coleta pausada em 25/11/2026. Avaliar, com gatilho no ERP Dias do Canto."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/produto-e-atendimento, legaltech, legislacao, mcp, dias-do-canto]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: produto-e-atendimento
natureza: ferramenta
quando_usar: "Gatilho: o escritório do ERP Dias do Canto (ou outro cliente jurídico) pedir uma função de 'redação do artigo vigente na data do fato', histórico de alterações de um dispositivo ou 'qual lei deu esta redação', sempre com revisão de advogado. Aí testar com 10 a 20 dispositivos conhecidos (CLT, CC, CPC) comparando com a página compilada do Planalto."
quando_nao_usar: "Como parecer ou resposta jurídica sem advogado; para legislação estadual ou municipal, decretos e jurisprudência sem conferir a cobertura no manifest.json (vários estados estão fora); como fonte oficial (a fonte é o Planalto, lido por cópias do Internet Archive); mandando dado do processo para o MCP remoto da Lexifina."
pre_requisito: "Pedido real do cliente jurídico; a lista de normas que ele usa; decisão de usar clone local (git + Python) em vez do MCP remoto quando houver dado de cliente na pergunta."
---

# Global Law

> **Radar: ⏳ avaliar.** Ideia excelente e bem verificada (o corpus brasileiro relê cada versão do git contra a fonte, com 0 divergências), e o ERP Dias do Canto é de um escritório de advocacia. Mas não há pedido do cliente, a cobertura tem buracos declarados e a coleta do Brasil foi pausada. Entra quando houver a função para construir.

## O que é

`lexifina/global-law`, da Lexifina. Um repositório que reúne, como **submódulos git**, um repositório por corpo de lei (`lexifina/brazil-law`, `germany-law`…). Em cada um, um arquivo por artigo e **um commit por versão no dia em que entrou em vigor**, com o ato alterador como autor (`git blame` mostra que lei escreveu cada parágrafo). Ferramentas em Python (`tools/law.py log | blame | show <data> | diff`), API REST pública sem chave e conector MCP remoto grátis (`https://global-law.lexifina.com/mcp`); o clone também sobe um MCP local no Claude Code, Cursor ou Codex. Dados verificados via `gh api` em 2026-11-26:

- `lexifina/global-law`: criado em 2026-10-28; **2.313 estrelas, 215 forks**; push em 2026-11-26; sem releases. O GitHub mostra licença `NOASSERTION`, mas o `LICENSE.md` é **CC0 1.0** para a árvore, ferramentas, testes e docs; o texto das leis fica em cada submódulo, com termos próprios. Contribuidores: a API recusou listar (histórico grande demais) [INCERTO].
- `lexifina/brazil-law`: criado em 2026-10-28; 22 estrelas. O `LICENSE` diz que o texto vem do Planalto (Casa Civil), lido por cópias do Internet Archive, que atos oficiais não têm direito autoral no Brasil (Lei 9.610/1998, art. 8º, IV) e que as contribuições da Lexifina são CC0.
- **O que o corpus do Brasil contém hoje** (README): Constituição e 323 códigos e leis federais com histórico desde 1851; 15.400 leis federais só com o texto vigente; texto original do DOU de 32.072 normas; 29.928 atos do CMN, BC, CVM, Receita e ANATEL; parte de jurisprudência e de estados.
- **O que falta** (README, coleta pausada em 25/11/2026): 3.669 leis numeradas, os 165.359 decretos numerados, redações anteriores de 5.000 atos que só têm o texto atual; legislação de BA, GO, TO e RN (coletada, não verificada) e de RJ, SC, RS, ES, AP, MA, RR e MT (sites bloquearam); efeitos que não mudam palavra (interpretações do STF "Vide ADI").

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Legislação versionada em Git, pesquisa por data, comparação de redações | Sim | README |
| Corpus brasileiro separado | Sim: `lexifina/brazil-law`, lido em `brazil/national/acts/` | README do brazil-law |
| REST, ferramentas Python e MCP remoto `global-law.lexifina.com/mcp` | Sim (REST sem chave) | README |
| Projeto central CC0; cada corpus com condições próprias | Sim (`LICENSE.md`); o GitHub exibe `NOASSERTION` | `LICENSE.md`, `gh api` |
| "Não pressupor cobertura estadual, municipal ou jurisprudência" | Correto e mais forte: há estados inteiros fora e a coleta está pausada | README do brazil-law |
| Discussão no HN (item 50268380) | O README cita esse item como "#1 no Hacker News (28/10/26)" para a versão do US Code; não abri o HN | README |

## Quando usar

- Função dentro do **ERP Dias do Canto** (se o escritório pedir): dado um artigo e a data do fato, mostrar a redação vigente naquele dia e o ato que a deu, com link para o Planalto e aviso de que não é parecer.
- Pesquisa pontual sua sobre histórico de um dispositivo (ex.: art. 134 da CLT), sem dado de cliente, pelo site ou pelo MCP remoto.

## Quando não usar

- Para resposta jurídica automática.
- Para decreto, norma estadual ou municipal sem conferir o `manifest.json`.
- Com dado do processo do cliente indo para o MCP ou para a API remota: usar o clone local.

## Como usar

1. Com o gatilho: `git clone --depth 1 https://github.com/lexifina/global-law`, `python3 tools/countries.py add brazil/national/acts`, e `python3 tools/law.py show <data> <arquivo>`.
2. Conferir 10 a 20 dispositivos conhecidos contra a página compilada do Planalto, nas datas de alterações que o cliente conhece.
3. No ERP, mostrar sempre a fonte oficial e a data da cópia usada.

## Riscos e custos

- **Cobertura incompleta e coleta pausada:** pode parar de ser atualizado; uma lei nova pode não estar lá.
- **Fonte indireta:** cópias do Internet Archive das páginas do Planalto; o próprio `LICENSE` lembra que "este texto não substitui o publicado no Diário Oficial da União".
- **Sigilo:** escritório de advocacia; pergunta com dado de cliente não vai para serviço de terceiro.
- **Dependência:** uma organização pequena e nova; contribuidores não verificados.

## Ver também

- [[calculadora-rtc-receita]] · [[nfse-emissor-nacional]] · [[categoria-produto-e-atendimento]] · [[catalogo-do-radar]]

## Fontes

- [github.com/lexifina/global-law](https://github.com/lexifina/global-law): README, `LICENSE.md`, lista de arquivos (lidos em 2026-11-26)
- [github.com/lexifina/brazil-law](https://github.com/lexifina/brazil-law): README e `LICENSE` (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.5, tratado como dado
