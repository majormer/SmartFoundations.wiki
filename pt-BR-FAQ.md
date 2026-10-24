[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# Perguntas Frequentes

Este FAQ é baseado no comportamento atual do Smart! e em perguntas comuns do Discord da era da reconstrução, começando com o lançamento público de 21 de outubro de 2025 para Satisfactory 1.1.

O Smart! foi reconstruído em fases. Se você lembra de um recurso estar ausente no final de 2025, ele pode ter retornado desde então.

## O Smart! Voltou ao Antigo Smart?

Sim. O conjunto de recursos original do Smart voltou, mas retornou peça por peça durante a reconstrução. Algumas versões posteriores também adicionaram novos recursos que o Smart original nunca teve.

Esses recursos não foram simplesmente copiados para frente. À medida que cada recurso retornava, ele era revisado, reconstruído para a versão atual do Satisfactory/Unreal e frequentemente aprimorado. Por exemplo, a Conexão Automática não recria mais apenas o antigo comportamento de esteira em linha reta: o Smart! agora gera splines de esteira adequados, e a família de Conexão Automática cresceu para incluir conexão automática de tubos e energia.

- 21 de outubro de 2025: O Smart! retornou com escalonamento de grade, espaçamento, degraus, deslocamento, HUD, setas e suporte a atalhos de teclado.
- 18 de novembro de 2025: A Conexão Automática de Esteiras retornou.
- 22-25 de novembro de 2025: A Conexão Automática de Tubos e Energia seguiu.
- 13 de dezembro de 2025: A Extensão retornou.
- 21 de fevereiro de 2026: A Atualização Smart e a Demolição Smart foram adicionadas como novos recursos.
- 23 de fevereiro de 2026: A Extensão Escalonada foi adicionada como um novo recurso, combinando escalonamento e Extensão de uma forma que o Smart original não suportava.
- 3 de maio de 2026: A Restauração Aprimorada Smart adicionou presets compartilháveis e restauração de topologia de Extensão.

Se um comentário antigo diz que "o Smart ainda não tem Extensão" ou "tubos ainda não são suportados", verifique a data. Isso era verdade durante parte da reconstrução, mas não para a versão atual.

## Alguma Coisa do Original Smart Ainda Está Ausente?

Não. No que diz respeito ao conjunto de recursos original do Smart, o atual Smart! restaurou os principais recursos que os jogadores lembram: escalonamento, transformações, conexão automática, Extensão, presets estilo Restauração e suporte a câmera companheira.

O multijogador em servidores dedicados — a última grande peça — foi lançado na versão 32.0.0.

## O Smart! É Um Mod De Trapaça?

Não. O Smart! usa construções normais do Satisfactory e custos de materiais normais.

O mod foi feito para remover o trabalho repetitivo de posicionamento, não para burlar a progressão. Ele deve construir apenas coisas que você poderia posicionar manualmente, e os presets compartilhados são verificados contra seus desbloqueios atuais antes de poderem ser importados ou aplicados.

## Posso Remover O Smart! De Um Save?

O Smart! foi projetado para deixar construções nativas do jogo para trás. Sua fábrica não deve depender de construções exclusivas do Smart para carregar.

Salve antes de alterar qualquer configuração de mods. Se você usou o Smart Camera, remova esse mod companheiro separadamente.

## O Smart! Funciona Em Multijogador?

Sim. O Smart! funciona em multijogador em servidores dedicados (Windows e Linux). Todos os recursos — escalonamento, Conexão Automática, Extensão, Caminhada Smart, Atualização Smart, Restauração Smart e Demolição Smart — funcionam quando você joga como cliente, com custos de construção normais, e tudo o que o Smart! posiciona é uma construção padrão replicada que outros jogadores podem ver, usar e demolir.

Instale a mesma versão do Smart! no servidor e em todos os clientes; o Gerenciador de Mods os mantém correspondentes. O multijogador é mais recente que o single-player, então se algo se comportar de forma diferente em uma sessão do que sozinho, por favor, reporte. Veja [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer).

## O Smart! Vai Funcionar Com Satisfactory 1.2?

O Smart! 35.0.0 tem como alvo o Satisfactory 1.2.4 / CL 502094 ou mais recente com SML 3.12.x. Versões antigas do jogo não são suportadas; atualize o jogo e os mods juntos.

## Por Que O Smart! Não Carrega No Meu Servidor Dedicado Após Atualizar Para 1.2?

A partir do Satisfactory 1.2, todos os mods, exceto o SML, devem estar em `FactoryGame/Mods/GameFeatures/` em vez do layout plano `FactoryGame/Mods/` usado na 1.1. O Satisfactory Mod Manager move seus mods existentes para a nova pasta automaticamente quando os atualiza para a 1.2, mas se você implantar no seu servidor dedicado manualmente (copiando arquivos você mesmo em vez de deixar o Gerenciador de Mods gerenciar o servidor), essa mudança não acontece sozinha. O servidor continua procurando no local antigo, o mod falha ao carregar e qualquer mod companheiro que dependa dele (como o Smart Camera) também falha.

Correção: mova `Mods/SmartFoundations` para `Mods/GameFeatures/SmartFoundations` no servidor manualmente (crie a pasta `GameFeatures` se estiver ausente), ou deixe o Gerenciador de Mods cuidar da implantação no servidor para que isso aconteça automaticamente em cada atualização.

## Por que meus controles não fazem nada?

Verifique as coisas simples primeiro:

- Você está segurando a Ferramenta de Construção FICSIT.
- Você tem um holograma de construção ativo.
- O controle ainda está vinculado em Opções > Vinculações de Teclas > "Controles do Mod Smart!".
- Você não está digitando em uma caixa de pesquisa ou outra interface.
- O item selecionado é compatível com o recurso Smart que você está tentando usar.

Smart! também mostra dicas de vinculação de teclas da Ferramenta de Construção FICSIT para muitas ações, e essas dicas seguem suas vinculações atuais.

## Por que a roda do mouse gira em vez de escalar?

Isso é normal. Smart! deixa a roda do mouse para a rotação padrão do jogo, a menos que um modo ou modificador Smart esteja ativo.

Modificadores padrão da roda do mouse:

- Segure `X` para ajustar X.
- Segure `Z` para ajustar Y.
- Segure `X + Z` para ajustar Z.
- Segure `;` para Espaçamento.
- Segure `I` para Degraus.
- Segure `Y` para Deslocamento.
- Segure `,` para Rotação.

Você também pode usar o Painel Smart com `K` se preferir controles visíveis.

## Por que `K` abre o Painel de Atualização em vez do Painel Smart?

Smart! usa `K` para controles em estilo de painel, mas o painel depende do que você está segurando.

K abre uma janela compartilhada cujas tarefas seguem o item de construção selecionado. Um tubo, esteira ou fio pode abrir por padrão em Atualizar. Uma esteira vertical também suporta Escalonamento. Trilhos e Caminhos de Veículo abrem por padrão em Caminhada. Use as abas disponíveis; tarefas indisponíveis explicam o que é necessário.

Postes de energia e conectores de parede abrem intencionalmente o Painel Smart para que você possa escalá-los. Para atualizar postes de energia ou conectores de parede, abra a Atualização Smart a partir de um fio/cabo elétrico ou use os modos de escaneamento do painel.

## Posso segurar ou ajeitar uma grade Smart?

Sim. Smart! funciona com Segurar e Ajeitar padrão do Satisfactory. Segure o holograma pai (padrão `H`) e ajeite-o com as teclas de seta, e toda a grade Smart se move com o pai — as cópias acompanham. A levitação padrão enquanto segurado funciona da mesma forma. (Ajeitar e levitar são recursos da ferramenta de construção padrão, não recursos Smart!; Smart! apenas faz a grade seguir o pai segurado.)

Smart! também tem uma configuração **Auto-Segurar** que trava o holograma automaticamente após você alterar a grade, para que uma grande prévia não se desloque. Você pode liberar esse bloqueio com a tecla Segurar padrão.

## Qual é o problema do Ajeitar Infinito?

**Corrigido na v33.2.0.** Versões antigas do Smart! tinham um conflito com o Ajeitar Infinito: segurar um modificador Smart! (X/Z) para escalar uma grade também podia girar o holograma ao mesmo tempo, porque o bloqueio temporário próprio do Smart! no edifício era lido pelo Ajeitar Infinito como "pronto para girar com a roda". A partir da v33.2.0, o Smart! só reivindica a roda do mouse para os momentos em que está realmente gerenciando o edifício (um modificador pressionado, ou Auto-Segurar mantendo uma grade escalada fixa) — um edifício que você trava manualmente ainda funciona com o Ajeitar Infinito exatamente como sempre funcionou.

Se você estiver na v33.2.0 ou posterior e ainda vir comportamento estranho da roda/rotação com o Ajeitar Infinito ou outro mod da ferramenta de construção instalado, por favor, reporte — isso seria um novo conflito, não o descrito acima.

## Por que a Conexão Automática pulou esteiras, tubos ou energia?

A Conexão Automática só constrói conexões que ela considera válidas.

Razões comuns para pular uma conexão:

- A Conexão Automática está desativada globalmente ou para esse tipo de conexão.
- A desativação da sessão foi acionada pelo comportamento de toque duplo `Num 0`.
- O nível selecionado está bloqueado, indisponível ou não é o que você esperava.
- O conector está muito longe.
- O ângulo é inválido para a colocação padrão de esteira, tubo ou fio.
- Um poste de energia está sem slots de conexão livres.
- O item de construção tem uma disposição de conectores que o Smart! ainda não entende com segurança.

Tente um pequeno layout de teste com as mesmas peças. Se o layout pequeno funcionar, o problema geralmente é distância, ângulo, direção do conector ou capacidade do poste.

## Por que a Extensão não inicia?

A Extensão precisa de uma fonte válida e de um item de construção selecionado correspondente.

Verifique:

- A Extensão está ativada.
- Você está segurando o mesmo tipo de edifício para o qual está mirando.
- A fonte é um edifício de produção ou um alvo de Extensão suportado.
- O layout da fonte tem espaço na direção da extensão.
- As esteiras, tubos ou peças de energia conectadas formam um layout que o Smart! pode clonar com segurança.
- Você não desativou temporariamente a Conexão Automática e a Extensão com toque duplo `Num 0`.

Algumas peças se tornaram suportadas mais tarde do que a própria Extensão. Por exemplo, postes de energia, buracos no chão, buracos na parede, válvulas e bombas foram melhorados após o primeiro lançamento da Extensão.

## Posso escalar a Extensão?

Sim. A Extensão Escalada foi introduzida em 23 de fevereiro de 2026.

Ative a Extensão em uma fonte válida e, em seguida, use o escalonamento X/Y para adicionar cópias e linhas. O escalonamento Z adiciona camadas verticais, e o espaçamento Z define o intervalo entre os andares. Cada camada repete o módulo horizontal; o Smart! não conecta automaticamente esteiras ou tubulações entre andares.

## O Smart! pode construir rotas de esteiras ou tubulações que fazem curvas ou sobem declives?

Sim. O modo Caminhada do Smart coloca uma rota conectada de esteira ou tubulação que faz curvas, sobe declives e roteia até um destino, em vez de uma grade reta e uniforme.

Segure um Suporte empilhável de Esteira (para esteiras) ou um Suporte empilhável de Tubulação (para tubulações), pressione `K` para abrir o Painel do Smart e, em seguida, escolha a aba **Caminhada**. Direcione o segmento principal para frente, uma peça por vez, usando os controles de escalonamento existentes, e dispare a Ferramenta de Construção FICSIT para construir toda a rota de uma vez, ao custo normal.

Funciona em modo de um jogador e como cliente em um servidor dedicado. Veja [Caminhada do Smart](pt-BR-Smart-Walking).

## Por que as Mineradoras ou alguns Construíveis Especiais não são suportados?

O Smart! foca em coisas que podem ser multiplicadas com segurança sem alterar as regras do jogo.

Extratores de recursos, como as Mineradoras, são restritos porque sua colocação depende de nós de recursos fixos no mundo.

As Bombas d'água suportam escalonamento horizontal, Extensão e Restauração, com validação de profundidade da água e terreno em cada filho. O escalonamento vertical permanece desativado. As Mineradoras podem ser atualizadas em seus nós de recursos nativos usando a Atualização do Smart. Alguns outros construíveis especiais são restritos quando sua colocação depende de pontos de encaixe, estado do mundo ou comportamentos padrão que não são seguros para clonar como edifícios de fábrica normais.

## A Atualização do Smart é segura?

A Atualização do Smart foi criada para atualizações em lote, mas grandes redes de esteiras são complicadas.

Para esteiras e esteiras verticais, as versões atuais reconstruem rotas de esteiras conectadas com mais cuidado do que as primeiras versões da Atualização do Smart. Ainda assim, faça um salvamento antes de atualizações muito grandes e dê um momento ao jogo após a conclusão da atualização.

O painel de Triagem era uma ferramenta temporária em uma versão anterior para reparar salvamentos corrompidos. Ele não está mais disponível. Versões antigas do Smart! que o incluíam são incompatíveis com Satisfactory 1.2.

Se você encontrar um travamento ou problema de esteira parada, inclua o modo de atualização usado, o tamanho aproximado da rede, a versão do Smart! e se o problema persiste após salvar/reiniciar.

## O que é a Demolição do Smart?

A Demolição do Smart agrupa edifícios colocados juntos pelo Smart! para que você possa demolir o grupo de uma vez, assim como faria com um Projeto colocado.

Use o modo de Demolição de Projetos do jogo para selecionar e remover o grupo.

## O Smart Camera faz parte do Smart!?

O Smart Camera é um mod complementar.

Ele fornece uma câmera de construção em picture-in-picture para construção de precisão. O Smart Camera 2.0.0 ou superior suporta visões independentes da ferramenta de construção, múltiplas visões de câmera e edição de layout ao vivo. Ao usar ambos os mods juntos, use o Smart! 35.0.0 ou superior e o Smart Camera 2.0.0 ou superior.

Controles padrão do Smart Camera:

- `[` alterna o modo de câmera.
- Segure `]` e use a roda do mouse para dar zoom.
- `F8` abre a edição compartilhada de layout de HUD/câmera; Concluído / Bloquear salva as alterações pendentes.

As edições de câmera em Todos os salvamentos incluem as substituições salvas existentes para essa câmera; Este salvamento afeta apenas o mundo atual. A aparência do HUD é sempre global para sua instalação local. Veja [Smart Camera](pt-BR-Smart-Camera).

## O que devo incluir em um relatório de bug?

Inclua detalhes suficientes para que outra pessoa possa recriar a configuração:

- Versão do Smart!.
- Versão do SML e do jogo.
- Um jogador, host, cliente ou servidor dedicado.
- O construível exato que você estava segurando.
- O recurso envolvido: Escalonamento, Conexão Automática, Extensão, Atualização do Smart, Restauração ou Smart Camera.
- Tamanho da grade e espaçamento, se relevante.
- Capturas de tela ou um vídeo curto.
- Relatório de travamento ou log, se houver.
- Se o Ajeitar Infinito, Contínua Infinita ou outro mod de ferramenta de construção está instalado.

Para problemas de Extensão ou Conexão Automática, inclua uma captura de tela do layout da fonte antes de colocar.

---

_Última atualização: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (rascunho de lançamento)_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
