[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Guia do jogador Smart Camera 2.0

> **Rascunho não lançado.** Preparado para o lançamento coordenado do Smart! 35.0.0. Este candidato não é compatível com o pacote atual do Smart! no SMR. O Smart Camera pode funcionar sozinho; a versão coordenada do Smart! é a 35.0.0.

O Smart Camera oferece visualizações adicionais durante a construção. Ele segue um holograma normal sem Smart!, aceita o enquadramento de grade/fronteira do Smart quando um Smart! compatível está engajado e permite que outros mods forneçam visualizações de câmera independentes. Ele não altera permissões de colocação, custos de recursos ou os dados de construção do seu mundo.

## Comece a usar

1. Carregue um jogo e selecione um edifício comum com a Ferramenta de Construção FICSIT. A visualização integrada segue esse holograma; esteiras verticais usam sua visualização de ponto final.
2. Com um Smart! compatível instalado e engajado, o Smart fornece sua visualização build-preview. Visualizações padrão/Smart equivalentes não aparecem duas vezes.
3. Abra **Mods → Smart! Camera** para configurar a visualização integrada e as câmeras registradas. Nomes amigáveis/câmeras de outros mods aparecem automaticamente após o registro no mundo carregado; não são necessários IDs digitados ou perfil manual.
4. Desative **Visualização integrada da ferramenta de construção** se você quiser apenas câmeras fornecidas por outros mods. Visualizações registradas têm controles de Ativação separados.

### Vista integrada com a assistência do Smart! desativada

![A vista integrada do Smart Camera acompanha um único holograma de Ventilador grande enquanto a assistência de construção do Smart! está desativada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

A vista integrada do Smart Camera acompanha um único holograma de Ventilador grande enquanto a assistência de construção do Smart! está desativada.

Neste exemplo, o Smart! está instalado, mas a assistência da sessão está desativada. A vista sobreposta é fornecida pelo próprio Smart Camera, e não pela câmera da grade do Smart!. Selecione o edifício novamente após desativar a assistência.

## Controles

| Controle padrão | Ação |
|---|---|
| `[` | Alterna o ângulo da câmera do edifício ativo, incluindo Desligado |
| Segure `]` + roda do mouse | Ajusta a distância da câmera do edifício; rolar para cima aproxima, para baixo afasta |
| `F8` | Entra no Modo de Edição de layout ao vivo |
| Arraste a barra de título de uma visualização | Move essa visualização registrada |
| Arraste qualquer canto em L | Redimensiona essa visualização registrada |
| **Concluído / Bloquear** | Salva as alterações de layout pendentes e retorna à construção |

Reatribua as três ações de Câmera na seção nativa **Opções → Teclas → Controles Smart! Camera**. Esses controles não exigem teclado numérico. Fora do Modo de Edição, a visualização não intercepta cliques comuns de construção. Mods que fornecem poses de câmera absolutas gerenciam seus próprios controles de mira; as teclas de ângulo/zoom da Câmera não os substituem.

## Ângulos e elevações

Os modos de construção são **Left45, Front45, Right45, Back45, TopDown, ForwardLevel** e apenas para elevação **Periscope**; **Off** oculta a visão do edifício. Periscope olha para fora a partir do ponto final da esteira vertical selecionada, ajudando a verificar sua direção e alinhamento ao definir a altura. Ele é ignorado ao alternar uma prévia comum que não seja de elevação. A distância ajustável da câmera do edifício é de 5–50m.

Uma substituição explícita de ângulo pode substituir o enquadramento automático de elevação. Para restaurar o comportamento automático sem perder seu layout, escolha **Usar enquadramento e distância do mod** no menu de ângulo para todos os salvamentos, ou **Usar enquadramento e distância globais** para este salvamento. Alterar apenas o layout preserva o enquadramento e a distância herdados.

## Mover e redimensionar visualizações

Pressione **F8** enquanto uma visualização estiver visível. Cada visualização ativa recebe seu título de mod/câmera e quatro alças de canto. Arraste para posicioná-la onde ajudar sua construção; solte para finalizar o gesto de prévia. A posição da câmera no mundo e a colocação nativa do holograma são independentes do retângulo da tela da sobreposição.

![Barra de título e alças de redimensionamento do layout ao vivo](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

O editor usa o último escopo **Todos os salvamentos / Este salvamento** selecionado, inicialmente Todos os salvamentos. Escolha **Todos os salvamentos / Este salvamento** no editor, ou escolha o escopo nas configurações da Câmera antes de **Editar layout de visualização após Retomar**. Alterar o escopo do editor mantém suas prévias atuais. Uma edição explícita em Todos os salvamentos inclui este salvamento e quaisquer outros perfis salvos existentes para essa câmera. Mover ou redimensionar com Todos os salvamentos selecionadas atualiza sua posição e tamanho através desses perfis. Outras configurações, como brilho ou Habilitado, mantêm seus próprios valores. Escolha Este salvamento para alterar o layout apenas para este mundo. Pressione **Concluído / Bloquear** para salvar todas as edições pendentes, ou **Cancelar** / Esc para descartá-las. Quando Smart! está instalado, as mesmas ações Concluído/Bloquear e Cancelar também completam sua prévia de aparência HUD; as preferências HUD ainda se aplicam entre salvamentos. Pressionar F8 novamente salva e sai. Visualizações inativas permanecem nas configurações, mas precisam de um alvo ativo para aparecer no editor de layout ao vivo.

## Configurações e persistência

Câmeras registradas mostram **Habilitado**, **Ativo/Inativo**, X/Y da tela, largura/altura, escala, taxa de atualização e brilho. Visões de edifício aplicáveis também mostram ângulo e distância. Os valores são aplicados ao vivo e salvos imediatamente; nenhuma recarga do mundo é necessária.

| Configuração | Significado e intervalo |
|---|---|
| Posição X / Y | Posição normalizada da tela 0–1 a partir do canto superior esquerdo |
| Largura / altura | Dimensões do alvo de renderização 64–2048 pixels por eixo |
| Escala | Escala de exibição 0.1–2; o tamanho efetivo da tela é dimensões × escala |
| Taxa de atualização | 5–60 capturas/seg; 20 é a sugestão padrão |
| Brilho | De -3 a +3 EV; valores positivos clareiam a imagem. Reduza se a imagem parecer desbotada. |
| Distância da visão do edifício | 500–5000cm (5–50m), quando o consumidor usa ângulos de edifício |

Comece com as sugestões do consumidor, depois ajuste apenas o necessário. Resoluções mais altas, taxas de atualização e mais visualizações ativas podem aumentar o custo de renderização.

**Todos os salvamentos** aplica o campo editado globalmente e às substituições salvas existentes dessa câmera. Por exemplo, desabilitar uma câmera em Todos os salvamentos a desabilita também no mundo atual, mesmo que você tenha salvo um layout lá anteriormente. Alterar o brilho não sobrescreve posições de janela salvas, e alterar a posição não reabilita uma câmera desabilitada. **Este salvamento** edita apenas o perfil do salvamento nativo carregado; outros salvamentos e valores globais ficam intactos. Edições posteriores usam o escopo que você escolher explicitamente. As preferências são locais à sua instalação/jogador; não são configurações replicadas para todos no servidor. Um nome de salvamento não é a chave de identidade, então não renomeie arquivos para gerenciar perfis da Câmera.

**Usar sugestões do mod** em Todos os salvamentos redefine o perfil completo dessa câmera em todos os salvamentos, incluindo suas substituições salvas. **Usar configurações globais** em Este salvamento remove apenas a substituição deste salvamento. Outras câmeras ficam inalteradas. A opção de herança de enquadramento/distância redefine apenas esses dois controles e preserva o layout. Perfis numéricos legados mantêm suas configurações explícitas até serem ajustados ou redefinidos.

## Múltiplos mods

Cada mod pode registrar várias câmeras com IDs de texto estáveis com namespace. Nomes amigáveis de mods e câmeras são visíveis mesmo quando a visualização está inativa. Um alvo ausente, uma visualização desativada ou um menu nativo aberto podem torná-la inativa sem remover sua entrada de configurações.

A **Câmera do Elevador Espacial** de referência incluída usa `SpaceElevatorCamera:player-look`. Sua origem permanece acima do Elevador Espacial nativo; girar o jogador rotaciona a visualização em 360°, e olhar para cima/baixo altera a inclinação. O movimento do jogador não a desloca. Sem elevador, não há visualização de referência renderizada. Este é um consumidor de exemplo separado, não um comportamento de Câmera integrado nem uma dependência de Smart!.

![O editor de layout mostra duas vistas independentes: a prévia de construção do Smart! e a Space Elevator Camera. As barras de título e alças dos cantos identificam as vistas em edição.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

O editor de layout mostra duas vistas independentes: a prévia de construção do Smart! e a Space Elevator Camera. As barras de título e alças dos cantos identificam as vistas em edição.

A pequena vista de construção mantém as duas prévias de ventiladores no enquadramento, enquanto a vista independente do Elevador Espacial mostra outra parte do mundo. Mova e redimensione cada janela separadamente no modo de edição; **Concluir / Bloquear** salva o layout escolhido.

## Menus, multijogador e solução de problemas

Menus nativos de pausa/interação ocultam as imagens e suspendem as capturas. Retomar restaura as visualizações elegíveis. O Modo de Edição é a exceção deliberada para que você possa ajustar retângulos ao vivo.

A renderização ocorre em cada cliente local, incluindo clientes standalone e multijogador; um servidor dedicado não renderiza essas visualizações. Use pacotes lançados correspondentes conforme exigido pelo gerenciador de mods. Saves comuns permanecem utilizáveis sem Câmera ou Smart!.

Se nenhuma visualização aparecer, verifique a lista de registro do mundo carregado, o estado Ativado, a alternância integrada, o alvo ativo e o ângulo (Desligado oculta uma visualização de edifício). Se o enquadramento da esteira vertical diferir das expectativas, restaure a herança de enquadramento/distância. Se a câmera de um consumidor desaparecer, esse mod pode não ter mais um alvo válido. Problemas específicos de hardware de tela preta na inicialização e relatórios mais antigos sobre o último edifício permanecem rastreados separadamente; este guia não promete que todos os problemas de gráficos/rede relatados sejam resolvidos.

Desenvolvedores: consulte o [guia da API do consumidor](pt-BR-Smart-Camera-Integration) e o [plugin de referência completo](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

---

_Última atualização: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (rascunho de lançamento)_

---

<!-- localized-navigation -->

**Smart!**

[Início](pt-BR-Home) · [Início Rápido](pt-BR-Quick-Start) · [Vídeos e Tutoriais](pt-BR-Videos-and-Tutorials) · [Controles](pt-BR-Controls) · [Controle e Steam Deck](pt-BR-Controller-and-Steam-Deck) · [Painel Smart e HUD](pt-BR-Smart-Panel-and-HUD) · [FAQ](pt-BR-FAQ) · [Galeria de Recursos](pt-BR-Feature-Gallery) · [Galeria de Construções](pt-BR-Buildable-Gallery)

**Recursos**

[Assistência Smart](pt-BR-Smart-Assistance) · [Escalonamento de Grade](pt-BR-Grid-Scaling) · [Transformações](pt-BR-Transforms) · [Conexão Automática](pt-BR-Auto-Connect) · [Conexão Automática com Esteira Vertical](pt-BR-Lift-Assisted-Auto-Connect) · [Grades de Esteira Vertical](pt-BR-Conveyor-Lift-Grids) · [Bombas d'água](pt-BR-Water-Extractors) · [Projetos](pt-BR-Blueprints) · [Extensão](pt-BR-Extend) · [Caminhada Smart](pt-BR-Smart-Walking) · [Restauração Smart](pt-BR-Smart-Restore) · [Atualização Smart](pt-BR-Smart-Upgrade) · [Demolição Smart](pt-BR-Smart-Dismantle) · [Smart Camera](pt-BR-Smart-Camera) · [Integração de Câmera para Criadores de Mods](pt-BR-Smart-Camera-Integration)

**Referência**

[Glossário](pt-BR-Glossary) · [Edifícios Suportados](pt-BR-Supported-Buildings) · [Referência de Configurações](pt-BR-Settings-Reference) · [Compatibilidade e Multijogador](pt-BR-Compatibility-and-Multiplayer) · [FAQ](pt-BR-FAQ) · [Histórico e Créditos](pt-BR-History-and-Credits) · [Apoie o Desenvolvimento](pt-BR-Support-Development) · [Solução de Problemas](pt-BR-Troubleshooting) · [Lista de Verificação de Capturas de Tela](pt-BR-Screenshot-Checklist)
