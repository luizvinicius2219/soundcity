# SoundCity — Retro Pixel

Projeto individual para Hack Brasil 2026. Mundo social musical isométrico centrado em identidade, descoberta de artistas e convivência por afinidade, sem foco geográfico obrigatório ou quizzes históricos.

Demo: https://soundcity-hackathon-vinickdevs-projects.vercel.app

Abra index.html em um navegador moderno. Sem dependências de build ou chaves. Fontes opcionais Google Fonts.

- Quarto personalizável, avatar controlável, perfil, artistas favoritos, inventário e loja com HC virtuais.
- Cidade: seis salas temáticas, busca e filtros.
- Eventos fictícios, confirmação de presença, XP e emblemas.
- Jam local: chat com personagens demonstrativos, reações, dança, fila e votos.
- Jukebox com loops originais sintetizados via Web Audio API, iniciados pelo usuário. Recomendações externas são links HTTPS; não há streaming comercial.
- Persistência local via localStorage.

Limitações: não há multiplayer, backend, autenticação ou integrações Spotify/Last.fm nesta versão. Os personagens e eventos são demonstrativos. Arte vetorial isométrica original, inspirada nas referências de design fornecidas pelo autor. Licença MIT.

## SoundID — perfil musical

A aba SoundID inclui rankings de artistas, faixas e álbuns em seis períodos, dados fictícios identificados para demonstração e exportação local de cards PNG 1080×1350 em três temas. Para dados reais, conecte Spotify Scrobbling na página de aplicativos do Last.fm e informe o nome de usuário público e uma API key válida (não a senha nem o shared secret). A consulta usa os métodos user.getTopArtists, user.getTopTracks e user.getTopAlbums diretamente do navegador. A chave fica em memória, sem persistência. Não há OAuth direto com Spotify nem transferência de métricas para XP, HC ou mecânicas de jogo. A consulta real depende das permissões e disponibilidade do Last.fm.
