# Música e efeitos sonoros: licença e conferência

Use na entrevista (decisão de som) e ao escrever as etapas que mexem com música e efeitos.

## Música
- **Instrumental, quando há fala ou texto na tela.** Música cantada disputa atenção com a fala e com a legenda.
- **Confira, não suponha.** Nome de arquivo, gênero e métricas de "sílabas" ou "energia" não dizem se a faixa tem voz. O teste que funciona: recorte o trecho que vai entrar no vídeo e transcreva. **Zero palavras:** instrumental. Qualquer palavra: tem voz. Já aconteceu de uma faixa marcada como "quase sem voz" pela análise de áudio ter 35 palavras cantadas em 31 s.
- **Licença clara antes de usar.** Música sem licença pode bloquear o vídeo no YouTube ou derrubar o post. Fontes com licença conhecida:
  - **incompetech.com** (Kevin MacLeod): instrumentais, licença Creative Commons Atribuição 4.0, com mp3 direto. Exige crédito.
  - **Openverse** (openverse.org): busca em acervos abertos; filtre por licença que permite uso comercial (CC0, CC BY).
  - **Bibliotecas das plataformas** (Biblioteca de Áudio do YouTube, músicas do Instagram e do Edits): valem dentro da própria plataforma.
  - Bancos pagos com API, se a pessoa assinar.
- **Crédito:** quando a licença pede (CC BY), o crédito vai na legenda da postagem ou na tela final. Guarde título, autor, link e licença junto com o arquivo.
- **Reels:** a música em alta da plataforma entra depois, no próprio app. O fluxo entrega uma versão sem música para isso, quando fizer sentido.
- **Corte na batida:** com a música escolhida, meça BPM, batidas, tempos fortes e seções (librosa). Entre num início de compasso de uma seção forte, não numa introdução calma.

## Efeitos sonoros
- **Biblioteca curada** numa pasta de ferramentas, por categoria (whoosh, impacto, pop, clique, riser…), com um índice que registra **origem e licença de cada arquivo**.
- **Fontes de licença clara:** CC0 e CC BY (Openverse, Freesound filtrado por licença) e bancos pagos. Efeito "embutido" em alguma ferramenta, sem licença documentada, pode ser usado no seu vídeo, mas não deve ser redistribuído (ex.: num repositório público).
- **Poucos e exatos:** todo efeito tem uma causa na tela. O mesmo whoosh em todo corte é o vício mais comum.
- **Alinhamento:** o pico do som cai um quadro depois da imagem. Meça onde cada arquivo atinge o pico; a maioria tem silêncio antes.

## Níveis
- Música sob a voz bem mais baixa que a voz (ducking automático quando há fala).
- Mix final em torno de −16 a −14 LUFS para redes e pico real em −1 dBTP ou menos. Meça o arquivo final em vez de confiar só no ouvido.
