[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Restaurar Smart

O Restaurar Smart salva seu trabalho no Smart! para que você possa reutilizá-lo mais tarde, compartilhá-lo ou carimbar um módulo inteiro de fábrica novamente da mesma maneira todas as vezes. Abra **K → Restaurar** no [Painel Smart](pt-BR-Smart-Panel-and-HUD) compartilhado. Suas duas subabas são **Presets de Grade** e **Módulos**.

É a resposta para "Gastei muito tempo ajustando este layout — como faço para recuperá-lo?"

![Tarefa Restaurar com subabas Presets de Grade e Módulos](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Presets de Grade

Um Preset de Grade salva tudo o que você configurou no Painel Smart, como um preset nomeado que você pode carregar com um clique:

- Tamanho da grade (X, Y, Z).
- Espaçamento, Degraus, Deslocamento e Rotação.
- O edifício e sua receita de produção selecionada.
- Configurações de Conexão Automática.

Use a aba Presets de Grade para:

- **Salvar do Painel** — nomeie sua configuração atual do painel e salve-a como um preset.
- **Carregar para o Painel** — carregue um preset salvo de volta no painel para ajustar antes de construir, ou aplique-o como está.
- **Exportar Código / Importar Código** — compartilhe um preset como um código, ou carregue um que alguém compartilhou com você.

Cada preset mostra um resumo em linguagem simples do que ele contém (edifício, grade, transformações, receita) para que você possa distingui-los de relance.

## Módulos

Um Módulo captura um **manifold de Extensão** inteiro — uma unidade conectada de edifícios com suas esteiras, tubulações, esteiras verticais, distribuidores e energia — que você pode carimbar repetidamente.

- Depois de visualizar ou construir uma [Extensão](pt-BR-Extend) Smart, ela vai para a **área de transferência da Extensão** no topo da aba. **Salvar como Módulo** transforma esse layout capturado em um Módulo nomeado e reutilizável.
- **Carregar Módulo** para um Módulo salvo para reconstruir esse layout: a Ferramenta de Construção FICSIT pode abrir automaticamente o edifício de origem e exibir uma prévia ao vivo que você pode **carimbar** (disparar para colocar, repetidamente) e **escalar com a roda do mouse** na hora.
- Como um Módulo restaurado não está travado em um lado da mesma forma que uma Extensão Escalonada nova, você pode **redimensionar a sequência em qualquer direção** ao longo do seu eixo antes de colocar — role para um lado para crescer em uma direção, e para o outro para crescer na outra.
- **Exportar Código / Importar Código** compartilham Módulos da mesma forma que os presets.

Cada Módulo mostra um resumo de suas partes (quantas esteiras, tubulações, distribuidores, etc.) para que você saiba o que ele reconstrói.

![A aba Módulos mostra uma disposição capturada de Construtores e sua entrada salva correspondente ao lado dos edifícios de origem.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

A aba Módulos mostra uma disposição capturada de Construtores e sua entrada salva correspondente ao lado dos edifícios de origem.

## Camadas e Módulos Salvos

Use **Z da Grade** para repetir o módulo salvo em andares adicionais, e **espaçamento Z** para ajustar o intervalo entre andares. Cada camada reconstrói suas fábricas e infraestrutura capturadas com custos normais de materiais.

Salvar após uma Extensão escalonada captura **um módulo completo**, para que possa ser repetido novamente em Restaurar. Se um módulo antigo contiver postes/cabos extras ou não conseguir identificar seus pontos finais de cabo, recapture-o de um layout funcional. Layouts salvos existentes não são reescritos automaticamente.

Buracos de piso de tubulação retêm seus suportes superior e inferior capturados no andar correto. Cabos de energia preservam cada face de saída e seus slots disponíveis. Um cabo além do alcance normal do jogo torna a prévia de Restaurar inválida; reduza o espaçamento ou ajuste o layout antes de construir. Um layout de origem alterado ou cotação de materiais também pode exigir a seleção da origem novamente.

Módulos de Bomba d'água permanecem horizontais e validam a profundidade da água e o terreno para cada filho. Suportes de rota associados retêm sua colocação capturada. Restaurar não habilita a clonagem arbitrária de edifícios de fábrica de outro mod.

**Carregar para o Painel** carrega valores de posicionamento editáveis; ele não constrói uma grade salva. **Carregar Módulo** habilita um layout capturado para posicionamento. Leia o resumo da entrada selecionada e os custos de materiais antes de construir.

## Controles do painel e do mundo

Use **K → Restaurar** para salvar, selecionar, carregar, importar ou exportar layouts. Após carregar, use o Painel de Escalonamento ou os controles de roda/teclado numérico para ajustar o posicionamento; o HUD relata a grade resultante e o ajuste ativo. Dispare a Ferramenta de Construção FICSIT para construí-la no custo exibido.

Para alternar entre restaurações aplicadas recentemente sem reabrir o Painel, segure `U` e pressione `Num 9` para o próximo preset recente ou `Num 3` para voltar. Veja [Controles](pt-BR-Controls).

## Compartilhar é Seguro para a Progressão

Presets compartilhados e Módulos são verificados em relação aos seus desbloqueios atuais antes de poderem ser importados ou aplicados. Se um deles precisar de um edifício, receita, esteira ou tubulação de um nível, esteira vertical, divisor, unificador, componente de energia ou outra peça que você ainda não desbloqueou, o Smart! o rejeita em vez de permitir que você construa algo que não poderia colocar manualmente.

Isso mantém as configurações compartilhadas honestas: importar uma nunca pula a progressão.

## Conteúdo das esteiras e conclusão

Os Módulos salvos descrevem a construção e as configurações; eles não duplicam a carga ativa das esteiras. Revise a cotação completa de materiais antes da colocação. Se uma operação relatar operação incompleta, inspecione o que foi colocado antes de tentar novamente; o cancelamento não promete desfazer a construção já realizada.

## Veja Também

- [Extensão](pt-BR-Extend) — o recurso cujos manifolds a aba Módulos captura.
- [Painel e HUD da Smart](pt-BR-Smart-Panel-and-HUD) — onde a aba Restaurar fica.
- [Escalonamento de Grade](pt-BR-Grid-Scaling) e [Transformações](pt-BR-Transforms) — o que um Preset de Grade salva.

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
