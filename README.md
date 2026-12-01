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

## SoundID — perfil musical independente

Rankings de artistas, faixas e álbuns em seis períodos, cards PNG e importação local dos arquivos JSON de histórico pessoal do Spotify. Dados demonstrativos disponíveis imediatamente. A importação suporta formatos básico e ampliado, calcula sessões com pelo menos 30 segundos, elimina duplicatas e não guarda IP, localização ou outros campos pessoais. Histórico importado fica em memória; álbuns dependem dos campos do histórico ampliado. Não depende de Last.fm. Não há OAuth direto com Spotify nem sincronização automática; integração futura sujeita aos termos e autorização aplicáveis. Os dados musicais não geram XP ou HC.


### Conexão direta Spotify (experimental, somente leitura)

A página `/spotify.html` usa OAuth 2.0 Authorization Code com PKCE, com os escopos `user-top-read` e `user-read-recently-played`. É necessário um aplicativo Spotify autorizado para esta finalidade, com Client ID público, Redirect URI `https://soundcity-hackathon-vinickdevs-projects.vercel.app/spotify.html` e usuários autorizados no modo de desenvolvimento. A página exibe a ordem original dos top artists/tracks, histórico recente e capas com links para o Spotify. Tokens e resultados são mantidos em memória; estado/verificador temporário em sessionStorage. Sem exportação de conteúdo Spotify ou uso em mecânicas de jogo. A separação técnica não garante conformidade com a política Spotify: a finalidade deve ser validada antes de uso. A integração ainda não foi testada com credenciais reais.
