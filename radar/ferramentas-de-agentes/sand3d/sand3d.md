---
titulo: "sand3d — modelagem 3D paramétrica em Python sobre o bpy do Blender, feita para LLM escrever"
resumo: "Biblioteca Apache-2.0 da Sandflow (3 semanas, v1.7.0) com operações de alto nível sobre o bpy, exportando GLB, URDF, USDA, IFC, OBJ e STL. Nenhum projeto seu gera objeto 3D hoje. Avaliar, só com pedido concreto de ativo ou configurador 3D."
tipo: referencia
dominio: radar
tags: [murilo/radar, radar/ferramentas-de-agentes, 3d, python, agentes]
status: ativo
atualizado: 2026-11-26
# radar (lido por gerar-indices.py e por agentes)
radar: avaliar
categoria: ferramentas-de-agentes
natureza: ferramenta
quando_usar: "Gatilho: um cliente pedir configurador de produto 3D (dimensões viram modelo GLB no navegador) ou um vídeo do 05-Editor precisar de objeto 3D paramétrico que não exista pronto; aí testar gerando 2 ou 3 peças com o agente e abrindo o GLB num visualizador."
quando_nao_usar: "Sem pedido de 3D (é o caso hoje); engenharia, peça para fabricar ou qualquer coisa que exija tolerância; em Python 3.12 ou Mac Intel com bpy 5.2 (não há wheel); como produto distribuído sem checar a licença do bpy."
pre_requisito: "Pedido real de 3D; Python 3.13 (ou 3.11) com bpy 5.2 (ou 4.5); um visualizador (Three.js ou o próprio Blender) para conferir."
---

# sand3d

> **Radar: ⏳ avaliar.** Projeto sério e ativo, mas nenhum projeto seu (Encaixe, AsyncHub, site, BizManager, ERP Dias do Canto, 05-Editor) pede objeto 3D. O relatório só propõe usos hipotéticos (configurador, e-commerce, games). Fica registrado para quando o pedido aparecer.

## O que é

`Sandflow-ai/sand3d`, da Sandflow (organização criada em 2026-09). Biblioteca Python que descreve "como uma forma é feita, parte por parte" sobre o `bpy` do Blender, para o modelo escrever a peça em poucas centenas de tokens. Dados verificados via `gh api` em 2026-11-26:

- Criado em 2026-11-03; **2.338 estrelas, 256 forks, 11 contribuidores**, 20 issues abertas; push em 2026-11-26.
- Licença **Apache-2.0**. Última release **v1.7.0** (2026-11-24).
- Python 3.13 (recomendado, bpy 5.2 LTS) ou 3.11 (bpy 4.5 LTS); sem wheel do bpy para Python 3.12 nem para Mac Intel a partir do 5.2.
- Exporta GLB, URDF, USDA (OpenUSD), IFC, OBJ e STL.

### Pesquisa de 2026-11-26 × fonte primária

| Afirmação do relatório | Confere? | Fonte |
| --- | --- | --- |
| Python, Blender, Apache 2.0 | Sim | `gh api`, README |
| `pip install sand3d`, dependência de bpy e versões específicas de Python | Sim (3.11 ou 3.13) | README |
| Exportação GLB, URDF, OpenUSD e outros | Sim (mais IFC, OBJ, STL) | README |
| Versão 1.7.0 | Sim (2026-11-24) | releases |
| "Autores relatam redução de tokens" | Sim: o README diz 2 a 6× menos tokens que Blender Python, CadQuery ou FeatureScript, medido pelos próprios autores; sem medição independente | README |

## Quando usar

- Configurador 3D para cliente; objeto 3D paramétrico para vídeo. Ambos hoje inexistentes.

## Quando não usar

- Sem pedido de 3D. Para vídeo, o motor do 05-Editor é o Remotion; não abrir uma frente 3D sem pauta.
- Engenharia ou fabricação.

## Riscos e custos

- **Licença do bpy:** o sand3d é Apache-2.0, mas depende do `bpy`, que é o Blender (GPL, [PROVÁVEL], não li a licença do pacote). Usar num backend próprio não é distribuir; embutir num produto entregue ao cliente exige revisar.
- **Maturidade:** 3 semanas, release frequente.
- **Custo:** CPU/GPU para render e exportação; sem custo de licença.

## Ver também

- [[raea]] · [[categoria-ferramentas-de-agentes]] · [[catalogo-do-radar]]

## Fontes

- [github.com/Sandflow-ai/sand3d](https://github.com/Sandflow-ai/sand3d): README e releases (lidos em 2026-11-26)
- Relatório "Oito tecnologias para agentes de IA" (2026-11-26), seção 2.6, tratado como dado
