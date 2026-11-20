---
titulo: "UniFace — biblioteca Python de análise facial (detecção, reconhecimento, anti-spoofing, anonimização)"
resumo: "Biblioteca Python MIT (yakhyo/uniface) que junta 15 tarefas de rosto sobre onnxruntime. O código é MIT, mas vários pesos são só não comerciais, e reconhecer pessoas pode envolver dado biométrico (sensível pela LGPD), conforme o uso. Serve, talvez, para o 05-Editor só como localizador de rosto (blur, reframe, contagem); não serve como login ou ponto por rosto nos SaaS. Avaliar."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, python, biometria, lgpd]
status: ativo
atualizado: 2026-11-20
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Gatilho no 05-Editor: automatizar a localização de rostos (quantos aparecem, onde, em que cena), borrar rosto de terceiros antes de publicar ou enquadrar rosto no reframe 9:16, usando só o detector (`FaceAnalyzer(recognizer=None)`), sem reconhecedor nem embedding, e só com pesos revistos pelo Me. Cofre. Reconhecer quem é a pessoa fica fora até decisão por uso com o Jurídico Async."
quando_nao_usar: "Login, ponto ou segurança por rosto em BizManager, ERP Dias do Canto, Encaixe e AsyncHub; qualquer coisa com pesos InsightFace (SCRFD, ArcFace, AgeGender, 2d106det), EdgeFace ou Emotion em produto pago; estimar raça, emoção ou idade de terceiros; usar liveness como fator de autenticação (não achei validação independente do modelo do UniFace)."
pre_requisito: "Python >=3.11 e <3.15 (exigência do pacote 4.3.0 do PyPI) com onnxruntime (CPU ou CUDA) num script local; lista de modelos permitidos aprovada pelo Me. Cofre (licença de peso); decisão por uso com o Jurídico Async antes de qualquer reconhecimento de pessoas."
---

# UniFace

> **Radar: ⏳ avaliar.** Biblioteca séria e bem documentada, mas o valor para a Async está num único gatilho (automatizar o catálogo e o blur no 05-Editor), e o resto do pacote é armadilha de licença e de LGPD.

## O que é

`yakhyo/uniface` ("A Unified Face Analysis Library for Python"), do usuário `yakhyo` no GitHub, MIT, site `yakhyo.github.io/uniface`. **Correspondência provável** com o print ("UNIFACE gratuito, código aberto, GitHub"): o print não trazia link. Os outros "UniFace" foram descartados: `xc-csc101/UniFace` (58★, parado desde 2023), `CVI-SZU/UniFace` (46★, parado desde 2023) e a linguagem Uniface da Rocket Software (o README do UniFace diz que não tem afiliação).

Verificado via `gh api`, PyPI e docs em 2026-11-20: criado em 2024-11-14, ~2,3 mil estrelas, 318 forks, 5 contribuidores, **1 issue e 2 PRs abertos**, push em 2026-11-14, última release v4.3.0 (2026-11-10). **PyPI 4.3.0:** exige Python >=3.11,<3.15 e, conferindo o wheel, **não contém AuraFace nem HyperFace** (só AdaFace, ArcFace, EdgeFace, MobileFace, SphereFace entre os reconhecedores). Tudo o que esta ficha cita de AuraFace, HyperFace e dos benchmarks vem da documentação da branch `main` e **pode não estar no pacote instalável**. Instala por `pip install "uniface[cpu]"` (ou `[gpu]` com CUDA); roda em CPU, Apple Silicon e CUDA via onnxruntime.

**15 tarefas (README da `main`):** detecção (RetinaFace, SCRFD, CenterFace, YOLOv5/8-Face, BlazeFace), reconhecimento (AdaFace, ArcFace, AuraFace*, EdgeFace, HyperFace*, MobileFace, SphereFace), rastreio (BYTETracker, IDs entre quadros), landmarks e face mesh, parsing e segmentação, matting de retrato, olhar, pose de cabeça, idade/sexo/raça, emoção, estados (óculos, máscara), qualidade de rosto, anti-spoofing (MiniFASNet), anonimização (5 tipos de blur) e busca vetorial (FAISS). *AuraFace e HyperFace não estão no pacote 4.3.0 do PyPI.

