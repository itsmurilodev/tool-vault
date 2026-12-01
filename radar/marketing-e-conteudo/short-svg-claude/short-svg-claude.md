---
titulo: "Short em SVG no Claude (guia VibeHub / Fabiano) — desenho vetorial HTML vira MP4 vertical"
resumo: "Método de terceiro: o Claude escreve um short.html em SVG que o navegador toca em 1080×1920; a captura de tela e o ffmpeg (ou o HyperFrames) viram o MP4. Avaliar. Não copiar os prompts na íntegra; a fonte é fechada por formulário."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/marketing-e-conteudo, video, pratica, claude]
status: ativo
atualizado: 2026-12-01
radar: avaliar
categoria: marketing-e-conteudo
natureza: pratica
quando_usar: "Quando houver uma história com fatos conferidos em fonte e a necessidade de um Short ou Reels em desenho vetorial chapado, com texto, cor e tempo exatos, sem gerador de imagem ou de vídeo."
quando_nao_usar: "História da marca com número, caso ou depoimento que ninguém confirmou; como segundo motor de render ao lado do Remotion (o passo que usa HyperFrames); copiar os prompts para skill global; publicar Reels da MDZTech enquanto isso estiver [DECIDIDO] para mais adiante no mdztech."
pre_requisito: "Fatos com fonte, ou frases verdadeiras da marca confirmadas pelo Murilo. Claude com 'Create and edit files' ligado. ffmpeg instalado. Decisão de motor se for renderizar sem gravar a tela."
---

# Short em SVG no Claude

> **Radar: ⏳ avaliar.** O método resolve texto e cor exatos em vídeo vertical barato, mas é guia de terceiro, os prompts não foram testados aqui, e o atalho de render concorre com o Remotion.

## O que é

Guia publicado por Fabiano na VibeHub Academy, colado pelo Murilo em 01/12/2026. A página pública pede dados para liberar o texto; o conteúdo abaixo é o que o Murilo colou, não uma leitura da fonte primária aberta. PDF e aula bônus não foram abertos.

Ideia central, segundo o guia: o Claude não gera imagem nem vídeo. Ele escreve HTML, CSS e JavaScript puros com SVG, num palco 1080×1920, com um relógio `render(t)` que desenha qualquer segundo do zero. O navegador toca o arquivo. O MP4 sai de uma gravação de tela aparada com ffmpeg, ou de um render quadro a quadro.

Traço em que o guia aposta: vetorial chapado, contorno grosso, cor forte, câmera que não para. Duração de 60 a 90 s, narração de 150 a 225 palavras (cerca de 2,5 por segundo), 8 a 12 cenas.

Números que o guia alega e que **não conferi**: cerca de 10 milhões de views em 13 Shorts do canal Zelva; “5× mais receita e 3× menos custos” no título da aula bônus; Pro do Claude a US$ 20/mês e cerca de R$ 111 com dólar a R$ 5,55; comandos ffmpeg “conferidos em 30/11/2026” na versão 9.0.2; nomes de versões futuras do macOS. Tratar tudo isso como [INCERTO].

## Ordem do método (11 passos do guia, resumidos)

Do 1 ao 5 o Claude escreve e desenha. Do 6 ao 10 o HTML vira MP4 com som e capa. O 11 publica.

1. Plano do Claude e “Create and edit files” (ou “Code execution and file creation”) ligado. No grátis, o guia diz que o limite de uso é a cada 5 horas e por semana.
2. Escolher o tipo de história e levantar os fatos com fonte (o guia chama isso de prompt 2). Descartar lenda e versões que brigam entre si. Guardar um resumo de cerca de 150 palavras.
3. Prompt mestre em duas etapas: primeiro só o plano (gancho, roteiro, elenco, cenários, final em loop); desenhar somente depois do OK. Corrigir história e ritmo nesta etapa.
4. Baixar o `short.html`. Se vier o desenho ao lado da conversa em vez do arquivo, pedir o mesmo código como arquivo para baixar.
5. Assistir duas vezes (história, depois legenda). Uma correção por mensagem, porque tudo depende de `render(t)`.
6. Mac: Captura de Tela (Shift, Command, 5), gravar só o palco, sem microfone. Ligar a gravacao antes e dar play depois. Renomear para um nome sem espaço.
7. Windows: Ferramenta de Captura (Windows, Shift, R), mesmo roteiro.
8. ffmpeg: cortar o começo parado, recortar o centro em 9:16, escalar para 1080×1920, 30 fps, H.264, sem áudio.
9. Voz e música. O guia sugere a narração do app do YouTube e faixa da Biblioteca de áudio do YouTube Studio. Short com mais de 1 minuto e reivindicação de Content ID, segundo o guia, fica bloqueado no mundo todo.
10. Capa a partir do próprio desenho (o guia usa a tecla C) ou de um quadro do MP4. YouTube pede 9:16; o guia cita 2160×3840 como ideal.
11. Enviar como Short. Thumbnail personalizada, segundo a ajuda do YouTube citada no guia, pede conta verificada por telefone. Marcar “Uso de IA” conforme a regra do YouTube.

