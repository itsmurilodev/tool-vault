---
titulo: "pyannote.audio — separação de falantes no áudio"
resumo: "Avaliar para o catálogo de brutos com várias vozes. O Community-1 roda localmente após aceitar as condições e baixar os pesos com token."
tipo: referencia
dominio: radar
tags: [radar/marketing-e-conteudo]
status: ativo
atualizado: 2026-11-19
radar: avaliar
categoria: marketing-e-conteudo
natureza: ferramenta
quando_usar: "Quando identificar turnos de várias vozes reduzir trabalho no catálogo do Editor."
quando_nao_usar: "Fala solo, correção de palavras do Whisper, identificação nominal de pessoas ou aprovação de cobertura."
pre_requisito: "Clipes autorizados com falantes anotados. Community-1 requer conta Hugging Face, aceite e token no primeiro download."
---

# pyannote.audio

> **Radar: avaliar.** Reservar para catálogo com várias vozes. Os dois casos do vid09 investigam texto e tempo, que a diarização não corrige.

## O que é

Biblioteca Python da equipe pyannote que detecta quando cada voz fala. O pipeline local Community-1 produz intervalos com rótulos como `SPEAKER_00`, inclusive uma versão sem sobreposição para cruzar com a transcrição. O rótulo representa uma voz dentro da análise, sem atribuir um nome ou dizer quem aparece em quadro.

## Quando usar

- Conversas com várias vozes e revisão repetitiva por parte do Catalogador de Brutos. Guardar falante anônimo, início e fim por turno, com conferência manual.
- Em um piloto, medir trocas de falante e sobreposições em clipes anotados antes de conectar ao catálogo. Erros de contagem de vozes ou ruído precisam ficar visíveis.

## Quando não usar

- Para corrigir o “O” do 2B1E, a hora “11h84” ou as bordas no 3633. A biblioteca separa vozes. O texto e o relógio da palavra continuam com o transcritor e o alinhador.
- Para passar o item EF01. A regra compara a origem do áudio com a da imagem e exige revisão humana das coberturas.

## Como usar

1. Com autorização específica, aceitar as condições do Community-1 e baixar os pesos com token do Hugging Face. Só depois carregar o modelo do disco e analisar offline. O serviço hospedado Precision-2 é uma opção separada.
2. Cruzar os turnos com os tempos do catálogo e comparar com a anotação humana em fala solo, duas pessoas e fala sobreposta. Medir erro de atribuição e tempo de revisão.

## Riscos e custos

- Código MIT. Modelo Community-1 CC BY 4.0, compatível com uso comercial com atribuição, observadas as condições aplicáveis ao acesso e os direitos sobre o material.
- Download verificado pela árvore oficial: 26.646.242 bytes de embedding e 5.906.507 bytes de segmentação, **32,55 MB de pesos**, além de configuração e dependências Python, PyTorch e FFmpeg/TorchCodec. O tamanho dos pesos não representa a instalação toda.
- No Apple M4 com 16 GB, o caminho esperado para clipes curtos é CPU. Não medi velocidade nem pico de memória do pipeline. O teste parou antes dos pesos porque o acesso inicial exige conta, aceite e token. Nenhum token solicitado e nenhum áudio enviado para serviço.

## Ver também

- [[whisperx]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- [Repositório, licença e requisitos do pyannote.audio](https://github.com/pyannote/pyannote-audio) · 2026-11-19
- [Community-1, acesso, licença e operação offline](https://huggingface.co/pyannote/speaker-diarization-community-1) · 2026-11-19
- [Metadados oficiais dos arquivos do Community-1](https://huggingface.co/api/models/pyannote/speaker-diarization-community-1/tree/main?recursive=true) · 2026-11-19