**Roda só em servidor ou máquina local, em Python.** Não encontrei suporte a navegador (WASM/JS) nas docs: [INCERTO] por ausência, não por confirmação. Os pesos baixam na primeira execução do GitHub Releases, com espelho em `huggingface.co/yakhyo/uniface-weights`. Dá para pré-baixar (`download_models`) e usar `UNIFACE_CACHE_DIR`.

## Licença dos pesos (decide o uso em produto pago)

O código é MIT, mas a própria doc (`docs/license-attribution.md`) avisa que **os pesos têm licenças próprias e vários proíbem uso comercial**.

| Modelo | Peso | Pode em produto pago? |
|---|---|---|
| SCRFD, ArcFace (`w600k_r50`/buffalo_l), AgeGender, Landmark106 (InsightFace) | Não comercial (dados de treino só para pesquisa; licença comercial por `recognition-oss-pack@insightface.ai`) | **Não** |
| EdgeFace | BSD-3 no GitHub, **CC BY-NC-SA 4.0 no Hugging Face** (conflito) | **Tratar como não** |
| Emotion (DDAMFN, treinado em AffectNet) | **Sem licença declarada** | **Não** |
| YOLOv5-Face, YOLOv8-Face | Código GPL-3.0; pesos "Follows source" (sem termo separado para o peso) | Só com cuidado (copyleft no código; peso sem licença explícita) |
| XSeg | Código e pesos GPL-3.0 | Só com cuidado (copyleft) |
| FairFace (idade, sexo, raça) | CC BY 4.0 | Sim tecnicamente, mas é dado sensível |
| AdaFace (MIT), AuraFace* (Apache-2.0, treinado em dataset comercial para permitir uso comercial), HyperFace* (MIT), MiniFASNet (Apache-2.0), BlazeFace/Face Mesh (Apache-2.0), RetinaFace RESNET50* (Apache-2.0 só na doc da `main`, pesos do HivisionIDPhotos; na doc da v4.3.0 o RetinaFace inteiro está como "Follows source"), MODNet/PP-Matting (Apache-2.0), eDifFIQA (MIT), FaceAttribNet (BSD-3) | **Licença do peso declarada na tabela** (*não estão no PyPI 4.3.0) | Candidatos a permitidos; conferir cada peso e a proveniência de treino |
| **RetinaFace MNET_V2 (o detector padrão)**, CenterFace, BiSeNet, MobileFace, SphereFace, PIPNet, MobileGaze, HeadPose | **"Follows source"**: a doc só atribui o repositório do mantenedor (MIT no repositório de código, conferido por mim em `yakhyo/retinaface-pytorch`, `Star-Clouds/CenterFace` e `yakhyo/face-parsing`) e diz que **não identificou termo separado para o peso** | **Não é licença explícita do peso nem liberação para produto.** Confirmar com o autor antes de qualquer uso, interno ou em produto |

**Pegadinhas verificadas no código/docs:**
- O `FaceAnalyzer()` sem argumentos usa **RetinaFace MNET_V2 + EdgeFace XXS** (`uniface/analyzer.py`, tag v4.3.0, L57-L82: `recognizer=_UNSET` carrega `EdgeFace(XXS)`), e o "primeiro script" do README acrescenta o FairFace (idade, sexo, raça). Ou seja, o exemplo do README já gera embedding com um reconhecedor de licença conflitante e infere atributos sensíveis. **Para blur, reframe ou contagem, usar só o detector ou `FaceAnalyzer(recognizer=None)`**: assim nenhum reconhecedor é carregado e nenhum embedding é gerado. Se um dia houver reconhecimento, escolher o modelo explicitamente (AdaFace, que está no PyPI; AuraFace só na `main`).
- Proveniência dos dados de treino: a doc avisa que muitos modelos foram treinados em conjuntos só para pesquisa (WebFace260M para AdaFace/EdgeFace, WIDER FACE nos detectores, MS-Celeb-1M) e que a página não julga se isso alcança quem usa os pesos. Risco residual de verdade para produto pago; pedir parecer se um dia for produto.

## Precisão e desempenho

