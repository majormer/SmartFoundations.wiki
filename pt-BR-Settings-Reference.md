[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Referência de Configurações

Esta página explica para que servem as configurações do Smart!. Os nomes podem variar ligeiramente entre versões.

Encontre-as no **Menu Principal → Mods → Smart!**. As alterações feitas aqui **persistem entre salvamentos e entre sessões**. (As teclas de atalho são separadas — veja [Controles](pt-BR-Controls).)

## Conexão Automática de Esteiras

Use estas configurações para controlar as prévias de esteiras.

- Ative ou desative a Conexão Automática de esteiras.
- Inclua logística estilo distribuidor, como divisores e unificadores.
- Escolha a versão principal da esteira.
- Escolha a versão da esteira para conexões de máquinas.
- Escolha o estilo de roteamento: padrão, curva ou reto.
- Escolha o tratamento de altura de conexão de máquina: **Somente Esteiras**, **Esteira vertical no Distribuidor** ou **Esteira vertical no Edifício**. Somente Esteiras é o padrão.
- Ative o comportamento de suporte de esteira empilhável.

## Conexão Automática de Tubulações

Use estas configurações para controlar as prévias de tubulações.

- Ative ou desative a Conexão Automática de tubulações.
- Escolha a versão principal da tubulação.
- Escolha a versão da tubulação para conexões de máquinas.
- Escolha o estilo de roteamento: automático, automático 2D, reto, curva, macarrão ou horizontal-para-vertical.
- Escolha o estilo do indicador de tubulação onde disponível.

As preferências de conexão são ao vivo: alterações de versão, estilo e roteamento atualizam a prévia imediatamente. A opção Aplicar do posicionamento controla a geometria da grade separadamente.

## Conexão Automática de Hipertubos

Um interruptor separado para prévias de hipertubos, independente da Conexão Automática de Tubulações.

- **Conexão Automática de Hipertubos** — ative ou desative a conexão automática de hipertubos. **Ligado por padrão.** (Adicionado na 33.1.0.)
- Escolha o modo de roteamento de hipertubos.

## Auto-Conexão de Energia

Use estas configurações para controlar as prévias de cabos de energia.

- Ative ou desative a Conexão Automática de energia.
- Escolha o modo de conexão.
- Defina o alcance da conexão.
- Reserve conexões de postes para que o Smart! não preencha todos os slots.
- **Conexão em Cadeia de Energia ao Escalonar** — quando Conectores de energia aprimorados estiverem desbloqueados, escalar uma fábrica ou gerador ao longo do eixo X do Smart conecta cada cópia diretamente à próxima em vez de puxar um poste para cada uma, correspondendo ao layout comum de manifold sem uma passada separada de Extensão. O Painel Smart pode substituí-lo para a construção atual, e o HUD relata a escolha efetiva. Ele respeita a capacidade disponível de cada conector. **Ligado por padrão.** (Adicionado na 34.2.0.)

## Conexão Automática de Projetos

Um interruptor separado para as junções entre cópias escalonadas dos seus **próprios** projetos — independente da Conexão Automática de Esteiras e Tubos acima, para que as cópias de projetos possam manter a fiação unida mesmo quando a conexão automática regular estiver desativada.

- **Conexão Automática de Junções de Projetos** — ative ou desative a conexão automática de esteiras, tubos, Hipertubos, trilhos, Caminhos de Veículos direcionados e conexões de energia elegíveis entre cópias escalonadas de projetos. **Ativado por padrão.** (Adicionado na 34.2.0.)

As conexões de junções de energia também exigem **Conexão Automática de Energia**. Cada cabo usa um soquete de poste de energia correspondente com capacidade disponível; fios internos e as duas faces de um conector de parede contam separadamente.

## Limite de segurança de posicionamento de projetos

O **Limite de segurança de posicionamento de projetos** em Comportamento de Construção está habilitado por padrão. Para um cliente multijogador remoto, ele bloqueia uma grade de Projetos estimada em mais de 2.000 edifícios, contando o original e todas as cópias. Você pode desabilitar essa configuração ao vivo para tentar uma colocação maior, com risco aumentado de travamento, desconexão e falha. As verificações normais de materiais, colocação e carga útil de construção ainda se aplicam. Construa em seções menores se uma colocação for recusada. Não é necessário recarregar o mundo.

## Padrões de Espaçamento de Projetos

Em **Comportamento de Construção**, use **Espaçamento Padrão X/Y/Z de Projetos (m)** para escolher a lacuna inicial para cada eixo de uma nova sessão de construção de projeto. Cada um tem como padrão **1 m** e aceita **0-100 m**. Zero permite encaixe rente; lacunas muito curtas podem não deixar espaço para junções de esteiras ou tubos.

As substituições de espaçamento do painel duram apenas para a sessão atual do projeto, incluindo colocações repetidas. Selecionar um projeto diferente ou guardar a ferramenta inicia uma nova sessão com seus padrões. Caudas de elevação não resolvidas elegíveis podem alinhar cópias empilhadas usando um espaçamento Z compartilhado e inclinações de esteira válidas nativas. Sem essas caudas, o espaçamento Z padrão permanece em uso. Veja [Projetos](pt-BR-Blueprints). As configurações são lidas em tempo real; não é necessário recarregar o mundo.

## Comportamento de Conexão Automática

- **Alcance de Logística Próxima** — quão longe divisores, unificadores, junções de tubos e orifícios de piso de tubos alcançam em direção às portas da fábrica ao conectar automaticamente. Diminua-o para impedir que a Conexão Automática alcance grupos de fábricas vizinhos. **Padrão de 25 m** (o comportamento fixo anterior). (Adicionado na 34.2.0.)

## Extensão

- Ative ou desative a Extensão.
- Ative ou desative a cópia de energia durante a Extensão, onde suportado.
- Encadeie a energia de edifício para edifício ao longo da faixa (uma vez que Conectores de energia aprimorados sejam desbloqueados).
- Encadeie a energia em fontes sem postes ao iniciar um novo manifold.

## Escalonamento

- O Bloqueio automático ao alterar grade trava o holograma após você modificar a grade, para que uma prévia grande não se mova acidentalmente. **Ativado por padrão** (desde a 32.1.2) — desative-o aqui se preferir que o holograma fique livre para reposicionar, e a tecla nativa de bloqueio libera qualquer trava individual.
- **Controles Relativos ao Jogador** — faz a construção seguir a direção para onde você está olhando em vez de eixos de bússola fixos: a roda do mouse aumenta a construção na direção para onde você está voltado, e o teclado numérico se torna uma bússola (para longe/para perto, direita/esquerda, cima/baixo). Aplica-se a escalonamento, espaçamento, degraus, deslocamento e rotação. **Desativado por padrão** — seus controles clássicos permanecem inalterados até você ativá-lo, e o Painel Smart sempre permanece em X/Y/Z fixos. Veja [Controles](pt-BR-Controls) para a análise completa. (Adicionado na 34.1.0.)
- **Toque para Alternar Modos de Transformação** — toque em uma tecla de transformação (Espaçamento, Degraus, Deslocamento, Rotação ou Receita em uma fábrica) para ativar esse modo; toque novamente para desativá-lo; toque em outra para mudar de modo. Feito para controles, Steam Deck e configurações de acessibilidade — os menus radiais/toque do Steam Input enviam toques rápidos e não conseguem manter uma tecla pressionada. Guardar, mudar de edifício ou abrir um painel sempre libera o modo. **Desativado por padrão** — o comportamento clássico de manter para usar permanece inalterado até você ativá-lo, e desativá-lo novamente o restaura instantaneamente. Veja [Controle & Steam Deck](pt-BR-Controller-and-Steam-Deck) para configurações de menu radial. (Adicionado na 34.2.0.)

## Incrementos de Rolagem

Encontrado em **Comportamento de Construção** nas configurações do mod. Quanto cada clique da roda do mouse altera uma transformação de grade. Esses quatro incrementos são compartilhados pelo Escalonamento de Grade, Extensão, Restauração e Caminhada Smart, então ajustá-los aqui altera a sensação em todos os lugares onde você rola para construir. (Adicionado na 33.5.3.)

- **Incremento de Espaçamento** (m) — metros de espaçamento adicionados por clique de rolagem (também espaçamento de Extensão e avanço de um segmento de Caminhada).
- **Incremento de Degraus** (m) — metros de degrau por clique (também elevação de um segmento de Caminhada).
- **Incremento de Deslocamento** (m) — metros de deslocamento por clique (também deslocamento de um segmento de Caminhada).
- **Incremento de Rotação** (graus) — graus de rotação por clique (também giro de um segmento de Caminhada).

Os padrões são 0,5 m e 5°. Os incrementos de distância aceitam 0,1–8 m; a rotação aceita 0,5–90°.

## Painel Smart

- **Aplicar colocação imediatamente** controla a geometria da grade/transformação. Quando desativado, Aplicar atualiza a prévia; fechar descarta edições de colocação não aplicadas.
- **Aplicar edições de segmento imediatamente** é o controle de geometria de Caminhada correspondente.
- Preferências de conexão, receitas e controles de construção nativos aplicáveis permanecem ativos e são rotulados separadamente.
- Um Painel movido manualmente lembra sua posição entre salvamentos; use a redefinição de posição para restaurá-la.

## Atualização Smart

- **Preservar grupos de demolição** tem como padrão Ligado. Substituições suportadas mantêm seu grupo original; desativá-lo pula a transferência do Smart sem remover a associação nativa.

## HUD

- Mostrar ou ocultar o HUD.
- Alterar a escala do HUD.
- Alterar a posição do HUD.
- Escolher um dos seis temas do HUD.
- Selecione **Editar layout de HUD após Retomar**, depois mova/redimensione, visualizar, salvar ou cancelar.
- **Redefinir Aparência do HUD** restaura os padrões. A aparência do HUD e as posições do Painel se aplicam a todos os salvamentos localmente; o escopo da Câmera não os altera.

## Escopos do Smart Camera 2.0

Em **Mods → Smart! Camera**, as visualizações aparecem automaticamente sob os nomes do mod fornecedor e da câmera, incluindo visualizações inativas. A visualização integrada da ferramenta de construção possui um controle de ativação independente. A posição por visualização é normalizada de 0 a 1, a resolução é de 64 a 2048 pixels por eixo, a escala é de 0,1 a 2, a taxa de captura é de 5 a 60/seg e o brilho é de -3 a +3 EV. As distâncias aplicáveis da câmera do edifício são de 5 a 50 m. As configurações da câmera são aplicadas imediatamente; visualizações ocultas por menus são atualizadas quando você Retoma. **Todos os salvamentos** atualiza apenas o campo editado em perfis globais e salvos existentes para essa câmera, incluindo o mundo atual. **Este salvamento** altera apenas o perfil de salvamento nativo atual. Campos não relacionados e outras câmeras permanecem intactos.

**Usar sugestões do mod** em Todos os salvamentos redefine essa câmera entre os salvamentos. **Usar configurações globais** em Este salvamento remove apenas a substituição atual. A redefinição de enquadramento/distância altera apenas esses dois campos. Edições de layout são visualizadas até o compartilhado **Concluído / Bloquear**; Cancelar descarta alterações pendentes de layout/HUD. Veja [Smart Camera](pt-BR-Smart-Camera).

## Setas

- Mostrar ou ocultar setas de direção.
- Ativar animação de órbita.
- Mostrar ou ocultar rótulos X/Y/Z.

---

_Última atualização: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