## O que cada prompt do guia faz (textos na fonte, não copiados)

| # | Função |
| --- | --- |
| 1 | Mestre: plano, depois `short.html` com palco, `render(t)`, elenco, câmera, legenda, capa |
| 2 | Antes do mestre: 5 histórias, linha do tempo com fonte, o que é contestado, resumo |
| 3 | Trocar só o traço |
| 4 | Prender personagem que mudou de cara entre cenas |
| 5 | Encurtar para 59 s |
| 6 | Legenda maior, entre 55% e 72% da altura, longe das laterais |
| 7 | Mais câmera e movimento secundário, sem mudar a história |
| 8 | Três versões de capa |
| 9 | Título, descrição e comentário fixado, sem fato fora do roteiro |
| 10 | História da marca (cliente, fundador ou origem) |
| 11 | Converter para projeto HyperFrames e renderizar |
| 12 | Consertar tela preta ou animação travada, sem reescrever o que funciona |

Seis tipos de história no guia: virada de dinheiro, golpe genial, erro caro, herói comum, resgate impossível, e “sua marca”. Os exemplos de terceiros são do guia, não foram reconferidos aqui.

## Cinco jeitos de HTML virar MP4, segundo o guia

1. Captura de Tela do Mac, R$ 0.
2. Ferramenta de Captura do Windows, R$ 0.
3. ffmpeg, programa livre, para aparar, recortar, juntar música e tirar o quadro da capa.
4. HyperFrames (HeyGen), render local. Ver [[hyperframes]]: no vault está como avaliar e não deve ser segundo motor ao lado do [[remotion]].
5. Claude Motion: o guia diz que é beta só em Team e Enterprise. [INCERTO]

## Quando usar

- Teste interno de um Short em desenho, com fatos que tenham fonte, para ver se o `short.html` e o ffmpeg entregam 1080×1920 limpo.
- Referência de método: plano antes do desenho, uma correção por vez, legenda na zona segura, fatos antes do traço.

## Quando não usar

- Prompt 10 / tipo 6 com número de cliente, prazo ou resultado que não foi confirmado. Na MDZTech isso esbarra em “não inventar número, caso nem depoimento”.
- Publicar como se o método ou os views do Zelva fossem resultado da MDZTech.
- Adotar HyperFrames neste fluxo sem a decisão de motor registrada na ficha [[hyperframes]].
- Copiar o traço padrão do guia (Impact/Arial Black e amarelo `#FFD400`) em peça da MDZTech: a marca é Poppins e âmbar `#FFB020`, Reels 1080×1920 com texto fora dos 250 px de cima e de baixo (`design-system` do mdztech).

## Como usar

1. Ler esta ficha e a fonte. Não colar os prompts da página em skill do vault.
2. Se for testar: um vídeo só, fatos com fonte, etapa 1 do plano aprovada por uma pessoa antes do desenho.
3. Se a peça for da MDZTech: trocar fonte e amarelo pela marca; não prometer produto pronto; Reels só se o Murilo mudar o [DECIDIDO] “mais adiante”.
4. Preferir captura de tela + ffmpeg. HyperFrames só com o gatilho da ficha dele.
5. Registrar o resultado do teste nesta ficha (o que funcionou, o que quebrou, quanto tempo levou).

## Riscos e custos

- Texto de terceiro, página com captura de lead. Não republicar os prompts. O tool-vault está público.
- Conta do Claude e limite de uso; Pro só se o Murilo decidir pagar. Preço em real [INCERTO].
- Gravação de tela pode engasgar; o guia sugere fechar abas ou usar HyperFrames, o que reabre o conflito de motor.
- Música e Content ID; declaração de uso de IA no YouTube.
- Personagem, rosto ou voz de pessoa real exigem autorização. O guia manda criar elenco original, sem copiar desenho existente.

## Ver também

- [[hyperframes]] · [[remotion]] · [[claude-virality-skill]] · [[categoria-marketing-e-conteudo]] · [[catalogo-do-radar]]

## Fontes

- Conteúdo colado pelo Murilo em 2026-12-01, guia “O prompt mestre do desenho animado no Claude”, VibeHub Academy / Fabiano. URL pública (atrás de formulário): https://guias.vibehub.academy/lvdec
- PDF citado, não aberto: https://guias.vibehub.academy/api/lvdec-pdf
- Aula bônus citada, não aberta: https://vibehub.academy/aula/vha-aula
- Ajuda citada no guia, não reaberta aqui: Claude pricing e create files; Apple 102618; Microsoft Snipping Tool; ffmpeg.org; YouTube Shorts, miniatura, declaração de IA e monetização.
