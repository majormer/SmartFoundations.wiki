[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Solução de Problemas

Para perguntas comuns mais amplas do Discord e histórico de versões, veja a [FAQ](pt-BR-FAQ).

## Controles do Smart! Não Fazem Nada

Verifique:

- Você está segurando a Ferramenta de Construção FICSIT.
- Você tem um holograma de construção ativo.
- Os controles do Smart! ainda estão vinculados em Opções > Vinculação de Teclas > "Controles do Mod Smart!".
- Você não está digitando em uma caixa de pesquisa ou outra interface.
- O mod Smart! está ativado.

Tecla padrão do painel: `K`.

## A Roda do Mouse Gira em Vez de Escalonar

Isso é esperado quando nenhum modo Smart está ativo. O Smart! deixa a roda do mouse para a rotação padrão do jogo, a menos que você esteja segurando um modificador ou tecla de modo Smart.

Para escalonar com a roda do mouse:

- Segure `X` para X.
- Segure `Z` para Y.
- Segure `X + Z` para Z.

Para ajustar transformações com a roda do mouse:

- Segure `;` para Espaçamento.
- Segure `I` para Degraus.
- Segure `Y` para Deslocamento.
- Segure `,` para Rotação.

## Conexão Automática Ignorou Algo

A Conexão Automática ignora conexões quando não consegue realizá-las com segurança.

Quando isso acontece, o HUD do Smart! mostra um breve resumo enquanto você mira — por exemplo, *"2 conexão(ões) de esteira ignorada(s): inclinação excessiva"* — para que você veja que algo não se conectou e por quê. Alguns caminhos da Conexão Automática omitem a conexão inválida; fluxos de trabalho que exigem uma rota completa validada podem bloquear toda a colocação. Leia a mensagem de prévia atual e o custo de materiais.

Esteiras e tubulações se conectam em qualquer lugar onde o próprio jogo permitiria que você colocasse uma manualmente, então "inclinação excessiva" ou "forma inválida" agora só aparece quando a esteira ou tubulação realmente não pode ser roteada — não apenas porque os conectores estão em um ângulo estranho. Se uma conexão for ignorada, geralmente significa que a mesma esteira ou tubulação manual também não seria construída.

Motivos comuns:

- A Conexão Automática está desativada.
- A configuração de nível não está correta.
- O conector está **muito longe**.
- A esteira está **muito inclinada** para ser construída (o próprio jogo rejeitaria a esteira).
- A forma da esteira é **inválida** (a curva roteada não pode ser construída).
- A direção do conector é incompatível.
- Uma **faixa** entre distribuidores não pôde ser concluída.
- O poste de energia não tem slots de conexão livres.

Se uma conexão for ignorada por inclinação excessiva ou distância excessiva, mover a grade um pouco mais longe do edifício, ou reduzir a diferença de altura entre os níveis, geralmente traz a conexão para dentro do alcance. Tente colocar um layout de teste menor para ver qual parte está confundindo a prévia.

## Extensão Não Inicia

Verifique:

- A Extensão está ativada.
- Você está mirando em um edifício de origem existente.
- Você está segurando um item de construção correspondente.
- Há espaço na direção que o Smart! está tentando estender.
- Você não tocou duas vezes em `Num 0` para desativar a Conexão Automática e a Extensão do Smart para a sessão.

## Atualização do Smart Parece Travada ou Arriscada

Para grandes atualizações de esteiras e esteiras verticais, aguarde um momento após a conclusão da atualização. Redes de esteiras podem levar tempo para estabilizar.

Se os diagnósticos ainda parecerem ruins após uma atualização muito grande, salve e recarregue antes de tentar mais ações de reparo.

## Caminhada indisponível ao segurar uma tubulação ou esteira

Feche o Painel, equipe o **suporte empilhável** correspondente, mire em um ponto final aberto existente e reabra **K → Caminhada**. Verifique o resumo de Retomada. Não coloque um novo suporte inicial primeiro. Suportes de parede/piso e pontos finais ambíguos ou ocupados não podem iniciar um barramento retomado. Veja [Caminhada Smart](pt-BR-Smart-Walking).

## Câmera Ativada ou layout parece inalterado

Os menus nativos ocultam as imagens da câmera. Retome após alterar Habilitado. Na Câmera 2.0, uma edição explícita de **Todos os salvamentos** inclui substituições salvas para o mundo atual; escolha **Este salvamento** para uma exceção local. As configurações do menu são salvas imediatamente, enquanto as alterações de layout/HUD arrastadas exigem **Concluído / Bloquear**. A ação Cancelar compartilhada descarta edições de layout pendentes. Não é necessário recarregar o mundo para essas configurações.

## Relatando Problemas

Ao relatar um problema, inclua:

- O que você estava tentando construir.
- O nome do objeto de construção.
- O tamanho da grade.
- Qual recurso do Smart estava ativo.
- Se Auto-Conectar ou Extensão estavam envolvidos.
- Jogador único ou multijogador.
- Anfitrião ou cliente, se multijogador.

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
