# Apocalipse [BR]

Seja Bem vindo ao Apocalipse [BR]! O servidor brasileiro mais dinâmico de Project Zomboid. Explore Knox County em regiões PvE e PvP, monte sua base e use o saldo dos abates de zumbis para comprar itens, mobília e veículos pela plataforma.

**UTILIZE O SUMÁRIO AO LADO PARA NAVEGAR ENTRE TÓPICOS**

# Login na plataforma

Ao clicar em **Entrar com a Steam**, seu navegador abre a página oficial da Steam (`steamcommunity.com`). É lá que você entra na sua conta e confirma o acesso. A Steam cuida de toda a autenticação, incluindo a senha e a verificação pelo Steam Guard, quando ativado. Suas credenciais ficam com a Steam.

Depois da confirmação, a Steam redireciona você de volta ao Apocalipse [BR]. A plataforma valida a confirmação com a Steam e usa o seu SteamID para identificar sua conta no servidor. 

Para exibir seu perfil, a plataforma usa o nome de exibição, o avatar e o link do perfil da Steam. O login da plataforma dispensa seu nome real, e-mail, telefone e documentos.

**A equipe do Apocalipse [BR] nunca pede dados pessoais ou credenciais Steam pelo chat do jogo, pelo Discord ou em chamados de suporte.** Digite sua senha e seus códigos de segurança **SOMENTE NA PÁGINA OFICIAL DA STEAM**.

[Entrar com a Steam][entrar] - [Política de privacidade][privacy]


# Como jogar no servidor

ATENÇÃO ⚠️ PARA ENTRAR NO SERVIDOR ENTRE NA VERSÃO CORRETA: 
- NA STEAM, CLICAR COM BOTÂO DIREITO NO PROJECT ZOMBOID > PROPRIEDADES - VERSÕES E BETAS > SELECIONE "Versão Pública Padrão". Só é necessário caso você tenha instalado alguma versão diferente.
![Opção Versão pública padrão na aba Versões e betas do Project Zomboid na Steam](assets/versao.jpg)
- REMOVA TODOS OS MODS POR MEIO DO CLIENT DA STEAM, PARA EVITAR CONFLITOS AO CONECTAR NO SERVER

### Conecte diretamente

1. #### Dentro do jogo, clique em "Multijogador" > "Adicionar servidor"
2. #### Digite: 
    - Nome: Apocalipse BR
    - IP: apocalipse.cloud 
    - Porta: 16261
3. #### Salvar

    ![Configuração do servidor](assets/server-config.png)

4. #### Adicione uma nova conta com o usuário e senha desejados e conecte

# Launcher Apocalipse [BR] (RECOMENDADO) 

O Launcher Apocalipse [BR], **configura e prepara** mods java para os clients, de acordo com o perfil escolhido, oferece uma grande variedade de ajustes de desempenho para melhorias de FPS no seu jogo e possui a capacidade de realizar o seu login no servidor sem necessidade de senha.

O Launcher possui integração nativa com a Steam e utiliza essa integração para associar o seu login Steam com o seu personagem no servidor automaticamente. **Você loga de maneira mais segura, sem digitar senhas**.

Apenas disponível para windows até então, mas pode ser compilado para Linux.

### Baixar, instalar e jogar no Windows

1. [Entre na plataforma com a Steam][entrar] antes de abrir o launcher. Use a mesma conta Steam com que você joga Project Zomboid. Esse primeiro acesso registra seu SteamID na plataforma para o login automático.

2. Na plataforma, clique em [Baixar para Windows (.msi)][launcher]. Abra o arquivo baixado, conclua a instalação e abra o **Apocalipse [BR] Launcher** pelo menu Iniciar.

3. Siga as instruções de configuração inicial, caso necessário identifique a pasta de instalação do Zomboid manualmente. O launcher depende da Steam aberta e logada na sua conta.

4. Na aba **Project Zomboid**, selecione o perfil desejado e clique em **Atualizar e Jogar**. Aguarde a preparação dos mods e, quando o jogo abrir, selecione o servidor Apocalipse [BR] no menu do jogo. 

**O primeiro login manual é sempre necessário, pois o login automático depende do download dos mods do servidor.**

### Problemas comuns de download e instalação

É comum em máquinas com Windows SmartScreen padrão terem os seguintes bloqueios:
1. #### "O Arquivo Normalmente não é baixado"

    ![Arquivo Normalmente não é baixado](assets/download-edge.jpg)
    - Clique no botão "..." indicado na imagem acima

    ![Arquivo Normalmente não é baixado](assets/download-edge-relatar-seguro.jpg)
    - Clique na opção "Manter"

    ![Arquivo Normalmente não é baixado](assets/download-edge-relatar-seguro-manter.jpg)
    - Expanda a opção do botão "Excluir" e selecione "Manter mesmo assim"

2. #### O SmartScreen Protegeu seu PC
    ![More Info](assets/smartscreen.jpg)
    - Clique no link "More info", ou "Mais informações" em português

    ![Run anyway](assets/smartscreen-runanyway.jpg)
    - Clique na opção "Run anyway" ou "Executar mesmo assim" em português


