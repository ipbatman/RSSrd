# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Português** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** é um leitor de notícias e uma central de informações completa. Reúna suas assinaturas em um único feed, baixe artigos com imagens e leia-os offline. O RSSrd não exige uma conta nem um servidor próprio.

O aplicativo utiliza uma interface nativa do Android e oferece tradução automática offline, armazenamento local de dados e backups automáticos. O RSSrd não exige cadastro nem servidor próprio.

## Início rápido

1. Abra o menu lateral e selecione **Fontes → + Adicionar fonte**.
2. Selecione o tipo de fonte:
    1. RSS, Atom e JSON Feed, com detecção automática
    2. JSON Feed
    3. Site sem RSS
    4. Monitoramento de alterações da página
    5. Google News
    6. Canais públicos do Telegram
3. Insira o endereço do site, feed ou canal. Opcionalmente, especifique um nome e uma pasta.
4. Escolha se deseja baixar o texto completo dos artigos, imagens e traduções. Salve a assinatura.
5. Volte ao feed e toque no botão de atualização. A aba **Todos** exibe artigos de todas as fontes ativadas. Toque no ícone de uma fonte para abrir seu feed individual.

Para transferir assinaturas de outro leitor, importe um arquivo OPML na seção **Fontes**.

## Fontes

| Tipo | Exemplo | Conteúdo disponível |
| --- | --- | --- |
| RSS e Atom | URL do feed ou site | Notícias, publicações de blogs e links para os artigos originais |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Publicações nos formatos JSON Feed 1 e 1.1 |
| Telegram | `@telegram` ou `https://t.me/s/telegram` | Texto e primeira imagem disponível na prévia pública do canal |
| Site sem RSS | `https://www.python.org/blogs/` | Novos artigos encontrados por meio de links na página |
| Alterações da página | URL da página e seletor CSS opcional | Capturas de texto com links clicáveis |
| Google News | `exploração espacial` ou URL de feed do Google News | Manchetes, descrições e links por assunto ou região |

### Sites sem RSS ou monitoramento de alterações da página

Escolha **Site sem RSS** se uma página contiver regularmente links para novos artigos. Por exemplo, o seletor `.news a` limita a busca a links dentro de um elemento com a classe `news`.

Escolha **Alterações da página** se quiser acompanhar mudanças no mesmo URL. Na primeira verificação, o RSSrd salva a versão inicial. Nas verificações seguintes, você recebe um novo cartão se o texto ou o URL de um link mudar. A versão anterior permanece disponível até a limpeza. Toque em um link na captura para abri-lo no navegador padrão.

Para acompanhar o preço de um produto, você pode especificar `#price` ou `.product .price` se o site usar essa marcação. Para receber alertas, ative as notificações nas configurações da fonte e conceda a permissão de notificações no Android.

## Capturas de tela

| Visualização padrão | Visualização compacta |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Visualização padrão RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Visualização compacta RSSrd"> |

| Visualização expandida | Configurações de tema e idioma |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Visualização expandida RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Configurações de tema e idioma RSSrd"> |

| Tema claro |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Tema claro RSSrd"> |  |

## Recursos

### Feed e leitura

- Alterne entre as fontes usando ícones com contadores de artigos não lidos.
- Organize assinaturas em pastas, pesquise artigos e ordene-os do mais recente ao mais antigo ou vice-versa.
- Configure filtros por palavras-chave e exclua artigos duplicados.
- Deslize para alternar entre artigos. Ao reabrir um artigo, retome a leitura na posição salva.
- Personalize o tamanho da fonte, o alinhamento do texto, o tema e a cor de destaque. A interface oferece suporte a 21 idiomas (inglês, alemão, espanhol, francês, italiano, português, neerlandês, polonês, ucraniano, turco, árabe, russo, persa, hebraico, hindi, indonésio, japonês, coreano, tailandês, vietnamita e chinês) e 22 variantes de localização, incluindo chinês simplificado e tradicional.
- Use os favoritos e o histórico de leitura e abra os artigos originais no navegador.
- Visualizador nativo de artigos.
- Visualização de imagens em tela cheia.

