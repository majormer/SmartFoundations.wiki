[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> As capturas de tela compartilhadas mostram a interface em inglês.

# Bombas d'água

As Bombas d'água suportam grades horizontais do Smart, Extensão e Restauração. Seus destinos devem permanecer como colocações válidas de água.

## Escalonar ou Estender uma linha

Selecione uma Bomba d'água e use as contagens de grade X/Y e o espaçamento para um layout horizontal. Para Estender, segure a bomba correspondente e mire em uma existente, depois inspecione a bomba copiada e as conexões de tubulação suportadas antes de construir. Veja [Extensão](pt-BR-Extend) para controles de direção e módulos capturados.

Cada filho usa as verificações de profundidade da água e terreno já aplicadas pelo escalonamento do Smart. Uma primeira bomba válida não torna os outros destinos válidos. Mover a linha para águas rasas ou terreno pode invalidá-la.

![Uma prévia horizontal de duas Bombas d'água do Smart ao lado de seus controles de Escalonamento, com a repetição vertical desabilitada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Esta prévia **2×1×1** repete duas Bombas d'água horizontalmente em água real. Ambos os destinos passaram na validação de posicionamento; **Grade Z** e **Espaçamento Z** estão desabilitados. As prévias azuis não estão construídas e nenhum manifold de tubulação é mostrado. O encadeamento de energia está habilitado neste exemplo.

## Conecte as saídas

Depois de posicionar a grade horizontal de bombas, alinhe uma fileira correspondente de Tubulações cruzadas com as saídas. Com o Auto-Connect de tubos ativado, examine os ramais curtos e a tubulação compartilhada antes de construir. Mantenha todo o trajeto livre da margem e das rochas. As regras normais de posicionamento e os custos de materiais se aplicam.

![Duas Bombas d'água repetidas horizontalmente, com ramais curtos de Auto-Connect para uma tubulação compartilhada.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Duas Bombas d'água repetidas horizontalmente, com ramais curtos de Auto-Connect para uma tubulação compartilhada.

Este exemplo mostra a disposição conectada. Forneça energia para colocar as bombas em funcionamento.

## Escolha os controles

Para uma grade horizontal, abra **K → Escalonamento** e insira **Grade X/Y** e **Espaçamento X/Y**, ou use os [controles de escalonamento com a roda e teclado numérico](pt-BR-Controls). O HUD em tempo de execução relata a grade e o espaçamento ativo, enquanto a prévia do mundo mostra onde cada bomba ficará. Os controles de grade vertical não habilitam outra camada de água.

Para Extensão, mire em um extrator existente compatível com a receita correspondente equipada, depois ajuste a linha capturada com o Painel ou os controles do mundo. Para um Módulo salvo, use o fluxo de trabalho Restaurar abaixo. Em todos os casos, inspecione cada destino e seu roteamento de tubulação antes de disparar a Ferramenta de Construção FICSIT.

## Restaurar uma disposição salva

Capture o layout de Extensão suportado como um Módulo, depois use **K → Restaurar → Módulos → Carregar Módulo** para visualizá-lo novamente. Reverifique todos os destinos e o custo total de materiais; Restaurar ainda valida as colocações de água.

As Bombas d'água permanecem horizontais: grades verticais e camadas verticais de Extensão/Restaurar são excluídas. Outros extratores de recursos não ganham escalonamento de colocação livre com este suporte. As Mineradoras podem, em vez disso, usar [Smart Atualizar](pt-BR-Smart-Upgrade) em seus nós de recursos originais.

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