- **Reconhecimento (números da documentação da `main`, de 2026-11-20; do autor/upstream, sem teste meu; AuraFace não está no pacote 4.3.0 do PyPI):** AuraFace R100 LFW 99,65%, CFP-FP 95,19%, AgeDB-30 96,10%, CPLFW 90,93%; MobileFace MNET_V2 LFW 99,55%, CPLFW 86,89%. LFW é fácil; CPLFW (pose) e idade derrubam bastante. A doc manda **calibrar o limiar com dados seus**: no AuraFace, em 1.000 pares LFW, 0,3 deu 99,0% e 0,4 deu 97,2% (o padrão da busca é 0,4). Já o par genuíno com 26 anos de diferença que pontua 0,583 (abaixo do "alta confiança" de 0,6) é do **AdaFace** IR-101 em retratos de arquivo.
- **Detecção:** RetinaFace MNET_V2 WIDER FACE 91,7/91,0/86,6% (fácil/médio/difícil), segundo a doc.
- **Anti-spoofing (MiniFASNet, 1,7 MB):** estima **vivacidade** (se a câmera viu um rosto real ou uma foto/tela); **não comprova identidade sozinho**. A doc lista foto impressa, tela e vídeo como detectados e **máscara 3D como "limitado"**, e diz: "sempre combine com outros métodos de verificação para alta segurança". Taxas de erro: o upstream (`minivision-ai/Silent-Face-Anti-Spoofing`) publica **FPR 1e-5 e TPR 97,8% para o modelo do APK Android** (entrada 80×80, 20 ms); isso **não equivale a FAR/FRR validados para o ONNX do UniFace**. Na doc do UniFace não achei taxa de erro nem avaliação independente: [INCERTO] além disso.
- **Desempenho em CPU:** a doc manda "medir no seu hardware" (`tools/detect.py`) e não publica FPS/latência. Medido no teste abaixo (M4, máquina carregada): MNET_V2 217 ms/quadro em CPU (CoreML 486 ms), R50 951 ms, BlazeFace 7 ms.

## Uso real (teste no 05-Editor, 2026-11-20)

Teste do Engenheiro do 05-Editor, conferido pelo Diretor Edição na folha de quadros. Evidência: `/Users/murilo/Orquestra/Agents/agent-0cebccb2-8adc-49a7-ba77-3f60b328ba20/teste_uniface_2026-11-20/` (`relatorio.md`, `folha.jpg`, `res2.json`).

- **O que:** só detectores, sem reconhecedor, numa cópia do plano 12 da v7 do vid09 (cena num salão com clientes, vídeo já publicado, nada escrito nele): 32 quadros a 2 fps, em venv descartável apagado depois. Download: 116 MB de pesos + ~300 MB de pacotes.
- **Resultado:** RetinaFace (MNET_V2 e R50) marcou os rostos do salão entre 47,35 e 48,85 s (um homem de frente, uma criança e 3 a 5 clientes), **batendo com a marcação humana do Validador**. Perdeu rostos de perfil e um quadro borrado. Sem falso positivo claro (1 duvidoso a 0,53). O R50 também marcou a acompanhante autorizada no fim do plano: o detector **não separa terceiro de pessoa autorizada**, e isso continua humano. BlazeFace: 0 rostos (só curto alcance, não serve para cena aberta).
- **Veredito do Diretor Edição:** continuar testando. Bom para avisar "há rostos aqui", não para decidir quem é terceiro.
- **Proposta de fluxo (depende do Murilo):** o Catalogador roda o MNET_V2 a 2 fps (~4 s por clipe de 15 s) e grava `rostos: [{t_ini, t_fim, max_rostos, conf_max}]`; um humano marca quem é terceiro; o Validador confere só esses trechos. Antes, mais 3 a 4 clipes com a máquina livre (salão cheio, rua, rosto de perfil).
- **Licença:** os pesos do RetinaFace seguem sem termo próprio ("Follows source", repositório MIT); a pendência de confirmar com o autor antes de adotar continua.

## Quando usar

- **05-Editor, Catalogador de Brutos:** localizar rostos (quantos, onde, em que cena) e enquadrar o rosto no reframe 9:16, com RetinaFace e, se precisar de um ID temporário dentro do vídeo, BYTETracker. **Detecção e BYTETracker só localizam rostos e dão IDs temporários dentro do clipe; não dizem quem é a pessoa** (`docs/modules/tracking.md`: IDs por associação de caixas, sem identidade). "Quem fala" e "quem aparece" por nome não saem daqui.
- **Blur de terceiros** antes de publicar: o Editor **já borra por máscaras com FFmpeg** (`Editor/scripts/preparar_trechos.py:49`, `gblur` por região). O ganho a medir é **automatizar a localização e a cobertura** (achar todos os rostos de terceiros em todos os quadros), não o blur em si. Usar só o detector. Correção do Diretor Edição (2026-11-20): as máscaras de `preparar_trechos.py` servem hoje a telas; para rostos, a regra aprovada é desfoque só no gancho e decisão caso a caso do Murilo, então o ganho é **detectar e avisar** (Catalogador marca "rostos de terceiros: N, quadros X–Y"; o Validador confere), não gerar máscara. Reframe 9:16 não se aplica: os brutos já são verticais.
- Alternativa mais leve já na casa a conferir antes: o que o Catalogador usa hoje [INCERTO, não li o fluxo] e o BlazeFace/MediaPipe (Apache-2.0) direto.

