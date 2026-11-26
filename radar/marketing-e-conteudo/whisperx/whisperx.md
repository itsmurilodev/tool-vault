---
titulo: "WhisperX — alinhamento de palavras no áudio"
resumo: "Testar como segunda medição de bordas em português. No vid09, alinhou a repetição fornecida e também uma hora inserida no texto."
tipo: referencia
dominio: radar
tags: [radar/marketing-e-conteudo]
status: ativo
atualizado: 2026-11-26
radar: testar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Para conferir segundos contestados quando a transcrição local e a checagem de bordas discordarem."
quando_nao_usar: "Para apagar palavras automaticamente, confirmar texto pelo score, aprovar um corte ou corrigir cobertura EF01."
pre_requisito: "WAV coerente com o relógio do bruto, texto candidato e revisão de áudio e imagem."
---

# WhisperX

> **Radar: testar.** Usar o alinhador em trechos contestados. O teste do vid09 mudou os tempos, mas o alinhamento forçado aceitou texto suspeito nos dois casos.

## O que é

Projeto de Max Bain e colaboradores, disponível desde 2022. A etapa testada recebe texto e áudio e procura o ponto mais provável para cada palavra por meio de um modelo acústico em português. O WhisperX completo também tem reconhecimento de fala via faster-whisper. No teste foi reutilizado o Whisper do Editor para isolar o efeito do alinhador.

## Quando usar

- Em um recorte de poucos segundos quando o validador acusar palavra cortada, o Whisper colar palavras no mesmo frame ou uma transcrição do clipe divergir da transcrição inteira.
- Conservar o texto original, a alternativa revisada, os tempos absolutos do bruto e a evidência do VAD. O score serve para localizar casos para revisão. A escolha editorial ainda precisa de audição e imagem.

## Quando não usar

- Para eliminar sozinho uma palavra inventada ou atestar que um horário foi falado. O algoritmo pode atribuir tempo e score a uma palavra do texto que foi instruído a alinhar.
- Para compensar um atraso na origem do WAV ou validar EF01. A correção de ingestão preserva o relógio do bruto e o EF01 compara as origens do áudio e da imagem na EDL.

## Como usar

### Teste real no Editor em 19/11/2026

Apple M4, 16 GB, macOS 27.2.1, Python 3.12, WhisperX 3.8.6, PyTorch 2.8.0, CPU com quatro threads. Peguei apenas 76–81 s do 2B1E e 0–5 s do 3633 em WAV mono 16 kHz com o filtro de ingestão `aresample=16000:async=1:first_pts=0`. Comparei o `whisper-cli` já instalado (large-v3-turbo q5, DTW e palavra a palavra) no recorte e o JSON da ingestão de cada clipe. No WhisperX carreguei os pesos portugueses do disco e chamei `align` com as hipóteses de texto e `interpolate_method="ignore"`. Os tempos abaixo são no bruto.

| Caso | Whisper atual | WhisperX no mesmo áudio | Consequência |
|---|---|---|---|
| 2B1E, “O” depois de “site” | No JSON inteiro, “O” 80,260–80,940 s e “site” seguinte com duração zero em 80,940 s. O recorte isolado não repetiu “O site” e deixou o “site” final em 79,950–80,940 s. | Ao fornecer a repetição, o “O” permaneceu em **79,929–79,969 s** (score 0,497) e o “site” em **80,009–80,309 s** (0,949). Ao tirar a repetição do texto, o “o” e o “site” legítimos ocuparam exatamente os mesmos pontos. O VAD marcou fala até 80,610 s. | O alinhador redistribui o texto e pode encaixar o fantasma no áudio da palavra legítima. A retranscrição isolada e a revisão da borda são necessárias. O vídeo do bruto acaba por volta de 80,147 s, então a decisão de imagem no fim precisa de conferência própria. |
| 3633, “11h34” | O JSON inteiro produziu “11h84”. No recorte saiu “11h 84”. A hora **11:34:50** vem do inventário, campo `criado_em`. | Fornecer “11h34” produziu **0,743–1,124 s**, score **0,711**. Fornecer “11h 84” ocupou a mesma região. | Usar os metadados para a hora na tela. Os scores não confirmam os dígitos nem se a hora foi falada. |
| 3633, “comer” | **2,270–2,460 s** no clipe inteiro e **2,680–3,000 s** no recorte. | **2,249–3,173 s**, score 0,952, tanto com a hora fornecida quanto sem ela. O VAD marcou pausa entre **2,690 e 2,980 s**. | O intervalo do alinhador atravessou a pausa do VAD, então ficou inconclusivo para cortar sozinho. |