### Leitura offline

Ative o download de textos completos e imagens antes de atualizar o feed. Quando os downloads terminarem, você poderá ler o conteúdo salvo offline. A quantidade de texto disponível depende do que o editor disponibiliza aos visitantes do site.

Para salvar um artigo individual sem assinar uma fonte, abra-o no navegador e selecione **Compartilhar → RSSrd**. Encontre o conteúdo salvo na seção **Artigos individuais**.

### Tradução

Em **Configurações → Tradução**, selecione o idioma de destino e quando a tradução deve começar. Há três modos disponíveis: sob demanda, ao abrir e ao baixar. Você pode escolher um modo de tradução separado para cada assinatura.

O RSSrd usa o Google ML Kit para detecção de idioma e tradução no dispositivo. Por padrão, baixa os modelos de idioma pela primeira vez via Wi-Fi. Depois disso, a tradução fica disponível offline. Você pode voltar ao original ou exibir ambas as versões. Na seção **Armazenamento**, você pode excluir separadamente as traduções salvas e os modelos de idioma baixados. Quando há conexão à Internet, é utilizada a tradução online.

### Atualizações e notificações

- Atualize o feed manualmente, conforme um agendamento, em intervalos regulares ou ao abrir o aplicativo se o intervalo especificado tiver decorrido.
- Escolha Wi-Fi, dados móveis ou ambos os tipos de conexão para atualizações em segundo plano.
- Ative as notificações apenas para as assinaturas necessárias.
- Atualizações em paralelo.
- Se uma fonte não for atualizada, há restrições impostas pelo provedor.

## Dados e backups

O RSSrd armazena sua biblioteca localmente em um banco de dados SQLite. Artigos salvos, imagens, traduções, favoritos e histórico de leitura ficam disponíveis offline.

| O que incluir no backup | Onde encontrar |
| --- | --- |
| Assinaturas e pastas no formato OPML | Armazenamento → OPML |
| Configurações do aplicativo | Armazenamento → Configurações |
| Artigos, assinaturas, favoritos e histórico de leitura | Armazenamento → Conteúdo |
| Backup diário | Armazenamento → Backup diário |

Antes de reinstalar o aplicativo, exporte suas configurações e conteúdo para uma pasta fora do aplicativo. A importação substitui os dados existentes correspondentes. O OPML é adequado para transferir assinaturas, mas não contém os artigos em si. Você precisará baixar os modelos de idioma novamente.

Em **Armazenamento**, você pode verificar o espaço ocupado pelo conteúdo lido e não lido, configurar os períodos de retenção e ver quais artigos se qualificam para a limpeza.

## Limitações

- Os canais do Telegram devem ter uma prévia pública acessível. Canais privados e autenticação por conta do Telegram não são compatíveis.
- Para sites sem RSS e monitoramento de alterações da página, o RSSrd processa o HTML retornado pelo servidor. O conteúdo que aparece somente após a execução de JavaScript pode estar indisponível.
- A integridade dos artigos baixados depende da disponibilidade do conteúdo original e das restrições do editor.
- Ao adicionar pela primeira vez uma fonte RSS ou Atom, o aplicativo baixa até 60 artigos. As atualizações posteriores oferecem suporte à paginação se a fonte fornecer os links correspondentes.
- A disponibilidade de cada fonte depende da conexão à Internet, das restrições regionais e das configurações de VPN.
- A tradução offline exige o download prévio dos modelos de idioma.
- O Android pode adiar atualizações em segundo plano e backups para economizar bateria.
- A versão mínima do sistema operacional compatível é Android 8.0.

## Novidades da versão 1.1.1 em relação à 1.0.31

