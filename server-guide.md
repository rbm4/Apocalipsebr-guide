# Apocalipse [BR]

Seja Bem vindo ao Apocalipse [BR]! O servidor brasileiro mais dinâmico de Project Zomboid. Explore Knox County em regiões PvE e PvP, monte sua base e use o saldo dos abates de zumbis para comprar itens, mobília e veículos pela plataforma.


## Login na plataforma

Ao clicar em **Entrar com a Steam**, seu navegador abre a página oficial da Steam (`steamcommunity.com`). É lá que você entra na sua conta e confirma o acesso. A Steam cuida de toda a autenticação, incluindo a senha e a verificação pelo Steam Guard, quando ativado. Suas credenciais ficam com a Steam.

Depois da confirmação, a Steam redireciona você de volta ao Apocalipse [BR]. A plataforma valida a confirmação com a Steam e usa o seu SteamID para identificar sua conta no servidor. Para exibir seu perfil, a plataforma usa o nome de exibição, o avatar e o link do perfil da Steam. O login da plataforma dispensa seu nome real, e-mail, telefone e documentos.

**A equipe do Apocalipse [BR] nunca pede dados pessoais ou credenciais Steam pelo chat do jogo, pelo Discord ou em chamados de suporte.** Digite sua senha e seus códigos de segurança **SOMENTE NA PÁGINA OFICIAL DA STEAM**.

[Entrar com a Steam][entrar]


# Como jogar no servidor

ATENÇÃO ⚠️ PARA ENTRAR NO SERVIDOR ENTRE NA VERSÃO CORRETA: 
- NA STEAM, CLICAR COM BOTÂO DIREITO NO PROJECT ZOMBOID > PROPRIEDADES - VERSÕES E BETAS > SELECIONE "Versão Pública Padrão". Só é necessário caso você tenha instalado alguma versão diferente.
![Opção Versão pública padrão na aba Versões e betas do Project Zomboid na Steam](assets/versao.jpg)
- REMOVA TODOS OS MODS POR MEIO DO CLIENT DA STEAM, PARA EVITAR CONFLITOS AO CONECTAR NO SERVER

## Conecte diretamente

1. Dentro do jogo, clique em "Multijogador" > "Adicionar servidor"
2. Digite Nome: 
- Apocalipse BR IP: apocalipse.cloud 
- Porta: 16261
3. Salvar

   ![Configuração do servidor](assets/server-config.png)

4. Adicione uma nova conta com o usuário e senha desejados e conecte

## (Recomendado) Launcher Apocalipse [BR]

O launcher para Windows abre a instalação do Project Zomboid que você baixou pela Steam, prepara os mods do perfil escolhido e oferece ajustes de desempenho.

### Baixar, instalar e jogar no Windows

1. [Entre na plataforma com a Steam][entrar] antes de abrir o launcher. Use a mesma conta Steam com que você joga Project Zomboid. Esse primeiro acesso registra seu SteamID na plataforma para o login automático.
2. Na plataforma, clique em [Baixar para Windows (.msi)][launcher]. Abra o arquivo baixado, conclua a instalação e abra o **Apocalipse [BR] Launcher** pelo menu Iniciar.

   ![Assistente de primeira instalação do Apocalipse BR Launcher no Windows](assets/launcher-instalacao-windows.png)

3. Deixe o aplicativo da Steam aberto com a mesma conta e selecione **Project Zomboid** no launcher. Em **Opções**, clique em **Detectar pasta (recomendado)**. Se a detecção falhar, use **Escolher pasta** e indique a pasta onde o jogo está instalado pela Steam.
4. Na aba **Project Zomboid**, selecione o perfil desejado e clique em **Atualizar e Jogar**. Aguarde a preparação dos mods e, quando o jogo abrir, selecione o Apocalipse [BR] no menu do jogo.

O login automático usa uma confirmação temporária da Steam para validar seu SteamID e localizar o usuário do jogo associado ao seu personagem. Assim, você pode entrar sem digitar a senha do jogo a cada conexão. Se ainda não tiver um usuário vinculado, siga as orientações do primeiro acesso no jogo. Você pode conferir o personagem registrado em [Status da conta][conta].

### Verificar o link de download no VirusTotal

Relatórios da plataforma **VirusTotal** sobre o Launcher do Apocalipse [BR]

- [Consultar o relatório do link oficial no VirusTotal][virustotal-relatorio].
- [Enviar a URL para análise no VirusTotal][virustotal-url]. Se o relatório tiver expirado, cole `https://plataforma.apocalipse.cloud/launcher/download` na aba **URL**.

O link oficial redireciona para o instalador da versão mais recente. Para consultar o relatório do arquivo `.msi` que você baixou, [pesquise o SHA-256 do arquivo no VirusTotal][virustotal-busca]. Caso prefira, você também pode fazer o upload do instalador para o VirusTotal e validar diretamente o arquivo.

### Atualizações automáticas do launcher

Ao abrir, o launcher procura uma nova versão. Quando a atualização estiver pronta, feche o jogo e selecione **Atualizar e reiniciar**. Confirme a solicitação do Windows, se aparecer, e aguarde o launcher reabrir. Se a atualização falhar, você pode [baixar o instalador atual][launcher] e executá-lo manualmente.

