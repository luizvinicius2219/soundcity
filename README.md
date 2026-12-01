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