- Novas fontes de redes sociais: X, Truth Social
- Modelos de extração personalizados: JSON, seletores CSS
- Download centralizado de modelos do GitHub
- Tradutores locais removidos devido à qualidade insatisfatória, mantendo apenas o Google Translate sem chave de API
- Suporte a vídeos: Telegram e páginas da web
- Diversas mudanças visuais

## Novidades da versão 1.0.31 em relação à 1.0.1

### Interface e leitura

- Interface nativa do Android em Kotlin.
- Remoção completa do WebView e da interface JavaScript.
- Visualizador de artigos reformulado.
- Animações suaves ao navegar entre artigos.
- Melhor renderização de títulos, parágrafos, listas, citações, tabelas e código-fonte.
- Zoom de imagens por gestos.
- Salvamento das imagens originais para visualização offline.
- Ajuste sincronizado do tamanho da fonte dos títulos e do corpo dos artigos.
- Mecanismos aprimorados para marcar artigos como lidos.
- Seções Fontes, Configurações e Armazenamento reformuladas.

### Desempenho

- Inicialização a frio do aplicativo significativamente mais rápida.
- Carregamento paginado dos cartões do feed.
- Uso do RecyclerView para exibir artigos.
- Uso otimizado da RAM e da memória gráfica.
- Inicialização adiada de componentes.
- Cache e decodificação de imagens otimizados.
- Menor carga na thread principal do aplicativo.

### Rede

- Atualização paralela das fontes.
- Tempos limite de rede adaptativos.
- Melhor funcionamento ao utilizar VPN.
- Tratamento de erros temporários de TLS.
- Limitação de novas tentativas de conexão ineficazes.
- Suporte à paginação RSS e Atom.
- Melhor tratamento dos canais públicos do Telegram.
- Aumento do tamanho máximo dos textos baixados.
- Redução de downloads repetidos e do tráfego de Internet.

### Armazenamento de dados

- Transição para o armazenamento local da biblioteca em SQLite.
- Pesquisa de texto completo nos artigos salvos.
- Leitura e gravação de dados otimizadas.
- Deduplicação de imagens.
- Download de imagens em segundo plano para leitura offline.
- Importação e exportação por streaming de bibliotecas grandes.
- Maior proteção de dados durante atualizações do aplicativo.
- Proteção contra exclusão em massa de artigos.
- Prévia da limpeza automática.
- Gráfico de uso do armazenamento incluindo imagens.
- Backups diários aprimorados.

### Tradução

- Detecção otimizada do idioma dos artigos.
- Cache de traduções aprimorado.
- Uso otimizado do Google ML Kit.
- Suporte a um tradutor online adicional.
- Manutenção da capacidade de tradução offline.

### Tamanho do aplicativo

- Otimização de código com R8.
- Remoção de recursos não utilizados.
- Compressão de bibliotecas nativas.
- Suporte a arquivos de instalação separados para ARM64, ARM32, x86 e x86_64.
- Manutenção do arquivo de instalação universal.

### Estabilidade e diagnóstico

- Diagnóstico ampliado das conexões de rede.
- Medição da velocidade de inicialização do aplicativo e abertura de artigos.
- Monitoramento do uso de RAM e memória gráfica.
- Medição da fluidez da interface e das animações.
- Contabilização separada do tráfego de feeds, textos e imagens.
- Testes de carga com bibliotecas grandes.
- Verificação da migração de dados e restauração de backups.
- Testes automatizados de compatibilidade com Android 8 e Android 15.

## Verificação do APK

Em 1 de janeiro de 2027, nenhum dos 68 mecanismos sinalizou o arquivo como malicioso (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 bytes
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Novidades

[Versões no GitHub](https://github.com/ipbatman/RSSrd/releases) · [Relatar um erro](https://github.com/ipbatman/RSSrd/issues) · [❤️ Apoiar o projeto](https://boosty.to/ipbatman/donate)
