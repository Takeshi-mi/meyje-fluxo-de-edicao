# Fluxo de edição com o Claude Code · edição MEYJE

Uma skill gratuita que te guia, passo a passo, a montar o **seu** fluxo de edição de vídeo com o Claude Code: cortes, câmera, legendas, som e animações, no seu estilo.

Ela não edita o vídeo por você e não é um prompt mágico. Ela conversa com você, pergunta como você grava e o que quer, analisa as referências de que você gosta e escreve as skills de cada etapa para o seu jeito de trabalhar. No fim, você tem uma skill sua (por exemplo, `/editar`) que te guia em cada vídeo.

Esta é a edição da MEYJE da skill [fluxo-de-edicao](https://github.com/LeiteZ/fluxo-de-edicao), de **Lucas Leite**. Ela mantém tudo o que a original faz e acrescenta o que aprendemos montando o nosso fluxo para **eventos gravados no celular**.

## O que esta edição acrescenta

| Novidade | Para quem |
| --- | --- |
| **Trilha pronta para evento** (`guias/trilha-evento-celular.md`): um evento rende várias peças (YouTube, reels, recap) do mesmo bruto, com etapas de peças e de mapa visual | Quem grava palestras, encontros, workshops |
| **Gravação no celular** (`guias/gravacao-celular.md`): configuração sugerida, frame rate variável, rotação, HDR e sincronia de dois celulares pelo áudio | Quem grava só com celular |
| **Revisão no Shotcut**, grátis (`guias/entrega-no-editor.md`, caminho D): o formato do projeto validado num teste real, com as armadilhas | Quem não tem Premiere |
| **Etapa de peças** (`guias/etapa-pecas.md`): como achar bons reels numa fala longa | Quem quer vários vídeos de um material |
| **Música e sons com licença** (`guias/musica-e-sons.md`): música instrumental conferida por transcrição, fontes de licença clara e crédito | Todo mundo que posta |
| **Skills portáteis** (`guias/principios-do-fluxo.md`, seção 12): o fluxo roda também em outros agentes que leem `SKILL.md` | Quem usa mais de um agente ou quer levar ao time |

O fluxo de 8 etapas da original (apresentador para a câmera, animações, revisão no Premiere) continua aqui, como o outro ponto de partida.

## O que você precisa
- Assinatura do Claude (Pro ou superior).
- [Claude Code](https://claude.com/claude-code) instalado no computador.
- O resto (Python, FFmpeg, transcrição, Shotcut, HyperFrames…) a própria skill confere e instala com você, explicando cada passo.

## Como instalar

Instale por um dos dois caminhos abaixo. Os dois sabem buscar as versões novas da skill.

**A. Plugin do Claude Code (recomendado):** dentro do Claude Code, digite:

```
/plugin marketplace add Takeshi-mi/meyje-fluxo-de-edicao
/plugin install fluxo-de-edicao@meyje-fluxo-de-edicao
```

Pelo plugin, o comando fica `/fluxo-de-edicao:fluxo-de-edicao` (o Claude Code põe o nome do plugin na frente). Pedir "monta meu fluxo de edição" também funciona.

**B. CLI `skills`:** serve para o Claude Code e para outros agentes que leem `SKILL.md`. No terminal:

```bash
npx skills add Takeshi-mi/meyje-fluxo-de-edicao -g
```

O comando fica `/fluxo-de-edicao`.

**Cópia manual (sem atualização):** copiar a pasta `skills/fluxo-de-edicao` para `~/.claude/skills/`, ou pedir ao Claude Code "instala esta skill para mim". Funciona, mas a cópia não se atualiza: para receber as melhorias, é preciso copiar de novo.

Se você já tem a original do Lucas Leite em `~/.claude/skills/fluxo-de-edicao`, apague essa pasta antes de instalar pelo caminho B: as duas têm o mesmo nome.

## Como atualizar

| Instalou por | Para atualizar |
| --- | --- |
| A. Plugin | No terminal: `claude plugin marketplace update meyje-fluxo-de-edicao` e depois `claude plugin update fluxo-de-edicao@meyje-fluxo-de-edicao`. Reinicie o Claude Code para valer. |
| B. CLI `skills` | `npx skills update` |
| Cópia manual | Copie a pasta de novo |

Para o plugin se atualizar sozinho: `/plugin` > **Marketplaces** > `meyje-fluxo-de-edicao` > ligue a atualização automática. Ela vem desligada para catálogos que não são da Anthropic.

O que mudou em cada versão está no [`CHANGELOG.md`](CHANGELOG.md).

**Atualizar não apaga o seu fluxo.** As skills que esta skill monta para você ficam em `~/.claude/skills/` (por exemplo, `/editar`), fora da pasta do plugin. O que a atualização substitui é só a própria `fluxo-de-edicao`. Por isso, não edite os arquivos dentro da pasta instalada: a próxima atualização desfaz a mudança. Para mudar a skill, veja "Como contribuir".

## Como usar
No Claude Code, digite `/fluxo-de-edicao:fluxo-de-edicao` se instalou pelo plugin, ou `/fluxo-de-edicao` se instalou pela CLI (ou peça "monta meu fluxo de edição"). Ela te guia:

1. **Ambiente:** confere o que já está instalado.
2. **Entrevista:** como você grava (câmera ou celular, evento ou estúdio), formato, programa de revisão (Premiere, Shotcut ou nenhum), transcrição, animação, câmera e som.
3. **Referências:** você junta trechos de vídeos de que gosta, e ela cria o seu perfil de estilo.
4. **Plano do fluxo:** as etapas, adaptadas para você.
5. **As skills:** uma por etapa, mais a skill mestra e o caderno de aprendizados.
6. **Teste:** um vídeo curto, do começo ao fim.

Dá para parar e continuar depois: ela anota onde parou.

## Depois de montar
O `/fluxo-de-edicao` monta o fluxo; quem edita é a **skill mestra** que você nomeou (ex.: `/editar`). Abra o Claude Code na pasta do vídeo, digite a skill mestra e ela te guia uma etapa por vez.

## Um fluxo pronto, de exemplo
O [fluxo-de-edicao-com-ia-meyje](https://github.com/Takeshi-mi/fluxo-de-edicao-com-ia-meyje) é o fluxo que esta skill montou para os eventos da MEYJE: 10 skills (`/editar` e as etapas `edit-*`), o perfil de estilo e os scripts do Shotcut. Serve para ver como fica o resultado.

## O que tem aqui
| Pasta | O que tem |
| --- | --- |
| `skills/fluxo-de-edicao/SKILL.md` | O roteiro da conversa |
| `skills/fluxo-de-edicao/guias/` | O conhecimento: princípios, decisões, referências, ofício de cada etapa, motion, HyperFrames, entrega no programa de edição, e os guias novos desta edição |
| `skills/fluxo-de-edicao/modelos/` | Os esqueletos das skills, do perfil e do estado do vídeo |
| `.claude-plugin/` | O manifesto do plugin e o catálogo para instalar pelo `/plugin` |

Tudo em texto. Leia, mude, adapte.

## Como contribuir

- **Achou um erro ou tem uma sugestão:** abra uma [issue](https://github.com/Takeshi-mi/meyje-fluxo-de-edicao/issues).
- **Quer mudar a skill:** faça um fork, altere em `skills/fluxo-de-edicao/` e abra um pull request. Descreva o que mudou e em que tipo de vídeo você testou.
- **Quer uma versão só sua:** faça um fork e instale a partir dele (`/plugin marketplace add <seu-usuario>/meyje-fluxo-de-edicao`). Para trazer as melhorias daqui depois, use "Sync fork" no GitHub.

Toda mudança que chega na branch `main` vira atualização para quem instalou pelo plugin ou pela CLI.

## Créditos e licença
- Skill original: [fluxo-de-edicao](https://github.com/LeiteZ/fluxo-de-edicao), de Lucas Leite, licença MIT. Esta edição parte do commit `703561d` (04/11/2026).
- Acréscimos: MEYJE, a partir da montagem real do fluxo de eventos da empresa.
- Licença MIT, com os dois avisos de copyright em [`LICENSE`](LICENSE). Use, mude e compartilhe à vontade.