As diferenças de texto e tempo foram medidas. A posição exata dos fonemas e o texto final não foram rotulados por audição humana neste ensaio.

### Piloto no fluxo

Usar primeiro o Whisper atual no clipe inteiro e em um recorte com contexto do problema. Conferir intervalos com VAD, tomar a hora de gravação do inventário, e usar o WhisperX só se continuar a dúvida de borda. Levar divergência ao Validador como tempo candidato junto com o clipe de revisão. Registrar erro de borda e retrabalho em mais casos anotados antes de qualquer mudança automática no validador.

## Riscos e custos

- Código WhisperX BSD 2-Clause e pesos do modelo português Apache 2.0, compatíveis com uso comercial observadas as atribuições e avisos.
- Neste piloto o peso PyTorch público baixado tinha **1.262.122.456 bytes**. A resolução para os dois venvs tinha um teto estimado de **303,85 MB de wheels** pela metadata do PyPI. Total da ordem de **1,57 GB de download**, sem conta nem token. Foi baixado só o peso necessário, não os formatos duplicados do repositório do modelo.
- Seis alinhamentos de 5 s em **0,88–1,82 s** cada após carga em **0,55 s**. Pico do processo **1.883 MiB**. O venv de WhisperX ocupou cerca de 1,0 GiB, sem o modelo e o cache. Verificado neste Mac para recortes. Transcrição integral pelo faster-whisper, diarização por pyannote e ocupação em lotes longos ficaram fora do ensaio. Nada de instalação global e nenhum áudio enviado.

## Cruzamento com a pesquisa de 2026-11-26

Os relatórios `relatorio_edicao_video_ia`, `Relatorio_HyperFrames_Agentes_IA` e `Pesquisa_Tecnica_Video_as_Code` citam o WhisperX como complemento do Whisper ("alinhamento e diarização; mais configuração", prioridade Alta, ação "Testar"; "utilizar WhisperX se a precisão temporal das legendas justificar a complexidade").

- **Confere:** repositório `m-bain/whisperX`, BSD-2-Clause; usa faster-whisper para transcrever e alinhamento wav2vec2; diarização via pyannote. Dados via `gh api` em 2026-11-26: 25,7 mil estrelas, ~120 contribuidores, push em 2026-11-21, última release ainda **v3.8.6 (2026-05-25)**, a mesma testada aqui.
- **Coerente com esta ficha:** "testar" e "só se a precisão temporal justificar" é o que o ensaio do vid09 já fez. A pesquisa não sabia do teste nem da armadilha medida (o alinhador encaixa palavra inventada).
- **Não muda o anel.** Continua **testar** como segunda medição de borda; a transcrição segue no [[whisper-cpp]]. Para segunda opinião de **texto**, a nova ficha [[parakeet]] (via `parakeet-cli`, já instalado) é mais barata que o WhisperX completo com faster-whisper. Ver [[transcricao-local-comparativo]].

## Ver também

- [[pyannote-audio]] · [[pyscenedetect]] · [[whisper-cpp]] · [[parakeet]] · [[transcricao-local-comparativo]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [m-bain/whisperX, documentação e licença](https://github.com/m-bain/whisperX) · 2026-11-19
- [Implementação do alinhador na versão testada](https://github.com/m-bain/whisperX/blob/v3.8.6/whisperx/alignment.py) · 2026-11-19
- [Modelo português, licença e arquivos](https://huggingface.co/jonatasgrosman/wav2vec2-large-xlsr-53-portuguese/tree/main) · 2026-11-19
- [Distribuição e requisitos do WhisperX 3.8.6](https://pypi.org/project/whisperx/3.8.6/) · 2026-11-19
