# Trilha pronta: evento gravado no celular

Um segundo ponto de partida, além do fluxo de 8 etapas. Ele saiu de uma montagem real da MEYJE: eventos (palestras, encontros, workshops) gravados com um ou dois celulares, revisão no **Shotcut** (grátis), e várias peças saindo do mesmo bruto (reels 9:16 e YouTube 16:9).

Use quando a pessoa disser na entrevista que grava **eventos** ou que grava **só com celular**. Apresente a trilha como sugestão: ela continua decidindo item por item.

## O que muda em relação ao fluxo de referência
- **Um evento rende várias peças.** O fluxo de referência edita um vídeo por vez. Aqui, o evento passa uma vez por iniciar, preparar e peças, e depois cada peça (cada reel, o YouTube, o recap) passa pelas etapas de edição.
- **Celular no lugar de câmera e microfone.** Exige tratar frame rate variável, rotação, HDR, dois celulares fora de sincronia e voz captada pelo microfone do celular. Ver `gravacao-celular.md`.
- **Shotcut no lugar do Premiere.** O Claude escreve o projeto `.mlt`, o `melt` renderiza um MP4 para revisar no celular e a pessoa ajusta no Shotcut. Ver `entrega-no-editor.md`, caminho D.
- **Sem motion no começo.** Só legendas e textos. Animação entra depois, se a pessoa quiser (HyperFrames renderiza com transparência numa trilha acima da câmera).
- **Recap com música** é um tipo de peça que o fluxo de referência quase não cobre: as imagens são escolhidas por análise visual e o corte segue a batida da música.

## As etapas (9 + a skill mestra)
Evento (uma vez):
1. **iniciar:** cria as subpastas do evento, organiza o briefing (pode ser ditado) e os materiais: logo, nomes e cargos de quem aparece, patrocinadores, termos. Aqui entra a etapa "assets" do fluxo de referência, porque em evento os assets são poucos e conhecidos.
2. **preparar:** inventário dos celulares, conversão do que for frame rate variável, sincronia entre celulares pelo áudio, limpeza da voz, transcrição por palavra, notas faladas, silêncios. Para recap e cobertura: cenas, notas técnicas por cena, folhas de contato e batidas da música.
3. **peças:** olha o evento inteiro e propõe as peças (YouTube, reels, recap) com os trechos de cada uma e o porquê. A pessoa aprova por número. Ver `etapa-pecas.md`.

Cada peça:
4. **cortes:** fala e entrevista pela transcrição, no ritmo do formato (reels apertado, YouTube respirado); recap na batida, com as melhores imagens. Marcadores no Shotcut para dúvida, hesitação e outro take bom. Aceita a volta do Shotcut: se a pessoa ajustou e salvou, o Claude lê o `.mlt` e adota os ajustes dela.
5. **mapa:** o plano visual antes de executar, sem animar nada: onde entra cobertura (imagens do evento sobre a fala), punches, palavras de destaque na legenda, nome na tela de quem fala, abertura, encerramento e momentos de som. Entrega uma lista numerada e marcadores. É a etapa para caprichar (modelo mais capaz, esforço alto); as seguintes executam o mapa. Equivale à `motion-mapa` do fluxo de referência.
6. **câmera:** zoom alternado no corte, punch nas frases fortes, reenquadramento 9:16 seguindo o rosto, câmera conversando com a cobertura e os textos (o rosto nunca fica atrás de nome ou legenda).
7. **legendas:** legenda estilo reels palavra a palavra, `.srt` para o YouTube e nome e cargo de quem fala. O formato (texto do Shotcut ou HyperFrames por cima) se decide com um teste lado a lado.
8. **som:** limpeza e nivelamento da voz, música com ducking (abaixa quando há fala) e poucos efeitos, só nos momentos fortes do mapa. Vem depois de câmera e textos, porque o som segue o que se vê.
9. **final:** render por formato, com versões, conferência de entrega (loudness, resolução, área segura, nomes) e as capas candidatas.

Mais a **skill mestra** (mostra onde o evento e cada peça estão e chama a etapa certa) e as **regras comuns**.

## Pastas
Uma pasta por evento, criada pela pessoa só com os vídeos; a etapa iniciar cria o resto:

| Pasta | O que tem | Quem mexe |
|---|---|---|
| `Brutos/` | vídeos de todos os celulares, misturados, do jeito que vieram (do Drive, do cabo). O celular de cada vídeo sai do metadado do arquivo | só a pessoa |
| `Musica/` | músicas escolhidas pela pessoa, com a licença conferida | só a pessoa |
| `Materiais/` | logo, nomes e cargos, patrocinadores | a pessoa; o Claude pode acrescentar |
| `Shotcut/` | projetos `.mlt` de cada peça, em versões | o Claude cria; a pessoa abre e ajusta |
| `Renders/` | vídeos finais, `.srt` e capas | o Claude cria versões novas |
| `_CLAUDE/` | estado, transcrições, análises, renders de revisão, aprendizados | o Claude |

Ids das peças: `yt01` (YouTube 16:9), `r01`, `r02`… (reels 9:16), `rc01` (recap). O estado do evento (`_CLAUDE/projeto.json`) tem um bloco por peça, cada uma com as próprias etapas.

## Convenções no Shotcut
- **Trilhas fixas em toda peça**, mesmo vazias: V1 `camera`, V2 `cobertura`, V3 `textos`, A1 `voz`, A2 `musica`, A3 `sfx`.
- **Marcadores do Claude** numa cor só, com o tipo entre colchetes: `[dúvida]`, `[hesitação]`, `[nota]`, `[sugestão]`, `[alerta]`, `[mapa]`. Marcador de outra cor é da pessoa e, na volta, vira instrução.
- **Revisões:** depois dos cortes, depois das legendas e no final. Cada uma com um MP4 para ver no celular e o projeto para ajustar. Correção pelo chat, citando o tempo ou o número do item.

## Modelo por etapa (sugestão)
| Etapa | Modelo | Esforço |
|---|---|---|
| skill mestra, iniciar, final | leve | baixo |
| preparar, legendas | intermediário | médio |
| câmera, som, aplicar aprendizados | o mais capaz | médio |
| peças, cortes, mapa | o mais capaz | alto |

## Armadilhas que já apareceram
- **Vertical tirado de vídeo deitado:** com 4K o recorte 9:16 sai nítido; com 1080p, não. Avise na etapa de peças.
- **Transcrição em evento:** barulho de fundo engole palavras. Transcreva o original e, nos trechos ruins, de novo com a voz filtrada; fique com o melhor e anote o que funcionou.
- **Disco:** vídeo de evento em 4K ocupa muito. Antes de gerar conversões, estime o tamanho e avise se o disco for ficar com pouco espaço.
- **Música:** só instrumental e com licença clara. Ver `musica-e-sons.md`.
