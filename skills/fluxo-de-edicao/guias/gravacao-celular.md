# Gravação no celular

Para quem grava com celular, um ou dois ao mesmo tempo. Use na entrevista (fase 2), para sugerir a configuração, e ao escrever a etapa de preparar.

## Configuração sugerida (igual em todos os celulares)
- **4K a 30 fps, deitado**, quando o vídeo vai servir YouTube e reels: o recorte 9:16 do 4K sai nítido, o de 1080p não. **Em pé** quando for só reels.
- **HDR desligado** (HDR10+ e similares): as cores ficam lavadas e os editores tratam mal.
- **Auto FPS desligado:** em pouca luz o celular baixa o fps sozinho e o vídeo vira frame rate variável.
- **Estabilização ligada.** HEVC é opcional: arquivo menor, edição um pouco mais pesada.
- **Mesmas configurações nos dois celulares** (resolução, fps, perfil de cor), para a sincronia e a cor baterem.
- **Áudio:** o microfone do celular capta o ambiente. A melhoria mais barata é um microfone de lapela ligado direto no celular. Sem ele, a limpeza da voz vira obrigatória na etapa de som.

Recursos e nomes de menu mudam entre marcas e versões: confirme no celular da pessoa.

## O que a etapa de preparar precisa tratar
- **Inventário com ffprobe:** duração, resolução **de exibição** (com a rotação aplicada), rotação, fps, codec, áudio e data de gravação de cada vídeo, incluindo subpastas. Vídeos baixados duas vezes (às vezes com `(1)` no nome) e com tamanho, duração e data iguais: use um só e avise.
- **Qual celular gravou:** o Android grava marca e modelo no metadado (`com.android.manufacturer`, `com.android.model`). Serve para comparar cor e configuração; o fluxo não depende disso.
- **Data de gravação:** o `creation_time` pode estar em UTC. Confira com o nome do arquivo, que costuma trazer a hora local.
- **Frame rate variável (VFR):** compare a taxa média com a nominal e meça a variação entre quadros. Converta para taxa constante **só o que for VFR de verdade**, numa pasta do Claude, apontando o estado para a cópia. Estime o tamanho antes.
- **60 fps misturado com 30:** entra no projeto de 30 normalmente. Anote: serve para câmera lenta no recap.
- **Rotação:** vídeo em pé guarda a rotação no metadado. Anote a resolução já desvirada e confira que o programa de revisão desvira sozinho (o `melt` do Shotcut desvira).
- **HDR que escapou:** alerte; converter para SDR só com o "sim".

## Dois celulares ao mesmo tempo (multicâmera)
- Sincronize só os clipes que se sobrepõem no tempo (pela data de gravação, com folga de alguns minutos: os relógios diferem).
- Correlação cruzada das formas de onda (áudio a 16 kHz mono), com o clipe mais longo como referência. Anote o deslocamento e a confiança, e valide numa palavra marcante nos dois arquivos.
- Confiança baixa: avise e peça ajuda. Não chute.
- Cores diferentes entre os celulares: primeiro igualar as configurações. Se ainda incomodar, um ajuste de cor leve no preparar.