## Quando não usar

- Como **fator de login ou de ponto**: ver tabela de projetos abaixo.
- Em qualquer produto pago com SCRFD, ArcFace (buffalo_l), AgeGender, 2d106det, EdgeFace ou Emotion.
- Para inferir raça, emoção, idade ou sexo de pessoas: dado sensível (raça/origem racial) e pouca utilidade para a Async.

## Encaixe por projeto

| Projeto | Uso | Veredito | Motivo |
|---|---|---|---|
| **05-Editor** (vídeos do Murilo) | Localizar rostos no Catalogador; gerar máscaras de blur de terceiros; enquadramento 9:16 | **Talvez** | Dor possível (localização e cobertura) e roda local, sem rede. Só o detector, sem reconhecedor (`recognizer=None`), e com pesos revistos. O Editor já borra com FFmpeg; o ganho a medir é achar os rostos. Reconhecer quem é a pessoa fica fora até decisão por uso com o Jurídico Async. |
| **BizManager** (Express/Prisma/PostgreSQL/React) | Login ou ponto por rosto | **Não serve** | Liveness do UniFace não é fator de autenticação validado, biblioteca Python fora do stack (exigiria um serviço extra), e templates biométricos de funcionários de várias empresas-clientes seriam um tratamento de risco; o papel da Async (operadora ou controladora) depende do caso e é questão do Jurídico. Ponto eletrônico tem regras próprias do Ministério do Trabalho [INCERTO, não verifiquei a norma]. Melhor: senha forte + 2FA/passkey. |
| **ERP Dias do Canto** (Laravel + React, escritório jurídico) | Segurança e acesso | **Não serve** | Mesmo problema, e o cliente é advocacia (sigilo). Biometria facial de advogados e clientes aumenta o risco sem ganho. Passkeys/2FA resolvem. |
| **Encaixe** (Next.js + Supabase) | Reconhecer cliente no agendamento | **Não serve** | Sem dor (agendamento por link). Reconhecer o cliente final exigiria gerar e comparar embeddings, o que pode ser tratamento de dado biométrico, sem benefício de negócio. |
| **AsyncHub CRM** (Next.js/TypeScript) | Reconhecer lead/cliente pela foto | **Não serve** | Uma foto comum, por si só, não estabelece biometria; reconhecer a pessoa por ela, sim, pode estabelecer, e não há necessidade de negócio para isso. |
| **Site institucional** (Next.js) | Qualquer | **Não serve** | Estático; nenhum uso. |

**Segurança em geral (franqueza):** uma biblioteca Python de anti-spoofing **não deve ser fator de autenticação** de um SaaS pequeno. O MiniFASNet é um classificador leve de 1,7 MB que **estima vivacidade, não identidade**; a doc diz que máscara 3D é "limitado" e que o desempenho varia com a luz. As únicas taxas que localizei (FPR 1e-5, TPR 97,8%) são do APK Android do upstream, não do ONNX do UniFace, e não achei avaliação independente nem certificação. Quem precisa de identidade forte contrata provedor de verificação de identidade (liveness com contrato e responsabilidade) ou usa passkeys/WebAuthn, em que a biometria (quando usada) é verificada no próprio dispositivo e o SaaS não recebe nem guarda o molde facial (WebAuthn §14.3). Já reconhecer rosto no servidor com o UniFace levaria a Async a guardar embeddings e a aceitar o risco de falso aceito.

## LGPD (aponte, não é parecer)