### Verificar o link de download no VirusTotal

Relatórios da plataforma **VirusTotal** sobre o Launcher do Apocalipse [BR]

- [Consultar o relatório do link oficial no VirusTotal][virustotal-relatorio].
- [Enviar a URL para análise no VirusTotal][virustotal-url]. Se o relatório tiver expirado, cole `https://plataforma.apocalipse.cloud/launcher/download` na aba **URL**.

O link oficial redireciona para o instalador da versão mais recente. Para consultar o relatório do arquivo `.msi` que você baixou, [pesquise o SHA-256 do arquivo no VirusTotal][virustotal-busca]. Caso prefira, você também pode fazer o upload do instalador para o VirusTotal e validar diretamente o arquivo.

As proteções do windows são comuns para instaladores "Não assinados" em geral, essas permissões só precisam ser habilitadas uma única vez, o Launcher é preparado para atualizar automaticamente.

### Atualizações automáticas do launcher

Ao abrir, o launcher procura uma nova versão. Quando a atualização estiver pronta, feche o jogo e selecione **Atualizar e reiniciar**. 

Confirme a solicitação do Windows, se aparecer, e aguarde o launcher reabrir. Se a atualização falhar, você pode [baixar o instalador atual][launcher] e executá-lo manualmente.

![Aviso de nova versão com a opção Atualizar e reiniciar no launcher](assets/auto-update.jpg)

### Otimizações e mods Java autorizados

O launcher dispõe de várias configurações para otimizar uso de memória, processamento e, no geral, melhorar FPS dos clients. 

Em **Opções → Otimizações ApocBR**, passe o mouse sobre cada opção para ver o que ela muda. As alterações valem na próxima vez que você iniciar o jogo.

![Otimizações clients](assets/otimicazoes.jpg)

Ao clicar em **Atualizar e Jogar**, o launcher baixa e verifica os mods da Oficina previstos no perfil e prepara automaticamente os mods Java autorizados e suas dependências, como o ZombieBuddy. 

