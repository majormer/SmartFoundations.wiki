[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Painel Smart e HUD

Pressione **K** com um edifício suportado selecionado. As ferramentas do Smart compartilham uma janela, com os controles que se aplicam ao seu edifício atual.

![Abas de tarefas compartilhadas e controles de colocação alinhados](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Escolha uma tarefa

| Aba | Use-a para |
|---|---|
| **Escalonamento** | Repetir o edifício selecionado e editar sua grade, espaçamento, degraus, deslocamento e rotação |
| **Extensão** | Selecionar um módulo de fábrica correspondente existente, inspecionar objetos associados conectados e repeti-lo |
| **Caminhada** | Direcionar uma rota conectada, ou retomar um barramento compatível existente |
| **Atualizar** | Escanear infraestrutura existente, escolher um nível e revisar custos de substituição |
| **Restaurar** | Salvar/carregar Presets de Grade ou Módulos capturados |

As tarefas disponíveis seguem o edifício selecionado. Trilhos de Ferrovia e Caminhos de Veículo abrem Caminhada diretamente e não oferecem Escalonamento comum. Uma receita de tubulação bruta pode abrir Atualizar; para iniciar ou retomar uma caminhada de tubulação, equipe o **suporte empilhável** correspondente primeiro.

Mudar para Atualizar suspende uma caminhada ativa. Mudar para uma tarefa que descartaria um caminho não construído pede confirmação. Leia o aviso antes de continuar; recusar mantém o caminho.

## Colocação e configurações ao vivo

O Escalonamento mantém X/Y/Z em colunas alinhadas. Esses campos permanecem relativos ao edifício mesmo com os Controles Relativos ao Jogador ativados. As setas coloridas mostram as direções reais.

**Aplicar colocação imediatamente** controla a geometria da colocação. Quando desligado, edite a grade e as transformações, depois pressione **Aplicar** para atualizar a prévia do mundo. Aplicar não constrói nada. Fechar descarta edições de colocação não aplicadas. **Redefinir** redefine os controles de colocação.

Preferências de conexão, receitas de produção e os controles nativos de edifício aplicáveis são **configurações ao vivo**. Por exemplo, alterar o roteamento de tubulação reconstrói sua prévia imediatamente; a rotação do suporte de parede altera o próprio suporte. Eles são rotulados separadamente e não estão esperando pelo botão Aplicar da colocação. Verifique a prévia e a cotação de materiais antes de disparar a Ferramenta de Construção FICSIT.

## Ajuda e posição da janela

Passe o mouse sobre um pequeno botão **?** ao lado de um edifício ou rótulo de seção para obter ajuda. Clique para manter os detalhes expandidos; clique novamente para recolhê-los. Cada tarefa explica seu próprio fluxo de trabalho.

Arraste a barra de título com o botão esquerdo do mouse, ou use o gesto de arrasto existente com o botão direito. Um painel movido manualmente lembra sua posição entre saves. As configurações do mod oferecem uma redefinição de posição.

## HUD durante a construção

O HUD mostra o valor ativo, contagens de grade coloridas e dicas de controles relevantes. **Controles: Relativo ao Edifício** ou **Controles: Relativo ao Jogador** identifica como a roda do mouse e as teclas direcionais se comportam. O rótulo descreve os controles, não o tema visual selecionado.

Durante a Caminhada, o HUD identifica a família de rotas e o segmento atual. As dicas mudam para operações de rota, como avançar, virar e subir. Controles remapeados são refletidos nas dicas.

![HUD compartilhado e editor de Câmera com uma única ação Concluído / Bloquear](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## Mover, redimensionar e personalizar o tema do HUD

Entre no **Modo de Edição** do layout com **F8** por padrão, ou escolha **Editar layout do HUD após Retomar** nas configurações do mod. Arraste a barra de título do HUD para movê-lo e use sua alça de redimensionamento ou o campo Escala para alterar seu tamanho. Escolha entre os seis temas; a família de fontes multilíngue existente é mantida.

Com o Smart Camera instalado, a mesma sessão de edição inclui as janelas da câmera. **Concluído / Bloquear** salva as edições pendentes do HUD e do layout da câmera juntas. **Cancelar** ou Esc descarta as edições pendentes. A entrada normal de construção e o HUD de escalonamento comum retornam quando o editor é fechado.

A aparência do HUD e as posições dos painéis se aplicam **em todos os salvamentos da sua instalação**. O seletor Todos os salvamentos / Este salvamento do editor de Câmera aplica-se apenas às preferências da câmera. **Redefinir Aparência do HUD** restaura os padrões do HUD. Fora do Modo de Edição, o HUD está bloqueado e não intercepta cliques de construção.

Veja [Controles](pt-BR-Controls), [Smart Caminhada](pt-BR-Smart-Walking), [Smart Atualizar](pt-BR-Smart-Upgrade), [Smart Restaurar](pt-BR-Smart-Restore) e [Smart Camera](pt-BR-Smart-Camera).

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