- **Enquadramento (sem parecer):** a LGPD define dado pessoal e dado pessoal sensível (art. 5º, I e II, que inclui "dado genético ou biométrico, quando vinculado a uma pessoa natural"), trata do tratamento de sensíveis no art. 11, do relatório de impacto (art. 5º, XVII, e art. 38) e dos papéis de controlador e operador (art. 5º, VI e VII). Se um uso é tratamento de dado biométrico, qual base legal serve, se cabe RIPD e quem é controlador ou operador **dependem do vínculo com pessoa natural, da finalidade, do papel efetivo e das circunstâncias**. Uma foto ou um rosto detectado, por si só, não estabelece uso biométrico.
- **O que muda com o uso (tecnicamente):** detectar e borrar não gera identificador biométrico; **gerar embedding e comparar** (reconhecimento, busca FAISS) o gera; atributos como raça (FairFace) são sensíveis por natureza. Rastreio com ID só dentro de um clipe, sem identidade, é caso intermediário.
- **Por uso:** a decisão é **por uso, com o Jurídico Async**, não por regra desta ficha. 05-Editor só localizando e borrando: perguntar ao Jurídico se há algo a registrar; reconhecer pessoas: **não fazer sem essa decisão**. BizManager, ERP, Encaixe, AsyncHub e site: não há uso previsto; qualquer proposta de reconhecimento ou autenticação por rosto **vai ao Jurídico Async antes de protótipo**, com os papéis a definir por ele.
- **Quem guarda:** embeddings e rostos nos servidores da Async seriam responsabilidade dela (segurança, retenção, vazamento). Não achei na doc política de retenção; é por conta de quem implanta.

## Como usar

1. Não instalar agora. Se o gatilho (Catalogador/blur) se confirmar, testar numa cópia do 05-Editor, em ambiente virtual isolado, com versão fixa.
2. Para blur, reframe e contagem: só o detector ou `FaceAnalyzer(recognizer=None)` (nenhum reconhecedor carregado, nenhum embedding). Escolher os modelos explicitamente, da lista revista; nunca usar `FaceAnalyzer()` sem argumentos.
3. Pré-baixar os pesos e rodar com os pesos em cache local; conferir o que a primeira execução baixa.
4. Medir tempo por clipe em CPU e a taxa de falha numa amostra dos vídeos do Murilo antes de confiar.
5. Não gerar nem guardar embeddings; se algum dia houver reconhecimento aprovado, decidir retenção com o Jurídico.

## Riscos e custos

- **Licença de peso:** a de maior risco. Código MIT não é peso MIT.
- **LGPD:** reconhecimento pode envolver dado biométrico (sensível); ver seção. Detecção para blur é de risco menor, sem decisão automática da minha parte.
- **Maturidade:** 2 anos, 5 contribuidores, dono único; ativo, mas a doc mostra pesos de terceiros e proveniência de treino incerta.
- **Desempenho:** sem número de CPU na fonte.
- **Viés:** modelos de reconhecimento têm precisão diferente por grupo; a doc só traz médias. [INCERTO] para o público brasileiro.
- **Stack:** Python; BizManager (Node) e Dias do Canto (PHP) precisariam de um microsserviço.

## Ver também

- [[categoria-marketing-e-conteudo]] · [[pyscenedetect]] · [[whisperx]] · [[pyannote-audio]] · [[catalogo-do-radar]]

## Fontes

- [github.com/yakhyo/uniface](https://github.com/yakhyo/uniface): README, `LICENSE`, `pyproject.toml`, `uniface/analyzer.py` (lidos em 2026-11-20)
- [docs: license-attribution](https://yakhyo.github.io/uniface/license-attribution/), `docs/models.md`, `docs/modules/recognition.md`, `docs/modules/spoofing.md`, `docs/concepts/model-cache-offline.md` (lidos no repo em 2026-11-20)
- [pypi.org/project/uniface/4.3.0](https://pypi.org/project/uniface/4.3.0/): metadados (`requires_python >=3.11,<3.15`) e conteúdo do wheel (`uniface/constants.py`), 2026-11-20
- `uniface/analyzer.py` na tag v4.3.0 e `docs/modules/tracking.md`; [minivision-ai/Silent-Face-Anti-Spoofing](https://github.com/minivision-ai/Silent-Face-Anti-Spoofing) (README, tabela do APK); `Editor/scripts/preparar_trechos.py` (leitura), 2026-11-20
- [Lei 13.709/2018 (LGPD)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm): arts. 5º, 11 e 38 citados a partir do parecer do Revisor; não reli o texto na íntegra