Os perfis de mods java como o [Viewpoint](#viewpoint) ajustam automaticamente as otimizações que precisam ficar desativadas por compatibilidade.

## Viewpoint

O Apocalipse [BR] oferece **suporte nativo ao Project Viewpoint**. Tanto viewpoint quanto outros mods java mod opcionais que permite explorar Project Zomboid de uma forma completamente diferente.

Para usufruir da configuração automática do Viewpoint, utilize o [Launcher do Apocalipse BR][launcher] com alguma das opções de perfil "Viewpoint", a depender de quais mods você deseja utilizar.

![Perfis de mod java](assets/perfis.jpg)

Novos mods java que forem suportados pelo server serão disponibilizados automaticamente via Launcher.

## Carteira e lojas

Entre com a Steam para usar os serviços da plataforma. Nas compras com dólares do apocalipse, a **carteira pertence à sua conta Steam** e a entrega vai para o **destino indicado na compra**.

| Na plataforma | O que você pode fazer |
| --- | --- |
| [Carteira][carteira] | Consultar o saldo em dólares do apocalipse (₳), ver movimentações e compras e enviar saldo a outro jogador. |
| [Loja de itens][loja] | Comprar itens do catálogo do servidor para receber no personagem conectado. |
| [Loja de mobília][mobilia] | Comprar mobília para receber no personagem conectado. |
| [Loja de carros][garagem] | Comprar veículos e escolher entre entrega na posição do personagem online ou em um ponto do mapa. |
| [Status da conta][conta] | Consultar seu personagem e sua experiência, alterar a senha do jogo ou usar **Unstuck** se o personagem ficar preso. |

Créditos na carteira são possíveis de adquirir por meio de:
- Abates de Zumbis
- Vendendo itens no mercado
- Quests
- Doações

## Temporada e comunidade

O servidor possui funcionalidade dinâmicas.

- [Eventos comunitários][eventos] — confira as atividades anunciadas e os detalhes de cada evento. Eventos financiado por jogadores para aumentar XP e Drop de itens
- [Rankings][jogador] — acompanhe o topo dos rankings em abates, tempo de sobrevivência e controle territorial por facção.
- [Discord oficial][discord] — acompanhe avisos, consulte as regras vigentes e converse com a comunidade.
- [Operações][operacoes] — (EM DESENVOLVIMENTO) consulte as operações que estão agendadas.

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
- Se a sua conexão com o server estiver instável, consulte nosso sistema de [Proxy de Conexão][proxy]. Ou confira o tópico de Proxy no guia.

#### Fiz login no jogo, e agora?

- Apenas jogue! Não é obrigatório realizar login no site ou utilizar o launcher. Todos os sistemas da plataforma são opcionais, o Apocalipse [BR] é gratuito e sempre será.

### Economia

- **Você ganha saldo** Por meio de abates de zumbis, conclusão de Missões (Quests) e pela venda de itens no mercado. Abra a [Carteira][carteira] para conferir o saldo da sua conta e todas as movimentações registradas.
- **Para transferir saldo para outro usuário** Na seção "**Enviar saldo**", localize o jogador pelo Username do jogo, confira o destinatário e informe o valor antes de confirmar.
- **Comprar e receber pelo site** Para compras de [itens][loja] ou [mobília][mobilia], mantenha seu personagem conectado para receber a entrega. Na [Loja de carros][garagem], você também pode selecionar o servidor e um ponto livre no mapa para receber o veículo.
- **Guias de mercado in-game** — vendas e trocas entre jogadores, leilões e outras formas de negociar podem ser encontrados na sessão de Guias de Mods.

### Bases e safehouses

- **Para solicitar uma área de safehouse** Abra a página [Safehouses][safehouses], marque a área desejada no mapa. Revise a prévia do custo e os avisos antes de enviar o pedido.
- **Consultar ou ampliar a base.** A mesma página mostra o histórico das solicitações e da sua Safehouse registrada, além da opção de solicitar ampliação quando estiver disponível.
- **Inatividade de safehouse** — safehouses são apagadas após 14 dias consecutivos sem o login do proprietário

- **Não é permitido** — Safehouses que cruzem estradas, lojas, postos de gasolina, setores industriais, estação de polícia, acampamentos militares.

- **É permitido** — Safehouse em prédio, hotéis, setores industriais vazios (sem loot), fazendas, safehouse avulsas

### Veículos e trailers

O Servidor dispõe de um mod próprio de Claim de veículos, para verificar cada um:

- **Consultar um veículo registrado.** Abra [Meus Veículos][veiculos] para ver os detalhes do veículo e sua posição no mapa.
- **Comprar veículos.** Veja os modelos disponíveis na [Loja de carros][garagem].
- **Inatividade de Claim de veículos** — Caso o veículo passe mais de 7 dias sem que o dono **Chegue próximo ao veículo**, a claim pode ser contestada
- **Armaduras** — Consultar nos guias de Mods

### Zumbis e zonas

As regiões controlam diretamente as propriedades de cada zumbi. Zumbis mais fortes e/ou com bônus podem dar pontos de kill extras.

| Zumbi | N° de Kills |
| --- | --- |
| Zumbi normal | +1 |
| Sprinter | +4 |
| Zumbi Resistente | 1 base + 1 para cada 2 hits consumidos |
| Sprinter Resistente | 4 base + 1 para cada 2 hits consumidos |
| Monstro de Silent Hill | 3 base + 1 para cada 2 hits consumidos |
| Pyramid Head | 3 base +10 |
| Nemesis, MrX | +50 |

1 ponto de kill = 1 crédito

### Progressão do personagem

A progressão do servidor possui várias frentes, para construção, craft, farm, roleplay, PvP, com destaque para os principais tipos de progressão:

- Nível máximo de skills: 20
- XP base 1x, força e fitness 1.25x
- Diário para recuperar XP
- Drops de itens de XP
- Lifestyle: Hobbies
- Craft de vacinas por meio de pesquisa
- Painéis Solares
- Armaduras e equipamentos nos carros
- Craft de Armas e munições
- Conquista e controle de território
- Quests Semanais, trilhas de profissão, histórias
- Quests secretas para descobrir com a gameplay
- Segredos no mapa, caça à tesouros
- Rankings
- Aparências
- Criação de Abelhas
- Crafts de armas e bolsas lendárias
- Construções de qualquer tile, porões

E muito mais!

Consulte nossos Guias de Mods para verificar como cada elemento desses funciona e como interagir com cada um.

### Facções e postos avançados

- A aba **Facções** do [ranking][jogador] mostra a classificação por controle territorial. Use o [Mapa de regiões][mapa] para planejar a exploração com o grupo.
- **Guias em preparação** — funcionamento das facções e regras de ocupação, manutenção e produção dos postos avançados.

### Regras e suporte

- Consulte os avisos e as regras vigentes no [Discord oficial][discord] antes de disputar territórios ou negociar com outros jogadores.
- Para relatar um erro, abra um [chamado de suporte][suporte]. Informe o servidor, o nome do personagem, quando aconteceu, o que você tentou fazer e o que ocorreu. Anexe capturas de tela quando ajudarem a mostrar o problema.
- Se o erro envolver uma compra ou transferência, inclua a movimentação correspondente da [Carteira][carteira] no chamado.

## Exclusividade Apocalipse [BR]

Confira abaixo funcionalidades, ferramentas, mods, e sistemas que o servidor dispõe para os usuários de maneira exclusiva que nenhum outro servidor oferece.

### Como utilizar o Proxy
### Auto-atendimento de Softwipe
### Junkebox
### Meus veículos

[inicio]: https://plataforma.apocalipse.cloud/
[entrar]: https://plataforma.apocalipse.cloud/login
[privacy]: https://plataforma.apocalipse.cloud/privacy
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