![Aviso de nova versão com a opção Atualizar e reiniciar no launcher](assets/launcher-atualizacao-automatica.png)

### Otimizações e mods Java autorizados

Em **Opções → Otimizações ApocBR**, passe o mouse sobre cada opção para ver o que ela muda. As alterações valem na próxima vez que você iniciar o jogo.

- **Reduzir a área carregada do mapa** diminui a quantidade de mapa que o jogo precisa manter carregada. Com o zoom afastado, você pode ver uma área menor ao redor do personagem.
- **Reconciliação de construções** reduz o trabalho que o jogo faz para atualizar edifícios e cômodos quando muda a área carregada.

Ao clicar em **Atualizar e Jogar**, o launcher baixa e verifica os mods da Oficina previstos no perfil e prepara automaticamente os mods Java autorizados e suas dependências, como o ZombieBuddy. A lista de mods da partida multijogador segue as regras do servidor. Os perfis de [Viewpoint](#viewpoint) ajustam automaticamente as otimizações que precisam ficar desativadas por compatibilidade.

## Viewpoint

O **Project Viewpoint** é um mod opcional que permite explorar Project Zomboid em primeira ou terceira pessoa, com renderização 3D e opções de iluminação.

1. Com o jogo fechado, abra o seletor de perfil ao lado de **Atualizar e Jogar**. Escolha **Viewpoint** para começar. O launcher mostra as variantes publicadas pela equipe, como **Viewpoint Visible Loot**, que deixa os itens mais visíveis, e **Viewpoint + Tree Flicker Patch**, que inclui uma correção para a cintilação das árvores.
2. Clique em **Atualizar e Jogar** e espere o launcher preparar o Viewpoint, o ZombieBuddy e os complementos do perfil.
3. No jogo, pressione **O** para ativar ou desativar a câmera do Viewpoint, **Shift + O** para alternar entre primeira e terceira pessoa e **Delete** para abrir os ajustes de câmera e gráficos. [Controles na Oficina Steam][viewpoint-oficina]

Para voltar ao visual isométrico padrão, feche o jogo e inicie de novo pelo perfil **Padrão**. Se tiver dificuldade para carregar o Viewpoint, abra **Ver detalhes** no launcher para conferir em qual etapa houve falha.

## Mapa de regiões
[Mapa de regiões][mapa]


## Carteira e lojas

Entre com a Steam para usar os serviços da plataforma. Nas compras com dólares do apocalipse, a carteira pertence à sua conta e a entrega vai para o destino indicado na compra.

| Na plataforma | O que você pode fazer |
| --- | --- |
| [Carteira][carteira] | Consultar o saldo em dólares do apocalipse (₳), ver movimentações e compras e enviar saldo a outro jogador. |
| [Loja de itens][loja] | Comprar itens do catálogo do servidor para receber no personagem conectado. |
| [Loja de mobília][mobilia] | Comprar mobília para receber no personagem conectado. |
| [Loja de carros][garagem] | Comprar veículos e escolher entre entrega na posição do personagem online ou em um ponto do mapa. |
| [Status da conta][conta] | Consultar seu personagem e sua experiência, alterar a senha do jogo ou usar **Unstuck** se o personagem ficar preso. |

## Temporada e comunidade

A Umbrella Corporation chegou a Knox County. A história da temporada passa por laboratórios subterrâneos, materiais de pesquisa e a busca por uma vacina ou cura para a infecção do jogo.

- [Eventos comunitários][eventos] — confira as atividades anunciadas e os detalhes de cada evento.
- [Operações][operacoes] — consulte as operações publicadas na plataforma.
- [Rankings][jogador] — acompanhe os destaques em abates, tempo de sobrevivência e controle territorial por facção.
- [Discord oficial][discord] — acompanhe avisos, consulte as regras vigentes e converse com a comunidade.

## Guias do servidor

| Assunto | O que você encontra |
| --- | --- |
| [Primeiros passos](#primeiros-passos) | Conta Steam, personagem, conexão e chat de voz. |
| [Economia](#economia) | Saldo, transferências, compras e entrega. |
| [Bases e safehouses](#bases-e-safehouses) | Solicitação de área, ampliação, proteção e inatividade. |
| [Veículos e trailers](#veículos-e-trailers) | Registro, compra, proteção e migração. |
| [Zumbis e zonas](#zumbis-e-zonas) | Mapa, risco e regras de PvE e PvP. |
| [Espólios e progressão](#espólios-e-progressão) | Itens encontrados no jogo, experiência, missões e diário de habilidades. |
| [Facções e postos avançados](#facções-e-postos-avançados) | Controle territorial e postos de facção. |
| [Regras e suporte](#regras-e-suporte) | Regras da temporada, chamados e relatos de erros. |

### Primeiros passos

- Siga o passo a passo de [Como jogar no servidor](#como-jogar-no-servidor) e consulte [Status da conta][conta] para conferir seu personagem, profissão, abates e tempo de sobrevivência registrados.
- Se a conexão estiver instável, veja os endereços alternativos em [Proxy de Conexão][proxy].
- **Guia em preparação** — como configurar o chat de voz, escolher o microfone e definir a tecla para falar.

### Economia

- **Ganhar saldo.** Abates de zumbis rendem dólares do apocalipse. Abra a [Carteira][carteira] para conferir o saldo da conta e as movimentações registradas.
- **Transferir saldo.** Na seção **Enviar saldo**, localize o jogador, confira o destinatário e informe o valor antes de confirmar.
- **Comprar e receber.** Para compras de [itens][loja] ou [mobília][mobilia], mantenha seu personagem conectado para receber a entrega. Na [Loja de carros][garagem], você também pode selecionar o servidor e um ponto livre no mapa para receber o veículo.
- **Guias em preparação** — vendas e trocas entre jogadores, leilões e outras formas de negociar.

### Bases e safehouses

- **Solicitar uma área.** Abra [Safehouses][safehouses], escolha o personagem responsável e marque a área no mapa. Revise a prévia do custo e os avisos antes de enviar o pedido.
- **Consultar ou ampliar a base.** A mesma página mostra as solicitações e as bases registradas, além da opção de solicitar ampliação quando estiver disponível.
- **Guias em preparação** — construções permitidas, proteção de itens e animais, permissões de acesso e efeito da inatividade sobre a proteção.

### Veículos e trailers

- **Consultar um veículo registrado.** Abra [Meus Veículos][veiculos] para ver os detalhes do veículo e sua posição no mapa.
- **Comprar ou migrar.** Veja os modelos disponíveis na [Loja de carros][garagem]. Para movimentações entre servidores, consulte as opções em [Migração de Veículos][migracao].
- **Guias em preparação** — registro e proteção de veículos, permissões de uso, limites, inatividade, negociação entre jogadores e acesso ao interior de trailers e motorhomes.

### Zumbis e zonas

- **Planejar uma rota.** Consulte o [Mapa de regiões][mapa] antes de sair da base. As regiões têm regras de combate e características de zumbis próprias. Confira se o destino fica em área PvE ou PvP.
- **Guia em preparação** — legenda do mapa, níveis de risco e diferenças entre regiões.

### Espólios e progressão

- Consulte sua experiência em [Status da conta][conta] e veja os [eventos comunitários][eventos] e as [operações][operacoes] da temporada.
- Use a [Wiki de Itens][wiki] para consultar os itens catalogados pela plataforma.
- **Guias em preparação** — onde encontrar equipamentos, como funcionam as missões, como registrar ou recuperar experiência e como criar livros de habilidade.

### Facções e postos avançados

- A aba **Facções** do [ranking][jogador] mostra a classificação por controle territorial. Use o [Mapa de regiões][mapa] para planejar a exploração com o grupo.
- **Guias em preparação** — funcionamento das facções e regras de ocupação, manutenção e produção dos postos avançados.

### Regras e suporte

- Consulte os avisos e as regras vigentes no [Discord oficial][discord] antes de disputar territórios ou negociar com outros jogadores.
- Para relatar um erro, abra um [chamado de suporte][suporte]. Informe o servidor, o nome do personagem, quando aconteceu, o que você tentou fazer e o que ocorreu. Anexe capturas de tela quando ajudarem a mostrar o problema.
- Se o erro envolver uma compra ou transferência, inclua a movimentação correspondente da [Carteira][carteira] no chamado.

[inicio]: https://plataforma.apocalipse.cloud/
[entrar]: https://plataforma.apocalipse.cloud/login
[launcher]: https://plataforma.apocalipse.cloud/launcher/download
[virustotal-relatorio]: https://www.virustotal.com/gui/url/8a961f5c97f87002d56a2f2ebee752f0575705bdbac9fcd3f85b4c880fd0e96c
[virustotal-url]: https://www.virustotal.com/gui/home/url
[virustotal-busca]: https://www.virustotal.com/gui/home/search
[viewpoint-oficina]: https://steamcommunity.com/sharedfiles/filedetails/?id=3809306528
[jogador]: https://plataforma.apocalipse.cloud/player
[mapa]: https://plataforma.apocalipse.cloud/map-regions
[conta]: https://plataforma.apocalipse.cloud/account-status
[carteira]: https://plataforma.apocalipse.cloud/wallet
[loja]: https://plataforma.apocalipse.cloud/items/store
[mobilia]: https://plataforma.apocalipse.cloud/furniture
[garagem]: https://plataforma.apocalipse.cloud/garage
[safehouses]: https://plataforma.apocalipse.cloud/safehouses/claim
[veiculos]: https://plataforma.apocalipse.cloud/claimed-cars
[migracao]: https://plataforma.apocalipse.cloud/migration
[eventos]: https://plataforma.apocalipse.cloud/events
[operacoes]: https://plataforma.apocalipse.cloud/operations
[wiki]: https://plataforma.apocalipse.cloud/items/wiki
[suporte]: https://plataforma.apocalipse.cloud/support-tickets
[proxy]: https://plataforma.apocalipse.cloud/proxy
[discord]: https://discord.gg/Rj9jWTsFun
